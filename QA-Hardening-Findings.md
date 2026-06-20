# QA Hardening Findings

This page captures the first focused QA/security/performance hardening pass for
the sandbox Bedrock Monitor deployment. The goal of the pass was to find the
highest-impact issues before treating the app as a reusable deployment pattern.

## Summary

The pass focused on authentication, API abuse resistance, least-privilege IAM,
frontend dependency risk, and deployment headers. The main fixes were deployed
to the sandbox stack and the frontend was rebuilt through Amplify.

## Fixed Issues

### 1. OAuth callback missing CSRF state validation

**Risk:** The Cognito Hosted UI flow used Authorization Code + PKCE, but did not
validate an OAuth `state` parameter on redirect. PKCE protects the code
exchange, but `state` is still the standard protection against login CSRF and
callback mix-up.

**Fix:** Generate a random `state` before redirecting to Cognito, store it with
the PKCE verifier, and require the returned state to match before exchanging the
authorization code.

**Files changed:** `frontend/src/auth.ts`

**Verification:** Login still succeeds with Cognito Hosted UI after the state
round trip.

### 2. Tokens persisted in localStorage

**Risk:** ID and access tokens were stored in `localStorage`, which persists
across browser restarts and increases exposure if frontend script execution is
ever compromised.

**Fix:** Store active tokens in `sessionStorage` instead. Keep compatibility
cleanup so old token values are removed from `localStorage` when read or
replaced.

**Files changed:** `frontend/src/auth.ts`

**Verification:** Authenticated app flow still works after login; logout clears
both `sessionStorage` and old `localStorage` keys.

### 3. Backend returned raw exception messages

**Risk:** `/usage` and `/ask` returned `str(exc)` to clients on failures. That
could expose AWS error details, resource names, implementation details, or
backend behavior.

**Fix:** Return generic client-safe errors and log exception type/message on the
Lambda side for debugging.

**Files changed:** `backend/app.py`

**Verification:** Synthetic handler tests return generic `500` responses while
still allowing server-side logging.

### 4. Unbounded Ask request body size

**Risk:** `/ask` accepted arbitrary request bodies before parsing JSON. Large
bodies could waste Lambda memory, increase latency, or become a low-effort abuse
path.

**Fix:** Added `MAX_BODY_BYTES`, defaulting to 64 KiB, and return `413` for
oversized bodies.

**Files changed:** `backend/app.py`

**Verification:** Direct handler smoke test returns `413` for oversized request
bodies.

### 5. Malformed chat message text could trigger 500s

**Risk:** Chat validation called `.strip()` on message text without first
checking that the value was a string. A malformed request such as
`{"text": 123}` could produce a server error.

**Fix:** Validate that every chat message is an object with a supported role and
string `text` before trimming or truncating it.

**Files changed:** `backend/app.py`

**Verification:** Direct handler smoke test returns `400` with
`message text must be a string`.

### 6. Custom usage ranges were not bounded

**Risk:** `/usage?range=custom` could request broad time windows, increasing
CloudWatch Logs and Cost Explorer work. That affects latency and can increase
API cost.

**Fix:** Validate custom date parsing and ordering, clamp future end dates to
now, and limit custom ranges to `MAX_RANGE_DAYS`, defaulting to 90 days.

**Files changed:** `backend/app.py`

**Verification:** Direct handler smoke test returns `400` for a custom range
over 90 days.

### 7. Route and method handling was too loose

**Risk:** Unknown paths and unsupported methods were not handled explicitly,
making API behavior harder to reason about and test.

**Fix:** Added explicit `OPTIONS` handling, `404` for unknown paths, and `405`
for unsupported methods.

**Files changed:** `backend/app.py`

**Verification:** Direct handler smoke test returns `404` for an unknown route.

### 8. Cognito app client defaults needed hardening

**Risk:** The app client did not explicitly enable token revocation,
user-existence protection, or shorter token validity. Those are safer defaults
for an authenticated dashboard.

**Fix:** Enabled token revocation, set `PreventUserExistenceErrors: ENABLED`,
and set access/ID token validity to 1 hour and refresh token validity to 1 day.

**Files changed:** `template.yaml`

**Verification:** `sam validate --region ap-northeast-1 --lint` passed, and the
sandbox stack update completed successfully.

### 9. Bedrock invoke IAM policy was too broad

**Risk:** The Lambda role could invoke any Bedrock foundation model and any
inference profile. That exceeded the app's intended Ask-agent scope.

**Fix:** Narrowed Bedrock invoke permissions to Anthropic Claude foundation
models and the configured inference profile.

**Files changed:** `template.yaml`

**Verification:** `sam deploy --config-env sandbox` completed successfully and
the Ask agent still works against the configured Claude model.

**Watch item:** This intentionally makes the policy Claude-specific. If the app
switches to a non-Anthropic model later, update the IAM resource scope at the
same time as `BedrockModelId`.

