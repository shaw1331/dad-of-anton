# Dad of Anton

A full-stack platform for **Indian equity research and workflow orchestration**. It scrapes market data from multiple sources, runs LLM-backed analysis pipelines as sequential workflows, tracks trades, and exposes everything through a Next.js dashboard backed by FastAPI and Supabase (PostgreSQL).

## What it does

- **Workflow engine** — Register named workflows made of ordered tasks; trigger runs manually via API/UI or on a daily schedule. Each run and per-task status is persisted in Supabase.
- **Stock analyser** — Two workflows (`stock_analyser` for an index, `single_stock_analyser` for one ticker) scrape fundamentals, technicals, news, and Trendlyne data, then produce strategy-specific LLM reports (value investing, momentum, swing momentum).
- **Exploratory tools** — Standalone API + UI for NSE screeners, Groww news, Trendlyne indices, and TradingView candles (used outside full workflow runs).
- **Trade journal** — Open/close positions with stop-loss and take-profit; scheduled jobs refresh CMP and auto-close on SL/TP hits.

## Architecture overview

```mermaid
flowchart TB
  subgraph client [Frontend — Next.js 15 :3000]
    Pages[App Router pages]
    ApiClient["lib/api/*"]
    Proxy["Rewrites /api/v1 → backend"]
    Pages --> ApiClient --> Proxy
  end

  subgraph server [Backend — FastAPI :8000]
    Routes[api/v1 routes]
    Orch[WorkflowOrchestrator]
    Sched[APScheduler]
    Factories[Scraper / Analysis / Agent factories]
    Routes --> Orch
    Routes --> Factories
    Sched --> Orch
    Sched --> TradesJob[Open-trade CMP refresh]
    Orch --> Tasks[Sequential BaseWorkflowTask.run]
    Tasks --> Factories
  end

  subgraph external [External data and AI]
    Screener[screener.in]
    Trendlyne[trendlyne.com]
    Groww[Groww news]
    TV[TradingView]
    NSE[NSE screeners]
    LLM[LLM via LangChain init_chat_model]
  end

  subgraph data [Supabase PostgreSQL]
    WR[workflow_runs]
    WTR[workflow_task_runs]
    TR[trades]
  end

  Proxy --> Routes
  Orch --> WR
  Orch --> WTR
  TradesJob --> TR
  Factories --> Screener
  Factories --> Trendlyne
  Factories --> Groww
  Factories --> TV
  Factories --> NSE
  Factories --> LLM
```

### Request paths

| Path | Behavior |
|------|----------|
| Browser → `localhost:3000/api/v1/*` | Next.js rewrites to `API_URL` (default `http://127.0.0.1:8000`) |
| Browser → `localhost:3000/*` | Next.js App Router pages |
| Direct → `localhost:8000/api/v1/*` | FastAPI (CORS allows `localhost:3000`) |
| `GET /health` | Backend liveness (outside `/api/v1`) |

## Project structure

```
dad-of-anton/
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI app, CORS, scheduler lifespan
│   │   ├── core/                   # Settings, Supabase client
│   │   ├── api/v1/                 # HTTP routes (routers per domain)
│   │   ├── workflow/               # Orchestrator, models, repositories
│   │   ├── stock_analyser/         # Workflows, tasks, analysis strategies, formatters
│   │   ├── scraper/                # ScraperFactory + source implementations
│   │   ├── ai/                     # AgentFactory, LangGraph-style agents
│   │   ├── nse_screener/           # Built-in NSE technical screeners
│   │   ├── stock_cache/            # Ticker search cache (STOCKS.csv)
│   │   ├── trades/                 # Trade repo, pricing, quantity helpers
│   │   └── scheduler/              # APScheduler jobs
│   ├── supabase/migrations/        # Append-only SQL migrations
│   ├── tests/                      # Pytest (mostly LLM integration tests)
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── app/                        # Next.js App Router (pages + local components)
│   ├── components/                 # Shared UI (shadcn/ui, site-nav, theme)
│   ├── lib/api/                    # Typed API clients
│   └── next.config.js              # API rewrites
├── docs/                           # Workflow design notes
├── docker-compose.yml
├── start.sh / start.bat
└── AGENTS.md                       # Contributor / agent conventions
```

