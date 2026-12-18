# Phase 7: Verification and Testing

## 7.1 Ensure coolify-proxy (Traefik) is running

After restoring the DB and restarting Coolify, the proxy may remain stopped:

```bash
ssh root@DEST_IP "docker start coolify-proxy 2>/dev/null; docker ps --filter name=coolify-proxy --format '{{.Names}}\t{{.Status}}'"
```

## 7.2 Set temporary sslip.io domains for testing

Since DNS still points to the old server, custom domains won't reach the new VPS. Temporarily set sslip.io domains on each resource so they're testable through the new Traefik proxy.

### Save current domains and set temporary ones

```bash
ssh root@DEST_IP "docker exec coolify php artisan tinker --execute=\"
use App\Models\ServiceApplication;
use App\Models\Application;

echo '=== ORIGINAL DOMAINS (SAVE THESE) ===' . PHP_EOL;

// ServiceApplications
\\\$svcApps = ServiceApplication::whereNotNull('fqdn')->where('fqdn', '!=', '')->get();
foreach (\\\$svcApps as \\\$app) {
    echo 'SvcApp ' . \\\$app->id . ' | ' . \\\$app->name . ' | ' . \\\$app->fqdn . PHP_EOL;
    \\\$app->fqdn = 'http://' . \\\$app->name . '-' . \\\$app->id . '.DEST_IP.sslip.io';
    \\\$app->save();
}

// Applications
\\\$apps = Application::whereNotNull('fqdn')->where('fqdn', '!=', '')->get();
foreach (\\\$apps as \\\$app) {
    echo 'App ' . \\\$app->id . ' | ' . \\\$app->name . ' | ' . \\\$app->fqdn . PHP_EOL;
    \\\$app->fqdn = 'http://' . \\\$app->uuid . '.DEST_IP.sslip.io';
    \\\$app->save();
}

echo PHP_EOL . '=== TEMPORARY DOMAINS SET ===' . PHP_EOL;
\""
```

Replace `DEST_IP` with the actual destination IP. Save the output — you'll need the original FQDNs to restore in Phase 8.

**Changing the FQDN in the database alone is not enough** — you must restart each affected service/app for Traefik to pick up the new routes. Use the deploy commands from step 6.0 to restart them.

## 7.3 Automated verification checks

Run these checks before asking the user to verify manually:

```bash
# Coolify panel responds
ssh root@DEST_IP "curl -s -o /dev/null -w '%{http_code}' http://localhost:8000"

# Container health — list any non-running containers
ssh root@DEST_IP "docker ps -a --format '{{.Names}}\t{{.Status}}' | grep -v 'Up '"

# Compare container count with source
echo "Source containers: $(docker ps -q | wc -l)"
echo "Destination containers: $(ssh root@DEST_IP 'docker ps -q | wc -l')"

# Check for failed jobs
ssh root@DEST_IP "docker exec coolify php artisan tinker --execute=\"
\\\$failed = DB::table('failed_jobs')->count();
echo 'Failed jobs: ' . \\\$failed . PHP_EOL;
if (\\\$failed > 0) {
    \\\$jobs = DB::table('failed_jobs')->latest()->limit(5)->get();
    foreach (\\\$jobs as \\\$job) {
        echo \\\$job->failed_at . ' | ' . \\\$job->exception . PHP_EOL;
    }
}
\""
```

### Curl each service through sslip.io

For each service with a temporary domain, check HTTP response:

```bash
ssh root@DEST_IP "curl -s -o /dev/null -w '%{http_code} %{url_effective}\n' http://SERVICE_NAME.DEST_IP.sslip.io"
```

## 7.4 User verification

After automated checks pass, ask the user to verify in the browser:

1. **Coolify Panel** — Accessible at `http://DEST_IP:8000`?
2. **Login** — Works?
3. **Each service** — Open via sslip.io domain and test basic functionality (n8n credentials, Chatwoot files, etc.)

If something doesn't work, investigate. Check logs:

```bash
ssh root@DEST_IP "docker logs CONTAINER 2>&1 | tail -50"
```

Do NOT proceed to Phase 8 until everything is working.
