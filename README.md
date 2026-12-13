# 🔗 LinkForge

A high-throughput **URL shortener with real-time analytics**, built as a pure-Python
full-stack application: **FastAPI + Postgres + Redis + HTMX**.

### ▶️ Live demo: **https://linkforge-9gwq.onrender.com**

> Deployed on Render (free tier; the first request after it's been idle takes
> ~30–50s to wake, then it's fast).

LinkForge is the classic "design a URL shortener" system-design problem turned into a
real, running, load-tested product — with the engineering that makes it scale:
cache-aside redirects, a distributed token-bucket rate limiter, and asynchronous,
batched analytics ingestion.

> No JavaScript framework. The UI is server-rendered HTML with **HTMX** for live
> updates, plus a light/dark theme toggle.

---

## Why it's interesting (the engineering)

| Concern | How LinkForge handles it |
|---|---|
| **Fast redirects** | Cache-aside in Redis. A hot link never touches Postgres; misses warm the cache with a TTL. Cache hit/miss is tracked and shown live. |
| **Abuse / fairness** | A **distributed token-bucket rate limiter** implemented as an atomic Redis **Lua** script. Uses the Redis server clock (`TIME`), so it's correct across many app instances regardless of host clock skew. |
| **Analytics without slowing redirects** | The redirect path only does an O(1) `LPUSH` of a click event. A background **ingestion worker** drains the queue in batches and writes raw events, **pre-aggregated hourly rollups** (upsert), and a denormalised counter. |
| **Dashboard stays fast at scale** | Reads hit the `click_stats_hourly` rollup table, not the raw event firehose. |
| **Compact short codes** | Base62 encoding of the auto-increment id, collision-free by construction. Custom aliases supported. |
| **Async end-to-end** | `asyncpg` + SQLAlchemy 2.0 async + `redis.asyncio`. The hot path bypasses the ORM and uses prepared SQL. |

## Architecture

![Architecture Diagram](mermaid.png)

## Quickstart (Docker)

```bash
docker compose up --build
# app:        http://localhost:8000
# dashboard:  http://localhost:8000/dashboard
```

Postgres and Redis stay on the internal compose network (not published to the
host), so the stack never clashes with a local Postgres/Redis. Seed demo data so
the dashboard has something to show — run it inside the app container:

```bash
docker compose exec app python scripts/seed.py
```

### Run locally without Docker

```bash
# start Postgres + Redis however you like, then:
cp .env.example .env
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## API

```bash
# create a short link
curl -X POST localhost:8000/api/links \
  -H 'content-type: application/json' \
  -d '{"long_url": "https://fastapi.tiangolo.com/"}'
# → {"short_code":"q0u","short_url":"http://localhost:8000/q0u", ...}

# follow it
curl -i localhost:8000/q0u            # 302 → destination

# stats for one link
curl localhost:8000/api/links/q0u
```

Exceed the bucket (default 20 burst, 5 req/s refill) and the API returns `429` with `Retry-After`.

## Load testing

```bash
locust -f locustfile.py --host http://localhost:8000 \
  --users 200 --spawn-rate 50 --run-time 60s --headless
```

A second, multi-endpoint scenario (`stress_test.py`) drives a realistic mix —
redirect / live alias-check / create / dashboard — at 150–600 concurrent users.

**Results** — single Uvicorn worker (same shape as the Render deployment), with
Postgres, Redis *and* the load generator all on one laptop, so CPU was the bottleneck:

```
Scenario            Users   Total reqs   Throughput   Failures   Redirect p50/p95/p99
----------------------------------------------------------------------------------------
Steady state         150       53,944     1,204/s      0.00%        39 / 71 / 98 ms
High load            400       52,757     1,179/s      0.00%        41 / 93 / 140 ms
Spike (ramp 300/s)   600       40,679     1,363/s      0.00%        38 / 120 / 640 ms

~147k requests, 0 failures · 99.5% cache hit rate · ingestion queue drained to 0
```

- **Zero failures** across every scenario; redirects stay <150 ms p95 even at 4× the
  saturation point, and latency recovers to ~3–8 ms instantly after a spike.
- The single worker is **CPU-bound on one core** (~1,200 req/s ceiling). The app is
  stateless, so it scales ~linearly; **4 workers on the same box reached ~2,200 req/s**.
- The distributed token-bucket limiter throttles correctly (20 burst → 429 → refill).

📄 **Full breakdown (per-endpoint latency, resource usage, and recommendations) in
[`report.md`](report.md).**

## Tests

54 tests — unit (base62, alias normalization, device parsing) and integration
(API, redirect, custom-alias collisions, live alias-check, rate limiting) driven
in-process via `httpx.AsyncClient` + `ASGITransport` (no running server needed).

```bash
# Unit tests only (no external services):
pytest tests/test_base62.py tests/test_unit.py -v

# Full suite (needs Postgres 16 + Redis 7 — see docker-compose.yml):
DATABASE_URL=postgresql+asyncpg://linkforge:linkforge@localhost:5432/linkforge \
REDIS_URL=redis://localhost:6379/0 \
pytest -v
```

CI runs the full suite on every push/PR to `main` via
[`.github/workflows/ci.yml`](.github/workflows/ci.yml) (Postgres + Redis service
containers).

## Database migrations

Schema is managed with [Alembic](https://alembic.sqlalchemy.org/) (async, over
`asyncpg` — no `psycopg2` needed).

```bash
alembic upgrade head                       # apply all migrations
alembic revision --autogenerate -m "msg"   # after a model change
alembic downgrade -1                        # roll back one step
```

For the zero-config demo, `app/main.py` also runs `Base.metadata.create_all` on
startup, so the app boots against a blank database without Alembic; on a
provisioned database you'd run `alembic upgrade head` instead (the two coexist —
Alembic only manages its own `alembic_version` table). Custom-alias uniqueness is
enforced at the DB level: `links.alias_key` stores the normalized alias
(`lower`, `_`→`-`) with a unique index (`uq_links_alias_key`), so `Test`/`TEST`
and `test-alias`/`test_alias` can't both be created. Auto base62 codes leave
`alias_key` NULL (Postgres treats NULLs as distinct), so they never collide.

## Deploy

The live demo runs on free tiers: the app and Redis (Key Value) on
[Render](https://render.com), and Postgres on [Neon](https://neon.com). Render's
own free Postgres is deleted after its trial period, so it is not used.

1. **Neon:** create a project in AWS US West (Oregon). Copy the connection string
   with **connection pooling off**, and delete `&channel_binding=require` from it
   (the app cannot connect with that parameter).
2. **Render:** choose **New → Blueprint**, connect this repo, paste the string
   when asked for `DATABASE_URL`, then **Apply**. `render.yaml` creates the web
   service and the Key Value instance.
3. The app listens on the injected `$PORT` and builds short links from
   `RENDER_EXTERNAL_URL`. Every push to `main` redeploys.

Free web services sleep after 15 minutes without traffic, so the first request
afterwards is slow. The Key Value instance is in memory only: a restart clears the
cache and any clicks not yet saved.

## Tech stack

FastAPI · SQLAlchemy 2.0 (async) · asyncpg · Redis (cache, Lua rate limiter, queue) ·
Jinja2 · HTMX · Docker Compose · Locust.

## Production Improvements I'd Add

These are intentionally out of scope for a focused portfolio app — they add real operational
complexity without changing what the project demonstrates architecturally. In a production
deployment I'd layer in:

- **Prometheus metrics**: expose a `/metrics` endpoint with a redirect-latency histogram,
  cache hit/miss counters, and an ingestion-queue depth gauge; these are the exact signals
  you need to tune TTLs, spot cache stampedes, and right-size the background worker.
- **Sentry error tracking**: capture unhandled exceptions and slow-transaction traces in
  the redirect and ingestion paths, where a silent failure means lost analytics or broken
  short links for end users.
- **Centralized structured logging**: attach a request ID to every redirect and API call,
  emit JSON logs, and ship to a log aggregator (e.g., Loki or Datadog); this makes it
  trivial to correlate a 5xx in the ingestion worker with the specific click event that
  triggered it.
- **Monitoring dashboards**: Grafana panels over the Prometheus metrics: redirect
  throughput, p50/p95/p99 latency, cache hit rate, and queue backlog in one view.
- **Alerting**: page on rising 5xx rate, a sustained drop in cache-hit rate (signals Redis
  eviction pressure), or an ingestion-queue backlog that keeps growing (worker falling
  behind click volume).
- **Rate limiting enhancements**: the app already ships a distributed token-bucket limiter
  (atomic Lua script, Redis server clock); for production you'd add per-API-key or tiered
  limits and enforce a shared policy across all app instances behind the load balancer.
- **Advanced deployment strategies**: blue-green or canary rollouts with health-gated
  promotion, Alembic migration gating before traffic switches over, and multi-instance
  autoscaling behind a load balancer to move past the single-worker CPU ceiling shown in
  the load tests.

These are deliberate scope decisions — the goal here was to build the core of a scalable
URL shortener cleanly, not to replicate a full SRE platform.

## Project layout

```
app/
  main.py            # app wiring + lifespan (worker, table create)
  config.py          # pydantic-settings
  database.py        # async engine/session
  models.py          # Link, ClickEvent, ClickStatHourly
  base62.py          # short-code encoding
  redis_client.py
  ratelimit.py       # token-bucket dependency
  lua/token_bucket.lua
  analytics.py       # ingestion worker + rollup queries
  routers/
    redirect.py      # GET /{code}  (hot path)
    links.py         # /api JSON
    web.py           # pages + HTMX partials
    helpers.py       # shared create-link logic
  templates/ static/
scripts/seed.py
locustfile.py
tests/
```