## Backend architecture

### Workflow system

The core execution model. Workflows are plain Python config objects registered in a global dict at import time.

| Component | Role |
|-----------|------|
| `workflow_registry.WORKFLOWS` | Name → `BaseWorkflowConfig` (tasks + validated input fields) |
| `BaseWorkflowConfig` | `name`, `description`, `input_fields`, ordered `tasks` (classes) |
| `BaseWorkflowTask` | Abstract `run(ctx)`; each task reads/writes shared context |
| `WorkflowOrchestrator` | `create_run`, `trigger_workflow` (FastAPI `BackgroundTasks`), `run_workflow` (sequential) |
| `WorkflowRunRepository` / `WorkflowTaskRunRepository` | Supabase persistence for runs and per-task rows |

**Registration:** Side-effect imports in `workflow/workflow_orchestrator_v1/__init__.py` load scraper modules and stock analyser workflow modules so `WORKFLOWS` is populated before any trigger.

**Trigger flow:** `POST /api/v1/workflows/{name}/trigger` → validate input → insert `workflow_runs` + `workflow_task_runs` → background task executes tasks in order, updating status and outputs.

**Registered workflows:**

| Name | Purpose |
|------|---------|
| `stock_analyser` | Scrape an index (e.g. NIFTY50), optional stock selection, shared analysis pipeline |
| `single_stock_analyser` | Same pipeline for one NSE ticker |

**`stock_analyser` task pipeline** (after index/single scrape):

1. `ScrapeTradingViewTask` — candle data  
2. `CalculateLevelsTask` — support/resistance from technicals  
3. `ScrapeTrendlyneTask` — Trendlyne index/stock metrics  
4. `ScrapeNewsTask` — Groww news (optional via `enable_news`)  
5. `AnalyzeNewsTask` — LLM news impact (`news_analysis` agent)  
6. `AnalyzeStocksTask` — LLM stock report per ticker (`stock_analysis` agent + chosen `strategy`)

Shared workflow inputs include `strategy`, `enable_news`, and `num_news_articles` (see `stock_analyser/tasks/__init__.py`).

### Factory pattern

Pluggable implementations are registered once at import, then resolved by name:

| Factory | Registers | Used by |
|---------|-----------|---------|
| `ScraperFactory` | `screener`, `trendlyne` index/stock scrapers | Scrape tasks |
| `AnalysisFactory` | `value_investing`, `momentum`, `swing_momentum` | `AnalyzeStocksTask` |
| `AgentFactory` | `stock_analysis`, `news_analysis` LangChain graphs | Analysis tasks |
| NSE screener factory | momentum, RSI, volume spike, near 52w high | `/nse-screener` routes |

### LLM layer

- Provider-agnostic via LangChain `init_chat_model`.
- Configured with `LLM_PROVIDER`, `LLM_MODEL`, `LLM_TEMPERATURE`, `LLM_NUM_CTX` (see `.env.example`).
- Supported providers: `ollama`, `groq`, `openai`, `google_genai`, `anthropic`, `openrouter`.
- Default is **Ollama** (`llama3` on `localhost:11434`). In Docker, `OLLAMA_HOST` points at `host.docker.internal:11434`.

### Scheduler (in-process)

`APScheduler` starts with the FastAPI lifespan (`scheduler/__init__.py`):

| Job | Schedule (IST) | Action |
|-----|----------------|--------|
| Daily stock analysis | 09:00 daily | Runs `stock_analyser` for each entry in `SCHEDULED_INDICES` (`jobs.py`) |
| Open trade CMP | Mon–Fri 09:30, 11:30, 13:30, 15:30 | Fetch LTP, update `trades.current_price`, auto-close on SL/TP |

### Data layer

- **Supabase** client in `core/database.py`; routes use **repositories**, not raw `supabase.table()` calls.
- Migrations in `backend/supabase/migrations/` (append-only).

