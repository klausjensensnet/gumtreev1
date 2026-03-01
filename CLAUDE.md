# CLAUDE.md — AI Assistant Guide for gumtreev1

## Project Overview

This is a **minimal Python 2 web scraper** originally forked from
[ScraperWiki](https://classic.scraperwiki.com/scrapers/gumtreev1/) in June 2015.
Its purpose is to scrape classified advertisement listings from Gumtree.com,
currently targeting Porsche Boxster listings.

- **Language**: Python 2
- **Primary file**: `scraper.py` (37 lines)
- **Output**: SQLite database (`data.sqlite`, git-ignored)

---

## Repository Structure

```
gumtreev1/
├── .gitignore       # Ignores data.sqlite (scraper output)
├── scraper.py       # Sole source file — the entire scraper
└── CLAUDE.md        # This file
```

There are no subdirectories, no package files, no build system, and no test suite.

---

## Codebase Details

### scraper.py

The scraper imports three dependencies:

| Import | Source | Role |
|---|---|---|
| `scraperwiki` | ScraperWiki platform library | Data storage (SQLite) and HTTP helpers |
| `urllib.urlopen` | Python 2 stdlib | Fetches the target webpage |
| `BeautifulSoup` (v3) | `BeautifulSoup` package | Parses the HTML response |

**Target URL** (hardcoded):
```
http://www.gumtree.com/search?q=boxster&search_category=porsche
```

**Intended extraction targets** (via `soup.findAll()`):
- Profile page links (`<a href=...>`)
- Short descriptions
- Posting time
- Listing location
- Ad headline (`adLinkSB` CSS class)

> **Note**: The `soup.findAll()` calls in the current code use incorrect syntax —
> they pass raw HTML strings as attribute dictionaries rather than proper
> CSS selectors or attribute name/value pairs. The scraper **will not produce
> useful output** in its current state. BeautifulSoup v3 `findAll` expects
> `attr={"attribute_name": "value"}`, not HTML markup fragments.

---

## Dependencies

There is **no `requirements.txt` or any other dependency manifest**. The implicit
runtime dependencies are:

- `scraperwiki` — the ScraperWiki platform library (Python 2, legacy)
- `BeautifulSoup` (version 3, i.e., `from BeautifulSoup import BeautifulSoup`) — **not** `bs4`
- Python 2 standard library (`urllib`)

To run locally you would need Python 2 and these packages installed manually.
BeautifulSoup v3 is available on PyPI as `BeautifulSoup` (not `beautifulsoup4`).

---

## Running the Scraper

There is no build step. Run directly:

```bash
python scraper.py
```

Output (if the scraper worked correctly) would be written to `data.sqlite` via
the `scraperwiki` library. That file is `.gitignore`d.

---

## Development Conventions

Because the project has no linter, formatter, or test suite configured, apply
these minimal conventions when making changes:

- **Python version**: The codebase is Python 2. Do not introduce Python 3-only
  syntax (e.g., `print()` as a function call is Python 3; `print` as a statement
  is Python 2) unless explicitly modernising the whole file.
- **BeautifulSoup version**: The file imports from `BeautifulSoup` (v3), not
  `bs4` (v4). Keep imports consistent unless upgrading deliberately.
- **No tests**: There is no test infrastructure. If adding tests, use `pytest`
  and create a `tests/` directory.
- **No CI/CD**: There are no pipelines. Validate manually before committing.
- **Single-file scope**: Avoid splitting into multiple files unless complexity
  warrants it — the project's simplicity is intentional.

---

## Git Workflow

| Branch | Purpose |
|---|---|
| `master` | Stable / original code |
| `claude/*` | AI-generated changes (current convention) |

Push to the designated feature branch, never directly to `master` without review.

```bash
git push -u origin <branch-name>
```

Remote: `http://local_proxy@127.0.0.1:43612/git/klausjensensnet/gumtreev1`

---

## Known Issues

1. **Broken `findAll` calls** — All `soup.findAll()` invocations pass HTML markup
   strings as the `attr` dictionary keys and values. BeautifulSoup does not
   interpret these as selectors; they will silently return empty lists.
2. **Python 2 EOL** — Python 2 reached end-of-life in January 2020. The scraper
   cannot run on a modern Python 3 environment without a port.
3. **Hardcoded URL** — The target URL and search query are hardcoded; there is
   no configuration or CLI argument support.
4. **ScraperWiki platform dependency** — `scraperwiki` is a legacy library tied
   to the now-defunct ScraperWiki Classic platform. Its availability via pip may
   be limited.
5. **HTTP (not HTTPS)** — The target URL uses `http://`; modern Gumtree redirects
   to HTTPS, which `urllib.urlopen` in Python 2 will follow, but TLS certificate
   verification is absent.

---

## Suggested Improvements (for future work)

These are **not** active tasks — document only, implement only when requested:

- Port to Python 3 (`urllib.request.urlopen`, `from bs4 import BeautifulSoup`)
- Fix `findAll` attribute selectors to use proper BeautifulSoup API
- Replace `scraperwiki` storage with standard `sqlite3` module
- Add a `requirements.txt` pinning dependency versions
- Add parameterisation (search query, target URL) via CLI args or config file
- Add basic test coverage with `pytest`
