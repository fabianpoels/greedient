# CLAUDE.md — Finance Agent

> This file is the authoritative reference for all development on this project.
> Read it fully before writing any code. Update it when architecture decisions change.

---

## 1. Project Overview

**Working title:** Greedient

Greedient is a self-hosted, open-source, agentic personal finance assistant. It is inspired by the OpenClaw architecture (plugin-based, conversational, proactive) but purpose-built for investment management.

The system manages a user's investment portfolio across multiple asset classes, monitors markets and unconventional signal sources, surfaces actionable opportunities aligned with the user's strategy, and optionally executes trades through connected brokers.

### What this project is NOT

- It is not a SaaS platform. It runs on infrastructure the user controls.
- It is not a passive dashboard. It proactively reaches out with intelligence and advice.
- It is not a reporting tool. Its primary purpose is to find and act on financial edge.
- It is not a high-frequency trading system. It operates on timescales of minutes to days.

---

## 2. Core Philosophy — The Prime Directive

> **This system exists to make money. Every architectural and feature decision should be evaluated against this goal.**

This is not a portfolio tracker with AI features bolted on. It is an **edge-seeking machine** — a system designed to find information asymmetry before markets price it in, and act on it in alignment with the user's investment strategy.

### 2.1 The Edge Principle

Markets efficiently process numerical data. Price moves, earnings beats, and volume anomalies are arb'd away quickly. The genuine, durable edge for a system like this lies in **unstructured qualitative signal at scale** — data that exists publicly but that no human analyst can read in full, and that traditional quantitative systems are not designed to process.

LLMs make this newly tractable. This is the core technical thesis of the project.

### 2.2 Signal Source Philosophy

The system must aggressively pursue both conventional and unconventional signal sources. Adding a new data source adapter should always be treated as a **first-class, high-value task** — not a maintenance item.

**Conventional sources (baseline, must-have):**
- OHLCV price data across all supported asset classes
- Financial news (Reuters, Bloomberg, Financial Times, sector press)
- Economic calendar (earnings dates, Fed meetings, CPI, ECB announcements)
- SEC/regulatory filings (8-K, insider buying/selling, short interest)
- Technical indicators (RSI, MACD, Bollinger Bands, volume profiles)
- Analyst ratings and price target changes

**Unconventional sources (differentiated edge — build and expand continuously):**
- **Reddit** — not just ticker sentiment. Emerging narratives, product complaints before earnings, sector mood shifts, post velocity patterns. Key subreddits: r/investing, r/stocks, r/wallstreetbets, r/SecurityAnalysis, sector-specific communities.
- **LinkedIn** — job posting patterns (mass hiring in a role = scaling; sudden departures = internal problems), executive hires from competitors, headcount growth/decline by company and sector, language shifts in job descriptions indicating strategic pivots.
- **GitHub** — developer activity on company open-source projects. Stars, commit velocity, contributor growth/decline. Relevant especially for technology stocks.
- **Patent filings** — public USPTO/EPO data. Clusters of patents in a new domain from a company can signal strategic direction months before announcements.
- **Earnings call transcripts** — the numbers are priced in instantly. The *language* used by executives (hedging, confidence levels, forward guidance vagueness, frequency of "uncertainty") contains processable signal that LLMs can extract across many calls simultaneously.
- **Job postings as macro signal** — cross-company patterns within a sector. If 40 semiconductor companies post "AI infrastructure engineer" roles in a 3-week window, something is shifting structurally.
- **Supply chain data** — shipping/import data (ImportYeti, Panjiva), logistics commentary, port congestion signals. Relevant for manufacturing, retail, and consumer goods.
- **StockTwits / X / financial forums** — momentum and narrative tracking.

### 2.3 Strategy Philosophy

The system operates with two distinct strategy tiers:

**Tier 1 — Established frameworks (production recommendations):**
Proven, well-documented investment strategies form the baseline. These include momentum, mean reversion, value/growth factor investing, sector rotation, and macroeconomic cycle positioning. These are the foundation. Do not reinvent them.

**Tier 2 — Experimental strategies (Strategy Lab):**
An isolated backtesting environment where novel, LLM-generated hypotheses can be validated against historical data before being promoted to production recommendations. Example: *"Companies where LinkedIn headcount grew >20% in 6 months tend to outperform their sector over the following quarter."* The system can propose and test hypotheses like this. They never reach the user as recommendations until they have evidential backing.

This separation keeps production recommendations disciplined while creating a structured space for genuine innovation.

