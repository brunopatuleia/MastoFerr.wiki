# Backup & Export

## Markdown Archive

Toots are automatically exported to Markdown files, organized by year and month:

```
data/markdown/
  2024/01.md
  2024/02.md
  2025/01.md
```

New toots are appended on every sync cycle.

## Manual Export

From **Settings → Backup** you can download:

- **SQLite database** — the full `mastoferr.db` file
- **Markdown archive** — all `.md` files as a zip
- **Filtered data export** — subset of your archive (by type, date range, or query) as JSON or CSV

## Restoring

Stop the container, replace `data/mastoferr.db` with your backup, restart.
