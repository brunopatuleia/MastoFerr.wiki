# Discord Confirmation

Any auto-toot source can require your explicit approval before the toot is published. When enabled, Mastoferr sends a Discord notification and waits for you to act from the **Post Queue** page.

## How it works

1. A trigger fires (e.g. you star a track in Navidrome or finish an album)
2. Mastoferr queues the toot and sends a Discord message previewing the content
3. You click **Confirm and post** in Discord → the [Post Queue](#post-queue) page opens
4. Click **Post** to publish, or **Dismiss** to discard
5. If ignored, pending toots expire after 24 hours and are discarded automatically

## Setup

1. In Discord → your server → **Edit Channel → Integrations → Webhooks → New Webhook**, copy the URL
2. In Mastoferr → **Settings → Auto Toots → Discord Confirmation**:
   - Paste the webhook URL
   - Check the boxes for each source you want to gate

## Post Queue

The queue page (`/queue`, also linked in the sidebar) lists all pending posts in one place.

Each card shows:
- **Post type** (starred, album, abs_started, etc.)
- **Time until expiry**
- Whether a **cover image** is attached
- The full **toot text** as it will be posted
- **Post** and **Dismiss** buttons

After an action you are redirected back to the queue with a status message. The page auto-refreshes every 30 seconds so new items appear without a manual reload.

## Notes

- Pending toots are stored in memory — if the app restarts, unconfirmed toots are lost (the queue will be empty after a restart, but no duplicate notifications are sent)
- The `/confirm-toot/{token}` endpoint still works for any old Discord links already sent before this update
- The queue endpoint is protected by the same session auth as the rest of the app
- Per-source — you can gate some sources and leave others ungated
- The dedup failsafe still applies at post time: if an identical toot was already posted within 24 hours the post will be blocked even from the queue
