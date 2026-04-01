# Profile Updater

Automatically updates your Mastodon profile metadata fields with what you're currently watching, reading, or listening to. Runs as a background thread and only writes to your profile when the content actually changes.

> Mastodon profiles support a maximum of **4 metadata fields**. The updater can occupy up to 4 slots (music, movies, books, custom). Enable only what you need if you use fields for other things like your website.

Configure in **Settings → Profile Fields**.

## Music — Last.fm / ListenBrainz / Navidrome / libre.fm

Shows your currently playing or most recently played track. You can configure multiple music sources — if one fails, the next is used as fallback. Updates every ~60 seconds.

**Example:** `🎵 Radiohead - Karma Police`

| Setting | Description |
|---------|-------------|
| Last.fm username | Your Last.fm username |
| Last.fm API key | Required for `%SimilarArtists%` in auto-toots |
| ListenBrainz token | Your ListenBrainz user token |
| Navidrome URL / user / password | Your Navidrome server credentials |
| libre.fm username | Your libre.fm username (no API key required) |

libre.fm uses the same API format as Last.fm and works as a standalone source or fallback.

## Movies — Letterboxd

Shows the last movie you watched from your public Letterboxd RSS feed. Includes year and star rating. Updates every 6 hours.

**Example:** `🎬 Oppenheimer (2023) ★★★★½`

## Books — Goodreads / Audiobookshelf

Shows the last book you finished and rated. Updated by:

- **Goodreads** — rated/finished book from your RSS feed (checked every 6 hours)
- **Audiobookshelf** — when you start or finish an audiobook (checked every 15 minutes); no rating shown since ABS does not provide one

If both are configured, whichever updated most recently wins.

**Example:** `📚 Dune by Frank Herbert ★★★★★`

## Custom Field

A static text field you control entirely. Useful for a status message, a link, or anything else.

## Field Order

Drag and drop the sections in Settings to control the order they appear on your Mastodon profile.