| Table | Purpose |
|-------|---------|
| `workflow_runs` | Workflow name, status, input JSON, trigger type, error, task progress |
| `workflow_task_runs` | Per-task status, output, timestamps for a run |
| `trades` | Journal: entry, qty, SL/TP, open/closed, close reason |

### API surface (`/api/v1`)

| Prefix | Description |
|--------|-------------|
| `GET /health` | API health |
| `/workflows` | List workflows, trigger, list/get/delete runs |
| `/stocks/search` | Ticker search (cached NSE list) |
| `/trades` | CRUD, quote, close |
| `/nse-screener` | List screeners, run screener |
| `/groww-news` | Fetch Groww news |
| `/trendlyne` | Trendlyne index data |
| `/tradingview` | Get/post candle data |

OpenAPI: `http://localhost:8000/api/v1/openapi.json`

## Frontend architecture

- **Next.js 15** App Router, **React 19**, **TypeScript** (strict).
- **shadcn/ui** (New York style) + Tailwind; dark mode via `class` and custom `dark-*` tokens.
- **Navigation:** Trades, Workflows, NSE Screener, Groww News, Trendlyne, TradingView (`components/site-nav.tsx`).
- **API access:** `frontend/lib/api/*` clients call same-origin `/api/v1/...`, rewritten to the backend (`next.config.js`). `API_URL` is read at **build time** for rewrites (Docker build arg).

| Route | Purpose |
|-------|---------|
| `/` | Home + health check |
| `/workflows`, `/workflows/[runId]` | Trigger workflows, inspect runs |
| `/trades` | Trade journal UI |
| `/screener` | NSE screener |
| `/groww-news`, `/trendlyne`, `/tradingview` | Data exploration tools |

## Prerequisites

- Python 3.9+
- Node.js 18+
- Supabase project (PostgreSQL + URL + anon key)
- LLM provider (Ollama recommended for local dev)

## Setup

### 1. Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Frontend

```bash
cd frontend
npm install
```

### 3. Environment

Copy `backend/.env.example` to `backend/.env` and configure:

| Variable | Description |
|----------|-------------|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Supabase anonymous key |
| `LLM_PROVIDER` | `ollama`, `groq`, `openai`, `google_genai`, `anthropic`, `openrouter` |
| `LLM_MODEL` | Model id (e.g. `llama3`) |
| `LLM_TEMPERATURE` | Sampling temperature |
| `LLM_NUM_CTX` | Context window (Ollama) |
| `OLLAMA_HOST` | If Ollama is not on `localhost:11434` (Docker uses `host.docker.internal`) |

Apply Supabase migrations from `backend/supabase/migrations/` to your project (in filename order).

## Running

### Quick start

```bash
./start.sh
```

- Backend: http://localhost:8000  
- Frontend: http://localhost:3000  

### Manual

**Backend:**

```bash
cd backend && source venv/bin/activate
uvicorn app.main:app --reload --port 8000
```

**Frontend:**

```bash
cd frontend && npm run dev
```

### Docker

```bash
docker compose up --build
```

Ollama runs on the **host**; containers use `host.docker.internal:11434` for LLM calls.

### Verification

```bash
# Import check
cd backend && source venv/bin/activate
python -c "from app.main import app; print('OK')"

# Smoke tests
curl -s localhost:8000/health
curl -s localhost:8000/api/v1/workflows

# Frontend proxy (Docker)
docker compose exec frontend wget -qO- http://localhost:3000/api/v1/health
```

## Testing

```bash
cd backend && python -m pytest tests/ -v
```

Most tests are **integration tests** that call a live LLM; Ollama (or your configured provider) must be running. There is little mocking today.

Frontend lint:

```bash
cd frontend && npm run lint
```

## Tech stack

| Layer | Technologies |
|-------|----------------|
| Backend | FastAPI, Pydantic, Supabase Python client, APScheduler, LangChain, HTTP scrapers |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind, shadcn/ui, Lucide icons |
| Database | Supabase (PostgreSQL) |
| AI | Pluggable LLM providers via LangChain |

## Further reading

- `AGENTS.md` — git workflow, conventions, and operational notes for contributors and coding agents.
- `docs/stock-analyser-workflow/` — detailed plans for scraper and analysis tasks.