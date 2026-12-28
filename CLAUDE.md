# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This project uses `uv` for dependency management and `make` as the task runner.

```bash
# Install dependencies (recreates .venv)
make install

# Install Playwright Chromium browser binaries
make playwright-chromium

# Run all tests
make test

# Run a single test file
uv run -- pytest tests/test_html_parser.py -vv

# Run a single test by name
uv run -- pytest tests/test_rate_limiter.py::TestRateLimiter::test_name -vv

# Format code (black + isort)
make format

# Build package (dist/)
./build.sh

# Publish to PyPI
./build.sh --publish

# Build documentation
make docs
```

### Chrome Debug Profile (Local Browser Mode)

```bash
make chrome-debug-profile                           # Create ~/.config/google-chrome-debug
make chrome-debug-login URL=https://linkedin.com    # Log into a site using the debug profile
make chrome-debug-stop                              # Kill the debug Chrome instance
```

## Architecture

IntelliScraper is an async web scraping library built on Playwright. The entry point is `AsyncScraper` in `scraper.py`, which orchestrates everything.

### Browser Backend Strategy Pattern

`AsyncScraper` delegates all browser lifecycle to a `BrowserBackend` subclass (`browser/backend.py`):

- **`LocalBrowserBackend`** (`browser/local.py`): Connects via CDP to an existing Chrome instance running with `--remote-debugging-port=9222`. Pages opened by the scraper are closed on exit; the Chrome process is left running.
- **`ManagedBrowserBackend`** (`browser/managed.py`): Launches a fresh Chromium instance with fingerprint spoofing, proxy config, and session injection. Closes everything on exit.

Backend is selected at `AsyncScraper.__init__` time via the `use_local_browser` flag.

### Page Pool & Concurrency

`AsyncScraper.initialize()` creates a pool of `max_concurrent_pages` Playwright pages upfront. An `asyncio.Semaphore` gates access so at most `max_concurrent_pages` scrapes run simultaneously. Pages are returned to the pool via round-robin (`_get_available_page`).

### Rate Limiting

`RateLimiter` (`rate_limiter.py`) is a token-bucket limiter shared across all concurrent pages. `await limiter.acquire()` is called before each `page.goto()`. The rate limit is global — with 4 pages and 900 rpm, all 4 pages share 15 req/sec, not 15 each.

### Browsing Modes

`BrowsingMode` enum has two values — `FAST` (no simulation) and `HUMAN_LIKE` (random scroll + delays). Mode is auto-resolved in `_resolve_browsing_mode`: explicit > local browser (HUMAN_LIKE) > proxy present (FAST) > default (HUMAN_LIKE).

### Session Management

`Session` (Pydantic model in `common/models.py`) holds cookies, localStorage, sessionStorage, and a browser fingerprint dict. Sessions are captured interactively via the `intelliscraper-session` CLI (`scripts/get_session_data.py`) and loaded from JSON. `ManagedBrowserBackend` injects them into the browser context on startup.

### Parsers

`BaseParser` (`parsers/base_parser.py`) is the ABC. `HTMLParser` (`parsers/html_parser.py`) wraps BeautifulSoup + `html-to-markdown` and exposes `.text`, `.links`, `.navigable_links`, `.markdown`, `.markdown_for_llm` as `cached_property` attributes. Extend `HTMLParser` with `@cached_property` methods for site-specific extraction. The `_ConversionOpts` class is a duck-typed workaround for a broken Rust-backed constructor in `html-to-markdown` v3.x.

### Proxy

`ProxyProvider` ABC (`proxy/base.py`) defines `get_proxy() -> Proxy`. `BrightDataProxy` (`proxy/brightdata.py`) is the built-in implementation. Pass either a `Proxy` model or a `ProxyProvider` to `AsyncScraper`; if a `ProxyProvider` is given, `.get_proxy()` is called once at init. Proxy applies only in managed browser mode.

### Public API Surface

Everything intended for external use is re-exported from `intelliscraper/__init__.py`. The `__all__` list is the canonical public API.

### Key Data Models (`common/models.py`)

- `ScrapeRequest` — input parameters (url, timeout, proxy, session, mode)
- `ScrapeResponse` — output (status, http_status_code, elapsed_time, scrap_html_content, error_msg, session_id, browser_mode)
- `ScrapStatus` enum — `SUCCESS`, `PARTIAL_SUCCESS`, `FAILED`, `RATE_LIMITED`, `BLOCKED`, `TIMEOUT`
- `Session` — serializable auth session with `SessionStats` for time-series event tracking

### Python Version

Requires Python 3.12+ (pinned in `.python-version`). The project is built with `hatchling` and published as `intelliscraper-core` on PyPI.
