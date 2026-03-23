# Updating & Deploying

## Standard update

```bash
cd MastoFerr
git pull
docker compose up --build -d
```

## Behind a reverse proxy (HTTPS)

Set `APP_URL` to your public HTTPS URL in `.env`:

```
APP_URL=https://mastoferr.example.com
```

This enables the `Secure` cookie flag and ensures OAuth redirects work correctly.

## Proxmox LXC

```bash
pct exec <vmid> -- bash -c 'cd /opt/tootkeeper && git pull && docker compose up --build -d'
```

## Data persistence

The database and media are stored in `./data/` on the host (bind-mounted). They survive container rebuilds.

## Environment changes

After editing `.env`:

```bash
docker compose down && docker compose up -d
```
