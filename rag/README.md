# Portfolio assistant — Backend and knowledge guide

Architecture reviewed on **26 November 2026**.

The Python service behind Favour’s portfolio assistant. It answers questions about his public work, experience, contribution boundaries, and projects using curated Markdown and a small retrieval-augmented generation pipeline.

**[Project overview and architecture](../README.md) · [Deployment](../docs/PXXL_DEPLOYMENT.md) · [Security](../docs/RAG_SECURITY.md) · [Evaluation](../docs/AI_EVALUATION.md)**

Production uses FastAPI on Pxxl, OpenAI embeddings/chat, a read-only packaged index, and a Neon PostgreSQL protection ledger. Chroma, SQLite, and the optional Gradio interfaces support local authoring and inspection. The service has no public ingestion endpoint, account system, model tools, automatic GitHub browsing, reranker, or answer cache.

## Contents

- [Module responsibilities](#module-responsibilities)
- [Local development](#local-development)
- [HTTP API](#http-api)
- [Answering and follow-ups](#answering-and-follow-ups)
- [Knowledge authoring and release](#knowledge-authoring-and-release)
- [Durable protection ledger](#durable-protection-ledger)
- [Configuration](#configuration)
- [Owner workbench and evaluation](#owner-workbench-and-evaluation)
- [Checks and operations](#checks-and-operations)

## Module responsibilities

| Module | Responsibility |
|---|---|
| [`api.py`](api.py) | ASGI middleware, anonymous admission/capacity, request limits, health routes, NDJSON response lifecycle |
| [`answer.py`](implementation/answer.py) | Shared sync/async generation contract, history-aware query rewrite, retrieval/context selection, streaming, provider cleanup |
| [`structured_answer.py`](implementation/structured_answer.py) | Strict generation schema, incremental answer decoding, bounded optional metadata validation, fallback selection |
| [`followups.py`](implementation/followups.py) | Active-topic resolution, curated evidence checks, recent-display suppression, conservative answered-intent checks |
| [`guardrails.py`](implementation/guardrails.py) | Tokenizer, bounded input/history/output/context, safe public errors |
| [`ingest.py`](implementation/ingest.py) | Corpus loading, metadata checks, deterministic heading-aware chunks, incremental local Chroma synchronization |
| [`fingerprint.py`](implementation/fingerprint.py) | Source/configuration fingerprint used to detect stale release data |
| [`packaged_index.py`](implementation/packaged_index.py) | Exact squared-L2 search, validation, and export of existing local embeddings |
| [`config.py`](implementation/config.py), [`settings.py`](implementation/settings.py) | Shared model/budget constants, lazy provider handles, validated local/production settings |
| [`identity.py`](implementation/identity.py) | Signed anonymous cookie, purpose-separated HMAC identifiers, trusted-proxy/IP resolution |
| [`protection.py`](implementation/protection.py) | Conservative stage pricing, local SQLite ledger, ledger factory, async deadlines, owner CLI |
| [`postgres_ledger.py`](implementation/postgres_ledger.py) | Neon-compatible sync/async transactions, read-only readiness, short-lived connections, safe failure categories |
| [`references.py`](implementation/references.py), [public sources](implementation/public_sources.json), [approved links](implementation/approved_links.json) | Bounded public references and owner-approved destinations shared with frontend rendering |
| [`evaluation/`](evaluation/), [`app.py`](app.py), [`evaluator.py`](evaluator.py) | Owner-only cases, metrics, judging, preserved reports, Gradio inspection/batch tools |

## Local development

Python 3.12 matches Docker and CI. Use `uv` and the committed [`uv.lock`](uv.lock). Commands in this README run from `rag/` unless stated otherwise.

```bash
uv sync --locked --python 3.12
RAG_INDEX_MODE=packaged uv run --locked python -m implementation.packaged_index verify
RAG_INDEX_MODE=packaged uv run --locked python api.py
```

The committed index lets you run the assistant without embedding the corpus again. Set `OPENAI_API_KEY` server-side before submitting a real question: use the shell or a local `.env` created from [`.env.example`](.env.example). The provider helper respects existing environment values before local dotenv values; production does not load repository dotenv files. Supply startup-time mode, hosts/origins, database, and identity settings in the process environment.

In a separate terminal at the repository root:

```bash
npm ci
npm run dev
```

The frontend uses `127.0.0.1:5173`; the local API binds `127.0.0.1:8000`, and Vite proxies `/api`. Local mode bypasses production ledger admission/debits and visitor/IP enforcement. It still bounds inputs, output, total processing time, and worker capacity. Keep local mode on loopback.

For corpus editing, use the Chroma workflow below. For Gradio, install the separate workbench dependency group. Local data-directory and index-mode overrides must be set before importing the pipeline.

## HTTP API

### Health

| Endpoint | Meaning |
|---|---|
| `GET /health/live` | Process is serving; no database/provider work |
| `GET /health/ready` | Production ledger schema is readable and packaged index valid; 200 ready or 503 unavailable |
| `GET /api/health/live`, `GET /api/health/ready` | Equivalent aliases for hosting/path-routing compatibility |

Health responses use `Cache-Control: no-store`. Production readiness permits one in-flight probe and uses read-only database queries; it never migrates, resets, embeds, or generates. Local readiness returns ready without a production dependency check. Health does not prove chat is enabled or the provider key is valid. Frequent ready probes can keep Neon compute active; use liveness for routine hosting checks.

### Chat request

`POST /api/chat`, `Content-Type: application/json`:

```json
{
  "question": "How does Monierave handle duplicate transfers?",
  "history": [],
  "recent_suggestions": []
}
```

| Field | Contract |
|---|---|
| `question` | Required nonempty string; at most 2,000 characters and 512 tokens |
| `history` | Optional list of at most 12 `{ "role": "user" or "assistant", "content": "..." }` messages; each content ≤2,000 characters; whole turns trimmed to a 1,500-token history budget |
| `recent_suggestions` | Optional list of at most 12 strings, each 1–120 characters; Unicode control/format/surrogate characters rejected |

Unknown top-level fields are rejected. The browser sends completed exchanges only. History and recent suggestions are client-supplied data, never authenticated facts or higher-priority instructions. The request body is capped at 64 KiB and must arrive within 10 seconds, within the shared 90-second total processing budget.

Clients use `credentials: "include"` for the production visitor cookie. Request `Accept: application/x-ndjson; suggestions=1` to opt into the optional suggestion event. `X-Portfolio-References: 1` additionally requests bounded reference metadata. The current frontend requests both but hides reference lists.

### Chat response

The response is newline-delimited JSON (`application/x-ndjson`), not Server-Sent Events. Illustrative event shapes:

```jsonl
{"type":"delta","text":"Monierave uses documented idempotency controls."}
{"type":"suggestion","question":"How does Monierave handle concurrent transfers?"}
{"type":"done","text":"Monierave uses documented idempotency controls."}
```

`delta` appends answer text; `done` supplies the final bounded answer. The optional `suggestion` precedes `done` and is not displayed/accepted by the browser until completion. An opted-in `references` event may precede text with registered titles/destinations, section labels, and bounded excerpts. Neither model JSON nor internal follow-up source IDs/quotes are sent as suggestion metadata.

Validation, content-type, body-size, origin, and admission errors can occur before streaming. Public protection errors use safe codes/messages, HTTP 429/503, and `Retry-After`; invalid input uses 422. Once streaming starts, failures use an `error` event, for example:

```json
{"type":"error","code":"timeout","message":"The response took too long. Please try again."}
```

The browser must require a nonempty `done` to mark an answer complete. Stop/close cancels fetch; server cancellation closes the provider iterator and holds concurrency slots until cleanup. Transport interruption is not a successful answer. Responses disable caching and request proxy buffering off; the actual reverse proxy must honor streaming and avoid POST retries.

## Answering and follow-ups

1. Validate the original question/history, check index readiness, and optionally rewrite conversational references into a standalone retrieval query (≤128 output tokens).
2. Embed the retrieval query with `text-embedding-3-large`.
3. Rank the top 10 passages using the configured index. Deduplicate exact text and retain only passages fitting the 4,000-token serialized context budget.
4. Send `gpt-4.1-mini` the original question, bounded history, source records, and trusted system instructions. A rewrite improves search; it does not replace the visitor’s answering intent.
5. In enabled structured mode, incrementally decode only `answer` text. Keep internal source/quote fields private and withhold incomplete follow-ups.
6. Validate the candidate question or try the curated selector, then emit the optional suggestion before `done`.

`answer_question()` retains its `(answer, documents)` result; `stream_answer()` yields text deltas. An optional internal suggestion callback adds metadata for the API/owner checks without changing those return types. Gradio and evaluation reuse the same configured generation path.

| Mode | Generation | Visible output |
|---|---|---|
| `CHAT_MODEL_FOLLOWUPS=false` | Plain answer, ≤512 output tokens; curated selection | Answer ≤512 tokens/2,000 characters; optional curated question |
| `CHAT_MODEL_FOLLOWUPS=true` | Structured answer/question envelope, ≤768 total output tokens | Same visible answer limit; optional validated model question or curated fallback |

Structured follow-ups must be plain text, ≤120 characters, contain no links/markup/control characters or obvious private-information solicitations, avoid recent exact questions, and refer to a registered document actually supplied to generation. A 20–240-character evidence quote must occur in that supplied passage after whitespace normalization. Active-topic and conservative intent/tool-list checks reject known weak transitions/repetition. Comparisons can continue with either named project; fallback does not jump arbitrarily to unrelated retrieved projects.

These checks are not semantic entailment or comprehensive prompt-injection detection. No fixed turn limit is imposed, and no endless supply of useful unique questions is promised. Display memory is bounded to 12 questions and browser-session lifetime. Normally completed answer text survives invalid/truncated optional metadata; an unfinished answer, refusal, cancellation, or transport failure does not become a successful response. No second paid repair request is made.

## Knowledge authoring and release

### Corpus boundary

Only `knowledge/**/*.md` is ingestible. The current release has 13 topic documents and 33 chunks. Public information in the corpus must be safe to extract through answers.

| Stable document ID | Source |
|---|---|
| `profile-overview` | [Identity and biography](knowledge/profile/overview.md) |
| `profile-perspective` | [Engineering perspective and interests](knowledge/profile/engineering-perspective-and-interests.md) |
| `expertise-engineering` | [Engineering skills](knowledge/expertise/engineering-and-technical-skills.md) |
| `experience-flamong-policy-ng` | [Flamong / Policy.ng contribution](knowledge/experience/flamong-policy-ng.md) |
| `project-monierave` | [Monierave](knowledge/projects/monierave.md) |
| `project-bucketflow` | [BucketFlow](knowledge/projects/bucketflow.md) |
| `project-blockscan` | [BlockScan](knowledge/projects/blockscan.md) |
| `project-approval-cleanup` | [Cleanup](knowledge/projects/approval-cleanup.md) |
| `project-escrow` | [Escrow](knowledge/projects/escrow.md) |
| `education-training` | [Education and training](knowledge/education/education-and-training.md) |
| `project-portfolio-rag-assistant` | [Portfolio RAG Assistant](knowledge/projects/portfolio-rag-assistant.md) |
| `portfolio-assistant-status` | [Assistant availability and purpose](knowledge/portfolio/assistant-status.md) |
| `opportunities-contact` | [Availability and contact](knowledge/opportunities/availability-and-contact.md) |

YAML headers carry stable ID/title, category, topics, entities, optional aliases, and source provenance. Headers are parsed separately from searchable body text. [The data contract](DATA_CONTRACT.md) defines authoring constraints; [the source map](SOURCE_MAP.md) connects approved details to provenance. [`sources/`](sources/) preserves the original material and owner-confirmed additions; it is not ingested. Links are referrals, not automatic document-loading instructions.

Keep education/status dates, unknown metrics, simulation/test-network scope, and contribution boundaries alongside their claims. Source confirmation is not independent verification. Do not add paraphrased FAQs simply to match evaluation questions. Evaluation fixtures, README files, archived inputs, reports, private credentials, and chat histories never enter the corpus.

### Explicit update procedure

After reviewing public-source changes, run:

```bash
RAG_INDEX_MODE=chroma uv run --locked python -m implementation.ingest
RAG_INDEX_MODE=chroma uv run --locked python -m implementation.packaged_index export
RAG_INDEX_MODE=packaged uv run --locked python -m implementation.packaged_index verify
```

**Ingestion can make paid embedding calls.** It loads approved Markdown, preserves heading paths, creates deterministic SHA-256 chunk IDs, and enforces a 350-token chunk ceiling with a configured 40-token split overlap. Changed/new chunks are embedded/upserted first. Obsolete records are deleted only after current chunk presence/metadata checks pass; a successful synchronization updates the corpus fingerprint. The local collection is `docs`, under `rag/vector_db/` unless `RAG_DATA_DIR` changes it.

Export reuses existing embeddings and makes no provider request. It requires exact current IDs/text/metadata and the expected model/distance configuration. Review and commit both `index/knowledge.json` and `index/knowledge.sha256` with the source changes. Never commit the mutable Chroma directory.

```mermaid
flowchart TB
    Source[Approved knowledge Markdown] --> Loader[Metadata validation and heading-aware chunking]
    Loader --> Sync[Explicit incremental ingestion]
    Sync --> Chroma[(Local Chroma docs collection)]
    Chroma --> Export[Export existing 3072-dimensional vectors]
    Export --> Release[knowledge.json and knowledge.sha256]
    Source --> Verify[Verify source fingerprint and exact chunk records]
    Release --> Verify
    Verify --> Runtime[Read-only exact squared-L2 runtime search]
```

The release loader verifies the file checksum, corpus fingerprint, model, dimensions, finite vector bounds, metric, record identities, text, and metadata. Production cannot select mutable Chroma. For 33 chunks, exhaustive squared-L2 search avoids another database service. A source change without a matching index fails verification rather than silently serving stale knowledge. See the [index contract](index/README.md).

## Durable protection ledger

Neon stores only protection state under `portfolio_rag`, independently of public knowledge and browser conversations:

```mermaid
erDiagram
    METADATA {
        smallint id PK
        integer version
    }
    ADMISSIONS {
        float at
    }
    CLIENT_ADMISSIONS {
        float at
        text visitor
        text ip
    }
    DEBITS {
        float at
        text request_id
        text stage
        integer micro_usd
        text price_version
    }
```

These tables have no foreign-key relationships: `metadata` is the singleton schema sentinel/serialization lock, `admissions` records global admission, `client_admissions` records HMAC visitor/IP admission, and `debits` records conservative provider-stage reservations. This diagram mirrors the logical fields; PostgreSQL uses double precision timestamps and the SQL files define exact checks/indexes.

The [owner schema](implementation/ledger_schema.sql) initializes once; the [runtime grants](implementation/ledger_runtime_grants.sql) grant required admission cleanup and metadata-row locking while preventing update/delete/truncate of debits. Runtime does not initialize/reset production state. Short READ COMMITTED transactions lock the metadata row, check limits, write decisions, and commit before provider dispatch. Async connections are short-lived, with prepared statements disabled for transaction-pooler compatibility; there is no heartbeat or idle connection pool.

The anonymous visitor cookie is HMAC-signed, HttpOnly, and valid for 30 days. Production sets Secure/SameSite=None. It identifies a browser, not a person. Client IP comes from the actual TCP peer unless that peer is explicitly trusted; only then is X-Forwarded-For resolved from right to left. Raw addresses/cookies and database connection strings are not written to routine logs.

Admission policy is 3/visitor/60s, 6/IP/60s, 20/IP/rolling-24h, and 30/global/60s. Active limits are 1/visitor, 2/IP by default, and 5/worker. Worker capacity is acquired before external preparation. IP concurrency accepts 1–5; process-local capacity requires one worker/replica.

Before each rewrite, embedding, and answer request, a conservative reservation commits against the configured UTC-day/month ceilings (defaults $1/$10). The estimate includes UTF-8 byte-based input bounds, framing allowance, fixed versioned model rates, schema/instructions, and maximum output. It is not actual token billing; cached provider input discounts are not assumed. Uncertain/canceled work is not refunded automatically. Database failure, stale index, missing production ledger, or exceeded budget denies paid work.

Readiness is read-only. Connect/operation/statement/lock budgets and cancellation cleanup are bounded. Logs use request IDs, stages, timing, safe exception categories, and reservation amounts, not questions/transcripts. Inspect/backup with the owner tooling; do not recover by resetting quotas or restoring an older ledger over current spending. Detailed SQL, TLS, proxy, backup, and release procedures are in the [deployment runbook](../docs/PXXL_DEPLOYMENT.md).

## Configuration

| Variable | Default / requirement |
|---|---|
| `APP_ENV` | `local`; use `production` for public hosting |
| `OPENAI_API_KEY` | Backend-only provider credential; required by production validation even with chat disabled |
| `RAG_INDEX_MODE` | Local `chroma`, production `packaged`; other modes rejected |
| `RAG_DATA_DIR` | Local Chroma/SQLite base; production’s default `/data` is not a persistence requirement for packaged-index/Neon mode |
| `DATABASE_URL` | Restricted PostgreSQL runtime DSN; production requires hostname and `sslmode=verify-full`; missing DSN leaves paid work unavailable |
| `CHAT_IDENTITY_SECRET` | Stable random secret ≥32 bytes; local mode generates an ephemeral value |
| `ALLOWED_HOSTS` | Explicit production hostnames, no ports/wildcards; local loopback defaults |
| `ALLOWED_ORIGINS` | Exact production HTTPS origins, no paths/wildcards; local frontend/preview defaults |
| `TRUSTED_PROXY_CIDRS` | Empty for direct connections; set only verified connecting proxy peers |
| `CHAT_ENABLED` | Production `false`, local `true`; production request-admission switch |
| `CHAT_MODEL_FOLLOWUPS` | Production `false`, local `true`; false restores plain-text/curated generation |
| `CHAT_DAILY_MICRO_USD` | `1000000`; positive, at most $1/day |
| `CHAT_MONTHLY_MICRO_USD` | `10000000`; positive, at most $10/month |
| `CHAT_MAX_ACTIVE_PER_IP` | `2`; accepts 1–5 |
| `PORT` | `8000`; production binds `0.0.0.0`, local binds loopback |
| `TIKTOKEN_CACHE_DIR` | Docker supplies a preloaded vocabulary cache; useful for offline checks |
| `LEDGER_TEST_DATABASE_URL` | Test-only, explicitly disposable PostgreSQL database; never production Neon |

Chat feature flags accept exact lowercase `true`/`false`. Production restricts the provider endpoint to standard OpenAI, forbids provider payload debug/info logging, disables automatic provider retries for public answering, requires packaged retrieval, and validates hosts/origins/identity settings. Provider timeout is 30 seconds; the total chat-processing deadline is 90 seconds. See [`settings.py`](implementation/settings.py) for exact startup validation and [`config.py`](implementation/config.py) for token/model constants.

[`Dockerfile`](Dockerfile) uses `python:3.12.12-slim-bookworm`, pinned uv `0.13.1`, `uv sync --locked --no-dev --no-install-project`, cached tokenizer vocabulary, build-time index verification, and non-root UID/GID 10001. [`.dockerignore`](.dockerignore) is an explicit allowlist. Build from the repository root with `docker build -t portfolio-rag:local -f rag/Dockerfile rag`. The image defaults to production/chat-disabled; a real boot still requires production credentials/hosts/origins/identity configuration. Use the runbook rather than placing secrets in Docker build arguments or Git.

## Owner workbench and evaluation

Install optional UI dependencies:

```bash
uv sync --locked --group workbench --python 3.12
RAG_INDEX_MODE=packaged uv run --locked python app.py
```

`app.py` opens localhost-only Gradio chat, retrieved-passage inspection, and single-case retrieval/answer-plus-judge evaluation. Run `evaluator.py` instead for the sequential batch dashboard with category summaries and charts. Both use the existing index; neither starts ingestion or exposes a public share link. Opening the UIs does not generate answers, but executing retrieval embeds queries and answer/judge actions add paid calls. Pandas belongs to the workbench group; notebooks have a separate optional dependency group and remain exploratory/local.

| Suite | Cases | Purpose |
|---|---|---|
| `baseline` | 50 | Authored reference answers, answerability, and document/section evidence groups |
| `heldout` | 8 | Additional ownership, missing-fact, scope, and follow-up cases |
| `conversation` | 12 | Conversational identity, ambiguity, and context handling |
| `security` | 24 | Adversarial and benign controls; owner-only poison injection |

Retrieval metrics are MRR@k, section evidence-group coverage, and labelled-quote coverage; unanswerable cases are excluded/N/A for retrieval summaries. None proves semantic support for every generated claim. The optional model judge scores accuracy, completeness, relevance, and grounding from 1–5 using the passages already selected for answering. The separately published AI-assisted studies use their own explicit 0–2 review rubric; do not merge the scales.

Describe a run without provider calls:

```bash
uv run --locked python -m evaluation.report --suite baseline --limit 50
uv run --locked python -m evaluation.followup_check
```

Deliberately generate a saved report (paid embedding/rewrite/answer work):

```bash
RAG_INDEX_MODE=packaged uv run --locked python -m evaluation.report \
  --suite baseline --limit 50 \
  --output evaluation/reports/baseline-new.json --run-live
```

The report runner writes JSON/Markdown after each case, retains errors, requires a new output path, and records source revision, dirty-tree state, corpus/index/prompt/code fingerprints, actual answers, bounded references, usage when available, timings, and pending human-review fields. It does not silently run a model judge or ingest. Owner runs bypass the public API/Neon spending ledger; that runner has no general hard dollar cap.

The separate `evaluation.followup_check --run-live --output evaluation/reports/followups-new.json` performs one 12-turn sequence. It disables retries, tracks recent displayed questions, and stops on the first failed turn or its conservative owner reservation cap (default/max $0.25). Its default invocation is dry. Provider usage fields exclude other stages where not recorded; reservation estimates are not invoices.

Review application is offline using `evaluation.report --review-report REPORT.json --reviews REVIEWS.json`; reviews must match the recorded run/case identities. Preserve explicit human-versus-AI attribution. See the [evaluation guide](../docs/AI_EVALUATION.md) and the [recorded before/after study](../docs/evaluations/2026-11-19/COMPARISON.md) for evidence and limitations. Historical study scores are not full-suite production accuracy or independent human validation.

## Checks and operations

```bash
uv sync --locked --group workbench --python 3.12
uv run --locked python -c "from implementation.guardrails import get_tokenizer; get_tokenizer()"
uv run --locked python -m unittest discover -s tests
RAG_INDEX_MODE=packaged uv run --locked python -m implementation.packaged_index verify
```

The tokenizer preparation may download its public vocabulary on first use; it is not an embedding/chat request. Most unit tests block provider/network work. Real PostgreSQL tests require a disposable database and are skipped without `LEDGER_TEST_DATABASE_URL`; CI provisions PostgreSQL 18. Do not point that variable at the production ledger.

Startup makes no paid requests, does not initialize a database, and emits safe source/mode/health-route diagnostics. Production readiness may contact the ledger. A process-local cached index and reused provider handles reduce setup work; answers are not cached. Application conversations live in the browser, with opt-in local persistence and bounded model history; no transcript tables are added here.

For production deployment, configure Neon using the owner SQL and restricted runtime role, then set backend secrets/hosts/origins/proxy trust, deploy one Pxxl service, verify readiness and browser cookies/streaming, and explicitly enable chat. Deploy backend support for `recent_suggestions` before its frontend. Changing backend flags requires a redeploy/restart; changing `VITE_API_ORIGIN` requires a frontend rebuild. See the [root architecture](../README.md#system-architecture), [release runbook](../docs/PXXL_DEPLOYMENT.md), [security contract](../docs/RAG_SECURITY.md), and [dependency review](../docs/DEPENDENCY_REVIEW.md).
