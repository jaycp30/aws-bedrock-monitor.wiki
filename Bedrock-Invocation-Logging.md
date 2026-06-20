# Bedrock Invocation Logging & Usage Parsing — How the Dashboard Gets Its Numbers

The whole dashboard rests on one data source: the CloudWatch log group
`/aws/bedrock/model-invocations`. This page explains what that log group is, how
it gets created, what it records, and how `backend/bedrock_logs.py` turns those
raw logs into the per-model token counts and the time-series chart.

> There is no single "how much Bedrock have I used?" API. The app **reconstructs**
> usage from invocation logs, then multiplies by live prices and cross-checks
> against Cost Explorer. This page covers the *logs* leg only.

## Part 1 — `/aws/bedrock/model-invocations`

### It's opt-in, and not created by our stack

This log group is **not** automatic and **not** in `template.yaml`. It comes from
the **Bedrock model-invocation logging** feature, which is **off by default**.
Someone enabled it explicitly, and the log-group name (`/aws/bedrock/model-invocations`)
is just the conventional name this project chose.

### How it gets created (the chain)

A single config call — `PutModelInvocationLoggingConfiguration` (run manually or
via `bedrock-lens --setup`) — wires it up. Inspect the live config with:

```bash
aws bedrock get-model-invocation-logging-configuration --region ap-northeast-1
```

Example (sandbox):

```json
"cloudWatchConfig": {
  "logGroupName": "/aws/bedrock/model-invocations",
  "roleArn": "...:role/AmazonBedrockModelInvocationLoggingRole"
},
"textDataDeliveryEnabled": true,
"imageDataDeliveryEnabled": false,
"embeddingDataDeliveryEnabled": false,
"videoDataDeliveryEnabled": true
```

The creation chain:

1. The config tells Bedrock: log every invocation to this group, using this role.
2. The **logging role** (`AmazonBedrockModelInvocationLoggingRole`) holds
   `logs:CreateLogGroup` + `CreateLogStream` + `PutLogEvents`.
3. Bedrock assumes that role and **auto-creates the log group** if absent, then
   writes a record on every model call.

This is **regional and opt-in**, which is why it must be enabled in *each* region
for a multi-region deploy. No config = no log group = empty dashboard for that
region (the parser handles this silently — see Part 2).

### Two ways this got enabled (they differ — read this)

There are **two distinct procedures** in this project, and the IAM role name tells
you which was used in a given account:

| Account | Procedure | Logging role | Notes |
|---------|-----------|--------------|-------|
| **Sandbox** (Tokyo, personal `441342223857`) | `bedrock-lens --setup --region ap-northeast-1` | `AmazonBedrockModelInvocationLoggingRole` (auto-named by the tool) | Quick. The tool's role includes `logs:CreateLogGroup`, so it auto-creates the group. |
| **Preprod** (5 regions) | **Manual**, hardened, least-privilege | `BedrockInvocationLoggingRole` (hand-named) | `bedrock-lens` was **not** used here. |

The Preprod setup was done by hand for two reasons: (1) to add `aws:SourceAccount`
+ `aws:SourceArn` confused-deputy protection on the trust policy, which
`bedrock-lens` does not, and (2) to scope the write policy tightly. A tell-tale
sign: the Preprod role's policy has **no `logs:CreateLogGroup`** — so the log group
must be created *first*, manually, before logging can be turned on.

#### The exact manual Preprod procedure (reproducible)