### 2.4 The Never-Stop-Looking Principle

At every stage of development, ask: *"What signal are we not capturing that could generate alpha?"* This question should be present in feature planning, code review, and architecture discussions. The system is never "complete" from a signal-sourcing perspective.

---

## 3. Architecture Overview

The system is composed of six layers. Each layer has clearly defined responsibilities and interfaces. Layers communicate through defined data flows — no layer reaches across boundaries to call internals of another.

```
┌─────────────────────────────────────────────────────┐
│                  INTERFACE LAYER                     │
│         Web Dashboard (React)  +  Messaging*         │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                  AGENT CORE                          │
│     Onboarding Agent · LLM Orchestrator · Router    │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│            MARKET INTELLIGENCE LAYER                 │
│  Data Sources · Universe Builder · Coarse Filter    │
│  Intelligence Processor · Alert Engine              │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                EXECUTION LAYER                       │
│      Sandbox Engine · Order Manager · Risk Engine   │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                  DATA LAYER                          │
│   Broker Connectors · Portfolio Engine · Market DB  │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│               INFRASTRUCTURE                         │
│     Temporal · FastAPI · TimescaleDB · Redis         │
│     DuckDB · Docker Compose                          │
└─────────────────────────────────────────────────────┘
```

*Messaging Gateway (Telegram/Discord) is architecturally wired in but not required for POC.*

---

## 4. Tech Stack

### 4.1 Full Stack Reference

| Concern | Technology | Notes |
|---|---|---|
| Backend API | Python 3.13 + FastAPI + uvicorn | Async-native, WebSocket support |
| Agent orchestration | LangGraph | Stateful graphs, human-in-the-loop |
| LLM routing | LiteLLM | Model-agnostic: Claude, GPT, Ollama |
| MCP server | FastMCP | Exposes backend as MCP tools |
| Frontend | React 19 + Vite (SPA) | No SSR. `@vitejs/plugin-react` |
| UI components | shadcn/ui + Tailwind CSS | Consistent, accessible components |
| Financial charts | TradingView Lightweight Charts | OHLCV, candlestick, purpose-built |
| Primary database | TimescaleDB (Postgres extension) | Relational + time-series in one |
| Analytical queries | DuckDB (embedded) | Fast analytics on historical data |
| Cache + pub/sub | Redis | Market data cache, alert events |
| Workflow engine | Temporal + Python SDK | Stateful workflows, retry, audit |
| Crypto exchanges | CCXT | 100+ exchanges, unified interface |
| Technical indicators | pandas-ta | C-backed, runs on pandas DataFrames |
| Sentiment analysis | LLM API (POC) → FinBERT (optional) | See §8.2 |
| Broker: US stocks | Alpaca SDK | Paper trading for POC |
| Broker: EU stocks | DEGIRO (scraper/unofficial) | *Assumption — confirm before building* |
| Broker: Crypto | CCXT → Kraken (EU-friendly) | Confirm preferred exchange |
| Deployment | Docker Compose | Runs on host, outside devcontainer |
| Node package manager | yarn (via corepack) | No npm. `corepack enable && corepack prepare yarn@stable` |

### 4.2 Why React Over Svelte

React 19 is chosen over SvelteKit despite Svelte's technical merits, for one explicit reason: **agentic coding tool output quality is substantially higher for React**. LLM training data density for React (components, hooks, patterns, debugging) is orders of magnitude greater than for Svelte. Claude Code produces production-quality React in one pass; Svelte requires more iteration. At the scale of this project, that compounds significantly. This is a deliberate, documented trade-off.

### 4.3 Why FastMCP

The backend should expose itself as an MCP server from day one using FastMCP. This serves two purposes:
1. During development, Claude Code and other MCP-compatible tools can call the backend directly.
2. In production, the system becomes consumable by other AI agents (OpenClaw skills, Claude Desktop, etc.) — enabling integration with the broader agentic ecosystem without additional work.

### 4.4 Development MCP Tools (for Claude Code)

Configure these in your Claude Code environment:
- **PostgreSQL MCP** — direct schema inspection and query execution against TimescaleDB
- **Redis MCP** — inspect cache state during development
- **GitHub MCP** — PR and issue management
- **Docker MCP** — container orchestration and debugging

---

## 5. Repository Structure

Monorepo. All services in one repository.

