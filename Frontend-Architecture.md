# Frontend Architecture — React for Backend People (Learning Notes)

> **These are personal learning notes, not project spec.** I'm a DevOps/infra
> person learning full-stack, so this page explains the frontend in terms I
> already understand (handlers, services, config) rather than frontend jargon.
> The concepts up top are evergreen; the file list near the bottom is a dated
> snapshot and *will* drift — trust the code, not this page, for the current
> structure.

## The one-line summary

The README calls the frontend a **"React + Vite + Recharts SPA."** Decoded:

| Term | What it actually is | Backend analogy |
|------|---------------------|-----------------|
| **React** | UI library — you write components (functions that return HTML-like markup) and React re-renders them when data changes | Like a templating engine, but reactive — it re-runs when state changes |
| **Vite** | Build tool + local dev server. Compiles `.tsx` → plain JS, serves with hot-reload | A compiler + `python -m http.server` rolled into one |
| **Recharts** | Charting library for React — draws the usage-over-time graph | matplotlib, but for the browser |
| **SPA** | Single-Page Application — one HTML page loads once, JS swaps content in place, no full page reloads | Like a long-running process vs. CGI re-spawning per request |

The whole frontend ships as **three runtime dependencies** (`react`, `react-dom`,
`recharts`). That leanness is deliberate — matches the "no unnecessary libraries"
rule. Everything else (`vite`, `typescript`, type packages) is *dev*-only: used to
build, never shipped to the browser.

## What actually reaches the browser

This tripped me up coming from backend: **the browser never sees `.tsx` or
TypeScript.** `npm run build` runs Vite, which compiles everything down into a
`dist/` folder of plain HTML + JS + CSS. *That* static bundle is what Amplify
hosts. So the source layout below is a build-time concern — at runtime it's just
static files behind a CDN.

```
.tsx / .ts / .css   --(vite build)-->   dist/   --(Amplify Hosting)-->   browser
   (source)                          (static bundle)
```

## The layers (this is the part worth understanding)

The frontend has the same shape as a backend app — entry point, handlers,
services, config — just with different names.

### Entry + shell
- **`main.tsx`** — the bootstrap. Mounts React onto the `<div id="root">` in
  `index.html`. Runs once. This is the frontend's `if __name__ == "__main__"`.
- **`App.tsx`** — the top-level component / page shell. Decides "logged in? show
  dashboard : show login" and lays out all the pieces.

### Components (the visual building blocks)
Each is a reusable UI function, one per file:

- **`Kpi`** — the big number tiles up top (total cost, token counts).
- **`UsageChart`** — the Recharts time-series graph.
- **`Tables`** — per-region and per-model breakdown tables.
- **`AskBox`** — the natural-language "Ask" input + multi-turn conversation thread.
- **`ProfileMenu`** — the account menu (sign out, etc.).
- **`LoadingState`** — the Lottie loading animation shown while data fetches.

### Logic / plumbing (no UI — just functions)
- **`api.ts`** — calls the backend (`GET /usage`, `POST /ask`). The HTTP client.
- **`auth.ts`** — Cognito login/logout + token handling. Talks to Cognito
  **directly from the browser** (this is why bot-protection has to be Cognito-side,
  not a server-verified CAPTCHA — there's no server in the login path).
- **`profile.ts`** — reads the logged-in user's info from the Cognito token.
- **`config.ts`** — reads build-time env config (API URL, Cognito IDs) that Vite
  injects via `import.meta.env`.
- **`format.ts`** — pure helpers: format numbers, currency, dates for display.

### Styling + types
- **`theme.css`** — design tokens (Gatekeeper brand colors/spacing as CSS variables).
- **`styles.css`** — the actual component styling, using those tokens.
- **`vite-env.d.ts`** — auto-generated TypeScript declarations for Vite env vars.
  Never edited by hand.

### Rule of thumb
`.tsx` = things you can see · `.ts` = logic behind them · `.css` = how they look.

## The flow when someone opens the app

```
index.html  →  main.tsx  →  App.tsx
                              ├─ auth.ts        (logged in?)
                              ├─ api.ts         (fetch /usage from the Lambda)
                              └─ renders components:
                                   Kpi · UsageChart · Tables · AskBox · ProfileMenu
                                   (all styled by theme.css + styles.css)
```

## Demo mode (handy for QA)

When no backend is configured, the frontend reads `public/demo.json` instead of
calling the API. That's why `npm run dev` shows data with zero AWS wiring — useful
for poking at the UI without a deployed stack.

---

### Snapshot of `frontend/src/` — as of 2026-06-13
*(This list rots when files are added/renamed. Run `find frontend/src -type f`
for the live version.)*

```
src/App.tsx                       src/main.tsx
src/api.ts                        src/profile.ts
src/auth.ts                       src/config.ts
src/format.ts                     src/styles.css
src/theme.css                     src/vite-env.d.ts
src/components/AskBox.tsx         src/components/Kpi.tsx
src/components/LoadingState.tsx   src/components/ProfileMenu.tsx
src/components/Tables.tsx         src/components/UsageChart.tsx
```
