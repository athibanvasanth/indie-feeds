# indie-feeds

Custom RSS feed generators for independent media sites that don't offer RSS, plus an AI-summarized daily digest. Auto-generated via GitHub Actions and served through GitHub Pages.

**Live site:** [athibanvasanth.github.io/indie-feeds](https://athibanvasanth.github.io/indie-feeds/)

## Generated Feeds

| Site | Strategy | Feed |
|------|----------|------|
| The Wire | WordPress REST API (`/wp-json/wp/v2/`) | [feed.xml](https://athibanvasanth.github.io/indie-feeds/feed.xml) |
| The Caravan | JSON-LD structured data | [caravan.xml](https://athibanvasanth.github.io/indie-feeds/caravan.xml) |

The Wire also generates ~50 per-category feeds (politics, rights, economy, etc.) — see the [live site](https://athibanvasanth.github.io/indie-feeds/) for the full list.

## Daily Digest

An AI-summarized digest of the day's news, generated once a day and published at [digest.html](https://athibanvasanth.github.io/indie-feeds/digest.html) (password-locked: the page is AES-GCM encrypted in the browser).

- **Newsletters** (full content via [kill-the-newsletter](https://kill-the-newsletter.com/), Scroll via a feed converter): Guardian, NYTimes, The Wire Daily, The Hindu, Scroll
- **RSS articles**: The Hindu (Coimbatore), The News Minute, The Indian Express (via Bing News), The Wire, Mint, The Caravan, Al Jazeera, Democracy Now!, Simon Willison, Rest of World, Boris Cherny
- **Tech**: TLDR Tech (scraped daily)

`generate_digest.py` fetches everything from the last 28 hours, decodes tracking URLs (awstrack, ablink, piano.io), and feeds it to Claude Opus 5.5 (via the Claude Code CLI, billed against the subscription) to produce a structured HTML digest with sections for Today's Briefing, India, World, Tech, and more. Every story carries a link, and the footer shows a health line per source.

## How It Works

Each generator script targets a different site using whatever structured data is available:

- `generate_feed.py` — The Wire (WordPress API, fetches categories dynamically)
- `generate_caravan_feed.py` — The Caravan (JSON-LD structured data)
- `generate_digest.py` — Daily digest (newsletters + RSS + TLDR → Claude Opus 5.5 summary)

All feeds are RSS 2.0 with media thumbnails, full HTML content, author info, and categories.

## Setup

```bash
pip install -r requirements.txt

export BASE_URL="https://athibanvasanth.github.io/indie-feeds"
python generate_feed.py
python generate_caravan_feed.py

# digest needs the Claude Code CLI installed and authenticated
# (CLAUDE_CODE_OAUTH_TOKEN from `claude setup-token` — bills against the
# subscription, not a metered API key)
export CLAUDE_CODE_OAUTH_TOKEN="..."
python generate_digest.py

# output lands in the public/ directory
```

## Deployment

GitHub Actions runs the feed generators hourly (at minute 37; GitHub drops many scheduled runs, so in practice 3–5 a day). The same run checks whether today's (UTC) digest already exists and regenerates it only once, on the first run after UTC midnight. A laptop timer (`digest-trigger.timer`, in the dotfiles repo) dispatches the workflow when the live digest isn't today's. Everything then deploys to GitHub Pages via `actions/deploy-pages`.

## Tests

`python3 -m unittest test_digest` — covers `clean_digest`, `rss2json_to_rss` and the feed-route fallback (`fetch_feed_any`).

## License

MIT — see [LICENSE](LICENSE).