```
greedient/
├── CLAUDE.md                    ← this file
├── README.md
├── docker-compose.yml           ← full stack definition
├── docker-compose.dev.yml       ← dev overrides (hot reload, etc.)
├── .env.example                 ← all required env vars, no secrets
├── .env                         ← gitignored, never committed
│
├── backend/                     ← Python FastAPI application
│   ├── pyproject.toml
│   ├── alembic/                 ← database migrations
│   ├── app/
│   │   ├── main.py              ← FastAPI app entrypoint
│   │   ├── config.py            ← settings via pydantic-settings
│   │   ├── api/                 ← REST + WebSocket route handlers
│   │   │   ├── portfolio.py
│   │   │   ├── alerts.py
│   │   │   ├── orders.py
│   │   │   ├── intelligence.py
│   │   │   └── ws.py            ← WebSocket endpoint
│   │   ├── agent/               ← LangGraph agent definitions
│   │   │   ├── orchestrator.py  ← main LLM orchestrator graph
│   │   │   ├── onboarding.py    ← onboarding agent graph
│   │   │   └── router.py        ← intent router (pre-LLM triage)
│   │   ├── intelligence/        ← market intelligence layer
│   │   │   ├── datasources/     ← pluggable source adapters
│   │   │   │   ├── base.py      ← DataSourceAdapter interface
│   │   │   │   ├── price.py     ← yfinance / Alpaca price feed
│   │   │   │   ├── news.py      ← NewsAPI / RSS
│   │   │   │   ├── reddit.py    ← PRAW adapter
│   │   │   │   ├── linkedin.py  ← LinkedIn job postings
│   │   │   │   ├── github.py    ← GitHub activity
│   │   │   │   ├── sec.py       ← SEC filings / EDGAR
│   │   │   │   ├── macro.py     ← FRED, ECB, economic calendar
│   │   │   │   └── earnings.py  ← earnings call transcripts
│   │   │   ├── universe.py      ← Universe Builder
│   │   │   ├── coarse_filter.py ← fast first-pass elimination
│   │   │   ├── processor.py     ← Intelligence Processor
│   │   │   └── alerts.py        ← Alert Engine (3 modes)
│   │   ├── execution/           ← execution layer
│   │   │   ├── order_manager.py ← Temporal workflow entry
│   │   │   ├── risk_engine.py   ← pre-trade validation
│   │   │   ├── sandbox.py       ← simulated broker
│   │   │   └── brokers/         ← pluggable broker connectors
│   │   │       ├── base.py      ← BrokerInterface
│   │   │       ├── alpaca.py
│   │   │       ├── kraken.py
│   │   │       └── degiro.py
│   │   ├── portfolio/
│   │   │   ├── engine.py        ← Portfolio Engine (source of truth)
│   │   │   └── cost_basis.py    ← FIFO / AVCO calculation
│   │   ├── mcp/
│   │   │   └── server.py        ← FastMCP server definition
│   │   ├── models/              ← Pydantic models (shared schemas)
│   │   │   ├── portfolio.py
│   │   │   ├── alerts.py
│   │   │   ├── orders.py
│   │   │   ├── signals.py
│   │   │   └── profile.py
│   │   ├── db/
│   │   │   ├── session.py       ← SQLAlchemy async session
│   │   │   └── models.py        ← ORM table definitions
│   │   └── workers/             ← Temporal workflow/activity definitions
│   │       ├── ingestion.py
│   │       ├── intelligence.py
│   │       ├── alerts.py
│   │       └── orders.py
│   └── tests/
│       ├── unit/
│       └── integration/
│
├── frontend/                    ← React 18 + Vite SPA
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Portfolio.tsx
│   │   │   ├── Intelligence.tsx
│   │   │   ├── Alerts.tsx
│   │   │   ├── Onboarding.tsx
│   │   │   ├── Sandbox.tsx
│   │   │   └── Settings.tsx
│   │   ├── components/
│   │   │   ├── charts/          ← TradingView wrappers
│   │   │   ├── portfolio/
│   │   │   ├── alerts/
│   │   │   ├── chat/            ← chat interface component
│   │   │   └── ui/              ← shadcn/ui components
│   │   ├── hooks/
│   │   ├── stores/              ← Zustand state management
│   │   ├── api/                 ← typed API client
│   │   └── ws/                  ← WebSocket client + event handlers
│   └── tests/
│
├── temporal/                    ← Temporal worker entrypoint
│   └── worker.py
│
└── infra/
    ├── timescaledb/
    │   └── init.sql             ← hypertable definitions
    └── redis/
        └── redis.conf
```

---

## 6. Component Responsibilities

### 6.1 Interface Layer

