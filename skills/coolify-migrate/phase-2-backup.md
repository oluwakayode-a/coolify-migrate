# Phase 2: Backup Everything

> **Scope:** Only back up databases managed by Coolify (ServiceDatabase and StandalonePostgresql models).
> Ignore containers deployed outside Coolify (e.g. docker-compose stacks, Harbor, or any container without a
> corresponding Coolify service record).
> Only back up actual database engines (PostgreSQL, MySQL, MariaDB, MongoDB). Skip Redis (handled separately via
> dump.rdb), ClickHouse, MinIO, and other non-database services.

## 2.0 Convert database containers running as ServiceApplication

Some database containers (PostgreSQL, MySQL, etc.) may be registered as `ServiceApplication` instead of `ServiceDatabase` in Coolify. This prevents backup configuration. Before setting up backups, find and convert them.

### Detect misregistered databases

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ServiceApplication;
\$apps = ServiceApplication::all();
foreach (\$apps as \$app) {
    \$img = strtolower(\$app->image);
    \$isDb = str_contains(\$img, 'postgres') || str_contains(\$img, 'pgvector')
        || str_contains(\$img, 'postgis') || str_contains(\$img, 'mysql')
        || str_contains(\$img, 'mariadb') || str_contains(\$img, 'mongo');
    if (\$isDb) {
        echo \$app->id . ' | ' . \$app->name . ' | ' . \$app->image
            . ' | service_id: ' . \$app->service_id . PHP_EOL;
    }
}
"
```

If any are found, convert each one. The conversion must:

1. Create a `ServiceDatabase` with the same data
2. Set `custom_type` so the UI recognizes the database type for backups
3. Migrate persistent volumes (bypass the cascade delete that would lose them)
4. Delete the `ServiceApplication` via direct query

### Detect the custom_type from the image

| Image contains                    | custom_type  |
| --------------------------------- | ------------ |
| `postgres`, `pgvector`, `postgis` | `postgresql` |
| `mysql`                           | `mysql`      |
| `mariadb`                         | `mariadb`    |
| `mongo`                           | `mongodb`    |

### Convert command

For each database container found above, run:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ServiceApplication;
use App\Models\ServiceDatabase;
use Illuminate\Support\Facades\DB;

\$app = ServiceApplication::findOrFail(APP_ID);

DB::transaction(function () use (\$app) {
    // 1. Create ServiceDatabase with same data
    \$db = ServiceDatabase::create([
        'name' => \$app->name,
        'human_name' => \$app->human_name,
        'description' => \$app->description,
        'image' => \$app->image,
        'exclude_from_status' => \$app->exclude_from_status,
        'is_log_drain_enabled' => \$app->is_log_drain_enabled,
        'service_id' => \$app->service_id,
        'is_migrated' => true,
        'custom_type' => 'CUSTOM_TYPE',
        'status' => \$app->status ?? 'running',
        'last_online_at' => \$app->last_online_at,
    ]);

    // 2. Migrate persistent storages (preserve volumes!)
    \$migrated = DB::table('local_persistent_volumes')
        ->where('resource_id', \$app->id)
        ->where('resource_type', 'App\\\Models\\\ServiceApplication')
        ->update([
            'resource_id' => \$db->id,
            'resource_type' => 'App\\\Models\\\ServiceDatabase',
        ]);

    // 3. Delete ServiceApplication via direct query (bypass cascade delete)
    DB::table('service_applications')->where('id', \$app->id)->delete();

    echo 'Converted! ServiceDatabase ID: ' . \$db->id . PHP_EOL;
    echo 'Volumes migrated: ' . \$migrated . PHP_EOL;
    echo 'databaseType: ' . \$db->databaseType() . PHP_EOL;
});
"
```

Replace `APP_ID` with the ServiceApplication ID and `CUSTOM_TYPE` with the detected type from the table above.

**Important notes:**

- `custom_type` is required for migrated databases (`is_migrated = true`) — without it the Coolify UI blocks the backup screen with "Select the type of database"
- The status field is copied from the ServiceApplication but may be stale. Step 2.2b will fix this by starting the parent service, which syncs the status automatically.
- Volumes are migrated via direct `UPDATE` to avoid the `ServiceApplication` deleting hook which cascade-deletes `persistentStorages()` and `fileStorages()`

### Verify conversion

