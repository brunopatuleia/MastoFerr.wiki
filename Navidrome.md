# Navidrome Integration

Mastoferr connects to your [Navidrome](https://www.navidrome.org/) server for album and loved track auto-toots, as well as music profile updates.

## Setup

Configure in **Settings → Profile Fields → Music**:

| Setting | Description |
|---------|-------------|
| Navidrome URL | e.g. `http://192.168.1.x:4533` |
| Username | Your Navidrome username |
| Password | Your Navidrome password |

---

## Album Listening Posts

Posts a toot with the album cover when you finish listening to an album. "Finished" means ≥65% of the tracks were played in a single session, in track order. Skipping backwards resets the session. Session state is persisted to the database and survives app restarts.

**Post format:**
```
Artist Name
[Year] Album Title

[cover image]

#NowPlaying #Rock #Alternative
```

Enable in **Settings → Auto Toots → Album Listening Posts**.

---

## Loved Track Posts

Posts a toot with the album cover whenever you star/love a track in Navidrome. New stars are detected within ~60 seconds.

**Default post format:**
```
Artist - Track Title

[cover image]

#NowPlaying #Genre
```

Enable in **Settings → Auto Toots → Navidrome — Loved Track**.

### Template Variables

You can write a custom template using these variables (click the chips in Settings to insert them):

| Variable | Description |
|----------|-------------|
| `%Artist%` | Track artist |
| `%Title%` | Track title |
| `%Album%` | Album name |
| `%Year%` | Release year |
| `%GenreTag%` | First genre as a hashtag |
| `%GenreTags%` | All genre hashtags (up to 5) |
| `%GenreTags:N%` | First N genre hashtags |
| `%SimilarArtists%` | Top 3 similar artists from Last.fm (requires Last.fm API key) |
| `%SongLink%` | Odesli/Songlink URL for the track |
