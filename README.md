<p align="center">
  <img src="./assets/hero-banner.jpg" alt="Stratton Oakmont AI stock research terminal" width="100%" />
</p>

<p align="center">
  <img src="./assets/pulse-header.svg" alt="Stratton Oakmont codebase metrics" width="100%" />
</p>

# Stratton Oakmont

Live site: [strattonoakmont.site](https://strattonoakmont.site) | Browser demo: [strattonoakmont.site/demo](https://strattonoakmont.site/demo) | Public calls: [strattonoakmont.site/record](https://strattonoakmont.site/record)

I built this because I wanted Jordan Belfort's tape-reading intensity and Gordon Gekko's obsession with market asymmetry, wired into an engineering stack that refuses to lie to itself. No back-dated calls, no curve-fit backtests masquerading as live alpha, and no hiding behind vague LLM commentary.

Every day, the desk ingests raw exchange data, scores stocks and Indian mutual funds strictly as of what was public at that timestamp (`as_of`), runs an adversarial bull/bear debate that tries to invalidate each thesis, and hashes the resulting calls with SHA-256 before the market outcome. Thirty days later, those seals open at [strattonoakmont.site/record](https://strattonoakmont.site/record) so anyone can check the receipts.

<p align="center">
  <img src="./assets/terminal-tour.gif" alt="Stratton Oakmont terminal tour" width="100%" />
</p>

## Screens inside the terminal

| Today & Session Playbook | Stock Workspace |
| :---: | :---: |
| <img src="./assets/home.webp" alt="Today and Session Playbook" width="100%" /> | <img src="./assets/stock.webp" alt="Stock Workspace" width="100%" /> |
| **Markets & Signals** | **Portfolio & Fund Look-Through** |
| <img src="./assets/markets.webp" alt="Markets and Signals" width="100%" /> | <img src="./assets/portfolio.webp" alt="Portfolio and Fund Look-Through" width="100%" /> |

## 825,164 lines of code, built from scratch

Getting India (NSE/BSE) and US data into one clean, point-in-time schema took way more code than I originally expected. When NSE changes a corporate filing format or an AMC tweaks its factsheet PDF layout, something breaks at 2am and you write another parser test.

| Layer | Files | Lines | What lives there |
| :--- | ---: | ---: | :--- |
| Quant & Ingestion Engine (Python) | 1,546 | 316,995 | NSE/BSE bhavcopy, INDstocks WebSocket ticks, SEC EDGAR (10-K, 10-Q, Form 4, 13F), FRED macro, AMFI/factsheet PDF parsing, VCP/PEAD/Quality setups, episodic memory |
| Engine Tests (Python) | 837 | 162,151 | Anti-lookahead checks, migration idempotency, paper-trader invariants, parser tests |
| Web Terminal (React + TypeScript) | 1,080 | 153,185 | Keyboard command codes (`TDY`, `MKT`, `STK`, `CRED`), custom Canvas charts, prerendered public pages, offline `/demo` |
| Edge API (Node + TypeScript) | 769 | 113,852 | Express v2 API, passkey and PIN unlock, SSE live updates, encrypted credit-report intake, public showcase & seal endpoints |
| Database Schema (PostgreSQL) | 65 | 46,474 | Partitioned tick and daily tables (38M+ live ticks), 947+ numbered migrations, isolated `stratton_ro`, `stratton_app`, and `showcase_reader` roles |
| Design System (CSS) | 140 | 32,507 | Tokenized dark-mode palette with automated contrast and legibility checks |

## Links

You can read the [product overview](https://strattonoakmont.site/product), walk through [how the pipeline works](https://strattonoakmont.site/how), check the [FAQ on SHA-256 seals](https://strattonoakmont.site/faq), inspect [`llms.txt`](https://strattonoakmont.site/llms.txt) or [`sitemap.xml`](https://strattonoakmont.site/sitemap.xml), or reach out via [contact](https://strattonoakmont.site/contact), [feedback](https://strattonoakmont.site/feedback), and [interest](https://strattonoakmont.site/interest) ([legal terms](https://strattonoakmont.site/legal)).

This repo holds public docs and live route status ([`SITE_INDEX.md`](./SITE_INDEX.md)), synced automatically via GitHub Actions.

*Research tooling only; not investment advice, not a broker, and not affiliated with the firm in The Wolf of Wall Street.*
