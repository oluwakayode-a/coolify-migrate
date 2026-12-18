# Phase 6: Restore Service-Specific Data

## 6.0 Deploy all Coolify-managed resources on the destination

After restoring the Coolify database, resources are configured but not running. Deploy **all** resource types — not just Services. Only deploy resources managed by Coolify (skip anything deployed via docker-compose or manually).

### Services

```bash
ssh root@DEST_IP "docker exec coolify php artisan tinker --execute=\"
use App\Actions\Service\StartService;
use App\Models\Service;
\\\$services = Service::all();
foreach (\\\$services as \\\$service) {
    echo 'Starting service: ' . \\\$service->name . ' (ID: ' . \\\$service->id . ')' . PHP_EOL;
    try {
        StartService::run(\\\$service, false, false);
        echo '  -> Dispatched' . PHP_EOL;
    } catch (\Exception \\\$e) {
        echo '  -> FAILED: ' . \\\$e->getMessage() . PHP_EOL;
    }
}
\""
```

### Applications

```bash
ssh root@DEST_IP "docker exec coolify php artisan tinker --execute=\"
use App\Jobs\ApplicationDeploymentJob;
use App\Models\Application;
use App\Models\ApplicationDeploymentQueue;

\\\$apps = Application::all();
foreach (\\\$apps as \\\$app) {
    echo 'Deploying app: ' . \\\$app->name . ' (ID: ' . \\\$app->id . ')' . PHP_EOL;
    try {
        \\\$deployment = ApplicationDeploymentQueue::create([
            'application_id' => \\\$app->id,
            'deployment_uuid' => (string) \Illuminate\Support\Str::uuid(),
            'force_rebuild' => false,
            'server_id' => \\\$app->destination->server->id,
            'destination_id' => \\\$app->destination->id,
            'is_webhook' => false,
        ]);
        dispatch(new ApplicationDeploymentJob(\\\$deployment->id));
        echo '  -> Dispatched' . PHP_EOL;
    } catch (\Exception \\\$e) {
        echo '  -> FAILED: ' . \\\$e->getMessage() . PHP_EOL;
    }
}
\""
```

### Standalone databases

```bash
ssh root@DEST_IP "docker exec coolify php artisan tinker --execute=\"
use App\Actions\Database\StartDatabase;
use App\Models\StandalonePostgresql;
use App\Models\StandaloneMysql;
use App\Models\StandaloneMariadb;
use App\Models\StandaloneMongodb;

\\\$models = [StandalonePostgresql::class, StandaloneMysql::class, StandaloneMariadb::class, StandaloneMongodb::class];
foreach (\\\$models as \\\$modelClass) {
    if (!class_exists(\\\$modelClass)) continue;
    foreach (\\\$modelClass::all() as \\\$db) {
        echo 'Starting DB: ' . \\\$db->name . ' (' . class_basename(\\\$modelClass) . ')' . PHP_EOL;
        try {
            StartDatabase::dispatch(\\\$db);
            echo '  -> Dispatched' . PHP_EOL;
        } catch (\Exception \\\$e) {
            echo '  -> FAILED: ' . \\\$e->getMessage() . PHP_EOL;
        }
    }
}
\""
```

Wait ~60 seconds for containers to come up, then verify:

```bash
ssh root@DEST_IP "docker ps --format '{{.Names}}\t{{.Status}}'"
```

If any resource fails to start (e.g. image pull errors, missing registry credentials), log it and continue — the user can address it in the Coolify UI later.

## 6.1 Configure N8N_ENCRYPTION_KEY

Skip if there is no n8n.

n8n stores its encryption key in `/home/node/.n8n/config` inside the container as JSON, not in the `.env`. Overwrite this file with the key collected in Phase 3 and restart:

```bash
ssh root@DEST_IP "docker exec N8N_CONTAINER sh -c 'echo \"{\\\"encryptionKey\\\": \\\"COLLECTED_KEY\\\"}\" > /home/node/.n8n/config' && docker restart N8N_CONTAINER"
```

Replace `N8N_CONTAINER` with the actual container name and `COLLECTED_KEY` with the key from Phase 3.2.

## 6.2 Restore Chatwoot storage

Skip if there is no Chatwoot.

Check if the service UUID changed:

```bash
ssh root@DEST_IP "ls /data/coolify/services/"
```

If it changed, move the files:

```bash
ssh root@DEST_IP "cp -r /data/coolify/services/OLD_UUID/* /data/coolify/services/NEW_UUID/"
```

## 6.3 Restore service databases

List backups and available containers:

```bash
ssh root@DEST_IP "ls -la /data/coolify/backups/ && echo '===' && docker ps --format '{{.Names}}\t{{.Image}}'"
```

Identify each backup, the corresponding database container, and type (PostgreSQL, MySQL). Generate and execute restore commands.

If database credentials are needed:

```bash
ssh root@DEST_IP "docker exec CONTAINER_DB printenv | grep -iE '(user|pass|database)'"
```

## 6.4 Restore Redis (service containers)

For each service Redis container on the destination VPS, restore the `.rdb` copied in Phase 2.4:

```bash
# 1. Find the Redis container volume on destination
VOLUME=$(ssh root@DEST_IP "docker inspect CONTAINER --format '{{range .Mounts}}{{if eq .Destination \"/data\"}}{{.Source}}{{end}}{{end}}'")

# 2. Stop the Redis container
ssh root@DEST_IP "docker stop CONTAINER"

# 3. Copy .rdb to the volume
ssh root@DEST_IP "cp /data/coolify/backups/redis/CONTAINER-dump.rdb $VOLUME/dump.rdb"

# 4. Restart the container
ssh root@DEST_IP "docker start CONTAINER"
```

Replace `CONTAINER` with each Redis container name. Repeat for all.

## 6.5 Restore Coolify Redis

Coolify Redis (`coolify-redis`) contains queue and cache state. Restore it too:

```bash
VOLUME=$(ssh root@DEST_IP "docker inspect coolify-redis --format '{{range .Mounts}}{{if eq .Destination \"/data\"}}{{.Source}}{{end}}{{end}}'")
ssh root@DEST_IP "docker stop coolify-redis && cp /data/coolify/backups/redis/coolify-redis-dump.rdb $VOLUME/dump.rdb && docker start coolify-redis"
```

Skip if no `coolify-redis-dump.rdb` was created in Phase 2.4.
