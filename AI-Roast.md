# AI Roast

The dashboard shows an AI-generated roast of your posting habits based on your archived toots. Supports Anthropic (Claude), OpenAI (GPT), Google (Gemini), and any OpenAI-compatible endpoint (Ollama, LM Studio, etc.).

## Setup

Set `AI_PROVIDER` and `AI_API_KEY` in `.env`, or configure them in **Settings → AI Roast**.

| Provider | `AI_PROVIDER` value | Default model |
|----------|---------------------|---------------|
| Anthropic | `anthropic` | `claude-haiku-4-5` |
| OpenAI | `openai` | `gpt-4o-mini` |
| Google | `gemini` | `gemini-2.0-flash` |
| Ollama / LM Studio | `openai-compatible` | set `AI_MODEL` + `AI_BASE_URL` |

## Feedback learning

- **👍** — roast used as style example for future generations
- **👎** — roast blacklisted and fed as a negative example; the AI learns to avoid it

## Posting

**Toot This** opens your Mastodon compose window pre-filled with the roast. You can edit or delete anything before posting — Mastoferr never posts directly from this feature.

Rate-limited to one generation per 30 seconds.
