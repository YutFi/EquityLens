
<div align="center">

<img src="docs/assets/banner.png" alt="EquityLens: See beyond the stock price. Screens of the Overview and Company Research pages, shown with synthetic demo data." width="100%" />

<br />

# EquityLens

**See beyond the stock price.**
A free, open-source, no-account stock research and education platform, Malaysia (Bursa) first. It runs entirely in your browser, is hosted as a static site, and uses no paid API, backend or subscription.

<br />

[![Open the app](https://img.shields.io/badge/Open_the_app-5eead4?style=for-the-badge&logoColor=06101c&logo=googlechrome)](https://yutfi.github.io/EquityLens/)
[![Version](https://img.shields.io/badge/Version-0.3.0-818cf8?style=for-the-badge)](CHANGELOG.md)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6e9f18?style=flat-square&logo=vitest&logoColor=white)
![Lightweight Charts](https://img.shields.io/badge/Lightweight_Charts_5-131722?style=flat-square&logo=tradingview&logoColor=white)

[Data](#read-this-first-data) · [Features](#features) · [How it works](#how-it-works) · [Use it](#use-it) · [Install](#install) · [Structure](#project-structure) · [Known limits](#known-limits)

<sub>The banner shows the app's own screens with <b>synthetic demo data</b> (fictional companies). It is not market data.</sub>

</div>

<br />

> **Status: v0.3.0.** Only what is listed under [Features](#features) exists. Everything else is labelled as not built inside the app. See [`PROJECT_SPEC.md`](PROJECT_SPEC.md) for the full vision and [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md) for the honest gaps.

## Read this first: data

**There is no automatic live Bursa Malaysia price or financial-statement feed in this release, and the app says so.** No free, legitimately usable, browser-accessible source was found that works from a static site without an API key, a paid proxy or a backend (details in [`docs/DATA_PROVIDERS.md`](docs/DATA_PROVIDERS.md)). Rather than scrape an unlicensed source or invent numbers, EquityLens works with:

| Source | What it is |
| --- | --- |
| **Your own price data** | Import daily OHLCV CSV files you are entitled to use. Stored only in your browser. |
| **Your own financial statements** | Type them in from a company's published report, or import a CSV (template provided). Labelled "entered by you", never verified. |
| **Your own EODHD key** (optional) | Adds a *Fetch from EODHD* button for Bursa companies. **Experimental and untested live**: the build environment could not reach eodhd.com, so CORS and free-plan Bursa coverage are unconfirmed. If it fails you get a plain explanation and CSV import still works. |
| **Synthetic demo data** | Fictional companies with generated prices *and generated statements* so every page can be explored. Always labelled synthetic, never presented as market data. |
| **Unverified seed directory** | Well-known Bursa names (code and name only; not the official listing). |

Nothing in the app is labelled "verified".

## Features

Everything below runs on the data you have loaded, in your browser. Each calculation is unit-tested and documented in [`docs/FORMULAS.md`](docs/FORMULAS.md).

| | |
| --- | --- |
| 🧭 **Overview, Markets, Discover** | Index card, breadth, movers, unusual volume, volatility, traded-value heatmap, a rule-based non-causal summary and a security directory. |
| 🕯️ **Company Research** | Candlestick chart; moving averages, Bollinger bands, RSI, MACD, ATR, support and resistance with plain-language readings; financial statements, 20 ratios with formulas, and a transparent 0-100 financial-health score; valuation (DCF, peers, own history, dividend model, bank P/B) with editable assumptions; a statistical forecast with walk-forward backtest; risk metrics and what-if sliders. |
| 💲 **Valuation and Forecasting** | The same tools for any loaded company. Forecasts show a range, a backtest and a reliability label. |
| ⭐ **Opportunities and Stock Screener** | A rule-based research-priority scanner (undervalued, growth, dividend, momentum, recovery, warning signals) with visible criteria, and filters across price, valuation, growth, yield, health and risk. "No data" is handled separately from "failed". |
| ⚖️ **Comparison and Sector Intelligence** | Up to 5 companies on one rebased chart with metrics, and medians of the companies you have loaded. |
| 🧮 **Investment Simulator** | Hypothetical portfolios, average cost, realised and unrealised P/L, user-entered dividends. No real money. |
| 👁️ **Watchlist** | Lists with alert rules, checked only while the site is open. |
| 📥 **Import, backup, privacy** | CSV import with strict validation, backup and restore (prices, statements, portfolios, watchlists), clear-all, no tracking. Dark and light themes, Beginner and Advanced modes, responsive layout. |

Forecasts, valuations and scores are estimates from simple models. In testing on synthetic prices, the forecast page frequently reports that no method beat the naive baseline. That is the intended honest outcome, not a bug.

## How it works

```mermaid
flowchart LR
  A["Your CSV files,<br/>typed statements,<br/>optional EODHD key,<br/>demo data"] --> B["Import and<br/>quality check"]
  B --> C[("Browser storage<br/>IndexedDB and localStorage")]
  C --> D["Analytics<br/>indicators, ratios, health,<br/>valuation, forecast, risk"]
  D --> E["React pages<br/>charts and tables"]
```

1. Data enters only through the import dialog, the statement form, your optional EODHD key or the demo loader.
2. Every price series carries its own quality metadata (source, observation date, coverage and a status such as `historical`, `incomplete` or `demo`). The status is recomputed from the bars, not trusted from the file.
3. Pages never talk to a data source directly. They read from the local store through provider adapters, and one failing provider degrades to a notice rather than a crash.
4. Calculations live in `src/analytics/` as plain functions with direct unit tests. Charts use TradingView Lightweight Charts for candlesticks and a small dependency-free SVG chart for the rest.

The app starts empty on purpose. It shows only data you load and never invents prices.

## Use it

**Open the app: <https://yutfi.github.io/EquityLens/>.** No install, no account, no key. (It is published by GitHub Pages from `main`. If the link shows a 404, see [Publish your own copy](#publish-your-own-copy).)

**Explore with demo data (1 minute).** Press **Explore with synthetic demo data** on the Overview, or go to **Settings → Load synthetic demo data**. Visit **Overview**, **Company Research**, **Opportunities** and **Forecasting**. When you are done, **Settings → Remove demo data**.

**Load real price history.**

1. Get a daily price file (CSV) you are allowed to use, for example an export from your broker.
2. Press **Import data** (top right), pick the company from **Security** or add a new code and name (Bursa codes such as `1155`).
3. Choose the CSV file or paste the text, then press **Import**. The report shows any rejected rows. Nothing is repaired or invented.
4. Open **Company Research** and click the company. Use the range buttons (1M to MAX) and Daily, Weekly or Monthly to change the chart.

**Add financial statements** (for ratios, health score and valuation). On a company page open **Financials & health** and press **Enter or import financials**. Type figures from the published annual report, or download the template, fill it in and import it. Leave a box empty if you do not have the figure. Losses are negative numbers.

**CSV format.** Headers are matched case-insensitively with common aliases: `Date, Open, High, Low, Close, Volume` and optionally `Adj Close`. Dates must be ISO (`YYYY-MM-DD`) unless you explicitly choose DD/MM or MM/DD. Invalid rows are rejected and reported. Make sure you have the right to use the data you import. Many vendors forbid redistribution; see [`docs/DATA_LICENSING.md`](docs/DATA_LICENSING.md).

**Header controls.** **Beginner / Advanced** (more detail), light and dark theme, and the market selector. Press `/` to search.

**On an iPhone or iPad.** Open the site in Safari, tap **Share → Add to Home Screen**, and it opens full screen with its own icon. To carry data from a computer, use **Settings → Export backup**, send the file to your phone and **Restore from backup** there. Safari can delete saved website data if you do not visit for about a week, so export a backup regularly. Layout was checked at iPhone screen sizes in a desktop browser only, not on a physical iPhone.

**Back up your data.** Everything is stored in your browser only, so clearing site data or using a private window removes it. Use **Settings → Export backup** regularly.

**Troubleshooting.**

- *The page shows nothing:* that is the empty state. Load demo data or import a CSV.
- *Import rejects rows:* check the date format and that Open, High, Low and Close are positive numbers. The report names the problem rows.
- *"Not enough history" for a forecast:* forecasts need at least 150 daily bars.
- *My data disappeared:* browser storage was cleared or you used a private window. Restore from a backup.

## Install

You need **Node.js 22 or newer** and **npm**.

```bash
git clone https://github.com/YutFi/EquityLens.git
cd EquityLens
npm install
npm run dev        # local copy at http://localhost:5173
```

```bash
npm test           # unit and smoke tests
npm run typecheck  # TypeScript check
npm run build      # production build in dist/
npm run preview    # serve the production build locally
```

More detail: [`docs/INSTALLATION.md`](docs/INSTALLATION.md) and [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

### Publish your own copy

1. Fork or push this repository to your GitHub account.
2. In the repository open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`, or run the *Deploy to GitHub Pages* workflow from the **Actions** tab. The workflow type-checks, tests, builds and publishes.
4. Your site appears at `https://<your-username>.github.io/<repository-name>/`. If you rename the repository, set `VITE_BASE` in the workflow to `/<new-name>/`. Details: [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## Project structure

```text
src/
├── core/         # Types, market configuration, market status, date and format helpers
├── data/         # CSV import, aggregation, quality assessment, storage, demo data, provider adapters
├── analytics/    # Returns, indicators, ratios, health, valuation, forecast, risk, opportunities, portfolio, alerts
├── state/        # AppContext (prices, statements, portfolios, watchlists) and useMetrics
├── components/   # Layout, PriceChart, Heatmap, DataTable, ImportDialog, badges, research panels
└── pages/        # Overview, Markets, Discover, Company, Valuation, Forecasting, Opportunities, Screener ...
docs/             # Architecture, formulas, forecasting, data providers, licensing, deployment, limitations
public/           # Icons and web manifest
```

| Doc | Purpose |
| --- | --- |
| [`ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Structure, data model, provider adapters |
| [`DATA_PROVIDERS.md`](docs/DATA_PROVIDERS.md) | Source investigation and findings |
| [`DATA_LICENSING.md`](docs/DATA_LICENSING.md) | Licensing and redistribution notes |
| [`FORMULAS.md`](docs/FORMULAS.md) | Every calculation currently implemented |
| [`FORECASTING.md`](docs/FORECASTING.md) | Forecasting methodology as implemented |
| [`KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md) | What this release cannot do |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CHANGELOG.md`](CHANGELOG.md) | Contributing and release notes |

## Known limits

- **No live feed.** There is no automatic live Bursa price or financial-statement source, and no company events, announcements or news (no free licensed Bursa feed exists, so nothing is invented).
- **No research assistant.** It would need a language-model service, which conflicts with the no-account and no-paid-API rules.
- ARIMA is deliberately omitted. Real-time prices and other exchanges (NASDAQ, NYSE, SGX, HKEX, LSE are configured but not built) are not available.
- Cross-company analysis covers only the companies you have loaded, never "the market".
- The EODHD fetch is experimental and untested against the live service.
- It needs an internet connection to open the first time and has no offline mode yet.
- Not yet tested on a physical iPhone.

<div align="center">

<br />

<sub>EquityLens is an independent financial research and educational platform. Everything it shows is for information only, and nothing is personalised financial advice or a recommendation to buy or sell. Forecasts are estimates and historical performance does not guarantee future results.</sub>

<br />

<sub>Charts by <a href="https://github.com/tradingview/lightweight-charts">TradingView Lightweight Charts™</a> (Apache-2.0, attribution displayed). Licensed under the <a href="LICENSE">MIT License</a>.</sub>

<br />

**EquityLens** · See beyond the stock price.

</div>
