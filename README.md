<div align="center">

# 📈 EmoQunt

**Sentiment-driven A-share / US-stock quantitative backtesting platform**

[中文](README_ZH.md) | English

A one-stop web experience for strategy building (templates and user Python code), backtesting,
parameter tuning, factor analysis and performance/risk management — with industry sentiment
factors and realistic trading costs. Ships with a modern **Vue3 SPA** (`/spa/*`) and a classic
Jinja2 frontend (`/`).

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![backtrader](https://img.shields.io/badge/backtrader-engine-8A2BE2)
![Vue](https://img.shields.io/badge/Vue%203-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![ECharts](https://img.shields.io/badge/ECharts-charts-AA344D)
![License](https://img.shields.io/badge/License-MITNC--1.0-red)

</div>

---

## 🖼 Screenshots

> Captured automatically via `conda run -n qdt python docs/screenshots/_capture.py --lang en` against the local source stack (the `--lang en` flag switches the UI to English and emits the `*-en.png` shots below; run it without the flag to regenerate the Chinese shots for [README_ZH](README_ZH.md)). The AI tool-card shot is kept from the Chinese UI — it requires a configured LLM key and its content is data-bound.

<table>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/screenshots/spa-home-light-en.png" alt="SPA home dashboard" width="100%"/><br/>
      <b>SPA home dashboard</b> — 10 draggable cards: quick entries · index strip (sparklines) · market breadth · K-line board · sector heatmap · top sectors · news source filter · recommendations · allocation donut · data-source heartbeats + sentiment calendar
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-kline-en.png" alt="K-line board" width="100%"/><br/>
      <b>K-line board</b> — candles + MA/BOLL overlays + MACD/KDJ/RSI sub-panels + last-price line + month-boundary ticks, day/week/month &amp; adjust switching
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-backtest-trades-en.png" alt="Backtest trade markers" width="100%"/><br/>
      <b>Backtest K-line trade markers</b> — backend <code>trades</code> passthrough, B/S arrows + weighted average-cost line, aligned with the backtest date range
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-home-tour-en.png" alt="First-visit tour" width="100%"/><br/>
      <b>First-visit tour</b> — driver.js, 7 steps; shown once, replayable
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-chat-tool-card-en.png" alt="AI tool card" width="100%"/><br/>
      <b>AI tool-result card</b> — Generative UI: quote card with one-click "open on homepage"
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-home-dark-en.png" alt="Dark mode" width="100%"/><br/>
      <b>Dark mode</b> — persists across reloads
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-backtest-en.png" alt="Backtest result" width="100%"/><br/>
      <b>Backtest result</b> — metric cards + dynamic equity/drawdown/return charts + risk panel
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-kline-week-en.png" alt="Weekly K-line" width="100%"/><br/>
      <b>Weekly K-line</b> — server-side aggregation, three linked panes
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-strategies-en.png" alt="Strategy list" width="100%"/><br/>
      <b>Strategy list</b>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-strategy-library-en.png" alt="Code strategy library" width="100%"/><br/>
      <b>Code strategy library</b> — user Python strategies, AST-whitelist validation, version snapshots &amp; rollback
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-strategy-detail-en.png" alt="Strategy detail" width="100%"/><br/>
      <b>Strategy detail</b> — parameters / source (CodeMirror) / versions / backtests / tuning tabs
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-runs-en.png" alt="Run history" width="100%"/><br/>
      <b>Run history</b> — async backtest runs with status filters, equity thumbnails and a detail dialog
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-tuning-en.png" alt="Tuning detail" width="100%"/><br/>
      <b>Parameter tuning</b> — IS/OOS dual metric columns + overfitting warning, final ranking by out-of-sample metrics, apply the best set
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-factor-library-en.png" alt="Factor library" width="100%"/><br/>
      <b>Factor library</b> — user Python factors, same sandbox and version history
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-factor-detail-en.png" alt="Factor detail" width="100%"/><br/>
      <b>Factor detail</b> — code / one-click HS300 analysis / versions
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-backtest-report-en.png" alt="Backtest report: monthly heatmap and trade details" width="100%"/><br/>
      <b>Backtest report · Round3</b> — monthly-returns heatmap (month×year) + trade-details table (FIFO round-trips with per-trade P&amp;L / holding days, all sortable)
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-market-en.png" alt="Market terminal" width="100%"/><br/>
      <b>Market terminal</b> — searchable symbol list, big-quote header, multi-period K-lines
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/spa-tunings-en.png" alt="Tuning tasks" width="100%"/><br/>
      <b>Tuning tasks</b> — every parameter-tuning run with combo progress and best combo
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/web-sentiment-en.png" alt="Sentiment analysis" width="100%"/><br/>
      <b>Classic sentiment analysis</b> (Jinja2, <code>/sentiment</code>)
    </td>
  </tr>
</table>

---

## ✨ Features

### 🧮 Backtesting engine
- **Dual-market cost models**: A-share `AShareCommInfo` (two-sided commission with 5 RMB minimum, sell-side-only 0.05% stamp duty, 0.001% transfer fee) vs US `USStockCommInfo` (symmetric commission); slippage always on (rate configurable)
- **Benchmark & risk-adjusted returns**: CSI 300 (A-share) / S&P 500 (US) benchmarks with Alpha / Beta / Information Ratio and overlay curves
- **Sentiment-filtered strategies**: crossover signals filtered by historical sentiment snapshots ("latest snapshot on or before the day" — look-ahead safe)
- **Trade-level win rate & trade markers**: per-fill `trades` passed to the SPA, rendered as B/S arrows plus an average-cost line on the backtest K-line
- **Performance & risk analytics**: total/annualized return, Sharpe, Sortino, max drawdown, Calmar, VaR/CVaR, downside deviation, stress-test scenarios; monthly returns (month×year) ship in the JSON payload and render as a heatmap
- **Tuning out-of-sample validation (OOS, anti-overfitting)**: the parameter grid backtests on the in-sample window only (default first 70%, tunable via `oos_ratio`); the IS top-5 plus baseline re-run on the **untouched** out-of-sample window and the final ranking follows OOS metrics; the detail page shows IS/OOS dual columns and an overfitting warning (OOS degrades >50% vs IS, or the IS argmax differs from the final best)

### 🗄 Data layer (multi-source failover)
- **A-share fallback chain**: Tushare Pro (optional, needs `TUSHARE_TOKEN`) → akshare Sina → Eastmoney → baostock, driven by a unified FetchRunner with **a per-source 30s hard timeout** (`QDT_SOURCE_TIMEOUT`) — a hung source degrades to the next instead of stalling the whole chain
- **US two-tier fallback**: yfinance (primary) → akshare Sina
- **Data-source health beats**: every fetch layer records success/failure (in-process, last 7 per source) exposed at `GET /api/data/source-health` and rendered as a homepage heartbeat bar
- **Local quote cache (SQLite + SWR)**: quote reads (`/api/kline` tail mode, market breadth, sector board) persist to `data/market_cache.db`; a fresh hit answers in milliseconds, a stale hit returns the old value immediately and refreshes in the background (de-duplicated per key) — the homepage first screen stays instant even right after a restart, where a cold fetch used to take 5–7 s
- **First-paint acceleration**: a startup warm-up thread (disable with `QDT_STARTUP_WARMUP=0`) prefetches index quotes, market breadth and the sector board into the local cache, so even the first visit on an empty cache skips the cold crawl; the homepage first paint is one aggregate `GET /api/market/overview` request (indices + watchlist + breadth + sectors instead of 8+ parallel calls; components fetched concurrently) — ~4 ms warm; with the PG/Redis cache, hits detect head/tail coverage gaps and **incrementally backfill only the missing window** (10-minute throttle), so a partial hit no longer serves stale data forever
- **Optional PostgreSQL + Redis cache** (one-command `docker-compose.yml`): read order Redis → PG → CSV → network; silently degrades to pure network mode
- Market data cached under `stock_data/`; sentiment snapshots at `nes_data/sentiment_results/{YYYYMMDD}.json` feed the homepage calendar and the backtest sentiment filter

### 🖥 Vue3 SPA (`/spa/*`)
- **Navigation**: collapsible grouped sidebar + breadcrumbs + dark mode + global command palette `Cmd+K` + top tab bar + sidebar favorites + first-visit tour (driver.js, replayable)
- **Global up/down colour scheme**: header dropdown — follow market (A-share red-up/green-down, US green-up/red-down) / red-up / green-up; applied at once to every K-line, sparkline and change badge, persisted to localStorage
- **Home dashboard**: quick entries, index strip (inline sparklines; click to open the chart; **includes S&P 500 / NASDAQ with a US badge**), watchlist panel (add/remove, inline sparklines, animated price & change flash; click to switch chart), recent backtests (one-click re-run with parameter refill), top sectors, news with source filter tabs, recommendations (click to drill into the chart), allocation donut (market / daily change / industry), data-source heartbeat bar, sentiment calendar; **draggable grid layout** persisted; SWR-style polling for quotes, backed by the local quote cache below
- **Market terminal** (`/market`): searchable symbol list (indices + watchlist), big-quote header with change badge, and multi-period candlestick chart (day/week/month)
- **Tuning tasks** (`/tunings`): every parameter-tuning task at a glance — combo progress bars, best combo, status filters and one-click access to the detail page
- **Multi-session AI chat**: session chips (new / switch / pin / rename / delete) with auto-generated titles, plus starter prompt cards grouped by Stocks / A-share factors / Data lookups — click one to start instantly
- **Dynamic ECharts**: equity/drawdown/daily-return **three-chart zoom linking** + monthly-returns heatmap + trade-details table (per-trade P&L / holding days); candlestick K-line + volume + indicator overlays + pinned tooltip panel; **dark-theme adaptation** for chart text/axes/tooltips (single source `lib/chartTheme.ts`)
- **Leaner first paint**: ECharts (~232 KB gz) loads as an async chunk via `LazyChart` — not downloaded until a chart page is visited
- **Code strategy library** (`/strategy-library`): user Python strategies validated by an AST whitelist, with version snapshots/rollback and detail tabs for parameters, source (lazy-loaded CodeMirror 6), versions, backtests and tuning
- **Run history & parameter tuning**: `/runs` lists async backtest runs with status filters, equity thumbnails and a detail dialog; `/tuning/:taskId` compares normalized equity curves of every grid combination (≤63 + baseline), shows an **IS/OOS dual-metric table (sortable)** with an out-of-sample progress bar and an **overfitting warning**, and applies the best set back to the strategy — the only write-back path to strategy parameters
- **Factor library** (`/factor-library`): author Python factors (top-level `compute(df) -> pd.Series` over one symbol's Chinese-column daily bars), same AST sandbox + version history, then run one-click cross-sectional analysis over the HS300 universe (IC / RankIC / ICIR / quantile returns / monotonicity) from the detail page's three tabs; A-shares only
- **SPA-exclusive pages**: strategy comparison (overlaid equity + metrics table), factor analysis (IC / quantile returns / monotonicity)
- **Browser-local persistence**: UI prefs (incl. the colour scheme), watchlist, backtest history & form, AI chat, favorites/tabs/layout/K-line preferences — all survive a refresh
- **AI investment assistant**: global drawer chat, LangGraph ReAct agent, SSE streaming + Markdown; **bind a code strategy** above the input and the agent picks up its parameters, source and latest backtest/tuning results ("the current strategy" just works); **structured tool-result cards** for quote/sentiment/recommendation/backtest/signal/strategy source/tuning task & progress/run history/factor analysis, with one click to open the chart
- **Tuning workflow in chat**: read the parameters → build a grid (≤63 combinations + baseline) → create the tuning task → poll it to a terminal state in the same turn → report the best combination against the baseline (parameters are never applied automatically)

### 🧾 Classic Jinja2 frontend (`/`)
- `base.html` + `app.css` design tokens, Bootstrap 5.3 + Font Awesome 6; 8 pages; the backtest form remembers your last input

### 🌍 Bilingual UI (Chinese/English)
- **Both frontends fully bilingual**: one-click language toggle in the SPA header and the Jinja2 navbar (中文 ⇄ English); the SPA persists to localStorage, the classic frontend to the `emoqunt_lang` cookie, and the SPA mirrors its choice into the cookie so the two frontends share one preference
- **Zero-dependency i18n**: the SPA uses a hand-rolled engine (`frontend/src/locales/`, per-view zh/en catalogs + a reactive `t()`); the backend uses `src/utils/i18n.py` (per-request ContextVar + `src/utils/i18n_data/` catalogs), consumed by Jinja2 templates through a global `t()`
- **Backend messages translate too**: form validation errors, strategy CRUD errors, recommendation reasons, agent tool notes, and matplotlib chart labels all follow the request language; the AI assistant replies in English under the English locale via a localized system prompt
- **Boundary**: data itself (quotes / sectors / news titles from Chinese sources such as akshare) and strategy descriptions keep their original language; backtest metric JSON keys (`总收益率` etc.) are the API contract and are translated only at display time

---

## 🚀 Quick Start

### 1. Requirements
- Python 3.11+ (conda recommended) + Node.js 18+ (only for building the SPA)
- Network access (akshare quotes, TrendRadar news, LLM API)

### 2. Install
```bash
pip install -r requirements.txt
cd frontend && npm install && npm run build   # build the SPA (/spa/* returns 503 without it)
```

### 3. Configure
```bash
cp .env.example .env    # fill in LLM API_KEY / LLM_MODEL / LLM_BASE_URL (AI assistant & sentiment)
                        # optional TUSHARE_TOKEN enables the primary Tushare data tier
```
Backtest/risk parameters live in `config/config.yaml` (overridable via `QDT_`-prefixed env vars).

### 4. Run
```bash
python web_app.py            # http://127.0.0.1:8000
```
- Classic frontend: http://localhost:8000/
- **Vue3 SPA**: http://localhost:8000/spa/
- SPA dev mode: `cd frontend && npm run dev` → http://localhost:5173/spa/ (`/api` proxied)

### 5. Optional: database cache layer
```bash
docker compose up -d         # PostgreSQL 16 + Redis 7 (via domestic mirror docker.m.daocloud.io)
```

### 6. Tests
```bash
pytest test/test_backtest.py test/test_tuning.py test/test_factor_library.py \
       test/test_quote_cache.py test/test_agent_p4.py test/test_agent_tools.py -v   # 700+ cases in the full suite
```
Pick test files explicitly — `test/` also contains manual scripts.

---

## 🧭 Usage

### Vue3 SPA routes

| Route | Purpose |
|-------|---------|
| `/spa/` | Home dashboard: quick entries, index strip, watchlist, K-line board, recent backtests, sectors/news/recommendations, allocation donut, source heartbeats |
| `/spa/backtest` | Backtest (form memory + dynamic charts + trade markers + risk analysis; supports `?historyId=` refill) |
| `/spa/strategies` | Strategy list (view/delete) |
| `/spa/strategy-library` · `/spa/strategy-library/:id` | Code strategy library and detail (parameters / source / versions / backtests / tuning) |
| `/spa/runs` | Run history — async backtest runs with status filters, equity thumbnails and a detail dialog |
| `/spa/tuning/:taskId` | Tuning detail — normalized equity comparison, IS/OOS metrics table with overfitting warning, apply the best parameters |
| `/spa/sentiment` | Sentiment analysis (news + sector scores) |
| `/spa/daily-recommend` | Daily recommendations |
| `/spa/strategy-compare` | Strategy comparison (2–5 equity curves + metrics table) |
| `/spa/factor-analysis` | Factor analysis (IC / quantile backtests / monotonicity) |
| `/spa/factor-library` · `/spa/factor-library/:id` | Factor library and detail (code / one-click HS300 analysis / versions) |

### Classic (Jinja2) routes

| Route | Purpose |
|-------|---------|
| `/` | Home — feature entries and system highlights |
| `/backtest` · `/run_backtest` | Backtest form and result (metric cards + equity/drawdown/dashboard charts) |
| `/strategies` | Strategy list — create/edit/delete custom strategies |
| `/sentiment` · `/analyze_sentiment` | Sentiment analysis and per-stock sentiment result |
| `/daily_recommend` | Daily recommendations (Top-3 sectors + ranked stock table) |

### API

<details>
<summary><b>Expand API list</b> (both frontends share the same <code>/api/*</code> endpoints; data-heavy handlers run in a threadpool)</summary>

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check (includes PG/Redis cache connectivity) |
| `/api/strategies` / `list` / `detail/{name}` / `templates` | GET | Strategy queries |
| `/api/strategies/create_new` / `create_from_template` | POST | Create strategies |
| `/api/strategies/{name}` | PUT / DELETE | Update / delete a strategy |
| `/api/backtest/run` | POST | Run a backtest, returns JSON time series (incl. per-fill `trades`) |
| `/api/strategies/compare` | POST | Compare multiple strategies |
| `/api/factor/analyze` | POST | Factor IC / quantile analysis |
| `/api/kline` | GET | K-line OHLCV (`days` for recent window, or `start_date/end_date` range mode) |
| `/api/sentiment` / `sentiment/data` | GET | Sentiment data |
| `/api/sentiment/calendar` | GET | Sentiment calendar |
| `/api/daily-recommend` (`/refresh`) | GET | Daily recommendations |
| `/api/market/breadth` / `sectors` | GET | Market breadth / sector board |
| `/api/data/source-health` | GET | Data-source health beats (last 7 attempts per source) |
| `/api/v2/strategies*` | GET / POST / PUT / DELETE | Code strategy library (incl. `/validate` and version list/restore) |
| `/api/v2/backtest/runs*` | GET / POST | Async backtest runs: submit / list / detail |
| `/api/v2/tuning/tasks*` | GET / POST | Tuning tasks: create / poll / `…/apply` the best parameters |
| `/api/v2/factors*` | GET / POST / PUT / DELETE | Python factor library (incl. `/validate`, versions and `/analyze`) |
| `/api/agent/chat` | POST | AI assistant (SSE streaming) |
| `/api/agent/chat/sync` | POST | AI assistant (non-streaming) |

</details>

---

## 🏗 Architecture

<details>
<summary><b>Expand directory tree</b></summary>

```
EmoQunt/
├── config/                 # Configuration (config.yaml + QDT_-prefixed env overrides)
├── data/                   # Runtime SQLite stores: emoquant.db (business) + market_cache.db (regenerable quote cache)
├── docs/
│   ├── research/           # UI research & decision records
│   └── screenshots/        # README screenshots + capture script
├── emoquant/               # SDK exposed to user strategy/factor code (trading + data APIs, host-bound runtime)
├── frontend/               # Vue3 SPA (Vite + TS + Element Plus + ECharts + Pinia + CodeMirror 6)
│   └── src/
│       ├── views/          # Home/Backtest/Strategy library & detail/Runs/Tuning/Sentiment/Recommend/Compare/Factor library & detail
│       ├── stores/         # Pinia stores (chat/ui/watchlist/backtestHistory/favorites/tabs/homeLayout/klinePrefs + persist plugin)
│       ├── api/            # axios wrapper + SSE parsing + type definitions
│       ├── chart/ lib/     # Candlestick option assembler / color tokens / indicator pure functions
│       ├── components/     # CommandPalette/AppTabs/SentimentCalendar/ChatPanel/ChatToolCard/CodeEditor, etc.
│       └── layouts/        # Sidebar (with favorites) + breadcrumbs + tabs + dark/command palette layout
├── nes_data/               # Sentiment data & snapshots (sentiment_results/{YYYYMMDD}.json)
├── src/
│   ├── agent/              # LangGraph ReAct investment assistant (+ strategy-context injection)
│   ├── Strategy/           # Strategy base + dynamic factory + sentiment filter + user strategies + code sandbox/loader
│   ├── analysis/           # Factor analysis (IC / quantiles / monotonicity)
│   ├── backtest/           # Backtest engine + performance analyzer + cost models + trade recorder
│   ├── data/               # Data management: FetchRunner fallback chain + quote cache (SQLite SWR) + db.py (PG/Redis cache) + SnapshotStore
│   ├── factor/             # Sentiment/technical/market factors + daily recommendations
│   ├── risk/               # Risk management (sizing / stop-loss / VaR / stress tests)
│   ├── services/           # Thin service-orchestration layer (strategies / backtest / runs / tuning / factor library)
│   ├── store/              # Business SQLite (code strategies / runs / tuning / factors; WAL + per-thread connections)
│   └── utils/              # Paths / logger / validators / env / serialization / TTL cache
├── test/                   # pytest suite
├── web/                    # Classic Jinja2 frontend (templates + static)
├── docker-compose.yml      # Optional: PostgreSQL 16 + Redis 7 cache layer
└── web_app.py              # Entry point (FastAPI, both frontends + unified /api)
```

</details>

### Tech stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI + Uvicorn + Jinja2 (threadpooled data handlers); optional `psycopg_pool` + cache layer |
| SPA frontend | Vue 3 + TypeScript + Vite + Element Plus + ECharts + Pinia (zero-dependency localStorage persist plugin) + CodeMirror 6 (lazy-loaded editor) |
| Classic frontend | Bootstrap 5.3 + Font Awesome 6 |
| Data | akshare / Tushare Pro (optional) / baostock / yfinance; optional PostgreSQL 16 + Redis 7; local SQLite quote cache (SWR) |
| Backtesting | backtrader + custom dual-market cost models |
| Analysis & viz | pandas, numpy, scipy, scikit-learn; ECharts (SPA), matplotlib / seaborn / plotly (server) |
| AI | OpenAI-compatible LLM + LangChain + LangGraph (ReAct agent) |
| Testing | pytest (700+ cases across the backtest / tuning / factor-library / quote-cache / agent suites) |

---

## 📝 Backtesting engine highlights

### Transaction costs
- **A-shares** (`AShareCommInfo`): commission both sides (default 3 bps, 5 RMB minimum per trade), stamp duty **sell-side only** 0.05%, transfer fee both sides 0.001%, slippage 0.05% (always on)
- **US stocks** (`USStockCommInfo`): symmetric commission, no stamp duty or transfer fee

### Benchmark & risk-adjusted returns
- Fetches the benchmark automatically by market (A-share = CSI 300, US = S&P 500)
- Computes Alpha / Beta (covariance method) and the Information Ratio; draws the benchmark curve on the charts

### Sentiment filter
- Scans `nes_data/sentiment_results/*.json` historical snapshots (parsed by the single SnapshotStore) into a "snapshot date × industry" sentiment panel
- Each backtest day uses only the latest snapshot **on or before that day** — look-ahead safe
- When enabled, golden-cross buys require sector sentiment ≥ −threshold and death-cross sells ≤ threshold

---

## ⚠️ Notes

- First backtest data fetch needs network access (results are cached; the fallback chain switches automatically when a source misbehaves)
- Sentiment analysis needs a valid LLM API key
- `logs/`, `output/`, `nes_data/` directories are auto-created on first run
- `data/` holds the runtime SQLite stores (business DB `emoqunt.db` + regenerable quote cache `market_cache.db`; delete the latter to force a cold fetch)
- `/spa/*` returns a 503 hint when the SPA is not built (`frontend/dist` missing)
- Backtest results are for reference only and do not constitute investment advice

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

Released under the [MITNC-1.0](LICENSE) (MIT + NO CLAUDE) license.