```bash
ACCOUNT=<preprod-account-id>
P=<preprod-profile>

# 1. One-time: create the logging role (IAM is global) -----------------
cat > bedrock-logging-trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "bedrock.amazonaws.com" },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": { "aws:SourceAccount": "${ACCOUNT}" },
      "ArnLike":      { "aws:SourceArn": "arn:aws:bedrock:*:${ACCOUNT}:*" }
    }
  }]
}
EOF

aws iam create-role --profile "$P" \
  --role-name BedrockInvocationLoggingRole \
  --assume-role-policy-document file://bedrock-logging-trust.json

cat > bedrock-logging-write.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
    "Resource": "arn:aws:logs:*:${ACCOUNT}:log-group:/aws/bedrock/model-invocations:log-stream:aws/bedrock/modelinvocations*"
  }]
}
EOF

aws iam put-role-policy --profile "$P" \
  --role-name BedrockInvocationLoggingRole \
  --policy-name BedrockInvocationLoggingWrite \
  --policy-document file://bedrock-logging-write.json

# 2. Per region: create the log group, then turn logging on ------------
ROLE_ARN="arn:aws:iam::${ACCOUNT}:role/BedrockInvocationLoggingRole"

for r in us-east-1 eu-west-1 us-west-2 ca-central-1 ap-southeast-2; do
  # The role intentionally lacks CreateLogGroup, so make the group first:
  aws logs create-log-group --region "$r" --profile "$P" \
    --log-group-name /aws/bedrock/model-invocations 2>/dev/null || true

  cat > logging-$r.json <<EOF
{
  "cloudWatchConfig": {
    "logGroupName": "/aws/bedrock/model-invocations",
    "roleArn": "${ROLE_ARN}"
  },
  "textDataDeliveryEnabled": false,
  "imageDataDeliveryEnabled": true,
  "embeddingDataDeliveryEnabled": true,
  "videoDataDeliveryEnabled": true
}
EOF

  aws bedrock put-model-invocation-logging-configuration \
    --region "$r" --profile "$P" \
    --logging-config file://logging-$r.json
done
```

> **Privacy note:** `textDataDeliveryEnabled` is **`false`** above — user prompts and
> model responses are never captured, only token counts. See
> **[Logging Data Delivery & Privacy](Logging-Data-Delivery-and-Privacy)** for why,
> and for proof the dashboard still works without prompt text.

### Logs vs metrics — why we use logs

Bedrock also auto-emits CloudWatch **metrics** (`AWS/Bedrock`: `Invocations`,
`InputTokenCount`, `OutputTokenCount`, `InvocationLatency`). We deliberately do
**not** use those:

| | Invocation Logging (used) | CloudWatch Metrics |
|---|---|---|
| On by default? | ❌ opt-in | ✅ always on |
| Granularity | one record per call | aggregated |
| Cache tokens broken out? | ✅ **yes** | ❌ no |
| Prompt/response content? | optional (toggle) | never |

Accurate cost needs the **cache read/write token split**, and only the logs carry
it. That single fact drives the whole design.

### What each record contains

Each entry is JSON with `"schemaType": "ModelInvocationLog"` and includes:

- **Context:** `timestamp`, `accountId`, `region`, `requestId`, `operation`
  (`Converse`, `InvokeModel`, …), `modelId`, and **`identity.arn`** (the IAM
  principal — used for the By-user table; see Job 2b).
- **`input`:** `inputTokenCount`, **`cacheReadInputTokenCount`**,
  **`cacheWriteInputTokenCount`** — and, if text delivery is on, the prompt body.
- **`output`:** `outputTokenCount` — and, if text delivery is on, the completion.
- **Latency** and the data-delivery flags.

The parser reads only the **token counts**; it ignores the prompt/response bodies.

### ⚠️ Privacy note (matters for shared accounts)

`textDataDeliveryEnabled: true` is what guarantees token counts are present — but
it **also writes full prompts and completions into the log group**. For a Preprod
(shared) account that means prompt/response content sits at rest in CloudWatch Logs —
a real **PII / data-residency / compliance** consideration. Mitigations: KMS
encryption on the group, tight IAM read access, short retention — or confirm
stakeholders are comfortable with content at rest before enabling.

## Part 2 — `backend/bedrock_logs.py`

Small file, three distinct jobs: **read**, **canonicalize**, **aggregate**.

### Job 1 — `iter_log_events` — read the raw logs

