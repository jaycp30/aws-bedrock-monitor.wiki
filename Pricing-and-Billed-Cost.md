# Pricing & Billed Cost — Estimated vs Actual

The dashboard shows **two** cost numbers side by side, from two different sources:

- **Estimated cost** — live AWS list prices × your token counts. Real-time,
  computed in `backend/pricing.py`.
- **Billed cost** — what AWS actually charged the account, from Cost Explorer.
  Authoritative but lagging, computed in `backend/app.py`.

Having both is the point: the *gap* between them is the "credits / discounts /
billing lag" story. This page covers both legs. (For where the token counts come
from, see [Bedrock Invocation Logging](Bedrock-Invocation-Logging).)

---

## Part 1 — `pricing.py`: estimated cost (live Price List API)

The goal: stay current on per-model prices **without code edits**. Prices come
from the AWS Price List API at request time (cached), and are stored internally
**per 1,000,000 tokens (USD)**.

### The 3-tier pricing strategy

`pricing.py` tries sources in priority order:

1. **`AmazonBedrockFoundationModels` CSV** — Anthropic/Claude models. Gives
   **both regional and global** (cross-region inference profile) rates, including
   **cache read/write** prices. The richest source.
2. **`AmazonBedrock` `get_products`** — fallback for non-Anthropic providers
   (Nova, Llama, Mistral, …). Regional rates only, no cache pricing.
3. **Unknown model** — `lookup()` returns `needs_pricing=True`; the model still
   shows in the table but with cost `0` and a flag, so a new/unpriced model is
   visible rather than silently wrong.

### Quirk: the Price List API lives in `us-east-1`

