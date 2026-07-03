Welcome to the aws-bedrock-monitor wiki!

## Pages

- [Backend `app.py`](Backend-App-Py) — the router/orchestrator: routing, caching plumbing, and how it glues the modules together
- [Ask Agent](Ask-Agent) — how the natural-language chat is built (async jobs + Converse + tool-use + Guardrail)
- [Bedrock Guardrails](Bedrock-Guardrails)
- [Amplify Hosting](Amplify-Hosting)
- [QA Hardening Findings](QA-Hardening-Findings)
- [Frontend Architecture](Frontend-Architecture) — React for backend people (learning notes)
- [Bedrock Invocation Logging](Bedrock-Invocation-Logging) — how usage data is collected & parsed (incl. per-user attribution)
- [Usage Caching & Warmup](Usage-Caching-and-Warmup) — S3 shared cache, stale fallback & EventBridge warmup that keep `/usage` fast
- [Logging Data Delivery & Privacy](Logging-Data-Delivery-and-Privacy) — the 4 delivery flags; why we don't capture user prompts
- [Pricing & Billed Cost](Pricing-and-Billed-Cost) — live Price List API (estimated) + Cost Explorer (billed)
