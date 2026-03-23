# Search

Full-text search across all archived content — toots, notifications, favorites, and bookmarks — powered by SQLite FTS5.

## Usage

Go to the **Search** page and type a query. Use the filter chips to narrow results by type.

## Query syntax

| Syntax | Example | Behaviour |
|--------|---------|-----------|
| Plain words | `coffee morning` | All words must appear (AND) |
| Quoted phrase | `"good morning"` | Exact phrase match |
| Prefix | *(automatic)* | Plain words are prefix-matched: `coff` matches `coffee` |

FTS5 operators (`OR`, `NOT`, `NEAR`) are stripped for safety.

## Highlighted snippets

Matching terms are highlighted in results. The highlight is applied server-side and HTML-escaped.