**Web Dashboard (React + Vite SPA)**
Primary and preferred UI. Communicates with the backend via REST for data fetching and WebSocket for real-time push (live prices, alert events, order status). Key pages:
- Dashboard — portfolio overview, allocation vs. target, recent alerts, market summary
- Portfolio — holdings detail, P&L, cost basis, performance over time
- Intelligence — live market intelligence feed, signal explorer, source breakdown
- Alerts — alert history, active alert rules, alert configuration
- Onboarding — initial setup flow and profile re-evaluation
- Sandbox — virtual portfolio management with simulated execution
- Settings — broker connections, data source config, notification preferences

**Messaging Gateway (Telegram / Discord — post-POC)**
Architecturally wired in from day one. Alert events and agent responses already route to a messaging interface abstraction. Enabling Telegram means implementing one adapter. Do not block on this for POC.

### 6.2 Agent Core

**Onboarding Agent (LangGraph)**
A multi-step conversational graph that produces an investor profile. Steps:
1. Risk tolerance assessment (conservative / moderate / aggressive)
2. Investment horizon (short / medium / long term)
3. Capital available for investment
4. Existing assets (manual entry or broker import)
5. Sector interests and exclusions
6. Strategy preference (income / growth / balanced / index)

Output: a structured `InvestorProfile` with a concrete `TargetAllocation` (percentage per asset class). This profile is the north star for all recommendation and alert logic.

Temporal triggers periodic re-evaluation (default: quarterly). When re-evaluated, the system compares the current portfolio against the updated profile and flags drift.

**LLM Orchestrator (LangGraph)**
The reasoning brain for conversational interaction. Responsibilities:
- Parse natural language queries and route to appropriate tools
- Generate "why this, why now" discovery context narratives for unknown assets
- Compose natural language responses from structured tool results
- Propose orders in response to user intent

Model routing via LiteLLM. Default: Claude (claude-sonnet-4-20250514). Fallback: GPT-4o. Local option: Ollama (llama3, mistral). Model is configurable per environment variable — no hardcoded model strings anywhere in the codebase.

**Intent Router (FastAPI, pre-LLM)**
Sits between the interface and the LLM. Intercepts simple, deterministic requests and resolves them without an LLM call:
- "What's my portfolio worth?" → direct Portfolio Engine query
- "What's the current price of AAPL?" → direct Market Data query
- "Show me my open alerts" → direct Alert Engine query

Only ambiguous, reasoning-required, or multi-step requests reach the LLM. This is a cost and latency optimisation that should always be maintained.

### 6.3 Market Intelligence Layer

**Data Source Aggregator**
Coordinates all external data ingestion. Each source is a class implementing `DataSourceAdapter`:

```python
class DataSourceAdapter(ABC):
    @abstractmethod
    async def fetch(self, context: FetchContext) -> list[RawEvent]:
        """Fetch raw events. Never interpret — just normalise and return."""

    @abstractmethod
    def source_id(self) -> str:
        """Unique identifier for this source."""

    @abstractmethod
    def credibility_weight(self) -> float:
        """0.0–1.0. Used in sentiment aggregation. Reuters > Reddit."""
```

Raw events are written to TimescaleDB unchanged. The intelligence layer interprets; the aggregator only normalises.

**Universe Builder (Temporal workflow — weekly)**
Builds the investable candidate universe from the investor profile. Process:
1. Resolve target sectors from strategy tags and interest fields
2. Apply market cap and liquidity filters based on risk tolerance
3. Query screener APIs (Polygon.io, Finviz) for matching assets
4. Include all supported asset classes: stocks, ETFs, crypto, metals, major FX rates
5. Store as a profile-linked asset list, refreshed weekly

The universe is the input to the discovery pipeline. It does not include assets already on the watchlist (those are processed on a faster cycle).

**Coarse Filter (Temporal workflow — daily + event-triggered)**
Fast, LLM-free first-pass elimination over the full universe. Eliminates ~90% of candidates using arithmetic on cached price data:
- Minimum average daily volume (liquidity floor, risk-adjusted)
- Volatility bounds (per risk tolerance profile)
- Trend direction (not in sustained downtrend)
- Minimum momentum signal (RSI range, unusual volume ratio)

Runs in seconds. Survivors (~50–120 assets) proceed to deep analysis.

Also triggered by macro events — if a significant sector event is detected, an immediate coarse filter scan of that sector fires regardless of schedule.

