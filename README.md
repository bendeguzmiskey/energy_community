# Energy Community MVP

A proof-of-concept web app that settles an energy community of 6 neighbouring
houses (3 prosumers, 3 consumers) using the **Mid-Price model (Középár-modell)**
and compares it against traditional grid billing.

```
+-------------+      POST /webhook/powermocker       +--------------------+
| PowerMocker |  ----------------------------------> |  FastAPI backend   |
| (Python)    |                                      |  SQLAlchemy + ORM  |
+-------------+                                      +----------+---------+
                                                                |
                                                                v
                                                         +--------------+
                                                         | PostgreSQL   |
                                                         |  (Podman)    |
                                                         +------+-------+
                                                                |
                                                                | /api/*
                                                                v
                                                         +--------------+
                                                         | React + Vite |
                                                         | Tailwind     |
                                                         | TanStack     |
                                                         | i18next EN/HU|
                                                         +--------------+
```

## Components

- `backend/` — FastAPI + SQLAlchemy + Alembic.
- `frontend/` — React + Vite + TypeScript + Tailwind + TanStack Query/Router + react-i18next + Playwright (headed Chrome).
- `powermocker/` — upstream synthetic energy data generator (cloned in-repo). A new `upload_to_backend.py` pushes generated CSV rows to the FastAPI webhook.
- `scripts/start_db.sh` — boots a local Podman Postgres container.

## Prerequisites

- Podman 4.4+ (Compose v2 plugin with health-check `depends_on` support)
- For local development without containers: Python 3.11 (pydantic-core 2.27 doesn't build on 3.14) and Node 20+ / npm 10+

## Quickstart — containerized demo (recommended)

Three independent containers wired on a shared Podman network. Start them in order.

```bash
# One-off: shared network
podman network create energy-net

# 1. Database + backend + frontend (this repo)
podman compose up --build         # in energy_community/

# 2. PowerMocker streamer (separate repo)
podman compose -f powermocker/docker-compose.yml up --build
```

Then open **http://localhost:8080** for the UI. Backend is exposed at `:8000`, PowerMocker at `:9000`, Postgres at `:5433`.

Trigger a data stream once everything is up:

```bash
# Drop existing data, then replay 30 days at 500 ms/day
curl -X POST http://localhost:9000/start \
     -H 'Content-Type: application/json' \
     -d '{"days": 30, "delay_ms": 500, "drop_first": true}'

curl http://localhost:9000/status     # progress
curl -X POST http://localhost:9000/stop
```

### Windows (Podman Desktop)

1. Install [Podman Desktop](https://podman-desktop.io/) and enable the Compose extension (bundles `podman compose`).
2. Start the Podman machine from the tray.
3. Open **PowerShell** in the repo root and run the same commands:
   ```powershell
   podman network create energy-net
   podman compose up --build
   podman compose -f powermocker\docker-compose.yml up --build
   ```
4. WSL2 is not required, but if you already use it, the Linux commands above work unchanged inside a WSL shell.

If `podman compose` complains about `depends_on: condition: service_healthy`, upgrade Podman to 4.4+ — older versions ignore that field and may start the backend before Postgres is ready.

## Development (no containers)

### 1. Start PostgreSQL in Podman

```bash
./scripts/start_db.sh
# → localhost:5433, user=energy, password=energy, db=energy_community
```

### 2. Backend

```bash
cd backend
python3.11 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/alembic upgrade head           # creates users + energy_records
.venv/bin/uvicorn app.main:app --reload  # starts on http://127.0.0.1:8000
```

On first startup the 6 hardcoded users are seeded automatically.

### API surface

| Method | Path                     | Purpose                                                   |
|--------|--------------------------|-----------------------------------------------------------|
| GET    | `/api/health`            | liveness probe                                            |
| GET    | `/api/users`             | 6 seeded houses                                           |
| GET    | `/api/data-range`        | first/last ingested timestamp + row count                 |
| GET    | `/api/settlement`        | aggregated Mid-Price settlement (params: `start`, `end`)  |
| POST   | `/api/data-drop`         | truncates `energy_records` (Demo reset)                   |
| POST   | `/webhook/powermocker`   | batch ingestion endpoint (15-min records)                 |

### 3. Upload simulated data from PowerMocker

The upstream PowerMocker already ships a generated CSV
(`powermocker/haz_adatok/osszes_haz_adat.csv`). Re-generate it via
`python powermocker/generator.py` if needed, then:

```bash
cd powermocker
../backend/.venv/bin/python upload_to_backend.py --drop-first         # full year
../backend/.venv/bin/python upload_to_backend.py --days 30 --drop-first
```

`generator.py` also posts to the backend automatically
(URL configurable via `POWERMOCKER_WEBHOOK_URL`).

### 4. Frontend

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173, proxies /api and /webhook to the backend
```

UI features

- Language toggle (EN/HU) via react-i18next.
- Date-window filter, Drop Data button (Demo Mode reset).
- A/B Comparison Panel — grid baseline vs community cost vs savings.
- Community dashboard — per-house settlement table.
- Prosumer profit increment — bar chart showing extra revenue vs grid-only.
- Source mix — visual cue for solar vs grid share in the latest hour.

### 5. Playwright tests (headed Chrome)

```bash
cd frontend
npx playwright install chromium    # one-off browser download
npm run test                       # headed Chrome
```

Tests under `frontend/tests/` cover:
- Dashboard renders title, EN/HU selector, date window, Drop Data button.
- EN → HU language switch.
- A/B panel renders mocked savings via an intercepted `/api/settlement` call.

## Mid-Price settlement algorithm

Hourly pseudocode (see `backend/app/settlement.py`):

1. Aggregate 15-min records into hourly per-user imports / exports using `consumption_kwh - generation_kwh`.
2. `supply = Σ exports`, `demand = Σ imports`, `shared = min(supply, demand)`.
3. Pro-rata allocate `shared` to importing members proportional to their deficit, and to exporters proportional to their surplus.
4. Charge community-allocated energy at 22.5 Ft/kWh; residual import from grid at 40 Ft/kWh, residual export to grid at 5 Ft/kWh.
5. Savings per user = `baseline_cost − community_cost`. Baseline cost = `import × 40 − export × 5`.

## Configuration

Environment variables (backend):

| Name                | Default                                                              |
|---------------------|----------------------------------------------------------------------|
| `DATABASE_URL`      | `postgresql+psycopg://energy:energy@localhost:5433/energy_community` |
| `GRID_BUY_PRICE`    | `40.0`                                                               |
| `GRID_SELL_PRICE`   | `5.0`                                                                |
| `COMMUNITY_PRICE`   | `22.5`                                                               |
| `CORS_ORIGINS`      | `http://localhost:5173`                                              |

PowerMocker: `POWERMOCKER_WEBHOOK_URL` overrides the target webhook.
