# Security

Security hardening was reviewed and applied by [Claude Code](https://claude.ai/claude-code) and Gemini Code Assist.

- **OAuth** — CSRF state token generated on login, verified in callback, cleared on use
- **Session cookie** — `SameSite=Strict`; `Secure` flag set automatically when `APP_URL` is `https://`
- **SSRF** — user-supplied URLs validated to block loopback and cloud metadata endpoints (169.254.169.254, etc.); Discord webhook URL validated against `discord.com/api/webhooks` allowlist
- **XSS** — FTS5 search snippets HTML-escaped server-side using sentinel markers; toot labels HTML-escaped before rendering in confirmation responses
- **Path traversal** — media IDs sanitized to `[a-zA-Z0-9_-]` before use as filenames
- **File type allowlist** — only safe media extensions (jpg, png, gif, webp, mp4, mp3, etc.) written to disk
- **Rate limiting** — AI roast: 1 req/30s; confirm-toot: 10 req/60s per IP
- **Auth** — `/auth/logout` requires an active session; all settings endpoints require authentication
- **SQL injection** — all queries use parameterized statements; FTS5 input sanitized before `MATCH`
- **Prompt injection** — toot content wrapped in XML delimiter tags before insertion into AI prompts
- **Container** — non-root user (`appuser`, UID 1000); memory capped at 512 MB, CPU at 1 core; health check enabled
- **Open redirect** — `?next=` on login validates relative paths only