**Intelligence Processor (Temporal workflow — 15-minute cycle)**
Deep analysis engine. Processes two asset streams:
1. **Watchlist assets** — deep analysis every cycle
2. **Coarse filter survivors** — deep analysis once they pass the filter

For each asset, runs:
- Technical indicator scoring (RSI, MACD, Bollinger Bands, volume ratio, momentum)
- Sentiment analysis on all associated text events (news, social, transcripts)
- Cross-source signal aggregation into a composite score (-1.0 to +1.0)
- Profile relevance scoring (sector match, strategy alignment, holdings similarity)

Discovery candidates receive:
- A **scoring penalty** (0.80× multiplier) — unknown stocks require stronger evidence
- A **higher alert threshold** (0.85 vs 0.75 for watchlist)
- An LLM context generation step ("why this, why now") before alert delivery

**Alert Engine (Temporal — event + schedule triggered)**
Generates three distinct alert types:

| Alert Type | Trigger | Logic |
|---|---|---|
| **Risk** | Held asset | Stop-loss proximity, unusual volatility, macro shock on holdings |
| **Opportunity** | Watchlist or discovery | Composite + relevance score exceeds threshold |
| **Rebalancing** | Portfolio drift | Actual allocation deviates from target by >threshold (default: 5%) |

All alerts are:
- Deduplicated with a configurable cooldown window per ticker per alert type
- Persistent (stored in DB, not just in-memory events)
- Actionable (link to trade flow from the alert itself)
- Explainable (contributing factors enumerated, source events linked)

### 6.4 Execution Layer

**Sandbox Engine (first-class operating mode)**
The entire application can run in sandbox mode with zero broker connections. This is not a dev-only flag — it is a primary operating mode for users who want to simulate before committing real capital.

Sandbox and live portfolios are separate namespaces within the Portfolio Engine but use identical logic. The Sandbox Engine:
- Accepts orders from the Order Manager
- Simulates fills using real market prices
- Applies a configurable slippage model (default: 0.1% for liquid assets)
- Updates the virtual portfolio via the same Portfolio Engine path as live trades

**Order Manager (Temporal workflow)**
Central gatekeeper for all trade execution. Implemented as a Temporal workflow — every order is a recoverable, auditable process:

```
propose_order
    → validate_with_risk_engine
    → [if semi-auto] request_user_confirmation  ← human-in-the-loop pause
    → [on confirm] route_to_broker_or_sandbox
    → await_fill_confirmation
    → update_portfolio_engine
    → notify_user
```

Supported order types: market, limit, stop-loss, trailing-stop.
Default mode: **semi-automatic** (system proposes, user confirms). Full automation is a per-strategy opt-in, not the default.

**Risk Engine (synchronous, always-on)**
Pre-trade validation. Called inline by the Order Manager — cannot be bypassed.

Checks (all configurable per investor profile):
- Position size vs. available capital (max % of portfolio per single trade)
- Max single-asset concentration (max % of total portfolio in one asset)
- Daily loss limit (halt trading if daily P&L falls below threshold)
- Total drawdown limit (halt trading if portfolio is down >X% from peak)

Applies identically in sandbox and live modes. All rejections logged with reason.

### 6.5 Data Layer

**Portfolio Engine (source of truth)**
Unified ledger for all holdings. Namespace-separated: `live` and `sandbox` are distinct portfolios with identical logic.

Tracks per holding:
- Cost basis (FIFO and AVCO, configurable)
- Unrealized / realized P&L
- Current allocation % vs. target allocation %
- FX exposure (critical for European investors holding USD-denominated assets)
- Dividend / yield income (tracked separately from capital gains)

Exposes `holdings_similarity(ticker)` — used by the Intelligence Processor to boost relevance scores for assets similar to existing holdings.

**Broker Connectors (pluggable)**
Each broker implements `BrokerInterface`:

```python
class BrokerInterface(ABC):
    async def get_positions(self) -> list[Position]: ...
    async def get_balance(self) -> Balance: ...
    async def place_order(self, order: Order) -> OrderResult: ...
    async def cancel_order(self, order_id: str) -> bool: ...
    async def get_history(self, from_date: date) -> list[Trade]: ...
    async def get_market_hours(self) -> MarketHours: ...
```

POC targets:
- **Alpaca** — US stocks, ETFs, crypto. Excellent API. Paper trading built-in. Free.
- **Kraken** — Crypto. EU-regulated, good API, CCXT-supported.
- **DEGIRO** — European stocks and ETFs. *⚠ Assumption: confirm this is the user's preferred EU broker before building the connector.*

