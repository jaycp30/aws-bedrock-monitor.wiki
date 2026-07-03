# Backend `app.py` — the Router & Orchestrator

`backend/app.py` is the backend Lambda's **entry point**, but it is more precise to
call it a **controller**: it routes requests, coordinates the sibling modules that hold
the real domain logic, and owns all the caching/response plumbing. It deliberately does
*not* parse logs, compute prices, or run the Ask agent itself — it calls the modules
that do.

If you only read one line: **`app.py` = routing + caching + HTTP responses + gluing the
modules together.**

---

## The three entry points

`template.yaml` wires `app.py` to Lambda in three ways. All three live in the same file
because they share the same caching/plumbing helpers.

| Entry point | Wired as | Triggered by | Job |
|-------------|----------|--------------|-----|
| `handler` | `UsageFunction`, `Handler: app.handler` | every API Gateway request | route by path/method, return fast |
| `ask_worker_handler` | `AskWorkerFunction`, `Handler: app.ask_worker_handler` | async `lambda:invoke` from `handler` | run the slow Bedrock Ask agent off the request path |
| `_warm_usage_cache` (via `handler`) | `UsageCacheWarmup` schedule → `{"warmup": true}` | EventBridge, every 30 min | pre-build the `/usage` cache so users hit warm data |

### 1. `handler` — the HTTP router

Every API Gateway (HTTP API v2.0) request lands in `handler()`, which routes by
path + method:

| Route | Handler function | What it does |
|-------|------------------|--------------|
| `GET /usage` | `get_usage_payload(params, prefer_stale=True)` | dashboard metrics (cached) |
| `POST /ask` | `_create_ask_job()` | queues an async agent job, returns `202` + `job_id` |
| `GET /ask/{id}` | `_get_ask_job()` | poll job status/answer |
| `OPTIONS *` | — | CORS preflight (`204`) |

`handler` returns in milliseconds. It never runs the Ask agent or a cold usage rebuild
inline — both are pushed to background invocations so the request path can't blow the
HTTP API's fixed **30 s** integration timeout (which surfaces as `503`).

### 2. `ask_worker_handler` — the async Ask worker

A separate Lambda (`AskWorkerFunction`). `POST /ask` writes a job row to DynamoDB and
fires this worker async; the worker lazy-imports `ask.py`, runs the Guardrailed
Converse loop, and writes `complete` + `answer` (or `failed` + `error`) back to the job
row. The browser polls `GET /ask/{id}` until it's done. See **[Ask Agent](Ask-Agent)**
for the full flow.

> **Why lazy-import `ask`?** `ask.py` pulls in `bedrock-runtime` and the Guardrail
> plumbing. `/usage` doesn't need any of that, so importing it lazily keeps the usage
> path's cold start lean.

### 3. `_warm_usage_cache` — the warmup

The EventBridge `{"warmup": true}` tick (every 30 min) runs this. It's split into a
**dispatcher** (fans out one self-invoked worker per range) and a **worker** (builds a
range). Full detail lives in **[Usage Caching & Warmup](Usage-Caching-and-Warmup)**.

---

## Where the real work lives (the sibling modules)

`app.py` orchestrates; these modules do the domain work:

| Module | Responsibility |
|--------|----------------|
| `bedrock_logs.py` | Reads & aggregates CloudWatch model-invocation **logs** → exact per-call token counts (incl. prompt-cache read/write) |
| `pricing.py` | Live **AWS Price List API** → per-model regional/global rates, cached |
| `ask.py` | The Guardrailed Bedrock **"Ask" agent** (lazy-imported so `/usage` never loads it) |

The data approach is ported from
[bedrock-lens](https://github.com/OmarCodes022/bedrock-lens) (MIT).

### `build_payload()` — the orchestrator function

`app.py`'s own big function is `build_payload()`. It's where a `/usage` payload is
actually assembled:

1. `_ensure_pricing()` — warm the live price table once per container (`pricing.py`).
2. Fan out across regions with a `ThreadPoolExecutor` (`_load_region_usage` →
   `bedrock_logs.aggregate`) to read each region's invocation logs in parallel.
3. Price each model's tokens via `pricing.calculate_cost()`.
4. Pull **actual billed** cost from Cost Explorer (`_billed_cost_by_region`) and
   reconcile it against the estimate. See **[Pricing & Billed Cost](Pricing-and-Billed-Cost)**.
5. Merge everything into the JSON the frontend renders (`by_region`, `by_model`,
   `by_user`, `series`, `totals`, `warnings`).

Everything *around* `build_payload` in `app.py` — `get_usage_payload`,
`_read_shared_usage_cache`, `_read_shared_ce_cost`, `_empty_payload`, `_resp`,
`_trigger_async_warmup` — is caching and response plumbing, not domain logic.

---

## Why both the CE-cache and warmup fixes lived here

Because caching, the warmup fan-out, and the API-never-blocks guard are all **plumbing
concerns** — exactly `app.py`'s job. The domain modules were untouched by those fixes.
That separation is the whole point of the controller layer: you can change *how* data is
cached, warmed, or served without touching *how* it's computed.

---

## Request-path mental model

```
API Gateway (HTTP API, Cognito JWT)
        │
        ▼
app.handler ── /usage ──▶ get_usage_payload(prefer_stale=True)
        │                     │ cache hit ──▶ return (ms)
        │                     │ cold      ──▶ fire async warmup, return empty "building"
        │
        ├── /ask (POST) ─────▶ _create_ask_job ──async──▶ app.ask_worker_handler
        │                                                   └─▶ ask.ask_chat (Converse+Guardrail)
        │
        └── /ask/{id} (GET) ─▶ _get_ask_job ──▶ DynamoDB job row

EventBridge {"warmup":true} ──▶ app.handler ──▶ _warm_usage_cache (dispatcher → workers)
```

---

## Related pages

- **[Usage Caching & Warmup](Usage-Caching-and-Warmup)** — the `/usage` read path, cache layers, and warmup fan-out.
- **[Ask Agent](Ask-Agent)** — the async `/ask` write path (Converse + tool-use + Guardrail).
- **[Bedrock Invocation Logging](Bedrock-Invocation-Logging)** — what `bedrock_logs.py` scans.
- **[Pricing & Billed Cost](Pricing-and-Billed-Cost)** — what `pricing.py` and `_billed_cost_by_region` compute.
