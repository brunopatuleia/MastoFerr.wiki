# Installation

## Requirements

- Docker and Docker Compose

## Steps

```bash
git clone https://github.com/brunopatuleia/MastoFerr.git
cd MastoFerr
cp .env.example .env
docker compose up -d
```

Open `http://localhost:6886`, enter your Mastodon instance domain (e.g. `mastodon.social`), and click **Login with Mastodon**. After authorizing, Mastoferr starts syncing your full history.

## Docker on Linux

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# log out and back in
docker compose up -d
```

## Headless / token-based setup

If you prefer not to use OAuth, set credentials directly in `.env`:

```
MASTODON_INSTANCE=https://mastodon.social
MASTODON_ACCESS_TOKEN=your_access_token_here
```

Get a token from your instance: **Preferences → Development → New application**, scopes `read write:accounts`.
