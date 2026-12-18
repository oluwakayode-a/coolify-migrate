# Phase 1: Configure SSH Access

Goal: Connect to the source VPS with its `.pem` key, then confirm password-based SSH access to the destination VPS.

## 1.1 Connect to the source VPS

From your local computer, use the source VPS IP, the SSH username provided by the VPS host (often `root` or `ubuntu`), and the path to its private key:

```bash
chmod 400 /path/to/source-key.pem
ssh -i /path/to/source-key.pem SOURCE_USER@SOURCE_IP
```

Replace the placeholders with your source VPS details. Keep the `.pem` file on your local computer; do not paste or upload its contents. Run the migration from the source VPS after connecting.

## 1.2 Get destination login details

Use the destination VPS SSH username and IP. The destination is configured for username/password authentication, so do not generate or install an SSH key for it. Keep the password out of commands and scripts; enter it only at SSH's password prompt.

## 1.3 Test destination access

From the source VPS, connect using the destination username and IP:

```bash
ssh -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new DEST_USER@DEST_IP "echo 'Connection OK'"
```

Replace `DEST_USER` and `DEST_IP`, then enter the destination password when prompted. Continue only after the command prints `Connection OK`. Use this same `DEST_USER@DEST_IP` target for destination SSH commands in later phases.