**Market Data Store (TimescaleDB + Redis + DuckDB)**
- TimescaleDB hypertables for OHLCV data across all asset classes
- Redis cache for recent price bars (TTL: 5 minutes for liquid assets)
- DuckDB for analytical queries: coarse filter scans, backtesting, performance attribution

Supported asset classes and their primary data sources:

| Asset Class | Primary Source | Secondary |
|---|---|---|
| US Stocks / ETFs | Alpaca free tier | yfinance |
| European Stocks / ETFs | yfinance | EOD Historical Data |
| Crypto | CoinGecko | CCXT per-exchange |
| Metals (Gold, Silver) | Metals-API / yfinance (GC=F) | |
| FX Rates | yfinance (EUR=X etc) | FRED |
| Macro indicators | FRED, ECB Data Portal | |

---

## 7. Data Models (Core Schemas)

All data models use Pydantic v2. All database models use SQLAlchemy 2.0 async.

### 7.1 InvestorProfile

```python
class InvestorProfile(BaseModel):
    profile_id: str
    created_at: datetime
    last_evaluated_at: datetime
    next_evaluation_at: datetime

    risk_tolerance: Literal["conservative", "moderate", "aggressive"]
    investment_horizon: Literal["short", "medium", "long"]
    base_currency: str  # default: "EUR"
    strategy: Literal["income", "growth", "balanced", "index"]

    sector_interests: list[str]       # e.g. ["technology", "renewable_energy"]
    sector_exclusions: list[str]      # e.g. ["gambling", "weapons"]

    target_allocation: TargetAllocation
    rebalancing_threshold: float      # default: 0.05 (5% drift triggers alert)
```

### 7.2 TargetAllocation

```python
class TargetAllocation(BaseModel):
    stocks: float       # 0.0–1.0, must sum to 1.0 across all classes
    etf: float
    crypto: float
    metals: float
    cash: float
    # extensible: new asset classes can be added
```

### 7.3 Signal

```python
class Signal(BaseModel):
    signal_id: str
    ticker: str
    timestamp: datetime
    signal_type: Literal["opportunity", "risk", "neutral"]
    source: Literal["watchlist", "discovery"]

    technical_score: float      # -1.0 to 1.0
    sentiment_score: float      # -1.0 to 1.0
    composite_score: float      # weighted combination
    relevance_score: float      # 0.0 to 1.0, profile-adjusted

    contributing_factors: list[str]
    source_event_ids: list[str]
    discovery_context: str | None   # LLM-generated narrative for unknown assets
```

### 7.4 Alert

```python
class Alert(BaseModel):
    alert_id: str
    alert_type: Literal["risk", "opportunity", "rebalancing"]
    ticker: str | None          # None for portfolio-level rebalancing alerts
    created_at: datetime
    read_at: datetime | None

    headline: str
    summary: str
    factors: list[str]
    suggested_action: str | None
    current_price: float | None

    signal_id: str | None       # linked signal, if applicable
    actionable: bool            # can a trade be initiated from this alert?
```

### 7.5 Order

```python
class Order(BaseModel):
    order_id: str
    portfolio_namespace: Literal["live", "sandbox"]
    ticker: str
    side: Literal["buy", "sell"]
    order_type: Literal["market", "limit", "stop_loss", "trailing_stop"]
    quantity: float | None
    notional: float | None      # dollar/euro value (alternative to quantity)
    limit_price: float | None
    stop_price: float | None
    trail_percent: float | None
    status: Literal["pending", "confirmed", "filled", "rejected", "cancelled"]
    created_at: datetime
    filled_at: datetime | None
    filled_price: float | None
    broker: str
    rejection_reason: str | None
```

---

## 8. Implementation Guidelines

### 8.1 Python Standards

- **Python 3.13+** required. Use modern syntax (match statements, `X | Y` unions, etc.)
- **Type hints everywhere.** No untyped functions. Use `from __future__ import annotations` in all files.
- **Pydantic v2** for all data models and config. Use `model_validator`, `field_validator`.
- **pydantic-settings** for all configuration. No raw `os.environ` calls outside of `config.py`.
- **Ruff** for linting and formatting. Config in `pyproject.toml`. Run on every save.
- **SQLAlchemy 2.0** async ORM. No sync database calls anywhere.
- **Dependency injection** via FastAPI's `Depends()`. No global mutable state.
- **async/await throughout.** No blocking I/O in async contexts. Use `asyncio.to_thread()` for unavoidably sync operations.

### 8.2 Sentiment Analysis

