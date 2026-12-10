<p align="center">
  <img src="./assets/hero-banner.jpg" alt="Stratton Oakmont — AI Stock Research Terminal for India & US" width="100%" />
</p>

<p align="center">
  <img src="./assets/pulse-header.svg" alt="Stratton Oakmont Live Stats" width="100%" />
</p>

# Stratton Oakmont — AI Stock Research Terminal & Quant Desk

**Live Site:** **[https://strattonoakmont.site](https://strattonoakmont.site)** · **Live Browser Demo:** **[https://strattonoakmont.site/demo](https://strattonoakmont.site/demo)** · **Public Sealed Record:** **[https://strattonoakmont.site/record](https://strattonoakmont.site/record)**

---

## The Goal (Jordan Belfort + Gordon Gekko, Rebuilt with Proof)

The name **Stratton Oakmont** (and handle **[@jordon-gekko](https://github.com/jordon-gekko)**) comes from the raw market obsession of **Jordan Belfort + Gordon Gekko** — hunting for asymmetric setups, reading tape, and sizing with conviction — **turned completely inside out**.

Instead of hype, back-dated screenshots, or black-box AI stock tips, everything here is built around **adversarial proof**:
1. **Seal first, reveal later:** Every day's research calls and paper-trader decisions are locked with a **SHA-256 cryptographic fingerprint** before the outcome is known, then revealed publicly **30 days later** at **[strattonoakmont.site/record](https://strattonoakmont.site/record)**.
2. **Point-in-time (`as_of`) truth:** Every price bar, SEC filing, NSE/BSE result, mutual fund factsheet, and news event is timestamped with when it actually became public — so neither the quant engine nor the AI debate can ever cheat by peeking into the future.
3. **Red-teamed theses & hard vetoes:** Every bullish or bearish thesis has to survive an automated bear/bull debate, country-risk governors, fragility guards, and calibration checks (`Brier` score tracking).

---

## Terminal Tour (GIF)

<p align="center">
  <img src="./assets/terminal-tour.gif" alt="Stratton Oakmont Terminal Tour" width="100%" />
</p>

---

## Screenshots

| Today & Session Playbook | Stock Workspace (One View per Ticker) |
| :---: | :---: |
| <img src="./assets/home.webp" alt="Today & Session Playbook" width="100%" /> | <img src="./assets/stock.webp" alt="Stock Workspace" width="100%" /> |
| **Markets, Heatmaps & Signals** | **Portfolio, Net Worth & MF Look-Through** |
| <img src="./assets/markets.webp" alt="Markets & Signals" width="100%" /> | <img src="./assets/portfolio.webp" alt="Portfolio & Fund Look-Through" width="100%" /> |

---

## Engineering Scale: 825,164 Lines of Code

Built from the ground up as a real, production multi-node research desk (not a wrapper around a chat prompt):

| Component | Files | Lines of Code | Highlights |
| :--- | ---: | ---: | :--- |
| **Quant & Ingestion Engine (`Python`)** | 1,546 | **316,995** | NSE/BSE bhavcopy, live WebSocket ticks, SEC EDGAR 10-K/10-Q/Form 4/13F, FRED macro, AMFI/MF factsheet PDF parser, factor rankings, VCP/PEAD/Quality setups, episodic memory |
| **Engine Test Suite (`Python`)** | 837 | **162,151** | Anti-lookahead & PIT checks, migration idempotency, paper-trader invariants, parser tests |
| **Web Terminal (`React + TypeScript`)** | 1,080 | **153,185** | Fast command-code navigation (`TDY`, `MKT`, `STK`, `CRED`), custom canvas charts, prerendered SEO pages, standalone `/demo` |
| **Edge API (`Node + TypeScript`)** | 769 | **113,852** | Express v2 API, WebAuthn/PIN lock, SSE live updates, encrypted credit-report parser, public showcase endpoints |
| **Database Schema (`PostgreSQL`)** | 65 | **46,474** | Partitioned price/tick tables (`38M+` live ticks), strict `stratton_ro` / `stratton_app` / `showcase_reader` role isolation |
| **Design System (`CSS`)** | 140 | **32,507** | Custom obsidian dark-mode tokens (`tokens.css`), enforced legibility & contrast tests |
| **Total** | **4,437** | **825,164** | **Solo-engineered end to end** |

---

## Public Links & Sitemap
- **[Home](https://strattonoakmont.site/)** — Overview of the quant research desk
- **[Product](https://strattonoakmont.site/product)** — AI Stock Research Terminal for India & US Markets
- **[Interactive Demo](https://strattonoakmont.site/demo)** — Try the live terminal in your browser with zero login
- **[Sealed Record](https://strattonoakmont.site/record)** — Daily SHA-256 sealed calls (30-day reveal lag)
- **[How It Works](https://strattonoakmont.site/how)** — Full pipeline from raw exchange feeds to sealed calls
- **[FAQ](https://strattonoakmont.site/faq)** — How seals, calibration, and data sourcing work
- **[Contact](https://strattonoakmont.site/contact)** · **[Feedback](https://strattonoakmont.site/feedback)** · **[Show Interest](https://strattonoakmont.site/interest)** · **[Legal](https://strattonoakmont.site/legal)**
- **Machine-readable:** [`llms.txt`](https://strattonoakmont.site/llms.txt) · [`sitemap.xml`](https://strattonoakmont.site/sitemap.xml)

> *This repository tracks public documentation and live site status ([`SITE_INDEX.md`](./SITE_INDEX.md)), synced automatically on every deploy via GitHub Actions.*

## Disclaimer
Stratton Oakmont is a personal quantitative research project. Nothing here or on `strattonoakmont.site` is investment advice, a recommendation, or a brokerage service. Not affiliated with the firm depicted in *The Wolf of Wall Street*.
