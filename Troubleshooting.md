# Troubleshooting

## Check the running container

```bash
docker compose ps
docker compose logs --tail=200 printbuddy
```

## Verify the image and compose source

```bash
grep -E 'image:|vmhomelab|maziggy|bambuddy' docker-compose.yml
```

Expected Printbuddy image:

```text
ghcr.io/vmhomelab/printbuddy:latest
```

or, for development testing:

```text
ghcr.io/vmhomelab/printbuddy:dev
```

If you see `ghcr.io/maziggy/bambuddy` or a raw compose URL under `maziggy/bambuddy`, refresh your compose file from the Printbuddy repo.

## Network mode

On Linux, `network_mode: host` is recommended for printer discovery, camera access, and virtual-printer workflows.

On Docker Desktop, use explicit port mappings instead because host networking is not available in the same way.

## Useful commands

```bash
# Pull latest stable image
docker pull ghcr.io/vmhomelab/printbuddy:latest

# Restart after config changes
docker compose up -d

# Follow logs
docker compose logs -f printbuddy
```