For the POC: use the configured LLM (via LiteLLM) for sentiment analysis. Send text to the model with a structured prompt, receive a scored sentiment result. This is more accurate than FinBERT for nuanced financial text and requires no additional infrastructure.

FinBERT is available as an optional configuration for users who want fully local operation and have sufficient hardware. It is **not the default**. When FinBERT is enabled, it runs as a separate FastAPI service (to isolate the PyTorch dependency) and the Intelligence Processor calls it via HTTP instead of the LLM API.

Do not make sentiment analysis depend on FinBERT being available. It must be optional.

### 8.3 React / Frontend Standards

- **TypeScript strict mode.** No `any`. Define types for all API responses in `src/api/types.ts`.
- **Functional components only.** No class components.
- **Zustand** for global state management (portfolio state, active alerts, WebSocket connection state).
- **TanStack Query (React Query)** for all REST data fetching and caching.
- **shadcn/ui** for all UI primitives. Do not write raw CSS for common components.
- **Tailwind CSS** for layout and custom styling.
- **TradingView Lightweight Charts** for all financial chart rendering. Do not use Recharts or Chart.js for OHLCV data.
- WebSocket events from the backend should update Zustand store directly — components derive from store, not from WebSocket events.

### 8.4 LangGraph Conventions

- Each agent is a separate file in `backend/app/agent/`.
- State schemas defined with TypedDict, annotated with `Annotated[list, add]` for append-only fields.
- All LLM calls go through LiteLLM. Never instantiate an LLM provider client directly.
- Tool definitions live alongside the agents that use them, not in a global tools file.
- Human-in-the-loop interrupts use `interrupt()` from LangGraph — not ad-hoc `input()` calls.

### 8.5 Temporal Conventions

- Workflow classes in `backend/app/workers/`.
- Activities are plain async functions decorated with `@activity.defn`.
- Workflows are classes decorated with `@workflow.defn`.
- Never put business logic in the workflow orchestration layer — only activity calls and flow control.
- All activity parameters and return types must be serialisable (Pydantic models work via JSON).
- Use `workflow.execute_activity()` with explicit `start_to_close_timeout` on every activity call.
- Worker entrypoint: `temporal/worker.py` — runs as a separate Docker service.

### 8.6 Broker Connector Conventions

- All connectors implement `BrokerInterface` fully.
- No broker-specific types leak outside the connector module. Always return normalised types (`Position`, `Order`, `Trade`).
- Paper/sandbox mode detection must be at the connector level — a live connector should raise if called in sandbox mode.
- Rate limit handling (backoff, retry) is the connector's responsibility. The Order Manager does not know about rate limits.

### 8.7 Adding a New Data Source

1. Create `backend/app/intelligence/datasources/<name>.py`
2. Implement `DataSourceAdapter` (see §6.3)
3. Set `credibility_weight()` — be conservative (most novel sources should be 0.3–0.5)
4. Register the adapter in `datasources/__init__.py`
5. Add required API keys to `.env.example`
6. Add a Temporal schedule for the new source in `workers/ingestion.py`
7. Write unit tests covering normalisation logic

This is explicitly a high-value, encouraged activity. New signal sources are a first-class contribution.

### 8.8 Testing Standards

- **Critical path tests are required** before marking any feature complete.
- Critical paths: Portfolio Engine calculations (cost basis, P&L), Risk Engine validation, Order Manager state transitions, Intelligence Processor scoring logic, all Pydantic model validators.
- Use `pytest` with `pytest-asyncio` for async tests.
- Integration tests use a test TimescaleDB instance spun up via Docker.
- Mock external APIs (brokers, LLMs, data sources) in unit tests — never hit live APIs in CI.
- Sandbox mode must be testable without any external connections.

---

## 9. Temporal Workflow Schedule Reference

| Workflow | Schedule | Trigger |
|---|---|---|
| `MarketDataIngestionWorkflow` | Every 15 min (market hours) | Schedule |
| `IntelligenceProcessingWorkflow` | Every 15 min + 2 min offset | Schedule |
| `CoarseFilterWorkflow` | Daily 06:00 UTC | Schedule + macro event |
| `UniverseRebuildWorkflow` | Weekly Sunday 05:00 UTC | Schedule |
| `AlertCheckWorkflow` | Every 5 min | Schedule + signal event |
| `PortfolioSyncWorkflow` | Every 60 min + on trade | Schedule + event |
| `OnboardingReEvaluationWorkflow` | Quarterly | Schedule |

---

## 10. Environment Variables Reference

