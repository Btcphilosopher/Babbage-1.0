# ⚙️ BABBAGE 1.0 — Distributed Compute Marketplace

> *"The Analytical Engine weaves algebraic patterns just as the Jacquard loom weaves flowers and leaves."*
> — Ada Lovelace, on Babbage's engine

---

## Overview

**Babbage 1.0** is a marketplace-first distributed compute platform — an exchange for CPU, GPU, RAM, Storage, and Network Bandwidth. Providers list capacity; consumers bid for it; a matching engine allocates in real-time.

It mirrors the architecture of cloud providers (AWS, GCP, Azure) but is fundamentally an **exchange**, not a single-provider system. Think of it as a stock exchange for compute.

---

## Architecture

```
babbage/
├── core/
│   ├── config.py          # Global settings (pricing params, weights, SLA thresholds)
│   ├── database.py        # SQLAlchemy engine + session factory
│   ├── models.py          # Pydantic schemas + SQLAlchemy ORM models
│   └── events.py          # Async publish/subscribe event bus
│
├── pricing/
│   └── engine.py          # Dynamic pricing: supply/demand, surge, regional, GPU premium
│
├── nodes/
│   ├── registry.py        # Node registration, heartbeat, resource allocation/release
│   └── provider.py        # Simulated provider agent fleet
│
├── market/
│   ├── matching.py        # Multi-criteria scoring + matching engine
│   ├── auction.py         # Sealed-bid Vickrey auction engine
│   └── listings.py        # Browse available compute listings
│
├── scheduler/
│   └── executor.py        # Async job scheduler + execution simulator
│
├── billing/
│   └── metering.py        # Per-second metering, billing records, invoice generation
│
├── api/
│   ├── app.py             # FastAPI factory + lifespan + startup seeding
│   └── routers/
│       ├── providers.py   # /providers/* endpoints
│       ├── jobs.py        # /jobs/* endpoints
│       ├── market.py      # /market/*, /pricing/*, /auctions/*
│       └── billing.py     # /billing/* endpoints
│
├── ui/
│   └── dashboard.py       # Streamlit dashboard (Anglo-Futurist dark theme)
│
├── main.py                # CLI entry point
└── requirements.txt
```

---

## Quick Start

### 1. Install dependencies

```bash
pip install -r babbage/requirements.txt
```

### 2. Start the API server

```bash
python main.py
```

API available at: http://localhost:8000
Interactive docs:  http://localhost:8000/docs

### 3. Launch the dashboard (optional)

```bash
python main.py --dashboard
```

Dashboard at: http://localhost:8501

### 4. Run the full demo sequence

```bash
python main.py --demo
```

This will:
- Start the API
- Register a custom provider
- Get live pricing snapshots
- Submit 3 jobs (ML training, ETL pipeline, fluid simulation)
- Preview matching
- Wait for execution
- Show billing reports
- Generate an invoice

---

## API Reference

### Providers

| Method | Endpoint                        | Description                   |
|--------|---------------------------------|-------------------------------|
| POST   | `/providers/register`           | Register new compute provider |
| GET    | `/providers/list`               | List all providers            |
| GET    | `/providers/{id}`               | Get provider details          |
| POST   | `/providers/{id}/heartbeat`     | Send heartbeat                |
| GET    | `/providers/{id}/resources`     | Get resource utilisation      |

### Jobs

| Method | Endpoint                          | Description                     |
|--------|-----------------------------------|---------------------------------|
| POST   | `/jobs/submit`                    | Submit compute job              |
| GET    | `/jobs/{id}`                      | Get job details                 |
| GET    | `/jobs/{id}/status`               | Get job status                  |
| POST   | `/jobs/{id}/cancel`               | Cancel job                      |
| GET    | `/jobs/{id}/match-preview`        | Preview matching (no allocation)|
| GET    | `/jobs/consumer/{id}`             | List consumer's jobs            |

### Market

| Method | Endpoint               | Description                      |
|--------|------------------------|----------------------------------|
| GET    | `/market/listings`     | Browse available compute         |
| GET    | `/market/summary`      | Market-wide stats                |

### Pricing

| Method | Endpoint                       | Description                  |
|--------|--------------------------------|------------------------------|
| GET    | `/pricing/current`             | All-region pricing snapshot  |
| GET    | `/pricing/current/{region}`    | Single-region snapshot       |
| GET    | `/pricing/estimate`            | Estimate job cost            |
| GET    | `/pricing/history/{region}`    | Historical pricing data      |

### Auctions

| Method | Endpoint                  | Description              |
|--------|---------------------------|--------------------------|
| POST   | `/auctions/{job_id}/open` | Open competitive auction |
| POST   | `/auctions/bid`           | Submit provider bid      |
| POST   | `/auctions/{job_id}/close`| Close auction, pick winner|
| GET    | `/auctions/{job_id}`      | Get auction state        |

### Billing

