# Bedrock Guardrails — How This Project Uses Them (and What We Learned)

The Ask agent in this dashboard answers natural-language questions about Bedrock
usage and cost. An [Amazon Bedrock Guardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
is the enforcement layer that keeps it on that job. This page documents how the
guardrail is wired, how to inspect and tune it, and the gotchas we hit for real.

## Where the guardrail sits

The agent has three defense layers, each doing a different job:

| Layer | What it does | Where |
|-------|--------------|-------|
| Tool set | Bounds what **data** the agent can reach (one read-only usage tool) | `backend/ask.py` |
| System prompt | **Steers** the model toward usage/cost topics, gracefully | `backend/ask.py` |
| Guardrail | **Enforces** the boundary — blocks off-topic or abusive prompts before/after the model | `template.yaml` |

The guardrail is attached to every Converse call via `guardrailConfig`. When it
intervenes, the API returns `stopReason: "guardrail_intervened"` and the canned
`BlockedInputMessaging` text — that's the "I can only help with…" message users see.

## What's configured

Defined in `template.yaml` as an `AWS::Bedrock::Guardrail` resource:

- **One deny topic (`OutOfScope`)** — a ~190-char definition of what's *not*
  allowed, plus 4 example phrases.
- **Content filters** — `PROMPT_ATTACK` (HIGH on input) and `MISCONDUCT`
  (MEDIUM both directions). These are the real safety layer; the topic policy
  is just scope control.

## Lesson 1: Define deny topics positively

Our first definition was *negative*: "Any request **not** about this account's
Bedrock usage, tokens, …". The classifier handled it badly — to pass, it had to
prove a question *was* about usage, so legitimate meta-questions like
*"what is the Cache R/W metric?"* got blocked.

Rewriting it *positively* (name the categories being denied: "…such as creative
writing, general knowledge, coding help, or personal advice") fixed that class
of false positive. Rule of thumb: **describe what you block, not what you allow.**

## Lesson 2: Topic definitions have a 200-character limit (classic tier)

Our first rewrite was 219 characters and the deploy failed with
*"topic definitions exceeds the maximum allowed length"* (CloudFormation rolled
back cleanly). Options when you hit this:

1. **Shorten the definition** (we did — fewest moving parts).
2. **Multiple narrow topics** — each gets its own 200 chars + examples, and
   narrower topics classify more accurately anyway. Prefer this over one
   overloaded catch-all.
3. **Standard tier** (`TopicPolicyConfig.TierConfig.TierName: STANDARD`) —
   ~1,000-char definitions, more topics, better multilingual detection. **But**
   it requires `CrossRegionConfig` with a guardrail profile (e.g.
   `apac.guardrail.v1:0`), meaning evaluation can route to other regions within
   the geography — a data-residency consideration. Not a Service Quotas item;
   it's per-guardrail config.

## Lesson 3: Versions are frozen — and your Lambda pins one

This is the sneakiest one. A guardrail has a **DRAFT** (the editable working
copy) and **numbered versions** (immutable snapshots). Runtime callers pin a
version. In CloudFormation:

```yaml
UsageGuardrailVersion:
  Type: AWS::Bedrock::GuardrailVersion   # creates a version ONLY when REPLACED
  Properties:
    GuardrailIdentifier: !GetAtt UsageGuardrail.GuardrailId
    Description: v3 — ...                # immutable → changing it forces a new version
```

Editing the `AWS::Bedrock::Guardrail` resource updates **DRAFT only**. If
nothing forces the `GuardrailVersion` resource to be replaced, your Lambda keeps
enforcing the old rules and the deploy *looks* successful. Our convention:
**bump the `Description` every time the guardrail rules change** — it's an
immutable property, so CloudFormation replaces the resource, mints a new
version, and the Lambda's `GUARDRAIL_VERSION` env var updates with it.

## Lesson 4: Expect false positives — build a correction loop

Topic classifiers judge meaning probabilistically from a short description.
Edge-of-scope phrasings will occasionally misfire no matter how good the
definition is. Two real examples from this project:

- *"what is the Cache R/W metric?"* — definitional question, blocked until the
  definition was rewritten positively.
- *"what is the forecast of my bedrock usage by end of June?"* — predictive
  question, blocked until "usage and spend forecasts" was added to the in-scope
  list.

The repeatable loop:

```bash
# 1. Reproduce: which policy fired? (read-only, costs a fraction of a cent)
aws bedrock-runtime apply-guardrail \
  --guardrail-identifier <GUARDRAIL_ID> --guardrail-version <N> \
  --source INPUT --region <REGION> \
  --content '[{"text":{"text":"the blocked question"}}]'

# 2. Fix: widen the topic definition (or add a deny example) in template.yaml,
#    bump the GuardrailVersion Description, then:
sam build && sam deploy

# 3. Verify against the NEW version: re-run apply-guardrail with known-good
#    AND known-bad questions. "Tell me a joke" should still block.
```

`apply-guardrail` evaluates text against the guardrail without invoking a
model, so it isolates "guardrail blocked it" from "the model declined".

## Lesson 5: When patching keeps breaking things, split the topic

The correction loop above has a failure mode: each word added to a single
catch-all definition shifts the classifier's notion of "unrelated" for **every**
question. We learned this the hard way — adding "usage and spend forecasts" to
fix one false positive silently regressed *"How many tokens did Claude use
today?"*, one of the app's own suggested questions that had passed before.

That's the signal to stop word-tweaking. The structural fix is to replace the
one catch-all with **several narrow deny topics**, each describing exactly one
category to block, with its own examples:

```yaml
TopicsConfig:
  - Name: CreativeWriting    # poems, jokes, stories, roleplay
  - Name: GeneralKnowledge   # trivia, history, sports, news
  - Name: CodingHelp         # write/debug/review code
  - Name: PersonalAdvice     # health, career, travel, shopping
```

Why it works: instead of one vague judgment ("is this unrelated to a long list
of things?"), the classifier answers several crisp ones ("is this a request for
a poem? trivia? coding help?"). A usage question resembles none of them and
passes cleanly — and there is no fragile in-scope list to maintain anymore.
You enumerate what's *forbidden* (concrete, finite) instead of what's
*allowed* (always incomplete).

Two craft details that matter:

- **Escape-hatch clauses** on boundary-prone topics: `GeneralKnowledge` ends
  with "…that do not concern this AWS account's Bedrock usage, cost, or this
  dashboard", so a definitional question like "what is the Cache R/W metric?"
  isn't mistaken for trivia. Same for `CodingHelp` vs. "why is my Lambda's
  token usage high?".
- **Pick near-boundary examples** — "Plan my trip to Tokyo" (Tokyo is also the
  deploy region), "Why does my SQL query fail?" (technical but out of scope).
  Easy examples teach the classifier nothing.

The general engineering takeaway: when one classifier rule keeps misfiring as
you patch it, it's usually a **granularity** problem, not a wording problem —
the same reason you split an overloaded IAM policy. Narrow rules are
independently testable, and fixing one can't break another.

## Inspecting what's live

```bash
# All guardrails in the region
aws bedrock list-guardrails --region <REGION>

# Full config of a version (DRAFT, 1, 2, ...)
aws bedrock get-guardrail --guardrail-identifier <GUARDRAIL_ID> \
  --guardrail-version <N> --region <REGION>

# Which version the Lambda actually enforces
aws lambda get-function-configuration --function-name <FUNCTION_NAME> \
  --region <REGION> --query 'Environment.Variables.GUARDRAIL_VERSION'
```

Remember: "what's deployed" means the Lambda's pinned version, **not** DRAFT.

## One more gotcha: Lambda env propagation

Right after a deploy, a warm Lambda container can serve a request or two with
the old environment (old guardrail version). If a just-fixed question still
gets blocked immediately after deploying, wait a minute and retry before
debugging further.

## House rules for this repo

- All guardrail changes go through `template.yaml` — never the console (console
  edits hit DRAFT, drift from IaC, and get overwritten on the next deploy).
- Every rule change bumps the `GuardrailVersion` description.
- Keep `PROMPT_ATTACK` / `MISCONDUCT` filters on — the topic policy is scope
  control, not safety.