After converting, confirm each new ServiceDatabase is backup-ready:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ServiceDatabase;
\$db = ServiceDatabase::find(DB_ID);
echo 'name: ' . \$db->name . PHP_EOL;
echo 'custom_type: ' . \$db->custom_type . PHP_EOL;
echo 'databaseType: ' . \$db->databaseType() . PHP_EOL;
echo 'status: ' . \$db->status . PHP_EOL;
echo 'backupSupported: ' . (\$db->isBackupSolutionAvailable() ? 'YES' : 'NO') . PHP_EOL;
"
```

## 2.1 Identify databases without backup configured

Check **both** ServiceDatabase and Standalone database models. The skill must cover all Coolify-managed databases.

### 2.1a ServiceDatabase models

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ServiceDatabase;
use App\Models\ScheduledDatabaseBackup;
\$dbs = ServiceDatabase::all();
foreach (\$dbs as \$db) {
    \$hasBackup = ScheduledDatabaseBackup::where('database_id', \$db->id)
        ->where('database_type', 'App\\\Models\\\ServiceDatabase')->exists();
    \$supported = \$db->isBackupSolutionAvailable();
    echo \$db->id . ' | ' . \$db->name . ' | backup: ' . (\$hasBackup ? 'YES' : 'NO')
        . ' | supported: ' . (\$supported ? 'YES' : 'NO') . PHP_EOL;
}
"
```

### 2.1b Standalone database models

Check each standalone type — these are databases deployed outside of a service stack:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ScheduledDatabaseBackup;

\$models = [
    'App\\\Models\\\StandalonePostgresql',
    'App\\\Models\\\StandaloneMysql',
    'App\\\Models\\\StandaloneMariadb',
    'App\\\Models\\\StandaloneMongodb',
];

foreach (\$models as \$modelClass) {
    if (!class_exists(\$modelClass)) continue;
    \$dbs = \$modelClass::all();
    foreach (\$dbs as \$db) {
        \$hasBackup = ScheduledDatabaseBackup::where('database_id', \$db->id)
            ->where('database_type', \$modelClass)->exists();
        echo \$modelClass . ' | ' . \$db->id . ' | ' . \$db->name . ' (' . \$db->uuid . ') | backup: '
            . (\$hasBackup ? 'YES' : 'NO') . PHP_EOL;
    }
}
"
```

### 2.1c Create backup schedules for databases without one

For each database **without backup** that is **supported** (PostgreSQL, MySQL, MariaDB, MongoDB, PostGIS — Redis is NOT supported), create the schedule. Use the correct `database_type` for the model:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ScheduledDatabaseBackup;

\$backup = ScheduledDatabaseBackup::create([
    'enabled' => true,
    'frequency' => 'daily',
    'save_s3' => false,
    's3_storage_id' => null,
    'database_id' => DATABASE_ID,
    'database_type' => 'DATABASE_TYPE',
    'team_id' => 0,
]);

echo 'Created backup ID: ' . \$backup->id;
"
```

Replace `DATABASE_ID` and `DATABASE_TYPE` (`App\Models\ServiceDatabase`, `App\Models\StandalonePostgresql`, etc.) for each database. Repeat for all that need it.

## 2.2 Backup Coolify (coolify-db)

Check if coolify-db backup is already configured:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ScheduledDatabaseBackup;
\$backup = ScheduledDatabaseBackup::find(0);
echo \$backup ? 'Backup configured: ' . \$backup->uuid : 'Backup NOT configured';
"
```

If **not configured**, set it up via tinker:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\Server;
use App\Models\StandalonePostgresql;
use App\Models\ScheduledDatabaseBackup;

\$server = Server::findOrFail(0);
\$out = instant_remote_process(['docker inspect coolify-db'], \$server);
\$envs = format_docker_envs_to_json(\$out);

\$database = StandalonePostgresql::create([
    'id' => 0,
    'name' => 'coolify-db',
    'description' => 'Coolify database',
    'postgres_user' => \$envs['POSTGRES_USER'],
    'postgres_password' => \$envs['POSTGRES_PASSWORD'],
    'postgres_db' => \$envs['POSTGRES_DB'],
    'status' => 'running',
    'destination_type' => 'App\\\Models\\\StandaloneDocker',
    'destination_id' => 0,
]);

\$backup = ScheduledDatabaseBackup::create([
    'id' => 0,
    'enabled' => true,
    'save_s3' => false,
    'frequency' => '0 0 * * *',
    'database_id' => \$database->id,
    'database_type' => 'App\\\Models\\\StandalonePostgresql',
    'team_id' => 0,
]);

echo 'Backup configured. UUID: ' . \$backup->uuid;
"
```

