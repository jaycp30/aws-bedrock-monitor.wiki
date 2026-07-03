# Usage Caching & Warmup — How `/usage` Stays Fast (and Stops 503-ing)

Rebuilding a `/usage` payload means scanning CloudWatch invocation logs across every
monitored region, normalising model ids, bucketing a time series, pricing each model,
and reconciling against Cost Explorer. On a cold Lambda — especially the five-region
Preprod deploy — that can take **40–65 s**, long enough to blow the API Gateway HTTP
API's **30 s** integration timeout and surface as an immediate `API error 503`.

This page covers the layered caching and background warmup that make `/usage` feel
instant and remove the cold-read 503. It is the read-path counterpart to the async
**[Ask Agent](Ask-Agent)** work.

---

## The three cache layers

`get_usage_payload(params, prefer_stale=, force_refresh=)` checks caches in order
before ever rebuilding. The cache key is a SHA-256 of the normalised request params
(range + regions), so different ranges cache independently.

| Layer | Store | TTL | Scope | Purpose |
|-------|-------|-----|-------|---------|
| **Memory** | per-container dict | `USAGE_CACHE_TTL_SECONDS=300` (5 min) | one warm Lambda container | fastest; free |
| **Shared** | S3 `UsageCacheBucket`, key `usage/v1/<sha256>.json` | 5 min fresh / 24 h stale | **all** containers + the warmup job | survives cold starts; shared across invocations |
| **Stale fallback** | memory or S3 | `USAGE_STALE_TTL_SECONDS=86400` (24 h) | any | last resort so the UI never cold-reads on the request path |

Lookup order on a browser `GET /usage` (which passes `prefer_stale=True`):

```
memory (fresh, <5 min) ──hit──▶ return
        │ miss
        ▼
S3 shared (fresh, <5 min) ──hit──▶ warm memory, return
        │ miss
        ▼
stale cache (<24 h) ──hit──▶ return WITH a "showing cached usage" warning
        │ miss (fully cold)
        ▼
fire async warmup + return an empty "building" payload  (refreshing: true)
        ▲  the API path NEVER builds inline — see "API path never blocks" below
```

The **warmup** path (`force_refresh=True`) and the **Ask** path (neither flag) still
call `build_payload()` synchronously on a miss — they run in background/worker Lambdas
with no 30 s HTTP limit. Only the browser `prefer_stale=True` path returns the empty
payload instead of blocking.

The shared S3 entry stores `{created_at, cache_key, payload}`; the `cache_key` is
re-checked on read to guard against hash collisions. The bucket is private (all public
access blocked), AES256-encrypted, and has a **2-day lifecycle expiry** on the `usage/`
prefix so stale objects clean themselves up.

> **Cost Explorer shares this bucket too.** The billed-cost lookup
> (`_billed_cost_by_region`) caches under a separate `cost/v1/` prefix in the *same*
> bucket, because the CE `GetCostAndUsage` API **costs $0.01 per request** and the
> warmup pre-builds four ranges. Without a shared cache, every cold-start warmup
> re-paid for CE (~$3.84/day worst case); with it, CE is hit ~4×/day. See
> **[Pricing & Billed Cost](Pricing-and-Billed-Cost)** for the three-tier CE cache.

---

## Stale-while-revalidate (why you sometimes see a banner)

When no fresh cache exists, the browser path prefers **stale** data over a cold
rebuild. The response is tagged so the UI can show:

> Showing cached usage from `<timestamp>`; fresh refresh is running in the background.

That banner is **normal and healthy** — it means the fallback worked and you were
spared a 30 s wait (or a 503). The numbers refresh on the next successful build or the
next warmup tick.

---

## Background warmup (EventBridge, every 30 min)

So the cache is usually warm *before* anyone asks, an **EventBridge schedule**
(`rate(30 minutes)`) invokes the API Lambda with:

```json
{ "warmup": true }
```

`_warm_usage_cache()` is split into a **dispatcher** and a **worker** so ranges never
starve each other:

```
{"warmup": true}                      ──▶ dispatcher (_dispatch_warmup)
   (no "ranges")                             │ self-invokes once per range, async
                                             ▼
{"warmup": true, "ranges": ["30d"]}   ──▶ worker (_warm_worker)
   (explicit "ranges")                       builds just that range with the FULL
                                             timeout budget, writes the shared cache
```

- The scheduled tick has **no `ranges`** → it's the **dispatcher**. It fires one async
  `lambda:invoke` per range in `USAGE_WARMUP_RANGES` (`today,7d,30d,90d`) at itself and
  returns immediately (logs `usage_warmup_dispatch`).
- Each self-invoke **carries a `ranges` list** → it's a **worker**. It builds that one
  range with `force_refresh=True`. Because each range gets its own invocation, none of
  them competes for the same 90 s budget.
- The worker keeps a light time-budget guard (`usage_warmup_skip` if under 25 s remain),
  but with one range per invocation it effectively never trips.
- Run locally (no `AWS_LAMBDA_FUNCTION_NAME`), the dispatcher can't self-invoke, so it
  falls back to building all ranges in-process.

This needs a `lambda:InvokeFunction` self-grant — the `WarmupSelfInvoke` IAM statement,
scoped by name pattern (`${AWS::StackName}-UsageFunction-*`) to dodge a CloudFormation
self-reference cycle.

### Why the memory/timeout are NOT bumped in the sandbox

The five-region GK client deploy pairs this fan-out with `MemorySize: 1536` and
`Timeout: 300` on `UsageFunction`, because there a single `30d`/`90d` scan runs
**120 s+** — past even the 90 s default timeout. The **single-region Tokyo sandbox is a
different story**. Measured warmup durations here:

