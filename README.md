# BriefReady

**Evidence-verified client project scoping workspace** — ingest unstructured WhatsApp/Slack chats, email threads, `.txt`, `.md`, `.eml`, `.docx`, and selectable `.pdf` specs into a **quote-verified project brief**, **10-decision readiness checklist**, **shareable `/c/[token]` Client Portal with Guided Option Charts**, **`v1 → v2` Scope Revision Diff**, **1-Page Mutual Kickoff Scope Receipt (SHA-256)**, and **quote-grounded engineering milestones** without silently inventing missing facts.

- **Live Web App (Vercel):** [https://codeastra-zeta.vercel.app](https://codeastra-zeta.vercel.app)
- **Backend API (Railway):** [https://codeastra-production.up.railway.app/api/health](https://codeastra-production.up.railway.app/api/health) (`/api/analyze`, `/api/clarify`, `/api/feedback`)
- **Repository:** [https://github.com/PriyamMishra853/BriefReady-](https://github.com/PriyamMishra853/BriefReady-)
- **Lead Architect:** Priyam Mishra ([xyzmishra220@gmail.com](mailto:xyzmishra220@gmail.com))

---

## Run in 2 Minutes (Zero API Keys Required)

BriefReady runs **100% locally in Instant Rules-Only Mode** with zero database or LLM keys required:

1. **Prerequisites:** Install [Node.js 22+](https://nodejs.org/) and `pnpm` (if missing, run `npm install -g pnpm`).
2. **Clone & install:**
   ```bash
   git clone https://github.com/PriyamMishra853/BriefReady-.git
   cd BriefReady-
   pnpm install
   ```
3. **Start locally:**
   ```bash
   pnpm dev
   ```
   Open **[http://localhost:3000](http://localhost:3000)** (Next.js frontend connected to the standalone Node HTTP/SSE backend on `http://localhost:4000`). Multi-doc upload, Surgical X-Ray, Decoy Shield, `/c/[token]` client portal, Starter Blueprints, Step-by-Step Chatbot, Iron Triangle simulator, and GitHub milestone exports all work out of the box with zero API keys or Redis credentials.

To build and run in production mode locally:

```bash
pnpm build && pnpm start
```

### Optional Cloud AI, Redis & Feedback Configuration (`.env.local`)

Copy `.env.example`, `backend/.env.example`, or `frontend/.env.example` into `.env.local` if you want multi-provider AI extraction, persistent 7-day Redis clarification sessions, or direct email delivery for issue reports:

```env
# Optional LLM extraction (omit all keys to run deterministic rules-only offline)
LLM_API_KEY=                    # Auto-infers Google / OpenAI / Anthropic from key prefix
OPENROUTER_API_KEY=             # OpenRouter multi-model pool
GROQ_API_KEY=                   # Fast Groq pool (e.g. openai/gpt-oss-120b, llama-3.1-8b-instant)
# Optional routing overrides:
# LLM_PROVIDER_ORDER=groq,openrouter,google,openai,anthropic
# LLM_PROVIDER=google | LLM_MODEL=gemini-3.5-flash-lite

# Optional Upstash Redis (persistent /c/[token] portals + distributed rate limits; auto-falls back to memory)
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
CLARIFY_TTL_SECONDS=604800      # 7-day default share link TTL

# Optional Issue/Feedback Email Routing (falls back cleanly to verified mailto: URL when unset)
RESEND_API_KEY=
FEEDBACK_TO_EMAIL=xyzmishra220@gmail.com

# Deployment URLs
FRONTEND_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:4000
BACKEND_URL=http://localhost:4000
```

---

## Core Invariant: No Silent Assumptions

- Every extracted requirement is labeled **`Confirmed`**, **`Unclear`**, or **`Missing`**.
- Every **`Confirmed`** or **`Unclear`** item MUST pass deterministic `verifyQuotes()` verbatim substring + offset verification against canonical cleaned source text, pinned to its exact `{ sourceId, sourceName, pageOrSection, speaker, timestamp, localStart, localEnd }` chunk. Any unverified LLM claim is automatically downgraded to **`Missing`**.
- Unresolved brief fields stay visually and structurally locked as **`To be confirmed`** (**Sealed Blueprint Slots**), while subjective wording (`"modern"`, `"quickly"`, `"simple"`, `"ASAP"`) stays isolated in **Needs Clarification**.
- Exported Brief Markdown, plain text, and print/PDF receipts carry:
  `Generated from confirmed statements only. Items marked To be confirmed need client input.`
- Every exported engineering task cites its verified client quote and source provenance (or explicitly reads `Blocked: To be confirmed`).

---

## System Architecture & Pipeline (`Pre-LLM Classifier → Quote Gate → Portal`)

BriefReady uses a split deployment architecture: **`frontend/`** (Next.js 16 + React 19 on Vercel) and **`backend/`** (standalone zero-Next `node:http` + SSE server on Railway), backed optionally by **`@upstash/redis`** for 7-day `/c/[token]` sessions and sliding-window rate limiting.

```mermaid
flowchart LR
  UI["Browser Intake (Next.js 16)<br/>5 files / 24k chars / PII mask"] --> API["Railway node:http + SSE<br/>20 req/min/IP Limiter"]
  API --> CH["1. Source Chunks & Decoy Shield<br/>UTF-16 index-exact mask + headers"]
  CH --> CLS["2. Deterministic Pre-LLM Classifier<br/>trivial-vague | standard | complex-adversarial"]
  CLS --> LLM["3. Adaptive Model Routing + Prompts<br/>Groq / OpenRouter / Gemini / OpenAI / Claude<br/>(or 100% offline Rules Fallback)"]
  LLM --> GATE["4. verifyQuotes() & Override Ledger<br/>Exact offset pin + supersededBy + Retry"]
  GATE --> GAP["5. Feasibility Matrix + Option Charts<br/>v1 -> v2 Diff + Milestones + Scope Receipt"]
  GAP <--> REDIS["/c/[token] Client Portal<br/>Upstash Redis 7d TTL / Memory + 4s Sync"]
```

---

## Key Capabilities & Engineering Highlights

1. **Multi-Doc & Multi-Turn Thread Provenance (`source-chunks.ts`, `document-import.ts`):**
   - Browser-local ingestion for up to **5 files** (`.pdf` page-by-page via `unpdf`, `.docx` section-by-section via `fflate`, `.eml`, `.md`, `.txt`; `24,000` chars / `30` chunks max) + WhatsApp/Slack/email turn parsing (`speaker` + `timestamp`), client-side email/phone PII redaction, clickable citation badges, and a **Chronological Override Ledger** resolving newer scalar updates cleanly via `supersededBy`.
2. **Pre-LLM Request Classifier, Complexity-Aware Routing & Adaptive Tuning (`backend/llm/classifier.ts`, `provider.ts`, `prompt.ts`, `extract.ts`, `orchestrator.ts`):**
   - Deterministically classifies requests into `trivial-vague` (`fast` tier, `900` tokens, `8s`), `standard` (`balanced` tier, `1800` tokens, `15s`), or `complex-adversarial` (`reasoning` tier, `2800` tokens, `15s`) across `LLM_API_KEY`, `OPENROUTER_API_KEY`, and `GROQ_API_KEY`.
   - Strips explicit negative exclusions (`"no mobile app"`) before detecting `domainProfile` (`marketing-site`, `saas-webapp`, `ecommerce`, `mobile-app`, `booking-service`, `general`), injects signal-conditional rules + compact few-shot calibration, locks `temperature: 0` / `topP: 1`, and performs up to **1 paraphrase-repair retry** on `complex-adversarial` downgrades (`>= 3`).
3. **UTF-16 Index-Preserving Decoy Shield & Surgical X-Ray (`decoy-mask.ts`, `highlight.ts`, `annotated-request-pane.tsx`):**
   - Length-exact `text.split('')` shadow masking neutralizes fenced/inline code, HTML/XML/JSON/YAML/SQL snippets, multi-line comments, email `>` quoted reply chains, `fake quote` injections, and chat header timestamps without shifting offsets — dropping `06-prompt-injection` offline extraction from `2/10` to **`0/10`** and rendering inline **`[MASKED DECOY]`** and click-to-jump **`Superseded`** X-Ray annotations.
4. **Quantitative Multi-Currency Feasibility Matrix & 3-Mode Iron Triangle (`gap-checker.ts`, `iron-triangle.ts`, `expectation-mirror.tsx`):**
   - Evaluates 5 cross-slot `Scope × Budget × Timeline × Content Ownership` rules across USD, EUR, GBP, and INR (`50K`, `Lakhs`, `L`, `Cr`), pairs with a Slot-Level **Expectation Mirror** (Assumption Exposure % + backend decoy telemetry), and lets users simulate **`Lean v1 MVP`**, **`Balanced Build`**, and **`Phased Roadmap`** trade-offs interactively.
5. **Shareable `/c/[token]` Client Portal, Guided Option Charts, Blueprints & Chatbot (`clarify.ts`, `option-charts.ts`, `scoping-templates.ts`, `guided-scoping-assistant.tsx`):**
   - **59 clickable Option Chart presets** (`5–6` per decision slot across all 10 `KeyDecisionId` decisions + style choices), **8 Starter Blueprints** with atomic `v1` scope restrictions, and a **Step-by-Step Guided Chatbot** inside both `/` and the 7-day TTL `/c/[token]` portal (`@upstash/redis` + in-memory fallback, instant `DELETE` revoke, optional Client Name & Sign-Off checkbox, ~4s live polling).
6. **Scope Receipts (SHA-256), `v1 → v2` Diffs, Quote-Grounded Milestones & Issue Listener (`brief-export.ts`, `revision-diff.ts`, `milestone-export.ts`, `feedback.ts`):**
   - Tracks `Missing → Confirmed` scope deltas, outputs a **1-Page Mutual Kickoff Scope Receipt** stamped with a canonical **SHA-256 Scope Integrity Fingerprint**, exports 4-stage tasks in 4 auth-free GitHub formats (Markdown, CSV, pre-filled `issues/new` links, REST JSON), and routes verified bug/UX feedback via `POST /api/feedback`.

---

## Verification & Testing Commands

```bash
pnpm format:check   # Prettier check
pnpm lint           # ESLint (Next.js core-web-vitals + React Hooks + TypeScript)
pnpm typecheck      # Strict tsc --noEmit (backend, frontend, root)
pnpm build          # Production build for backend/ and frontend/
pnpm test:unit      # 13 Vitest suites (95 unit, API, classifier, decoy & benchmark tests)
pnpm test:e2e       # 10 Playwright Chromium E2E specs + @axe-core/playwright WCAG 2.2 AA audits
```

---

## Project Structure

```text
backend/
  api/              analyze.ts, clarify.ts, feedback.ts, health.ts
  clarify/          store.ts (@upstash/redis 7-day TTL + in-memory lock & fallback)
  data/             lexicon.json (71 vague/domain/feasibility rules)
  llm/              classifier.ts, provider.ts (Groq/OpenRouter/Google/OpenAI/Anthropic),
                    prompt.ts, extract.ts, index.ts
  pipeline/
    ingestion/      input-guard.ts, source-chunks.ts, decoy-mask.ts
    verification/   rule-engine.ts, quote-verifier.ts, merge.ts, gap-checker.ts,
                    clarity-score.ts, revision-diff.ts
    generation/     brief-generator.ts, question-generator.ts, option-charts.ts (59 presets)
    constants.ts, orchestrator.ts, index.ts
  rate-limit/       Sliding-window 20 req/min/IP (@upstash/ratelimit + memory fallback)
  schemas/          brief.ts (shared Zod schemas & TS types)
  server.ts         Standalone node:http server (CORS GET/POST/DELETE/OPTIONS, SSE)
frontend/
  app/              /, /c/[token], /icon.svg, and /api/* proxy/fallback routes
  components/       layout/, landing/ (3D hero + 5-node 3D flowchart), workbench/,
                    workspace-tabs/ (Brief, Checklist, Findings, Questions, Chatbot, Milestones, Receipt),
                    portal/ (clarify-portal-client.tsx), ui/
  hooks/            use-analysis-stream.ts, use-clarify-share.ts
  lib/              api/, import/, scoping/, export/, utils/
scripts/            dev.mjs, start.mjs
tests/unit/         13 Vitest suites (95 tests passing)
tests/e2e/          10 Playwright E2E + Axe WCAG 2.2 AA specs passing
docs/               architecture.md, decisions.md, test-log.md
DISCLOSURES.md      Open-source dependencies, contributors & AI tooling disclosures
```

---

## Deploying Backend on Railway & Frontend on Vercel

### 1. Backend (`backend/`) on Railway

1. Connect the repository in Railway with **Root Directory** set to **`backend`** ([backend/railway.json](backend/railway.json)) — or repository root `/` using [railway.json](railway.json).
2. Set `FRONTEND_URL` (allowed CORS origin, e.g. `https://codeastra-zeta.vercel.app`), `UPSTASH_REDIS_REST_URL` & `UPSTASH_REDIS_REST_TOKEN` (optional persistent clarify/rate-limit state), `CLARIFY_TTL_SECONDS=604800`, and optional AI/feedback keys (`LLM_API_KEY`, `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `RESEND_API_KEY`).

### 2. Frontend (`frontend/`) on Vercel

1. Import the repository in Vercel with **Root Directory** set to **`frontend`**.
2. Set `NEXT_PUBLIC_API_URL=https://codeastra-production.up.railway.app` and `BACKEND_URL=https://codeastra-production.up.railway.app`.

---

## Documentation

- [System Architecture & Pipeline Diagram](docs/architecture.md)
- [Engineering & Trade-off Decisions](docs/decisions.md)
- [Evaluation Benchmarks & Test Log](docs/test-log.md)
- [Contributors & Third-Party Disclosures](DISCLOSURES.md)

---

## Maintainer, Contributors & Credits

- **Project Lead & Core Architect:** **Priyam Mishra** ([xyzmishra220@gmail.com](mailto:xyzmishra220@gmail.com)) — Architected the standalone Node HTTP/SSE backend (`backend/`), deterministic `verifyQuotes()` gate, Pre-LLM Request Classifier & multi-provider complexity-aware routing, Redis `/c/[token]` Clarification & Sign-Off Portal, security/concurrency hardening, and end-to-end test infrastructure.
- **Collaborators:**
  - **Ashish Kumar** — Frontend workspace UI, multi-document browser importer UI, `/c/[token]` portal components, and Vercel deployment wiring.
  - **Ayush Jaiswal** — UTF-16 Decoy Shield rules, Guided Option Charts catalog, milestone exports, and shared schema parity.
  - **Ayush Srivastava** — Manual thread/INR evaluation, Playwright E2E & Axe WCAG 2.2 AA audits, and documentation QA.
