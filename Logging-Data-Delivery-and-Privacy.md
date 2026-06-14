# Bedrock Logging — Data Delivery Settings & Privacy Posture

This page documents how the dashboard's Bedrock **model-invocation logging** is
configured, and — most importantly — **why we do not capture user prompts or model
responses**. It explains the four data-delivery flags, what each one controls, and
why the dashboard works perfectly without ever storing the text users type.

## TL;DR — we do not capture user prompts

```jsonc
{
  "textDataDeliveryEnabled":      false,   // ← user prompts + model replies NOT captured
  "imageDataDeliveryEnabled":     true,
  "embeddingDataDeliveryEnabled": true,
  "videoDataDeliveryEnabled":     true
}
```

> **`textDataDeliveryEnabled` is set to `false` on every region.** That means the
> actual content of a user's prompt and the model's reply is **never written to
> CloudWatch**. The dashboard only ever sees token *counts* — not the words.

This is a deliberate **data-minimisation** decision: the dashboard's job is usage and
cost, and that needs numbers, not message content. Not collecting prompt text removes
an entire category of privacy and compliance risk (PII, confidential data, regulated
content) before it can ever exist in our logs.

## What the four flags actually control

Bedrock model-invocation logging can deliver up to four *modalities* of invocation
data to the log destination. Each flag gates whether that modality's **content body**
is written:

| Flag | Controls delivery of… | Our setting | Why |
|------|------------------------|-------------|-----|
| `textDataDeliveryEnabled` | The **text** of prompts and responses (`inputBodyJson` / `outputBodyJson`) | **`false`** | We do not want to capture what users type or what the model replies. |
| `imageDataDeliveryEnabled` | Image-generation invocation content | `true` | Harmless; the dashboard ignores it. Left on so image *invocations* are still logged if ever used. |
| `embeddingDataDeliveryEnabled` | Embedding invocation content | `true` | Harmless; embeddings carry token counts the dashboard could use. |
| `videoDataDeliveryEnabled` | Video-generation invocation content | `true` | Harmless; the dashboard ignores it. |

**Important nuance:** these flags gate the **content bodies only**. The *metadata*
about each invocation — token counts, model id, region, timestamp, and caller
identity — is logged **regardless** of these flags. That metadata is exactly what the
dashboard needs, which is why turning text delivery off costs us nothing.

## What a log record looks like with text delivery OFF

With `textDataDeliveryEnabled: false`, a real record contains the numbers but **no**
prompt or response text:

```jsonc
{
  "timestamp": "2026-06-14T18:29:55Z",
  "region": "ca-central-1",
  "operation": "Converse",
  "modelId": "global.amazon.nova-2-lite-v1:0",
  "input":  { "inputContentType": "application/json", "inputTokenCount": 47 },
  "output": { "outputContentType": "application/json", "outputTokenCount": 10 },
  "identity": { "arn": "arn:aws:sts::...:assumed-role/.../botocore-session-..." },
  "schemaType": "ModelInvocationLog"
}
```

Compare that to a record with text delivery **ON**, which additionally embeds the full
`input.inputBodyJson` (every word of the user's prompt) and `output.outputBodyJson`
(the model's full reply). Those two fields are the privacy risk — and they are exactly
what we have switched off.

## Why the dashboard still works

The dashboard never reads prompt text. Its cost and usage figures come **only** from
fields that live *outside* the text bodies:

| Field (always logged) | Used for |
|-----------------------|----------|
| `inputTokenCount` | input-token usage & cost |
| `outputTokenCount` | output-token usage & cost |
| `cacheReadInputTokenCount` | prompt-cache read usage |
| `cacheWriteInputTokenCount` | prompt-cache write usage |
| `modelId` | per-model breakdown & price lookup |
| `region` | per-region breakdown |

These feed `pricing.calculate_cost(...)` (see `backend/app.py`) and the token
aggregation in `backend/bedrock_logs.py`. **Billed cost** comes from Cost Explorer, a
separate API that doesn't touch these logs at all. So with text delivery off:

- ✅ Token totals (input / output / cache) — work
- ✅ Estimated cost (live Price List × tokens) — work
- ✅ Billed cost (Cost Explorer) — work
- ✅ Per-model / per-region breakdowns — work
- ❌ Reading users' actual prompts/responses — **not possible (by design)**

## The one thing still captured: caller identity

Be aware that `identity.arn` **is** recorded on every invocation regardless of these
flags — it identifies *which principal* made the call (and a role-session name can
contain a username or email). This is invocation metadata, not message content, and
cannot be disabled via the data-delivery flags. If caller identity is itself a
concern, that needs to be addressed separately (e.g. via how roles/sessions are
named, or log retention).

## Verification (how we confirmed it)

The setting was validated end-to-end before relying on it:

1. Flipped `textDataDeliveryEnabled` to `false` on all regions.
2. Made test invocations via **both** the CLI (`Converse`) and the **Bedrock console
   playground** (`ConverseStream`), across multiple model families (Nova, Llama).
3. Inspected the resulting CloudWatch records: **no** `inputBodyJson` /
   `outputBodyJson`, while `inputTokenCount` / `outputTokenCount` /
   `cacheReadInputTokenCount` / `cacheWriteInputTokenCount` / `modelId` were all
   present.

Result: confirmed across both invocation paths and multiple models — token data is
preserved, prompt/response text is gone.

## How to inspect / change the setting

```bash
# Inspect (read-only) — confirm text delivery is off
aws bedrock get-model-invocation-logging-configuration \
  --region <region> --profile <profile> \
  --query 'loggingConfig.textDataDeliveryEnabled'        # → false

# Change safely: PUT is a FULL REPLACE, so GET → flip one flag → PUT back
aws bedrock get-model-invocation-logging-configuration \
  --region <region> --profile <profile> \
  --query loggingConfig --output json > current.json
jq '.textDataDeliveryEnabled = false' current.json > new.json
aws bedrock put-model-invocation-logging-configuration \
  --region <region> --profile <profile> \
  --logging-config "file://new.json"
```

> ⚠️ `put-model-invocation-logging-configuration` **replaces the entire config**. Never
> PUT a partial object — always GET the current config, change the one flag, and PUT it
> back, or you'll wipe the log destination and role.

## Historical note

Disabling text delivery is **forward-only** — it stops *new* text from being captured
but does not scrub records already written. After flipping the flag, the existing log
streams (which still contained prompt/response text) were **deleted** so no historical
prompt content remains. New, text-free streams are created automatically on the next
invocation.

## Related pages

- **[Bedrock Invocation Logging](Bedrock-Invocation-Logging)** — how usage data is collected & parsed.
- **[Pricing & Billed Cost](Pricing-and-Billed-Cost)** — estimated vs billed cost.
- **[Ask Agent](Ask-Agent)** — the natural-language agent built on this data.
