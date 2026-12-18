# Phase 3: Collect Encryption Keys

Coolify backs up all service `.env` files automatically — you do NOT need to manually collect keys from every service. This phase only covers keys that are critical for the migration and may not be included in the `.env` backup.

## 3.1 APP_KEY from Coolify

```bash
grep "^APP_KEY=" /data/coolify/source/.env
```

## 3.2 N8N_ENCRYPTION_KEY

Skip if there is no n8n in `docker ps`.

The n8n encryption key is sometimes not set as an environment variable — n8n auto-generates one and stores it in its data directory. Check all three locations in order:

**1. Service .env files:**

```bash
find /data/coolify -name ".env" -exec grep -l "N8N_ENCRYPTION_KEY" {} \; 2>/dev/null
```

If found, extract the value. If the value is empty or `NOT_SET`, continue to the next method.

**2. Container environment:**

```bash
N8N_CONTAINER=$(docker ps --format '{{.Names}}' | grep -i n8n | head -1)
docker exec "$N8N_CONTAINER" printenv N8N_ENCRYPTION_KEY
```

**3. n8n data directory (auto-generated key):**

```bash
docker exec "$N8N_CONTAINER" cat /home/node/.n8n/.n8n-encryption-key 2>/dev/null \
  || docker exec "$N8N_CONTAINER" node -e "try{console.log(JSON.parse(require('fs').readFileSync('/home/node/.n8n/config','utf8')).encryptionKey)}catch(e){console.log('NOT_FOUND')}"
```

## 3.3 Present summary

Show the user the collected keys and ask them to save in a secure location as extra backup:

```text
Collected keys:
- Coolify APP_KEY: base64:xxxxx
- N8N_ENCRYPTION_KEY: xxxxx
```

Do NOT collect keys from other services (e.g. Chatwoot) — their `.env` files are backed up by Coolify and will be restored automatically.