Both `_fetch_live_csv` and `_fetch_live_products` create the client with
`region_name="us-east-1"` regardless of which region's *prices* you want. The
Price List API is a global service reachable only via us-east-1; the **target
region** is passed as a filter/selector, not as the client region. (Don't
"fix" this to the workload region — it'll stop working.)

### How the CSV path works (`_fetch_live_csv`)

1. `list_price_lists` with a **future `EffectiveDate` (2030-01-01)** → returns the
   *latest* price list. Pick the `PriceListArn` whose `RegionCode` matches.
2. `get_price_list_file_url(..., FileFormat="csv")` → a signed download URL.
3. Download via `urllib` with a **certifi-backed SSL context** (works in Lambda
   and on machines lacking system CA certs).
4. **Skip the first 5 rows** (AWS metadata); row 6 is the header.
5. For each row, map the `usageType` metric → an internal slot via `_METRIC_SLOTS`.
   That table handles **both naming schemes**: CamelCase (`InputTokenCount-Units`,
   Claude ≤4.6) and snake_case (`input_tokens_standard-Units`, ≥4.7) — and the
   `_Global` variants for cross-region profiles.
6. Split into `regional` and `global_` rate tables (a model needs both input and
   output present to be recorded).

### How the fallback works (`_fetch_live_products`)

Paginates `get_products` for `ServiceCode=AmazonBedrock` filtered to the region,
reads the `OnDemand` `priceDimensions`, and **normalizes units to per-1M**:
`1K tokens → ×1000`, `1M tokens → as-is`. Cache prices default to `0.0` (this
path doesn't carry them).

### Display names & cross-region prefixes

- `_fetch_model_names` → `list_foundation_models` builds a `modelId → modelName`
  map for friendly labels (with `_derive_display_name` as a fallback that prettifies
  the id).
- `_fetch_cross_region_prefixes` → `list_inference_profiles` (SYSTEM_DEFINED)
  **derives** the live prefixes (`us.` / `eu.` / `ap.` / `global.` …) instead of
  hardcoding them; falls back to defaults if the call fails. These feed the model-id
  normalization in `bedrock_logs.py`.

### Caching & init

- `init_pricing()` runs **once per warm container**. It loads
  `/tmp/bedrock_pricing_cache.json` if fresh (TTL `PRICING_CACHE_TTL`, default
  **24h**), otherwise fetches and saves.
- Fetches run in parallel (`ThreadPoolExecutor`) — CSV, products, model names,
  and prefixes at once — to keep cold-start latency down (pricing was ~3.2s cold).
- Builds `_live_cache` (products + CSV regional) and `_global_cache` (CSV global),
  then **sorts keys by length descending** for longest-match lookup.

### Lookup & cost math

- `lookup(model_id, prefer_global)` normalizes the id (strip non-alphanumerics)
  and does a **longest-substring match** against the sorted caches. `prefer_global`
  picks the global rate table first (used when the call came via a `global.`
  profile); falls back to the other table. No match → `needs_pricing=True`.
- `calculate_cost(...)` is then just:

  ```
  (input·in_rate + output·out_rate + cache_write·cw_rate + cache_read·cr_rate) / 1e6
  ```

  All four token types priced separately — which is why the cache-token detail
  from the logs matters.

---

## Part 2 — Cost Explorer: billed cost (`_billed_cost_by_region` in `app.py`)

This is the *actual* charged amount, per region.

### The query

```python
ce = boto3.client("ce", region_name=CE_REGION)   # us-east-1 — CE is global via us-east-1
ce.get_cost_and_usage(
    TimePeriod={"Start": start_d, "End": end_d},   # end is EXCLUSIVE → end date + 1 day
    Granularity="MONTHLY" if (end - start).days > 2 else "DAILY",
    Metrics=["UnblendedCost"],
    Filter={"Dimensions": {"Key": "SERVICE", "Values": ["Amazon Bedrock"]}},
    GroupBy=[{"Type": "DIMENSION", "Key": "REGION"}],
)
```

Key details:

- **`UnblendedCost`** — the actual on-demand charge (after the account's rates),
  the figure that reconciles to the bill.
- **`end_d = end.date() + 1 day`** — Cost Explorer's `TimePeriod` end is
  **exclusive**, so you add a day to include the final day.
- **Granularity** flips to `DAILY` for short ranges (≤2 days) and `MONTHLY` for
  longer ones — CE bills granularity affects cost/limits.
- **`SERVICE = "Amazon Bedrock"`** filter isolates Bedrock from the rest of the
  account's spend.
- **`GroupBy REGION`** → per-region billed cost (a null region key becomes
  `"global"`). Results are summed into `{region: amount}`.

### Caching & error handling

- File cache in `CE_CACHE_DIR`, keyed by date range, TTL `CE_CACHE_TTL_SECONDS`
  (~6h). Cost Explorer is slow and rate-limited, so this avoids hammering it.
- On any failure it returns `{"_error": "..."}`; `build_payload` turns that into a
  user-facing **warning** and sets billed cost to `{}` (the dashboard still renders
  estimated cost). Errors are surfaced, not swallowed.

---

## How the two reconcile

`build_payload` merges billed cost into each region row and totals them alongside
estimated cost. When they diverge (often a lot in sandbox), it's one of:

- **Billing lag** — CE trails 24–48h; recent usage shows in estimated but not yet
  billed.
- **Credits / discounts / negotiated rates** — reduce billed, not estimated
  (estimated always uses public list prices).
- **Price changes** — estimated uses *current* list prices.

This is exactly the explanation the Ask agent gives when asked "why is estimated
≠ billed?" — and it's grounded in these two code paths.

## Preprod-deploy notes

- **Cost Explorer must be enabled** in the Preprod account (it's account-wide, opt-in
  the first time). Without it, billed cost stays empty and you'll see the warning.
- **CE is account-level**, so the billed figure reflects the *whole* Preprod account's
  Bedrock spend across regions — fine, since we filter by SERVICE and group by region.
- **Pricing is per-region**; the CSV path covers Claude in each region, and the
  cross-region prefixes are derived live — but **sanity-check a new region's prices
  resolve** (watch for `needs_pricing` flags / the "No live price found for…"
  warning) after the multi-region deploy.
- Both caches are **per-container** and in `/tmp` — cold containers re-fetch; no
  shared cache across Lambda instances.

See also: [Bedrock Invocation Logging](Bedrock-Invocation-Logging) · [Frontend Architecture](Frontend-Architecture) · [QA Hardening Findings](QA-Hardening-Findings)