A **generator** (streams records, doesn't build a giant list). For one region's
log group, between two epoch-ms timestamps:

- Uses `filter_log_events` (not Logs Insights) — **no per-GB scan charge**, just
  standard API calls.
- **Graceful "no logging" path:** if the log group doesn't exist, AWS throws
  `ResourceNotFoundException`; the function `return`s silently → "zero records
  for this region." This is what masks a forgotten per-region enablement: the
  dashboard loads but shows zero, no error.
- **Paginates** via `nextToken` until exhausted (otherwise you'd see only the
  first page).
- Per event: parses the `message` JSON, skips malformed lines, keeps only
  `schemaType == "ModelInvocationLog"`, and tags each with `_eventId` /
  `_ingestionTime` / `_timestamp` (added metadata, for dedup + bucketing).

### Job 2 — `normalize_model_id` — one id per model

The same model logs under many ids: `arn:…/jp.anthropic.claude-sonnet-4-6:0`,
`us.anthropic.claude-sonnet-4-6`, `global.anthropic.claude-sonnet-4-6`… all the
same model via different inference profiles. Without merging, the per-model table
shows duplicate rows. It strips:

1. ARN → id (everything after the last `/`).
2. The geographic prefix (`us.` / `eu.` / `ap.` / `global.`).
3. The trailing version (`:0`, via regex).

→ one canonical key like `anthropic.claude-sonnet-4-6`. It separately remembers
`is_global` because global profiles can be priced differently.

### Job 2b — `identity_principal` — who made the call

Every record carries an `identity.arn` — the IAM principal that invoked Bedrock.
`identity_principal()` turns that ARN into a **(display name, full ARN)** pair so the
dashboard can show a readable "By user" table:

| ARN shape | Display |
|-----------|---------|
| `…:user/alex.o@example.com` | `alex.o@example.com` |
| `…:assumed-role/<role>/<session>` | `<role>/<session>` |
| `…:role/<role>` | `<role>` |
| missing / unparseable | `unknown` |

> **`identity.arn` is metadata, not content** — it is present even when
> `textDataDeliveryEnabled` is `false`. So per-user attribution works *without*
> capturing any prompt or response text. It only reflects invocations made **after**
> invocation logging was enabled in that region.

### Job 3 — `_bucket` + `aggregate` — totals + time series + per-user

- **`_bucket`** floors an epoch-ms timestamp to a period boundary
  (`(ms//1000)//period*period`) → ISO string. e.g. with a 1-hour period, 14:37
  and 14:52 both floor to 14:00 — that's how individual calls become chart points.
- **`aggregate`** consumes the streamed records and returns **three** structures
  `(usage, series, users)`:
  - **`usage[model]`** — `calls` + the four token sums (`input`, `output`,
    `cache_write`, `cache_read`) + `is_global`. → the per-model table.
  - **`series[bucket]`** — input (incl. cache tokens), output, invocations per
    time bucket. → the chart.
  - **`users[principal]`** — the same per-model token/call fields, grouped by the
    `identity_principal()` display name (with `identity_arn`). → the **By user** table.
    `app.py` prices each user's models and rolls them up into the `by_user` payload.

### The shape

```
iter_log_events(region A) ─┐                  ┌▶ usage{model: tokens/calls}    → per-model table
iter_log_events(region B) ─┼─▶ aggregate(...) ┼▶ series{time: tokens/calls}    → chart
iter_log_events(region C) ─┘                  └▶ users{principal: tokens/calls} → By user table
        (lazy streams)         (sum + bucket)
```

> **Parallel fan-out:** `app.py` reads each region's logs concurrently
> (`ThreadPoolExecutor`, `USAGE_REGION_WORKERS=5`) via `_load_region_usage()`, then
> merges the per-region `(usage, series, users)` results. `/usage` latency drops from
> *sum-of-regions* to roughly *slowest-region*. (Single-region sandbox sees little
> difference; the five-region Preprod deploy is where it pays off.)

Pricing and billed-cost (Cost Explorer) happen *outside* this file — it deals
purely in tokens and counts.

## Preprod-deploy checklist (for this data path)

- **Enable invocation logging in every Preprod region** (`PutModelInvocationLoggingConfiguration`
  + a logging role with `CreateLogGroup`/`CreateLogStream`/`PutLogEvents`). Add the
  `aws:SourceAccount` condition on the role's trust policy.
- **Verify each region's log group actually has events** after enabling — the
  silent-empty path won't warn you.
- **Decide the content-logging policy** (text delivery on = prompts at rest).
- High-volume regions lean on the pagination loop; watch the `usage_build_timing`
  log for per-region scan latency.

See also: [Frontend Architecture](Frontend-Architecture) · [QA Hardening Findings](QA-Hardening-Findings)
