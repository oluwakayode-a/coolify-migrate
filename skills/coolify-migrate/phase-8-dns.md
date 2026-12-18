# Phase 8: Repoint Domains and Shut Down Old Server

## 8.1 Restore original domains

Restore the original FQDNs saved in Phase 7.2 output:

```bash
ssh root@DEST_IP "docker exec coolify php artisan tinker --execute=\"
use App\Models\ServiceApplication;
use App\Models\Application;

// Restore each original FQDN — replace with actual values from Phase 7.2 output
// ServiceApplication::find(ID)->update(['fqdn' => 'ORIGINAL_FQDN']);
// Application::find(ID)->update(['fqdn' => 'ORIGINAL_FQDN']);
\""
```

**Changing the FQDN in the database alone is not enough** — you must restart each affected service/app for Traefik to pick up the real routes. Use the deploy commands from step 6.0 to restart them.

## 8.2 Guide DNS update

The user needs to update DNS records manually in their provider's panel. Tell them which domains need updating and to which IP (the new VPS). The essential step is changing the **A record** for each domain to the new IP.

## 8.3 Verify propagation

For each domain:

```bash
dig +short domain.example.com
```

The result should show the new VPS IP.

## 8.4 Verify SSL

Ask the user to access each service by domain and confirm the padlock appears. If SSL doesn't renew, guide them to: Coolify > Proxy > Regenerate SSL.

## 8.5 Stop services on the old VPS

After the user confirms everything works:

```bash
docker stop $(docker ps -q)
```

Warn that if they run anything outside Coolify on this VPS, they should stop containers selectively.

## 8.6 Final recommendations

Tell the user:

- **Do NOT delete the old VPS yet.** Keep it with containers stopped for at least 7 days.
- If something goes wrong, they can restart and revert DNS in minutes.
- After 7 days without issues, they can delete the old VPS.