| range | sandbox (1 region) | GK (5 regions) |
|-------|-------------------|----------------|
| today | ~3.7 s | — |
| 7d | ~0.4 s | 40–65 s |
| 30d | ~7.3 s | ~120 s |
| 90d | ~2–10 s | ~127 s |

All four sandbox ranges finish in **~13 s combined** — comfortably inside the default
90 s timeout. Bumping the sandbox to 1536 MB would **triple its warmup compute cost for
zero benefit**, so the sandbox intentionally keeps the `Globals` defaults (`512` MB /
`90` s). Revisit only if sandbox log volume ever pushes a single range past ~60 s.

## API path never blocks (the 503 killer)

On a **fully cold** cache, the browser `GET /usage` path used to call `build_payload()`
inline. A heavy range could run past the HTTP API's fixed **30 s** integration timeout,
which surfaces as `API error 503` — and that 30 s limit is **not configurable**.

Now, on a fully cold cache, the API path (`prefer_stale=True`) never builds inline.
Instead it:

1. fires a background warmup for that range via `_trigger_async_warmup` (a self-invoke,
   **debounced `ASYNC_WARMUP_DEBOUNCE_SECONDS=120`** so a burst of UI polls triggers at
   most one warmup), and
2. returns an **empty payload** (`_empty_payload`) — zeroed totals, empty tables, plus
   `refreshing: true` and a "being prepared…" warning.

The UI shows a brief "building" state and re-polls; once the warmup writes the cache,
the next poll serves real (or stale) data. **Net result: no more 503 — worst case a
graceful "building" state.** In the sandbox this path is rarely hit at all (the warmup
keeps the cache warm), but it's the same defensive guarantee the client stack relies on.

---

## Configuration

| Env var | Default | Meaning |
|---------|---------|---------|
| `USAGE_CACHE_TTL_SECONDS` | `300` | fresh window for memory + shared cache |
| `USAGE_STALE_TTL_SECONDS` | `86400` | how old a cached payload may be and still be served as a fallback |
| `USAGE_REGION_WORKERS` | `5` | `ThreadPoolExecutor` size for parallel per-region log reads |
| `USAGE_WARMUP_RANGES` | `today,7d,30d,90d` | ranges the EventBridge job pre-builds |
| `USAGE_SHARED_CACHE_BUCKET` | `!Ref UsageCacheBucket` | S3 bucket for the shared cache (empty disables it) |
| `USAGE_SHARED_CACHE_PREFIX` | `usage/v1` | key prefix for `/usage` payloads |
| `CE_SHARED_CACHE_PREFIX` | `cost/v1` | key prefix for Cost Explorer billed-cost results (same bucket) |
| `CE_CACHE_TTL_SECONDS` | `86400` (24h) | fresh window for the CE billed-cost cache (`/tmp` + shared S3); template sets 24h to curb CE API spend |
| `ASYNC_WARMUP_DEBOUNCE_SECONDS` | `120` | min gap between API-path self-invoked warmups for the same range |

Set `USAGE_CACHE_TTL_SECONDS=0` to disable caching entirely (every request rebuilds).

---

## Log markers (CloudWatch)

```json
{"event":"usage_cache","hit":true,"source":"memory"}
{"event":"usage_cache","hit":true,"source":"shared"}
{"event":"usage_cache","hit":true,"source":"memory_stale"}
{"event":"usage_shared_cache","hit":true,"stale":false}
{"event":"ce_shared_cache","hit":true,"age_ms":1234.5}
{"event":"usage_cache","hit":false,"source":"cold_async_warmup","range":"90d"}
{"event":"usage_warmup_dispatch","dispatched":["today","7d","30d","90d"],"errors":[]}
{"event":"usage_warmup_trigger","range":"90d"}
{"event":"usage_warmup","range":"7d","status":"ok"}
{"event":"usage_warmup_skip","range":"30d"}
```

`source` tells you which layer served the payload; `cold_async_warmup` means the API
path returned an empty "building" payload and kicked off a background warmup;
`usage_warmup_dispatch` is the fan-out; `usage_warmup_trigger` is one self-invoke;
`usage_warmup_skip` means the worker's time-budget guard stopped before that range.

---

## Infrastructure (`template.yaml`)

- **`UsageCacheBucket`** (`AWS::S3::Bucket`) — private, AES256, 2-day lifecycle on
  **both** the `usage/` and `cost/` prefixes.
- **`UsageCacheWarmup`** — a `Schedule` event on `UsageFunction` firing
  `{"warmup":true}` every 30 minutes.
- **IAM — `SharedUsageCache`** grants the Lambda `s3:GetObject/PutObject` scoped to
  `${UsageCacheBucket.Arn}/usage/*` **and** `${UsageCacheBucket.Arn}/cost/*` (the CE
  billed-cost cache lives under `cost/`).
- **IAM — `WarmupSelfInvoke`** grants `lambda:InvokeFunction` on
  `${AWS::StackName}-UsageFunction-*` so the function can self-invoke for the warmup
  fan-out and the API-path async warmup. Name-pattern scoped to avoid a self-reference
  cycle.

---

## Related pages

- **[Bedrock Invocation Logging](Bedrock-Invocation-Logging)** — what a rebuild actually scans.
- **[Ask Agent](Ask-Agent)** — the async-job counterpart for the write/Converse path.
- **[Pricing & Billed Cost](Pricing-and-Billed-Cost)** — the pricing step inside a rebuild.
