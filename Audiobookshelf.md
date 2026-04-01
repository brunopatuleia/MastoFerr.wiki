# Audiobookshelf Integration

Mastoferr connects to your [Audiobookshelf](https://www.audiobookshelf.org/) server and posts a toot with the book cover when you start or finish a new audiobook.

## Post Format

```
The Name of the Wind
The Kingkiller Chronicle, Book 1
Patrick Rothfuss
Narrated by Nick Podehl
[2009]

[cover image]

#NowReading #Audiobooks #Books #Fantasy #Epic
```

Subtitle and narrator are included when available. Genres are appended as hashtags (up to 5).

## Setup

1. In Audiobookshelf → **Settings → API Keys**, create a new key
2. In Mastoferr → **Settings → Auto Toots → Audiobookshelf**:
   - Enter your server URL (e.g. `http://192.168.1.x:13378`)
   - Enter the API token
3. Save

Mastoferr polls every 15 minutes. Each book is only posted once — already-posted IDs are tracked in the database.

## Share Links (optional)

If your Audiobookshelf is publicly accessible, Mastoferr can append a share link to the toot.

| Setting | Description |
|---------|-------------|
| ABS Public URL | The public-facing URL of your ABS server (e.g. `https://abs.example.com`) |
| Share link expiry | How long the link stays active, in hours |

Leave **ABS Public URL** blank to disable. This is purely opt-in — if you only use ABS on LAN or VPN there is nothing to configure here.

## Profile Field Update

Starting or finishing a book on Audiobookshelf also updates your **LAST BOOK** Mastodon profile field in the same loop iteration, showing `📚 Title by Author`. If you also have Goodreads configured, whichever source updated the field most recently takes precedence.