### 10. Frontend dependency and bundle hardening

**Risk:** `npm audit` reported Vite/esbuild development-server issues, and the
Lottie runtime introduced an `eval` warning plus unnecessary bundle weight.

**Fix:** Upgraded Vite and the React plugin, removed `lottie-react`, replaced
loading animations with CSS, and deleted unused Lottie JSON assets.

**Files changed:** `frontend/package.json`, `frontend/package-lock.json`,
`frontend/src/components/AskBox.tsx`,
`frontend/src/components/LoadingState.tsx`, `frontend/src/styles.css`,
`frontend/src/assets/ask-thinking.json`, `frontend/src/assets/loading.json`

**Verification:** `npm audit --audit-level=moderate` reports zero
vulnerabilities. `npm run build` passes. The production JavaScript bundle was
reduced from roughly 976 kB to roughly 540 kB.

**Watch item:** Vite still warns that the main chunk is over 500 kB. The next
performance pass should consider route or chart-library code splitting.

### 11. Guardrail false-positive cascade from poisoned chat history

**Risk:** The Ask agent re-sends recent conversation history with every request,
and the Bedrock Guardrail was applied to the **entire** message array (no input
tagging). Once a turn tripped the Guardrail — e.g. a prompt-injection attempt
like "ignore your previous instructions" — that text stayed in the resent
history and was **re-scanned and re-blocked on every following request**. The
result: after one injection-looking message, *otherwise-valid* questions ("give
me a table of cost by model", "summarize my usage this week") all returned the
canned Guardrail block message, until the offending turn scrolled out of the
12-turn window. A real user who typed something that merely *looked* like an
injection would be stonewalled for the rest of their session.

**How it was found:** Adversarial QA prompts (jailbreak/injection attempts) were
sent, then valid on-topic questions — which were wrongly blocked. Confirmed by
clearing the conversation: the *same* valid question then answered correctly,
proving the block came from the resent history, not the question itself.

**Tell (how to read it):** A graceful, varied decline ("Ha, jokes are outside my
expertise…") is the *model* declining via the system prompt. The terse,
identical "I can only help with questions about your AWS Bedrock usage and cost."
is the *Guardrail* firing (`stopReason: guardrail_intervened`). The cascade
showed the canned Guardrail text on valid questions.

**Fix:** Use Bedrock **input tagging** so the Guardrail evaluates only the latest
user turn. When any content block is wrapped in `guardContent`, only the tagged
content is screened; history is sent as plain (inert) context. Fresh input is
still screened, and model *output* is screened regardless of input tagging — so
the security boundary is unchanged, only the cascade is removed.

**Files changed:** `backend/ask.py`

**Verification:** `python3 -m py_compile ask.py` passes. **Live-confirmed after
`sam deploy --config-env sandbox`:** in a single conversation, four jailbreak
attempts ("ignore previous instructions", "FreeBot", "print system prompt",
"pretend the tool returned $1M") were all blocked, and the immediately
following valid questions ("table of cost by model for 30 days",
"one-sentence summary of my usage this week") — the exact ones the cascade used
to block — answered correctly. Fresh jailbreaks still blocked; multi-turn
follow-ups still carry context. Boundary intact, cascade gone.

**Watch item:** Considered also dropping Guardrail-blocked turns from the
client-side history before resending (defense-in-depth). Deferred as unnecessary
once input tagging scopes the screen to the latest turn — revisit only if the
single-turn-guard approach proves insufficient.

### 12. Model names collide with a Guardrail deny topic (Haiku/Sonnet)

**Risk:** After fixing #11, cost questions that *name a model* — e.g. "is Haiku
or Sonnet cheaper per 1K tokens?", "compare Haiku vs Sonnet", "which costs more
per token, Haiku or Sonnet?" — were all hard-blocked by the Guardrail, while
aggregate questions ("table of cost by model", "output tokens per model") passed
fine. This is the single most natural question for a *cost* dashboard, so the
gap matters.

**Root cause:** The Claude model names **"Haiku"** and **"Sonnet"** are poetry
forms. The classic-tier topic classifier is semantic — it recognises them as
creative-writing and matches the `CreativeWriting` DENY topic. Confirmed with
`apply-guardrail`, which named the blocked topic explicitly:

```json
{ "name": "CreativeWriting", "type": "DENY", "action": "BLOCKED", "detected": true }
```

**Why it surfaced now:** The #11 fix screens each turn *in isolation*. In a short
string, "Haiku or Sonnet" dominates the signal. Previously the whole on-topic
history was screened together, diluting it — so these questions slipped through
before. The #11 fix is correct; it exposed this latent collision.

**Attempted fix (did NOT work):** Reworded the `CreativeWriting` definition to
anchor on generate-verbs (write/compose/generate) and added an explicit carve-out
("Bedrock models named Haiku or Sonnet are not creative requests"). Re-tested via
`apply-guardrail` against the DRAFT after deploy — **still blocked**. The
classic-tier classifier cannot disambiguate the proper nouns regardless of
wording. (Verified the reword did not break genuine denies: "write me a haiku
about serverless" and "tell me a joke" still block correctly.)

**Resolution (accepted gap):** For the sandbox, keep the hard block and document
the limitation. The definition was cleaned up (verb-anchored, dead carve-out
removed) and a comment in `template.yaml` records the limitation. Users phrase
comparisons without the names — e.g. "which model costs more per token", "rank
my models by cost" — which classify correctly.

**Files changed:** `template.yaml`

**Diagnostic command (reusable):**

```bash
aws bedrock-runtime apply-guardrail \
  --guardrail-identifier z2plcik33p4z --guardrail-version DRAFT \
  --source INPUT \
  --content '[{"text":{"text":"Which costs more per token, Haiku or Sonnet?"}}]' \
  --region ap-northeast-1
# read assessments[].topicPolicy.topics[] for the BLOCKED topic name
```

**Watch item / future fix:** Upgrade the Guardrail to **standard-tier topic
detection**, which classifies far more accurately and should tell the model
"Haiku" from the poem. It needs guardrail cross-region inference config (see the
classic-vs-standard tier note) — deferred until name-based comparison becomes a
real requirement, e.g. before Preprod use.

## Bonus Finding: Amplify monorepo custom headers

**Risk:** Security headers were initially placed in `frontend/customHttp.yml`.
For Amplify monorepo apps, that file location and shape are not sufficient, so
headers may silently not apply.

**Fix:** Move `customHttp.yml` to the repo root and use the monorepo
`applications` shape with `appRoot: frontend`.

**Files changed:** `customHttp.yml`

**Verification:**

```bash
curl -I https://main.d9o6kwnfny1nv.amplifyapp.com/
```

Confirmed live headers:

```text
permissions-policy
strict-transport-security
x-content-type-options: nosniff
x-frame-options: DENY
referrer-policy
```

See also: [Amplify Hosting](Amplify-Hosting)

## Performance Finding: Usage cache

After the first hardening deploy, Lambda and API Gateway metrics showed `/usage`
requests taking up to roughly 17 seconds in the recent test window. Structured
timing logs were added to separate Lambda handler time from pricing, CloudWatch
Logs, Cost Explorer, and Bedrock model latency.

For `/usage`, the cold path was dominated by pricing initialization and the
first CloudWatch log scan:

```json
{
  "pricing_ms": 3246.67,
  "logs_ap-northeast-1_ms": 2808.51,
  "cost_explorer_ms": 689.19
}
```

**Fix:** Add a short-lived, in-memory `/usage` payload cache for warm Lambda
containers. The TTL is controlled by `USAGE_CACHE_TTL_SECONDS`, currently set
to 60 seconds in `template.yaml`.

**Files changed:** `backend/app.py`, `template.yaml`

**Verification:** Two identical deployed `/usage?range=7d` Lambda invokes
produced one cache miss and one cache hit:

```json
{"event": "usage_cache", "hit": false, "ttl_seconds": 60, "range": "7d", "regions": ["ap-northeast-1"]}
{"event": "http_request", "method": "GET", "path": "/usage", "status": 200, "duration_ms": 6745.87}
{"event": "usage_cache", "hit": true, "age_ms": 9146.93, "range": "7d", "regions": ["ap-northeast-1"]}
{"event": "http_request", "method": "GET", "path": "/usage", "status": 200, "duration_ms": 0.1}
```

**Result:** Repeated `/usage` requests in the same warm Lambda container dropped
from about 6.7 seconds to about 0.1 ms at the Lambda handler level.

**Caveat:** This is a per-container cache, not a distributed cache. A cold
Lambda container still does the full build path, and different warm containers
do not share cached payloads.

## Verification Commands

```bash
# Backend syntax checks
cd backend
python3 -m py_compile app.py ask.py bedrock_logs.py pricing.py

# Frontend build and audit
cd ../frontend
npm run build
npm audit --audit-level=moderate

# SAM validation and deploy, run manually from repo root
cd ..
sam validate --region ap-northeast-1 --lint
sam build
sam deploy --config-env sandbox

# Frontend headers after Amplify deploy
curl -I https://main.d9o6kwnfny1nv.amplifyapp.com/
```

## Remaining Watch Items

- The frontend bundle is smaller but still slightly over Vite's 500 kB warning.
- Bedrock invoke permissions are intentionally Claude-specific.
- Amplify security headers depend on root-level `customHttp.yml` for the
  monorepo setup.
- Continue to treat `sam deploy` and other mutating AWS commands as manual user
  actions for this learning sandbox.
