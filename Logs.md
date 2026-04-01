# Logs

Mastoferr exposes a live log viewer at `/logs` so you can see what the app is doing in the background without SSHing into the container.

## How It Works

An in-memory circular buffer (last 500 entries) is attached to the root Python logger at startup. Every module — profile updater, collector, scheduler, auto-toot posting — writes to the same buffer. The buffer is reset on container restart.

## Using the Log Viewer

| Control | Description |
|---------|-------------|
| **Min level** | Filter to INFO, WARNING, or ERROR and above |
| **Live (3s)** | Toggle auto-refresh every 3 seconds |
| **Auto-scroll** | Keep the view pinned to the latest entry |
| **Clear** | Flush the in-memory buffer (does not affect Docker logs) |

Entries are colour-coded: white = INFO, orange = WARNING, red = ERROR / CRITICAL.

## What to Look For

| Log message | Meaning |
|-------------|---------|
| `Profile updater started / stopped` | Thread lifecycle events |
| `Profile updater: old thread still alive after 20 s stop wait` | Thread did not exit cleanly — check for hung API calls |
| `Toot blocked by dedup failsafe (type=…)` | The [dedup failsafe](Auto-Toots#dedup-failsafe) prevented a duplicate post |
| `Posted album toot: …` | Album toot fired successfully |
| `Album toot queued for confirmation: …` | Waiting for Discord approval |
| `Book field updated (ABS finished): …` | Audiobookshelf updated the profile LAST BOOK field |
| `Profile updater loop error: …` | Unhandled exception in the update loop — check the full message |

## API

| Endpoint | Description |
|----------|-------------|
| `GET /api/logs?level=INFO` | Returns the buffer as JSON; `level` can be DEBUG / INFO / WARNING / ERROR |
| `POST /api/logs/clear` | Flushes the buffer |

Both endpoints require authentication if `APP_PASSWORD` is set.
