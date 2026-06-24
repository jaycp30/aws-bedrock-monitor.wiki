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
        │ miss
        ▼
build_payload()  (cold CloudWatch rebuild)  ──▶ write memory + S3, return
        │ on build error
        ▼
stale cache (<24 h) ──hit──▶ return WITH warning   (else re-raise)
```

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

`_warm_usage_cache()` then rebuilds each range in `USAGE_WARMUP_RANGES`
(`today,7d,30d,90d`) with `force_refresh=True` and writes the shared S3 cache. It is
**time-budget aware**: before each range it checks `context.get_remaining_time_in_millis()`
and **skips** the rest if under 25 s remain (logging `usage_warmup_skip`) rather than
risk a mid-build Lambda timeout.

> **Multi-region caveat:** in the five-region Preprod deploy, a single `7d`/`30d` scan
> can take 40–65 s, so one warmup invocation may only refresh the first range or two
> before the 90 s Lambda timeout — later ranges get skipped and caught on the next
> tick. The single-region sandbox warms all four ranges comfortably.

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
| `CE_CACHE_TTL_SECONDS` | `21600` (6h) | fresh window for the CE billed-cost cache (`/tmp` + shared S3) |

Set `USAGE_CACHE_TTL_SECONDS=0` to disable caching entirely (every request rebuilds).

---

## Log markers (CloudWatch)

```json
{"event":"usage_cache","hit":true,"source":"memory"}
{"event":"usage_cache","hit":true,"source":"shared"}
{"event":"usage_cache","hit":true,"source":"memory_stale"}
{"event":"usage_shared_cache","hit":true,"stale":false}
{"event":"ce_shared_cache","hit":true,"age_ms":1234.5}
{"event":"usage_warmup","range":"7d","status":"ok"}
{"event":"usage_warmup_skip","range":"30d"}
```

`source` tells you which layer served the payload; `usage_warmup_skip` means the
time-budget guard stopped before that range.

---

## Infrastructure (`template.yaml`)

- **`UsageCacheBucket`** (`AWS::S3::Bucket`) — private, AES256, 2-day lifecycle on
  **both** the `usage/` and `cost/` prefixes.
- **`UsageCacheWarmup`** — a `Schedule` event on `UsageFunction` firing
  `{"warmup":true}` every 30 minutes.
- **IAM** — `SharedUsageCache` grants the Lambda `s3:GetObject/PutObject` scoped to
  `${UsageCacheBucket.Arn}/usage/*` **and** `${UsageCacheBucket.Arn}/cost/*` (the CE
  billed-cost cache lives under `cost/`).

---

## Related pages

- **[Bedrock Invocation Logging](Bedrock-Invocation-Logging)** — what a rebuild actually scans.
- **[Ask Agent](Ask-Agent)** — the async-job counterpart for the write/Converse path.
- **[Pricing & Billed Cost](Pricing-and-Billed-Cost)** — the pricing step inside a rebuild.
