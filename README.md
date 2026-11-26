# Favour — Personal Studio

Architecture reviewed against the checked-in implementation on **26 November 2026**.

An interactive portfolio built as a desktop workspace, with six project case studies and an evidence-grounded AI assistant. Visitors can explore the work directly, open independent windows, or ask about Favour’s experience and contributions.

**[Visit the portfolio](https://www.favourututu.com/) · [Assistant/backend guide](rag/README.md) · [Deployment runbook](docs/PXXL_DEPLOYMENT.md) · [Evaluation evidence](docs/AI_EVALUATION.md)**

This repository contains the portfolio frontend and its Python assistant service. The banking, policy, and blockchain products presented in the desktop are separate projects linked from their cases; their application backends and smart contracts do not run inside this portfolio.

## Contents

- [Product experience](#product-experience)
- [System architecture](#system-architecture)
- [Frontend architecture](#frontend-architecture)
- [Assistant request lifecycle](#assistant-request-lifecycle)
- [Knowledge and retrieval](#knowledge-and-retrieval)
- [State, sessions, and caching](#state-sessions-and-caching)
- [Security and operating limits](#security-and-operating-limits)
- [Run locally](#run-locally)
- [Configuration and deployment](#configuration-and-deployment)
- [Evaluation and verification](#evaluation-and-verification)
- [Repository map](#repository-map)
- [Maintaining the project](#maintaining-the-project)
- [Documentation](#documentation)

## Product experience

The landing screen introduces Favour, offers a direct **Start with BlockScan** action and Contact, and presents six title-only project launchers. The dock opens About, Notes, and the assistant alongside external social destinations.

| Case | Public fragment | Focus |
|---|---|---|
| Monierave | `#monierave` | Go banking simulation; transactions, ledger correctness, sessions, and asynchronous processing |
| Policy.ng | `#policyng` | Favour’s frontend contribution to public and administrative workflows |
| BucketFlow | `#bucketflow` | USDC allocation and wallet interaction on Sepolia |
| BlockScan | `#blockscan` | Sepolia exploration, search, and live-data interface behavior |
| Cleanup | `#cleanup` | Token allowances, scan boundaries, and revocation workflows |
| Escrow | `#escrow` | Repository-only contract payment workflow; no fabricated product screenshot |

Desktop project windows can stack, move, expand, and close. Previous/Next replaces the current case while retaining its window placement; direct project launches can open separate windows. Project fragments support direct links and browser Back/Forward. The reading order is Monierave → Policy.ng → BucketFlow → BlockScan → Cleanup → Escrow, independently of the visitor’s icon arrangement.

Mobile uses full-screen window presentation and a dedicated home layout with bottom dock/settings placement. Settings includes miniature drag/arrow demonstrations, arrangement controls, reset/undo, sound enablement, volume, and sound preview. Interface sound defaults to muted and respects saved preferences. Keyboard focus, Escape dismissal, touch arrangement, and reduced-motion behavior are implemented alongside pointer interactions.

The assistant is discoverable through a once-per-tab-session dock animation and desktop “Assistant” label; discovery never opens chat or makes a model request. Hover project previews, the overhead lamp, and the preloader are not mounted. About’s globe is an explicitly requested enhancement with retry/fallback behavior.

## System architecture

The release separates static presentation, paid model work, public retrieval data, and durable protection state.

```mermaid
flowchart TB
    Visitor[Visitor browser]
    Web[React and Vite frontend on Vercel]
    API[FastAPI service on Pxxl]
    Index[(Packaged public knowledge index)]
    Ledger[(Neon PostgreSQL protection ledger)]
    Provider[OpenAI embeddings and chat]
    Map[Optional external map resources]

    Visitor -->|Loads static app and assets| Web
    Visitor -->|HTTPS POST and NDJSON stream| API
    Visitor -.->|Explicit globe interaction| Map
    API -->|Read-only local retrieval| Index
    API -->|Atomic admission and cost reservations| Ledger
    API -->|Server-side provider requests| Provider
```

| Layer | Implementation | Responsibility |
|---|---|---|
| Interface | React 19, TypeScript, Vite | Desktop shell, cases, settings, accessible controls, and assistant UI |
| UI behavior | Motion, Web Animations API, cuelume | Selected animated icons, window transitions, dock interaction, and optional audio |
| Optional geography | MapLibre GL | Explicitly loaded globe; external tiles/fonts with failure recovery |
| Chat transport | FastAPI, Uvicorn, fetch streams | Validated request contract, cancellation, deadlines, and NDJSON events |
| RAG pipeline | Python, LangChain, OpenAI | Query rewriting, embeddings, evidence selection, answers, and optional follow-ups |
| Production retrieval | Verified JSON release index | Exact squared-L2 search over precomputed public embeddings |
| Durable protection | Psycopg and Neon PostgreSQL | Anonymous visitor/IP admission and conservative spending reservations |
| Owner workbench | Chroma, Gradio, evaluation CLI | Explicit ingestion, single-case inspection, batch scoring, and saved reports |

The production path uses one API process, the index included in its image, and an external ledger. It requires no writable vector database, Redis, background worker, or Pxxl persistent volume. Local authoring retains Chroma and SQLite tooling. Repository configuration describes this architecture; it does not independently establish current host uptime or capacity.

## Frontend architecture

[`App.tsx`](src/App.tsx) composes the home screen, dock, settings, and window layer. Content and state transitions are kept outside presentation components:

| Area | Main files | Design |
|---|---|---|
| Project/profile content | [`src/data/`](src/data/) | Typed project stories, media, contact details, notes, and geography |
| Window state | [`windows.ts`](src/state/windows.ts), [`useWindowManager.ts`](src/hooks/useWindowManager.ts) | Reducer-based stacking, focus, expansion, project replacement, fragment history, and transition cleanup |
| Icon arrangement | [`studioLayout.ts`](src/state/studioLayout.ts), [`useDesktopLayout.ts`](src/hooks/useDesktopLayout.ts) | Validated six-project orders, responsive slots, separate mobile/desktop storage, legacy migration, and draft/save/cancel behavior |
| Window presentation | [`src/components/windows/`](src/components/windows/) | Shared frame, project case, About, and Notes |
| Assistant | [`src/components/assistant/`](src/components/assistant/) | Lazily loaded feature, chat history, stream parser, approved links, and optional follow-up composer |
| Resilience | [`storage.ts`](src/utils/storage.ts), [`ResilientImage.tsx`](src/components/shared/ResilientImage.tsx), [`withDeadline.ts`](src/utils/withDeadline.ts) | Safe storage fallbacks, image fallbacks, and bounded optional module loading |

The assistant module loads on demand and may be prepared on dock interaction; no API call occurs until a question is submitted. Its conversation component survives window closure within the mounted app. The optional globe and icon motion features have separate loading boundaries, so their failure does not prevent reading the portfolio.

Window animation origins belong to the window manager, not URLs or storage. Opening/closing uses approximately 240/180 ms transitions; direct fragment visits fade without a launcher origin. Focus returns to the launcher or another appropriate visible target. Mobile covered content is made inert. There is no account-based routing framework: project navigation uses stable URL fragments.

## Assistant request lifecycle

The browser sends the current question, up to six completed exchanges, and optionally the last 12 displayed follow-up questions. The backend treats all of this, including retrieved passages, as untrusted data.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as FastAPI
    participant L as Neon ledger
    participant O as OpenAI
    participant I as Packaged index

    B->>A: POST /api/chat with bounded input
    A->>A: Check boundary and capacity
    A->>L: Atomic quota admission
    L-->>A: Commit or deny
    A->>A: Validate JSON body
    opt Prior conversation exists
        A->>L: Reserve rewrite spending
        A->>O: Rewrite search query
        O-->>A: Bounded search query
    end
    A->>L: Reserve embedding spending
    A->>O: Embed retrieval query
    O-->>A: Query vector
    A->>I: Top-10 L2 search
    I-->>A: Passages and metadata
    A->>A: Bound and deduplicate context
    A->>L: Reserve answer spending
    A->>O: Generate answer and follow-up
    loop Answer stream
        O-->>A: Provider chunks
        A-->>B: Decoded answer deltas
    end
    A->>A: Validate or select fallback
    A-->>B: Optional suggestion, then done
    A->>A: Close stream and release slots
```

A denied reservation stops the next paid operation. The first question normally needs a query embedding and one answer request; conversation history can add one rewrite request. Model-generated follow-ups share the answer request rather than adding a separate generation call.

`CHAT_MODEL_FOLLOWUPS=true` uses a structured internal envelope containing an answer and an optional question with supporting document identity/quote. Only decoded answer text streams. The question must pass length, text/link/control, repetition, active-topic, registered-source, and supplied-quote checks. Clear already-answered intents are filtered with conservative local heuristics. Invalid metadata falls back to an evidence-backed curated selector; exhausted topics may yield no suggestion. A normally completed answer survives malformed optional metadata without another paid call. Incomplete answers, refusals, transport failures, and cancellation retain error/interruption behavior.

The composer shows the question as an optional placeholder. Tab or the mobile acceptance control inserts it with the caret at the end, without submitting it or selecting all text. Typing, dismissal, clearing, and stale events are handled independently of the model. There is no fixed conversation-turn limit, but neither evidence checks nor display memory guarantee a useful, unique question after every answer.

For endpoint payloads, event examples, and validation details, see the [backend API contract](rag/README.md#http-api).

## Knowledge and retrieval

Only [`rag/knowledge/**/*.md`](rag/knowledge/) is ingested. The current release contains **13 topic documents and 33 chunks**, covering identity, education, experience, engineering skills, projects, availability, and contribution boundaries. Archived sources, evaluation answers, repository documentation, and visitor conversations are outside the corpus.

```mermaid
flowchart TB
    K[Reviewed public Markdown] --> C[Heading-aware token-bounded chunks]
    C --> E[Explicit owner-run embedding and synchronization]
    E --> D[(Local Chroma docs collection)]
    D --> X[Export existing embeddings]
    X --> R[Versioned knowledge JSON and checksum]
    K --> V[Source and artifact verification]
    R --> V
    V --> P[Read-only index inside backend image]
```

- **Chunking:** deterministic IDs; preserved title/section metadata; a 350-token ceiling and configured 40-token overlap for split sections.
- **Embedding:** `text-embedding-3-large`, with 3,072-dimensional vectors in the release artifact.
- **Search:** top 10 exact squared-L2 matches in production, followed by duplicate removal and a 4,000-token serialized context limit. Local Chroma uses the compatible L2 path.
- **Generation:** `gpt-4.1-mini`; the original question remains the answering target even when history is rewritten for retrieval.
- **Release verification:** checksums, corpus fingerprint, model, dimensions, metric, chunk IDs, exact text, and metadata must match. Verification/export uses existing vectors; ingestion and query embedding incur provider work.

The assistant answers from curated public evidence. It does not automatically inspect linked GitHub repositories, browse websites, execute tools, train a model, or perform agentic/graph retrieval. There is no reranker or application-level answer cache. A checksum establishes artifact consistency, not source truth or answer correctness. See the [backend guide](rag/README.md#knowledge-authoring-and-release) for the update procedure and all corpus entries.

## State, sessions, and caching

| State | Location and lifetime |
|---|---|
| Open windows, positions, expansion, active request | React memory; reset on reload |
| Project navigation | Browser fragment/history; no screen coordinates in URLs |
| Icon order | Validated localStorage, separately versioned for desktop/mobile; old keys retained for migration/rollback |
| Arrangement method, sound, volume | localStorage with validation and storage-denial fallbacks |
| Dock discovery | sessionStorage; once per tab session |
| Chat history | React memory by default; opt-in localStorage retains up to 100 completed messages, excluding interrupted/error exchanges |
| Model history | At most 12 completed messages/six exchanges; backend additionally trims whole turns to 1,500 tokens |
| Recent suggestions | Browser memory, last 12 displayed questions; cleared with chat and lost on reload/remount |
| Visitor identity | Signed anonymous cookie, valid for 30 days; not a login or verified person |
| Quotas and conservative spend | Durable Neon ledger; no server-side conversation/session table |
| Provider handles and retrieval index | Bounded process-local reuse; no cached generated answers |

The browser imports only the public source/link registries from `rag/implementation/`; it does not bundle the knowledge corpus, embeddings, provider credentials, or database URL. The application ledger stores HMAC visitor/IP identifiers, timestamps, request IDs, reservation stages, amounts, and pricing version—not transcripts or raw IP addresses. Relevant context is sent to the model provider; application storage choices do not describe provider retention policy.

## Security and operating limits

Production uses exact allowed hosts/origins, JSON-only bounded requests, signed HttpOnly visitor cookies, explicit trusted-proxy handling, server-side credentials, restricted database grants, pre-dispatch cost reservations, and safe diagnostic logging. Cookies are Secure/SameSite=None in production; cross-site browser cookie restrictions and actual proxy boundaries require deployment verification. CORS is not authentication.

| Control | Configured production policy |
|---|---|
| Visitor admission | 3 admitted requests per rolling 60 seconds; 1 active |
| IP admission | 6 per rolling 60 seconds; 20 per rolling 24 hours |
| IP concurrency | 2 by default; configurable from 1–5 |
| Worker admission/capacity | 30 per rolling 60 seconds; 5 active requests |
| Spending | Conservative $1/UTC-day and $10/UTC-month ceilings; configurable downward |
| Input | Question ≤2,000 characters/512 tokens; body ≤64 KiB with a 10-second receive limit |
| Request/provider time | 90-second total processing deadline; 30-second provider timeout; bounded database preparation/cleanup |
| Visible answer | ≤512 tokens and 2,000 characters |
| Structured generation | ≤768 tokens including optional suggestion metadata; instructions/schema/input also reserved |
| Production retries | Automatic provider retries disabled |

Limits are admission policies, not measured server capacity or actual billing totals. Admission may count an invalid request because durable admission precedes body parsing. Reservations remain conservative after interrupted/uncertain provider work; failures do not silently refund uncertain spending or reset quotas. Production without a usable ledger/index fails closed.

Responses render restricted Markdown, without raw HTML or remote image embeds. Only exact owner-approved destinations become clickable, including recognized bare URLs. The public reference registry is separate from claim verification: bounded reference metadata may travel in the stream, but the current UI hides retrieved-reference lists. Internal suggestion evidence never becomes a public event.

The runtime role cannot update/delete/truncate debit records, and short PostgreSQL transactions serialize quota/spend decisions using a singleton metadata-row lock. Provider calls happen outside database locks. Process-local concurrency assumes **one worker/replica**. See [security](docs/RAG_SECURITY.md), [dependency exceptions](docs/DEPENDENCY_REVIEW.md), and [deployment checks](docs/PXXL_DEPLOYMENT.md) for limitations and operator responsibilities.

## Run locally

### Requirements

- Node **22.12+ within Node 22** (`package.json` requires `<23`) and npm.
- Python **3.12** for parity with CI/Docker, and `uv` (CI/Docker pin `0.13.1`).
- An OpenAI API key only when deliberately sending real assistant questions or ingesting new embeddings.
- Docker/PostgreSQL are optional for frontend work; production-like ledger/container checks require them.

### Frontend

```bash
npm ci
npm run dev
```

Open `http://127.0.0.1:5173`. The portfolio can be explored without starting Python. Vite proxies `/api` to `http://127.0.0.1:8000` for local assistant requests; it does not provide the Python service itself.

### Assistant, in a second terminal

```bash
cd rag
uv sync --locked --python 3.12
RAG_INDEX_MODE=packaged uv run --locked python -m implementation.packaged_index verify
RAG_INDEX_MODE=packaged uv run --locked python api.py
```

Before asking a real question, set `OPENAI_API_KEY` in your shell or create `rag/.env` from [`rag/.env.example`](rag/.env.example) and fill it locally. Do not overwrite an existing environment file or commit credentials. The committed packaged index supports this path without re-ingestion or a local Neon database. Its verification may download tokenizer vocabulary on a fresh machine, but makes no embedding/generation call.

Default local mode skips production admission/spending enforcement; it is for development and is not safe to expose as the public deployment. Startup-time settings such as `APP_ENV` and `RAG_INDEX_MODE` should be supplied in the process environment. See [backend setup](rag/README.md#local-development) for Chroma authoring and optional Gradio tools.

## Configuration and deployment

| Setting | Where | Purpose |
|---|---|---|
| `VITE_API_ORIGIN` | Frontend build environment | Public HTTPS backend origin; unset locally to use the Vite proxy |
| `APP_ENV=production` | Backend | Enable production validation and protection |
| `OPENAI_API_KEY` | Backend secret | Provider access; never a `VITE_` variable |
| `DATABASE_URL` | Backend secret | Restricted Neon runtime connection with `sslmode=verify-full` |
| `CHAT_IDENTITY_SECRET` | Backend secret | Stable random signing/HMAC secret of at least 32 bytes |
| `ALLOWED_HOSTS`, `ALLOWED_ORIGINS` | Backend | Explicit hostnames and HTTPS frontend origins |
| `CHAT_ENABLED` | Backend | Whole-assistant switch; production default `false` |
| `CHAT_MODEL_FOLLOWUPS` | Backend | Structured follow-ups; local default `true`, production default `false` |
| `TRUSTED_PROXY_CIDRS` | Backend | Verified connecting proxy peers only |
| `RAG_INDEX_MODE` | Backend | `packaged` required in production; `chroma` is the local default |

The [backend configuration reference](rag/README.md#configuration) includes ports, spending, concurrency, and local data-directory settings.

**Frontend:** Vercel builds the repository root with `npm ci`/`npm run build` and serves `dist/`. [`vercel.json`](vercel.json) supplies the SPA fallback and security headers. `VITE_API_ORIGIN` is public build-time configuration; changing it requires a frontend rebuild.

**Backend:** Pxxl runs [`rag/Dockerfile`](rag/Dockerfile) with build context `rag`, one worker/replica, `python api.py`, and port 8000 (or `PORT`). The image uses Python 3.12, pinned uv, locked runtime dependencies, a cached tokenizer, a verified index, and non-root UID/GID 10001. Workbench/notebook tools, environment files, tests, owner reports, and mutable local databases are excluded from the image.

**Database:** initialize Neon once with the owner-only schema, create a separate runtime login, and apply the [restricted grants](rag/implementation/ledger_runtime_grants.sql). Startup never creates or resets the ledger. Do not fix deployment errors by deleting accounting state.

**Release order:** deploy backend support for the optional `recent_suggestions` field before its frontend; older strict backends reject that field. Verify health/proxy/cookies, then enable `CHAT_ENABLED=true` and, if desired, `CHAT_MODEL_FOLLOWUPS=true`. Backend environment changes require a restart/redeploy. The model-follow-up flag can roll back to plain generation plus curated suggestions without a database migration.

Use `/health/live` for hosting liveness checks. `/health/ready` checks the production ledger and index, returns 503 when unavailable, and makes no paid model calls; frequent readiness polling still opens database connections. `/api/health/live` and `/api/health/ready` are equivalent aliases. Liveness is not proof that paid chat is ready or enabled. Follow the [deployment runbook](docs/PXXL_DEPLOYMENT.md) for the complete operator sequence.

## Evaluation and verification

The project separates implementation regressions, retrieval metrics, generated-answer review, and conversational follow-up checks.

| Evidence/tool | What it establishes |
|---|---|
| Vitest, Python tests, Playwright | Deterministic implementation behavior; model/storage mocks do not establish answer quality |
| PostgreSQL integration tests | Real database transaction/grant/cancellation behavior against a disposable database; separate from hosted Neon verification |
| Retrieval evaluation | MRR@10, section evidence-group coverage, and labelled-quote coverage; these are not semantic entailment scores |
| Optional model judge | Accuracy, completeness, relevance, and grounding on a 1–5 scale; separate paid judging calls |
| Saved evaluation reports | Actual answers, timing, provenance, failures, and explicitly attributed review records |

Available suites include **50 baseline**, **8 held-out-labelled**, **12 conversation**, and **24 security** cases. The recorded 28-response study ran the first 20 baseline cases plus the eight additional cases; it was not a full 50-question benchmark run. Its before/after AI-assisted strict passes changed from **22/28 to 27/28** on the same development cases: all six original failures passed, but one new regression remained. Those reused cases are no longer an untouched holdout. The AI-authored review rubric uses 0–2 dimensions and is distinct from the optional model judge’s 1–5 rubric.

The separate 12-turn live follow-up check completed 12 answers with four model suggestions, seven curated fallbacks, and one absent suggestion. Five recorded weak/failing cases were subsequently corrected and replayed offline; that replay is not another live quality measurement. Published reports identify AI-assisted scoring. No independently documented human benchmark, reviewer agreement, full-suite production accuracy, or measured cost saving is inferred from the repository artifacts.

See the [before/after study](docs/evaluations/2026-11-19/COMPARISON.md), [live follow-up report](docs/evaluations/2026-11-19/model-followups/REPORT.md), [continuity correction](docs/evaluations/2026-11-19/model-followups/CONTINUITY-FIX.md), and [evaluation guide](docs/AI_EVALUATION.md).

### Development checks

From the repository root:

```bash
npm run lint
npm run typecheck
npm test
npm run build
npx playwright install chromium webkit
npm run test:e2e
```

The browser suite uses the production build, desktop Chromium, mobile-touch Chromium, and WebKit. Run `npm run test:map-smoke` separately for the external-service/WebGL check; run Playwright commands sequentially because they share reports. `npm run test:watch` is available for component development.

From `rag`:

```bash
uv sync --locked --group workbench --python 3.12
uv run --locked python -c "from implementation.guardrails import get_tokenizer; get_tokenizer()"
uv run --locked python -m unittest discover -s tests
```

PostgreSQL tests require an explicitly disposable `LEDGER_TEST_DATABASE_URL`; without one, database-dependent cases are skipped. Never point these tests at production Neon. The [CI workflow](.github/workflows/quality.yml) provisions PostgreSQL 18, runs frontend/browser/backend checks, audits dependencies, scans full Git history/current source, builds the non-root image, and runs network-disabled container smoke checks. Dependency exceptions and the two exact historical Gitleaks checksum exceptions are documented in [security](docs/RAG_SECURITY.md) and [dependency review](docs/DEPENDENCY_REVIEW.md).

`npm run measure:performance -- after` records local device-profile measurements against a running port-4173 preview. `npm run capture:social` updates the reviewed share image; inspect it and align `index.html` before release. Neither script proves production Core Web Vitals. Optional globe/motion bundles may still produce build-size warnings.

## Repository map

```text
portfolio/
├── src/
│   ├── App.tsx                  # Desktop composition and lazy assistant boundary
│   ├── components/              # Desktop, dock, windows, assistant, icons, map
│   ├── data/                    # Project/profile/note/location content
│   ├── hooks/                   # Window, arrangement, sound, media-query behavior
│   ├── state/                   # Pure reducers, slot ordering, layout migration
│   ├── styles/                  # Global and portfolio presentation
│   └── utils/                   # Validated storage and resource deadlines
├── public/                     # Reviewed images, SVGs, fonts, social preview
├── rag/
│   ├── api.py                  # Public FastAPI transport
│   ├── implementation/         # Answering, indexing, protection, SQL, registries
│   ├── knowledge/              # Only ingestible public corpus
│   ├── index/                  # Versioned JSON embeddings and checksum
│   ├── sources/                # Archived/confirmed provenance; not ingested
│   ├── evaluation/             # Fixtures, scoring, owner-only report runners
│   ├── tests/                  # Offline and disposable-PostgreSQL regressions
│   ├── app.py                  # Optional Gradio chat/single-case workbench
│   ├── evaluator.py            # Optional Gradio batch dashboard
│   └── Dockerfile              # Backend-only production image
├── tests/                      # Frontend unit, browser, and protocol fixtures
├── scripts/                    # Secret scan, social capture, performance tools
├── docs/                       # Contracts, runbooks, historical evidence
├── .github/workflows/quality.yml
├── index.html                  # Static metadata and share-image references
└── vercel.json                 # Frontend hosting configuration
```

## Maintaining the project

| Change | Files/workflow |
|---|---|
| Project story, media, stack, links | [`projects.ts`](src/data/projects.ts); keep legacy internal keys and public slugs stable |
| Introduction/contact, biography, notes | [`profile.ts`](src/data/profile.ts), [`notes.ts`](src/data/notes.ts), About/Notes window components |
| Assistant facts | Approved changes to [`knowledge/`](rag/knowledge/) and provenance, then explicit ingestion/export/verification; frontend copy alone does not refresh RAG |
| Clickable assistant destinations | [`approved_links.json`](rag/implementation/approved_links.json), [`public_sources.json`](rag/implementation/public_sources.json); changes affect both server metadata and frontend link policy |
| Title, description, social card | [`index.html`](index.html), [`public/og/`](public/og/), [`capture-social-preview.mjs`](scripts/capture-social-preview.mjs) |
| New dependencies | Commit the relevant lockfile; review runtime image inclusion and dependency audit policy |

Production publishes `dist/` and the explicit backend image allowlist, not the whole working tree. [`vite.config.ts`](vite.config.ts) removes obsolete public assets from the build; [`.vercelignore`](.vercelignore) preserves the two imported public registries. Local `.env` files, Chroma/SQLite state, notebook experiments, generated reports, caches, and original design inputs stay excluded. See the [repository policy](docs/REPOSITORY_POLICY.md). Adapted icon attribution is preserved in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

## Documentation

| Guide | Purpose |
|---|---|
| [Backend and assistant README](rag/README.md) | Local setup, modules, API, index release, configuration, workbench |
| [Assistant integration](docs/ASSISTANT.md) | Composer, streaming, link policy, history, follow-up behavior |
| [Security contract](docs/RAG_SECURITY.md) | Threat boundaries, accounting, limits, diagnostics, scan exceptions |
| [Pxxl/Neon deployment](docs/PXXL_DEPLOYMENT.md) | Schema initialization, runtime grants, secrets, TLS, edge/proxy checks, rollout |
| [Evaluation guide](docs/AI_EVALUATION.md) | Suites, metrics, paid-run opt-in, review artifacts, limitations |
| [Historical owner feedback](docs/HUMAN_EVALUATION_RECORD.md) | Recovered qualitative observations, separated from formal scored review |
| [Data model](docs/BACKEND_SCHEMA.md) | Frontend identifiers/storage and backend request/ledger contracts |
| [Knowledge contract](rag/DATA_CONTRACT.md) and [source map](rag/SOURCE_MAP.md) | Metadata, authoring, approved source provenance |
| [Repository policy](docs/REPOSITORY_POLICY.md) | Tracked content versus local and deployment-only inputs |
| [Product context](PRODUCT.md), [PRD](docs/PRD.md), [design](DESIGN.md) | Intent, requirements, visual/interaction system |
| [Technical design](docs/TRD.md), [app flows](docs/APP_FLOW.md) | Supporting architecture and visitor journeys |
| [Delivery records](docs/PORTFOLIO_DELIVERY.md), [studio changes](docs/STUDIO_IMPLEMENTATION.md), [frontend release](docs/FRONTEND_RELEASE.md), [implementation record](docs/IMPLEMENTATION_PLAN.md) | Dated decisions and verification history |

The README describes the checked-in implementation. Dated plans, screenshots, performance captures, and evaluation reports preserve historical states and should be read with their stated scope; they are not claims that every proposed feature is mounted or every deployment check has passed.
