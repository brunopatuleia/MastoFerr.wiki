# Auto Toots

Mastoferr can automatically post to your Mastodon account based on your activity. All sources are opt-in and configured in **Settings → Auto Toots**.

## Available Sources

| Source | Trigger |
|--------|---------|
| [Audiobookshelf](Audiobookshelf) | You start a new audiobook |
| [Audiobookshelf (finished)](Audiobookshelf) | You finish an audiobook |
| [Navidrome — Album](Navidrome) | You listen to ≥65% of an album in track order |
| [Navidrome — Loved Track](Navidrome) | You star/love a track in Navidrome |
| [Weekly Music Recap](Weekly-Music-Recap) | Every Monday at midnight |
| Goodreads — Book Activity | You start or finish a book on Goodreads |

## Discord Confirmation

Any source can optionally require your approval via Discord before the toot is posted. When a trigger fires, Discord sends a preview of the toot; clicking the link opens the **Post Queue** (`/queue`) where you can **Post** or **Dismiss** each pending item. See [Discord Confirmation](Discord-Confirmation).

## Templates

Sources that support a custom template show clickable variable chips in the settings editor. Click a chip to insert the corresponding `%Variable%` placeholder at the cursor position. Available variables differ per source — see each source's page for the full list.

## Hashtags

Each source has a hashtag field. Leave it blank to use the default. Genre tags are appended automatically (up to 5) when genre data is available. All special characters (hyphens, ampersands, etc.) are stripped from genre names — e.g. `Avant-garde Metal` → `#AvantGardeMetal`.

## Dedup Failsafe

Every auto-toot is checked against a `posted_toots` database table before being sent. Posting is blocked if either condition is met:

| Rule | Threshold |
|------|-----------|
| Same **post type** (e.g. album, starred track) posted too recently | 30 minutes |
| **Identical content** (SHA-256 hash) already posted | 24 hours |

When a toot is blocked you will see a `WARNING: Toot blocked by dedup failsafe` entry in the [Logs](Logs) page. The table is pruned automatically — rows older than 24 hours are removed on each write.

This failsafe applies to all sources: album, starred track, book started/finished (Goodreads), weekly artists, ABS started/finished, and the Discord confirm-toot endpoint.