## 2.2b Start services with stale database statuses

The backup job silently skips databases whose status is not `running`. Before triggering backups, find any ServiceDatabase with a stale status and start its parent service through Coolify. This deploys the compose stack, which naturally syncs the status.

### Detect stale databases

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ServiceDatabase;
\$dbs = ServiceDatabase::all();
foreach (\$dbs as \$db) {
    if (!str_starts_with(\$db->status, 'running')) {
        echo 'STALE ' . \$db->id . ' | ' . \$db->name . ' | status: ' . \$db->status . ' | service_id: ' . \$db->service_id . PHP_EOL;
    } else {
        echo 'OK    ' . \$db->id . ' | ' . \$db->name . PHP_EOL;
    }
}
"
```

### Start each stale service

For each unique `service_id` from the stale list above:

```bash
docker exec coolify php artisan tinker --execute="
use App\Actions\Service\StartService;
use App\Models\Service;
\$service = Service::findOrFail(SERVICE_ID);
echo 'Starting service: ' . \$service->name . PHP_EOL;
StartService::run(\$service, false, false);
echo 'Done' . PHP_EOL;
"
```

Replace `SERVICE_ID` with each affected service. Wait ~30 seconds for containers to come up, then re-run the detect query above. All databases should show `running` or `running:healthy` before proceeding.

**Important:**

- Do NOT use `RestartService` — it stops containers but may not bring them back up reliably. Use `StartService` which is idempotent and deploys the full compose stack.
- If a service fails to start (e.g. image pull errors, missing registry credentials), skip it — there is no running database to back up. Log which services failed so the user can address them in the Coolify UI if needed.

## 2.3 Trigger all backups

```bash
# Dry-run first to see what will run
docker exec coolify php artisan schedule:run-manual --type=backups --dry-run

# Actually trigger
docker exec coolify php artisan schedule:run-manual --type=backups
```

To trigger a specific backup by ID:

```bash
docker exec coolify php artisan tinker --execute="
use App\Models\ScheduledDatabaseBackup;
use App\Jobs\DatabaseBackupJob;
\$backup = ScheduledDatabaseBackup::find(ID_HERE);
DatabaseBackupJob::dispatch(\$backup);
echo 'Backup dispatched for: ' . \$backup->database->name;
"
```

## 2.4 Backup Redis

Coolify's backup mechanism does not support Redis. For each Redis container, copy `dump.rdb` directly from the Docker volume.

List Redis containers:

```bash
docker ps --format '{{.Names}}' | grep -i redis
```

For each container:

```bash
# 1. Check if password is needed (try both env vars)
REDIS_PASS=$(docker exec CONTAINER printenv REDIS_PASSWORD 2>/dev/null)
[ -z "$REDIS_PASS" ] && REDIS_PASS=$(docker exec CONTAINER printenv REDIS_AUTH 2>/dev/null)

# 2. Force an up-to-date snapshot
docker exec -e REDISCLI_AUTH="$REDIS_PASS" CONTAINER redis-cli BGSAVE

# 3. Wait for completion (repeat until timestamp changes)
sleep 2
docker exec -e REDISCLI_AUTH="$REDIS_PASS" CONTAINER redis-cli LASTSAVE

# 4. Find the volume — try /data first, then check all mounts for dump.rdb
VOLUME=$(docker inspect CONTAINER --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Source}}{{end}}{{end}}')
if [ -z "$VOLUME" ] || [ ! -f "$VOLUME/dump.rdb" ]; then
    # Fallback: search all mount sources for dump.rdb
    for SRC in $(docker inspect CONTAINER --format '{{range .Mounts}}{{.Source}} {{end}}'); do
        if [ -f "$SRC/dump.rdb" ]; then
            VOLUME="$SRC"
            break
        fi
    done
fi

mkdir -p /data/coolify/backups/redis
cp "$VOLUME/dump.rdb" "/data/coolify/backups/redis/CONTAINER-dump.rdb"
```

Replace `CONTAINER` with each Redis container name.

## 2.5 Verify backups

Wait a few minutes for backups to complete, then verify:

```bash
ls -la /data/coolify/backups/
ls -la /data/coolify/backups/redis/

# Check Coolify backup logs
docker exec coolify php artisan logs:scheduled --lines=20
```

Verify that:

- Recent files exist (today's date)
- File sizes are not 0 bytes
- There are backups for each database
- There are .rdb files for each Redis container

If something failed, check errors:

```bash
docker exec coolify php artisan logs:scheduled --errors
```
