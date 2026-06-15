# The "Ask" Agent — How the Natural-Language Chat Is Built

The dashboard has an **Ask** box: you type a question in plain English ("Which model
cost the most this month?") and get an answer grounded in your real Bedrock usage
numbers. This page documents how that feature is set up, configured, and deployed —
end to end, from the React box to the Bedrock Converse call.

It is **not** a generic chatbot. It can only talk about *this account's* Bedrock
usage and cost, and it never makes numbers up.

---

## The big idea: three layers, three jobs

The whole design rests on separating *steering* from *enforcement*. Each layer does
one job, and they fail safe if any one of them is bypassed:

| Layer | What it does | Where it lives |
|-------|--------------|----------------|
| **Tool set** (`get_usage`) | Bounds what **data** the agent can reach — a single read-only usage tool. It physically cannot query anything else. | `backend/ask.py` |
| **System prompt** | **Steers** the model toward usage/cost answers and tells it to always cite real figures, never invent them. | `backend/ask.py` |
| **Bedrock Guardrail** | **Enforces** the boundary — blocks off-topic or abusive prompts before/after the model, regardless of what the prompt says. | `template.yaml` |

Why three? Because a system prompt alone is *advice* the model can be talked out of
(prompt injection). The Guardrail is the hard wall. The tool set means that even if
both were bypassed, there is simply no data path to anything except usage numbers.

See **[Bedrock Guardrails](Bedrock-Guardrails)** for a deep dive on the enforcement layer.

---

## Request flow (end to end)

```
Browser (AskBox.tsx)
  │  user types a question; React keeps the whole thread in state
  ▼
api.ts  askChat()
  │  POST /ask  { "messages": [ {role,text}, ... ] }
  │  Authorization: Bearer <Cognito JWT>
  ▼
API Gateway (HTTP API + Cognito JWT authorizer)
  ▼
Lambda  app.py  handler()
  │  _validate_chat()  → clean, alternating user/assistant history
  ▼
ask.py  ask_chat(history)
  │  build Converse messages; tag ONLY the latest user turn for the Guardrail
  ▼
bedrock.converse()  (loops up to MAX_TURNS)
  │  model asks for get_usage  →  ask.py calls app.get_usage_payload()
  │  real numbers go back to the model  →  model writes the answer
  ▼
{ "answer": "..." }  →  back up the chain to the chat thread
```

**Key property: the Lambda is stateless.** It keeps no conversation memory. The
*browser* carries the conversation and re-sends the recent turns with every request.
This is why you can scale to zero and why "Clear conversation" is purely client-side.

---

## The backend agent — `backend/ask.py`

This one file is the whole agent. The important pieces:

### Model & limits (env-driven)

```python
MODEL_ID    = os.environ.get("BEDROCK_MODEL_ID", "jp.anthropic.claude-haiku-4-5-20251001-v1:0")
MAX_TURNS   = int(os.environ.get("ASK_MAX_TURNS", "5"))   # tool-call loop budget
MAX_TOKENS  = int(os.environ.get("ASK_MAX_TOKENS", "1600"))
```

- **Haiku by default** — cheap and more than enough for "summarize my usage." Swap
  the model per deploy via the `BedrockModelId` stack parameter (note the regional
  inference-profile prefix: `jp.` for Tokyo, `apac.`/`global.` elsewhere).
- `temperature` is pinned low (`0.2`) — this is a data-reporting agent, not a creative one.

### The system prompt (steering)

A single block of text (`SYSTEM_PROMPT`) that tells the model:
- Answer **only** about this account's Bedrock usage, tokens, models, regions,
  cache usage, and cost.
- **Always call `get_usage`** to fetch real figures — never invent numbers.
- Politely decline and redirect anything off-topic.
- Only recent turns are visible; if the user references something older, ask them to restate it.

### The tool (data boundary)

A single tool, `get_usage`, with a tight input schema — the model may only ask for a
`range` of `today | 7d | 30d | 90d`:

```python
TOOLS = [{ "toolSpec": {
    "name": "get_usage",
    "description": "Get Bedrock usage and cost for a time range, broken down by model and region…",
    "inputSchema": { "json": { "type": "object",
        "properties": { "range": { "type": "string", "enum": ["today","7d","30d","90d"] } },
        "required": ["range"] } },
}}]
```

When the model calls it, `_run_tool()` invokes **the dashboard's own
`get_usage_payload()`** (lazy-imported from `app.py` to avoid a circular import).
That means the Ask agent and the dashboard tiles read from the *exact same* code
path — answers can never drift from what the charts show.

### The Converse loop

`ask_chat()` runs up to `MAX_TURNS` iterations:

1. Call `bedrock.converse(...)`.
2. If `stopReason == "tool_use"` → run the requested tool, append the JSON result,
   loop again.
3. If `stopReason == "guardrail_intervened"` → return the Guardrail's safe message.
4. Otherwise → return the model's text answer.
5. If the loop exhausts `MAX_TURNS` → return a "try a more specific question" fallback.

### The Guardrail-tagging subtlety (important)

Bedrock screens *every* content block by default. But we re-send recent history on
each request, so a past turn that tripped the Guardrail (e.g. a prompt-injection
attempt) would be **re-scanned and re-blocked on every later request** — stonewalling
otherwise-valid questions until that turn scrolls out of the window.

The fix: **input tagging.** We wrap only the newest user turn in `guardContent`:

```python
block = ({"guardContent": {"text": {"text": turn["text"]}}}   # screened
         if guard_this_turn
         else {"text": turn["text"]})                          # inert context
```

When any block is tagged, Bedrock screens *only* the tagged content on input. Past
turns become inert context. (Model **output** is still screened regardless.) See
QA-Hardening-Findings for the bug this fixed.

### Observability

`_log_json()` emits compact structured CloudWatch logs (`ask_converse_timing`,
`ask_tool_timing`) — **without** logging prompt or answer text. You get timings and
stop reasons for debugging, not user content.

---

## The HTTP route — `backend/app.py`

- **Route:** `POST /ask` (alongside `GET /usage`), declared in `template.yaml`.
- **Validation:** `_validate_chat()` is the security boundary for input. It:
  - accepts `{"messages": [...]}` (multi-turn) or legacy `{"question": "..."}`,
  - requires roles to be `user`/`assistant` and to **alternate**,
  - requires the thread to **end with a user** message,
  - truncates over-long turns (`MAX_TURN_CHARS`) and caps the number of turns (`MAX_CHAT_TURNS`).
- `bedrock-runtime` is **lazy-imported** only on `/ask`, so `/usage` requests don't
  pay the import cost.

---

## The infrastructure — `template.yaml` (AWS SAM)

Everything the agent needs is provisioned in the stack:

- **`BedrockModelId` parameter** — chooses the model/inference profile per deploy.
- **Lambda env vars** wire it together: `BEDROCK_MODEL_ID`, `ASK_MAX_TOKENS`,
  `GUARDRAIL_ID`, `GUARDRAIL_VERSION`.
- **IAM (least privilege)** — two scoped statements:
  - `AskAgentInvoke` → `bedrock:InvokeModel*` on the specific inference profile ARN.
  - `AskAgentGuardrail` → `bedrock:ApplyGuardrail` on the Guardrail ARN only.
- **`UsageGuardrail`** (`AWS::Bedrock::Guardrail`) — four narrow DENY topics
  (CreativeWriting, GeneralKnowledge, CodingHelp, PersonalAdvice) plus content
  filters (`PROMPT_ATTACK` HIGH on input, `MISCONDUCT` MEDIUM). Full details and
  the gotchas live in **[Bedrock Guardrails](Bedrock-Guardrails)**.
- **`UsageGuardrailVersion`** — bump its `Description` whenever you change the
  Guardrail rules, or the Lambda keeps pointing at the old version (it's
  replacement-triggered).

---

## The frontend — `frontend/src/components/AskBox.tsx`

A deliberately small chat surface:

- Holds the whole conversation in `thread` (React state). On submit it appends the
  user turn, calls `askChat(nextThread.slice(-SENT_TURNS))` (last 12 turns), and
  appends the assistant reply.
- Shows starter **suggestion chips** when empty, a **thinking** indicator (which
  escalates its wording after 4s of waiting), and a **Clear conversation** button
  (client-side only — there's no server state to clear).
- `askChat()` in `api.ts` does `POST /ask` with the Cognito bearer token and reads
  back `data.answer`.
- **Demo mode:** when no backend is configured, `askChat()` returns a canned message
  instead of calling the API — so the static demo build still renders the box.

---

## Configuration cheat-sheet

| Setting | Default | Where | Notes |
|---------|---------|-------|-------|
| Model | `jp.anthropic.claude-haiku-4-5-20251001-v1:0` | `BedrockModelId` param → `BEDROCK_MODEL_ID` | Mind the region prefix (`jp.`/`apac.`/`global.`) |
| Max tool-loop turns | `5` | `ASK_MAX_TURNS` env | Caps Converse iterations |
| Max output tokens | `1600` | `ASK_MAX_TOKENS` env | Per answer |
| Temperature | `0.2` | hardcoded in `ask.py` | Low on purpose |
| Turns sent from browser | `12` | `SENT_TURNS` (UI) / `MAX_HISTORY_TURNS` (backend) | Bounds token cost |
| Guardrail | 4 deny topics + content filters | `template.yaml` | See [Bedrock Guardrails](Bedrock-Guardrails) |

---

## Try it locally (read-only)

```bash
# Single question against live Bedrock in Tokyo:
cd backend && python ask.py "summarize my usage this week" ap-northeast-1
```

Each call incurs a small Bedrock token cost. The CLI path uses `ask()`, which is
just `ask_chat()` with a one-message history.

---

## Code map — where each piece lives

The Ask feature is almost entirely in **one file**: `backend/ask.py`. The HTTP route
that calls it lives in `backend/app.py`. Precise breakdown:

### `backend/ask.py` — the whole agent

| What | Location | Purpose |
|------|----------|---------|
| Model + limits config | `ask.py:19-25` | `MODEL_ID` (Haiku default), `MAX_TURNS`, `MAX_TOKENS`, `GUARDRAIL_ID`/`VERSION` — all env-driven |
| System prompt | `ask.py:29-40` | `SYSTEM_PROMPT` — steers the model to usage/cost topics, "always use the tool, never invent numbers" |
| Tool definition | `ask.py:42-66` | `TOOLS` — the single `get_usage` tool with its input schema (`range` enum) |
| Tool executor | `ask.py:76-90` | `_run_tool()` — calls the dashboard's own `get_usage_payload()` so answers use real numbers |
| Converse call builder | `ask.py:93-107` | `_converse_kwargs()` — assembles model + system + tools + Guardrail config |
| Main loop | `ask.py:120-186` | `ask_chat()` — builds messages, tags the latest turn for the Guardrail, runs the `bedrock.converse()` tool-use loop |
| CLI / single-question entry | `ask.py:115-117` | `ask()` — wraps `ask_chat()` for one-shot use |

### `backend/app.py` — the route that invokes it

| What | Location | Purpose |
|------|----------|---------|
| Input validation | `app.py:332-371` | `_validate_chat()` — cleans the `{messages:[...]}` thread (roles alternate, ends with user, length caps) |
| The `POST /ask` handler | `app.py:394-415` | Validates, lazy-imports `ask`, calls `ask.ask_chat(history, region=...)`, returns `{answer}` |

> Line numbers are a snapshot and may drift as the code changes — use the function
> and constant names as the durable anchors.

## Related pages

- **[Bedrock Guardrails](Bedrock-Guardrails)** — the enforcement layer in detail (and the gotchas).
- **[Bedrock Invocation Logging](Bedrock-Invocation-Logging)** — where the usage numbers come from.
- **[Pricing & Billed Cost](Pricing-and-Billed-Cost)** — how estimated vs billed cost is computed.
- **[Frontend Architecture](Frontend-Architecture)** — how the React app is structured.