| Method | Endpoint                            | Description               |
|--------|-------------------------------------|---------------------------|
| GET    | `/billing/report/{consumer_id}`     | Usage report + records    |
| GET    | `/billing/job/{job_id}`             | Single-job billing record |
| POST   | `/billing/invoice/generate`         | Generate invoice          |
| GET    | `/billing/invoice/{id}`             | Retrieve invoice          |
| GET    | `/billing/invoices/{consumer_id}`   | List invoices             |

---

## Example Requests

### Register a Provider

```bash
curl -X POST http://localhost:8000/providers/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Titan Compute Node",
    "region": "eu-west-1",
    "contact_email": "ops@titan.io",
    "sla_tier": "gold",
    "capacity": {
      "cpu_cores": 256,
      "ram_gb": 512,
      "gpu_units": 8,
      "storage_gb": 10000,
      "bandwidth_mbps": 20000
    }
  }'
```

### Submit a Job

```bash
curl -X POST http://localhost:8000/jobs/submit \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Train Diffusion Model",
    "consumer_id": "acme-ai-labs",
    "priority": "high",
    "sla_required": "silver",
    "max_hourly_budget": 12.00,
    "duration_seconds": 7200,
    "preferred_region": "eu-west-1",
    "required_resources": {
      "cpu_cores": 16,
      "ram_gb": 64,
      "gpu_units": 4,
      "storage_gb": 500,
      "bandwidth_mbps": 1000
    }
  }'
```

### Get Live Pricing

```bash
curl http://localhost:8000/pricing/current/eu-west-1
```

### Billing Report

```bash
curl "http://localhost:8000/billing/report/acme-ai-labs?days=30"
```

---

## Core System Design

### Pricing Model

Prices are computed dynamically per resource per region per second:

```
price = base_price
      × regional_multiplier      (1.00–1.25 by region)
      × demand_multiplier         (logistic curve on utilisation)
      × peak_multiplier           (1.20× business hours, 0.85× weekends)
```

**Surge pricing** activates above 75% utilisation using a logistic curve,
capping at 3.5× base price. GPU pricing bypasses peak multipliers (always premium).

### Matching Engine

Jobs are scored against each available node on three weighted axes:

| Dimension   | Weight | Metric                              |
|-------------|--------|-------------------------------------|
| Cost        | 40%    | How far under budget the node is    |
| Speed       | 35%    | Available CPU/RAM headroom          |
| Proximity   | 25%    | Region match (same=1.0, cluster=0.7)|

SLA gates apply: a GOLD-required job won't match a BRONZE node.
Reputation score scales the final match score multiplicatively.

### Auction Engine

Open a job for competitive bidding with `POST /auctions/{job_id}/open`.
Providers bid via `POST /auctions/bid`. On close, the **lowest bid wins
but pays the second-lowest price** (Vickrey/sealed-second-price auction) —
incentivising providers to bid their true cost floor.

### Billing

- Per-second granularity: `price_per_hour ÷ 3600 × seconds_elapsed`
- 5% platform fee on all transactions
- Invoice generation with 20% VAT
- Full line-item breakdown per job

---

## Configuration

All settings live in `babbage/core/config.py`:

```python
BASE_CPU_PRICE           = 0.048     # $/vCPU/hr
BASE_GPU_PRICE           = 2.80      # $/GPU/hr
SURGE_THRESHOLD          = 0.75      # Utilisation above which surge kicks in
MAX_SURGE_MULTIPLIER     = 3.5       # Maximum surge multiplier
PLATFORM_FEE_PERCENT     = 5.0       # % taken by Babbage
EXECUTION_SPEED_FACTOR   = 10.0      # Simulation speed (10× real-time)
TICK_INTERVAL_SECONDS    = 2.0       # Scheduler loop interval
```

---

## Extending to Production

| Component       | Simulation (Now)            | Production Path                      |
|-----------------|-----------------------------|--------------------------------------|
| Database        | SQLite                      | PostgreSQL / CockroachDB             |
| Event bus       | In-process async            | Apache Kafka / Redis Streams         |
| Node agents     | Simulated Python threads    | gRPC daemons on real hardware        |
| Execution       | `asyncio.sleep` simulation  | Container orchestration (k8s / Nomad)|
| Auth            | None                        | JWT / OAuth2 + API keys              |
| Payments        | Invoice records             | Stripe / Lightning Network           |
| Monitoring      | Logging                     | Prometheus + Grafana                 |

---

## Regions Supported

| Region Code        | Location        | Price Multiplier |
|--------------------|-----------------|------------------|
| `us-east-1`        | N. Virginia     | 1.00×            |
| `us-west-2`        | Oregon          | 1.05×            |
| `eu-west-1`        | Ireland         | 1.10×            |
| `eu-central-1`     | Frankfurt       | 1.12×            |
| `ap-southeast-1`   | Singapore       | 1.18×            |
| `ap-northeast-1`   | Tokyo           | 1.22×            |
| `sa-east-1`        | São Paulo       | 1.15×            |
| `af-south-1`       | Cape Town       | 1.25×            |

---

*Babbage 1.0 — Built on the principle that compute should be as liquid as capital.*
