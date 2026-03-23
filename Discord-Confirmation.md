# Discord Confirmation

Any auto-toot source can require your explicit approval via Discord before the toot is published.

## How it works

1. The trigger fires (e.g. you start an audiobook)
2. Mastoferr queues the toot and sends a Discord message with a **Confirm** link
3. You click the link → the toot is posted
4. If you ignore it, the toot expires after 10 minutes and is discarded

## Setup

1. In Discord → your server → **Edit Channel → Integrations → Webhooks → New Webhook**, copy the URL
2. In Mastoferr → **Settings → Auto Toots → Discord Confirmation**:
   - Paste the webhook URL
   - Check the boxes for each source you want to gate

## Notes

- Confirmation links are single-use and expire after 10 minutes
- The endpoint is rate-limited to 10 clicks per 60 seconds per IP
- Per-source — you can gate some sources and leave others ungated
