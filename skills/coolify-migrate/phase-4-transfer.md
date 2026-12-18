# Phase 4: Transfer Data to the New VPS

## 4.1 Create directories on destination

```bash
ssh root@DEST_IP "mkdir -p /data/coolify/backups /data/coolify/ssh"
```

## 4.2 Transfer backups

```bash
rsync -avz --progress /data/coolify/backups/ root@DEST_IP:/data/coolify/backups/
```

## 4.3 Transfer Coolify SSH keys

```bash
rsync -avz --progress /data/coolify/ssh/ root@DEST_IP:/data/coolify/ssh/
```

## 4.4 Transfer Chatwoot storage

Skip if there is no Chatwoot in `docker ps`.

Identify the volume:

```bash
CHATWOOT_CONTAINER=$(docker ps --format '{{.Names}}' | grep -i chatwoot | head -1)
docker inspect "$CHATWOOT_CONTAINER" --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\\n"}}{{end}}'
```

Identify the mount containing `/app/storage` or `/storage` and transfer:

```bash
rsync -avz --progress /data/coolify/services/UUID/ root@DEST_IP:/data/coolify/services/UUID/
```

Replace `UUID` with the actual service UUID from the mount path.

## 4.5 Transfer Docker credentials

Private registry images (e.g. Harbor, ghcr.io private repos) won't pull without Docker credentials. If the source has a Docker config, transfer it:

```bash
[ -f /root/.docker/config.json ] && rsync -avz /root/.docker/config.json root@DEST_IP:/root/.docker/config.json && echo "Docker credentials transferred" || echo "No Docker credentials found, skipping"
```

## 4.6 Verify transfer

```bash
ssh root@DEST_IP "ls -la /data/coolify/backups/ && ls -la /data/coolify/ssh/keys/"
```
