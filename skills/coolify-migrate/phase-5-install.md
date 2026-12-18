# Phase 5: Install and Restore Coolify on Destination

From here on, execute commands on the destination VPS via SSH.

## 5.1 Install Coolify

```bash
ssh root@DEST_IP "curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash"
```

Warn the user to NOT configure anything in the panel yet.

## 5.2 Stop Coolify services

```bash
ssh root@DEST_IP "docker stop coolify coolify-redis coolify-realtime coolify-proxy"
```

## 5.3 Restore the database

List available backups:

```bash
ssh root@DEST_IP "ls -lt /data/coolify/backups/coolify/"
```

Identify the most recent and restore according to format:

For `.sql`:

```bash
ssh root@DEST_IP "cat /data/coolify/backups/coolify/FILE.sql | docker exec -i coolify-db psql -U coolify"
```

For `.sql.gz`:

```bash
ssh root@DEST_IP "gunzip -c /data/coolify/backups/coolify/FILE.sql.gz | docker exec -i coolify-db psql -U coolify"
```

For `.dump`:

```bash
ssh root@DEST_IP "cat /data/coolify/backups/coolify/FILE.dump | docker exec -i coolify-db pg_restore -U coolify -d coolify --clean --if-exists"
```

For `.dump.gz`:

```bash
ssh root@DEST_IP "gunzip -c /data/coolify/backups/coolify/FILE.dump.gz | docker exec -i coolify-db pg_restore -U coolify -d coolify --clean --if-exists"
```

## 5.4 Configure APP_PREVIOUS_KEYS

Use the APP_KEY collected in Phase 3.1:

```bash
ssh root@DEST_IP "echo 'APP_PREVIOUS_KEYS=OLD_KEY' >> /data/coolify/source/.env"
```

Do NOT replace the current APP_KEY. Only add APP_PREVIOUS_KEYS.

## 5.5 Restart Coolify

```bash
ssh root@DEST_IP "curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash"
```

## 5.6 Fix SSH key permissions and authorize keys

This step must run **after** the Coolify restart (5.5), because the install script may generate or modify keys in `/data/coolify/ssh/keys/`.

Fix permissions on restored keys:

```bash
ssh root@DEST_IP "chmod 700 /data/coolify/ssh/keys/ && chmod 600 /data/coolify/ssh/keys/*"
```

Extract public keys from each private key and add to `authorized_keys` (do NOT replace existing entries). Without this, Coolify cannot SSH into localhost and all services will show "Server not reachable".

```bash
ssh root@DEST_IP "for key in /data/coolify/ssh/keys/*; do
    PUB=\$(ssh-keygen -y -f \"\$key\" 2>/dev/null)
    if [ -n \"\$PUB\" ]; then
        grep -qF \"\$PUB\" ~/.ssh/authorized_keys 2>/dev/null || echo \"\$PUB\" >> ~/.ssh/authorized_keys
        echo \"Authorized: \$(basename \$key)\"
    fi
done"
```

[Reference](https://coolify.io/docs/knowledge-base/how-to/backup-restore-coolify)

## 5.7 Verify panel access

Ask the user to access the panel in the browser (`http://DEST_IP:8000`) and confirm that:

- The panel opens
- Login works
- Resources appear
