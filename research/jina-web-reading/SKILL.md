---
name: jina-web-reading
description: Jina AI Reader for clean web page extraction — use `curl -s "https://r.jina.ai/URL"` to get LLM-ready markdown from any URL. Faster and more reliable than browser for static content. Documented fallback chains and domain-specific quirks.
---

# Jina AI Reader — Web Reading Pipeline

Read web pages as clean markdown. Fast, no browser needed, works on most content sites.

## Basic Usage

```bash
curl -s "https://r.jina.ai/https://example.com"
```

Just prepend `https://r.jina.ai/` to any URL.

## Fallback Chain

When Jina fails, use this ordered fallback:

1. **Jina Reader** → `curl -s "https://r.jina.ai/URL"` (try first, ~1 second)
2. **DuckDuckGo HTML** → `curl -s "https://html.duckduckgo.com/html/?q=QUERY"` (for search)
3. **Browser** → `browser_navigate` + `browser_snapshot(full=true)` (last resort, slow)
4. **Skip** → If all fail, note the gap and move on

## Rate Limit Handling

- Jina occasionally returns empty or truncated responses → retry once after 3 seconds
- If retry fails, fall back to DuckDuckGo or browser for same query
- Don't hammer Jina with >20 requests in <30 seconds — space them out in scripts

## Domain-Specific Quirks

### ✅ Works Great
| Domain | Use Case | Notes |
|--------|----------|-------|
| `explodingtopics.com/blog/trending-topics` | Trend discovery table | **NOT** the homepage — returns marketing page without data |
| `producthunt.com` | Top launches, reviews | Works reliably |
| `producthunt.com/products/slug` | Individual product pages | Good for competitor validation |
| `later.com/blog/tiktok-trends/` | TikTok trend roundups | Biweekly updates |
| `reddit.com/r/subreddit/*` | Subreddit threads | Works where browser gets blocked |
| `en.wikipedia.org` | Wikipedia articles | Clean markdown output |
| `github.com/*/blob/*` | README files, source code | Markdown rendering |
| `raw.githubusercontent.com` | Raw markdown files | Fallback for data.json lightweight mode |
| `arxiv.org/abs/*` | Academic paper abstracts | Good for research |
| `news.ycombinator.com` | HN threads | Comments included |
| `medium.com` | Blog posts | Clean article extraction |

### ⚠️ Partial / Needs Special URL
| Domain | Issue | Fix |
|--------|-------|-----|
| `explodingtopics.com` (homepage) | Returns marketing page, NO trend table | Use `/blog/trending-topics` path instead |
| `apps.apple.com` | App Store pages often fail | Use iTunes Search API instead: `curl -s "https://itunes.apple.com/search?term=QUERY&country=us&entity=software&limit=8"` |
| `twitter.com` / `x.com** | May require login for some content | Use `xurl` CLI skill instead |

### ❌ Blocked / Doesn't Work
| Domain | Issue | Alternative |
|--------|-------|-------------|
| `google.com/search` | Jina returns CAPTCHA page | Use DuckDuckGo HTML |
| `tiktok.com` | Login wall | Use Later.com trend reports |
| Bing Trends (`bing.com/trends`) | 404 discontinued | Use Google Trends RSS: `trends.google.com/trending/rss?geo=US` |
| `subrift.com` | Domain parked | Source is dead, skip |

## Output Format

Jina returns clean markdown:

```markdown
Title: Page Title

URL Source: https://example.com

Published Time: 2026-06-15

Markdown Content:
# Actual page content here

- Lists preserved
- **Bold** and *italic* preserved
[Links](url) preserved
```

The `## Markdown Content` section is the useful part — everything above is metadata.

## Tips

- **Always use `-s` flag** on curl to suppress progress bar output
- For programmatic use, pipe through `python3 -c "import sys; data=sys.stdin.read(); idx=data.find('## Markdown Content'); print(data[idx:] if idx>=0 else data)"` to strip Jina metadata headers
- When reading multiple URLs in a script, add `sleep 1` between requests to avoid rate limits
- Jina handles JavaScript-rendered pages (React, Vue, etc.) — this is its superpower over raw curl