All variables documented in `.env.example`. Never hardcode. Never commit `.env`.

```bash
# Application
APP_ENV=development              # development | production
APP_PORT=8000
BASE_CURRENCY=EUR                # user's base currency

# LLM
LITELLM_MODEL=claude-sonnet-4-20250514
ANTHROPIC_API_KEY=
OPENAI_API_KEY=                  # optional fallback
OLLAMA_BASE_URL=                 # optional local model

# Database
DATABASE_URL=postgresql+asyncpg://user:pass@timescaledb:5432/greedient
REDIS_URL=redis://redis:6379/0

# Temporal
TEMPORAL_HOST=temporal:7233
TEMPORAL_NAMESPACE=default

# Brokers (all optional — sandbox works without any)
ALPACA_API_KEY=
ALPACA_SECRET_KEY=
ALPACA_PAPER=true                # true = paper trading
KRAKEN_API_KEY=
KRAKEN_SECRET_KEY=
DEGIRO_USERNAME=                 # if DEGIRO connector is built
DEGIRO_PASSWORD=

# Data Sources
NEWS_API_KEY=
POLYGON_API_KEY=
REDDIT_CLIENT_ID=
REDDIT_CLIENT_SECRET=
REDDIT_USER_AGENT=greedient/1.0
FRED_API_KEY=
METALS_API_KEY=

# Optional: FinBERT (local sentiment model)
FINBERT_ENABLED=false
FINBERT_SERVICE_URL=http://finbert:8001
```

---

## 11. Scope Boundaries (POC)

### In scope for POC

- Full onboarding flow → investor profile → target allocation
- Portfolio Engine (live namespace + sandbox namespace)
- Sandbox mode as a complete operating mode
- Market data ingestion: US stocks, ETFs, crypto, metals, major FX rates
- Intelligence Processor: technical scoring + LLM-based sentiment
- Data sources: price feeds, news (NewsAPI/RSS), Reddit
- Alert Engine: all three alert types (risk, opportunity, rebalancing)
- Universe Builder + Coarse Filter (discovery pipeline)
- Order Manager with semi-automatic confirmation flow
- Risk Engine
- Broker connectors: Alpaca (paper) + one crypto exchange
- React dashboard: all core pages
- FastMCP server exposure
- Docker Compose deployment

### Explicitly deferred (post-POC)

- Messaging Gateway (Telegram/Discord)
- FinBERT local sentiment model
- LinkedIn, GitHub, patent, earnings call transcript data sources
- Full live broker execution (beyond paper/sandbox testing)
- DEGIRO connector
- Strategy Lab (backtesting experimental strategies)
- Portfolio benchmarking
- Tax awareness
- Options and futures
- True forex execution
- Multi-node deployment

---

## 12. Open Assumptions (Confirm Before Building)

The following were assumed during architecture design. Confirm or correct before implementing the affected components:

1. **Single-user per instance** — architecture assumes one investor profile per deployment. If multi-user is needed, a significant auth and data isolation layer must be added.
2. **DEGIRO as EU broker** — assumed based on Italian/European context. Confirm this is the preferred EU stock/ETF broker before building the connector.
3. **Preferred crypto exchange** — Kraken assumed as EU-friendly. Confirm preferred exchange.
4. **Base currency EUR** — assumed based on Italian context. Adjustable via `BASE_CURRENCY` env var.
5. **Alpaca for US paper trading** — no cost, excellent API. Confirm acceptable for US stock/ETF exposure.

---

## 13. Development Principles for Claude Code

When implementing features in this codebase:

1. **Check this file first.** If something conflicts with CLAUDE.md, ask before proceeding.
2. **Never hardcode model names, API keys, or environment-specific values.**
3. **Every new data source adapter is valuable.** Treat them as first-class features.
4. **The Risk Engine cannot be bypassed.** It runs on every order, in every mode.
5. **Sandbox mode must work end-to-end without any external broker connections.** If a feature breaks sandbox-only operation, it is a bug.
6. **LLM calls are expensive.** The Intent Router exists for a reason. Use it. Don't send to the LLM what can be resolved deterministically.
7. **The portfolio Engine is the single source of truth.** No component should maintain its own copy of portfolio state.
8. **All Temporal activities must be idempotent.** They will be retried on failure.
9. **Type hints are not optional.** Untyped code will not be merged.
10. **When in doubt about scope, refer to §11.** If something is listed as deferred, do not build it — stub it with a clear `NotImplementedError` and a comment referencing the deferred item.