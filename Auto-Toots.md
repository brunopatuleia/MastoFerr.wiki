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

Any source can optionally require your approval via Discord before the toot is posted. See [Discord Confirmation](Discord-Confirmation).

## Templates

Sources that support a custom template show clickable variable chips in the settings editor. Click a chip to insert the corresponding `%Variable%` placeholder at the cursor position. Available variables differ per source — see each source's page for the full list.

## Hashtags

Each source has a hashtag field. Leave it blank to use the default. Genre tags are appended automatically (up to 5) when genre data is available. All special characters (hyphens, ampersands, etc.) are stripped from genre names — e.g. `Avant-garde Metal` → `#AvantGardeMetal`.
