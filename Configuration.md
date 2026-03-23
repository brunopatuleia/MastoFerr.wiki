# Configuration

All configuration is done via the `.env` file. Most settings can also be changed from the **Settings** page in the web UI after login.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_URL` | `http://localhost:6886` | The URL where Mastoferr is reachable. Important for OAuth redirects. Use `https://` if behind a reverse proxy with TLS. |
| `POLL_INTERVAL` | `5` | How often to sync new activity, in minutes. |
| `DB_PATH` | `/app/data/mastoferr.db` | Database path inside the container. |
| `MEDIA_PATH` | `/app/data/media` | Where downloaded media is stored inside the container. |
| `APP_PASSWORD` | *(disabled)* | Optional password to protect the web UI. Leave blank for no auth. |
| `MASTODON_INSTANCE` | | Your instance URL (e.g. `https://mastodon.social`). Can be set via OAuth instead. |
| `MASTODON_ACCESS_TOKEN` | | Access token. Can be set via OAuth instead. |
| `AI_PROVIDER` | *(disabled)* | AI provider for roast: `anthropic`, `openai`, `gemini`, or `openai-compatible`. |
| `AI_API_KEY` | | API key for the chosen AI provider. |
| `AI_MODEL` | *(auto)* | Model override (e.g. `claude-sonnet-4-6`, `gpt-4o`, `gemini-2.0-flash`). |
| `AI_BASE_URL` | | Base URL for `openai-compatible` providers (e.g. `http://localhost:11434/v1` for Ollama). |

## Ports

The default port is `6886`. To change it, edit `docker-compose.yml`:

```yaml
ports:
  - "8080:6886"
```

And update `APP_URL` to match:

```
APP_URL=http://your-server:8080
```
