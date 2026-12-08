# DeepProwl (BETA 1.0)

Official website: [https://deepprowl.de/](https://deepprowl.de/)

**DeepProwl** is a 100% local desktop application for Technical SEO Auditing, Link Graph Analysis, and **AI Search Readiness** evaluation (**LLM / RAG / GEO**). Every project is stored locally in an isolated SQLite database — with no cloud subscriptions or artificial URL limits.

Built with **PySide6**, **PySide6-Fluent-Widgets**, **Peewee ORM**, **aiohttp**, and **Playwright**.

---

## 📦 Download

All builds and source code archives are published in **[Releases](../../releases)**:

- **Windows 11 (Ready-to-Run `.exe`)**:
  1. Download `DeepProwl-v1.0.0-beta.1-win64.zip` from **[Releases](../../releases)**.
  2. Extract the archive to any folder (e.g., `C:\Tools\DeepProwl`).
  3. Run **`DeepProwl.exe`**.
  > Projects, settings, and logs are stored locally in the `data/` folder right next to `DeepProwl.exe`.

- **Source Code (`.zip`)**:
  - Download `DeepProwl-v1.0.0-beta.1-source.zip` from **[Releases](../../releases)** and follow the setup steps below.

---

## 🌟 Key Features

- **Hybrid Crawler (`aiohttp` + `Playwright`)**:
  - Automatically switches between high-speed `aiohttp` for static HTML sites and `Playwright` (Chromium) for JavaScript/SPA rendering.
  - Configurable concurrency (1–10 threads), rate-limiting delays, `robots.txt` compliance, and scheduled re-crawls.
  - Full **Proxy Support (`HTTP`, `HTTPS`, `SOCKS4`, `SOCKS5`)** with built-in proxy testing in Settings and automatic failover.
  - Built-in **User-Agent** presets (`Chrome Desktop (Windows)`, `Firefox Desktop (Windows)`, `GoogleBot Desktop (Chrome)`, `BingBot`, `DeepProwl Bot`) plus `Custom Agent`.
- **Sitemap Diagnostics**:
  - Supports XML sitemaps, Sitemap Index files, `.xml.gz`, and plain-text sitemaps.
  - Detects server/HTML errors, in-file duplicates, cross-sitemap overlaps, scheme/domain mismatches, `robots.txt` blocks, and `hreflang` reciprocal errors, saving diagnostic history in SQLite.
- **Technical SEO Audit (11 Check Groups)**:
  - Title, Meta Description, Canonical tags, Heading hierarchy (`H1–H6`), URL parameters, Image `alt` & dimensions, OpenGraph / Twitter Cards, Schema.org (JSON-LD), Technical meta tags, HTML performance, and target keyword density.
- **AI Readiness Audit (14 Criteria)**:
  - Evaluates access for AI search crawlers (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), `llms.txt`, RAG chunking structure, direct-answer formatting, E-E-A-T signals (authorship, dates, citations), and structured Schema.org coverage.
- **Link & Graph Analysis**:
  - Internal vs. external link classification (`dofollow`, `nofollow`, `sponsored`, `ugc`), live HTTP status checks, **Crawl Depth**, and **Link Equity**.
  - Built-in **Orphan Pages** detection and **Insights** modal for **Deep Pages (Depth ≥ 4)** and **Anchor Quality Analysis**.
- **Modern Fluent UI & 4 Languages**:
  - Light & Dark themes, live log terminal, CSV/TSV exports, and instant switching across **English**, **Русский**, **Українська**, and **Deutsch**.

---

## 🚀 Running from Source

### System Requirements
- **Python**: 3.10 or higher
- **OS**: Windows 11, macOS, or Linux
- **RAM**: 4 GB minimum (8 GB recommended for Playwright SPA mode)

### Setup & Launch

1. Extract `DeepProwl-v1.0.0-beta.1-source.zip` and open a terminal in the extracted folder.
2. **Create and activate a virtual environment**:
   - **Windows 11 (PowerShell)**:
     ```powershell
     py -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **Linux / macOS**:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   playwright install chromium   # only required for Playwright SPA mode
   ```
4. **Launch**:
   - **Windows**: double-click `run.bat` (or run `.\run.ps1`)
   - **Linux / macOS**: `./run.sh`

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details.
