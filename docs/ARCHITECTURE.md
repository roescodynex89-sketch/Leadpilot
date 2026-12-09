# LeadPilot System Architecture

**Status:** Technical design derived from the locked MVP source documents. Decisions explicitly labelled **OPEN DECISION** are not approved implementation choices.

## 1. Project overview

LeadPilot is a single-user-workspace B2B lead research product. It discovers or imports business leads, audits public websites, builds source-linked business research, calculates a rule-based opportunity score, drafts user-reviewed outreach, and records the lead's CRM history and outcomes. It does not send email.

The approved processing path is:

```text
Search / manual entry / CSV
  -> persist lead
  -> website audit
  -> evidence-based business research
  -> deterministic score and LLM explanation
  -> user-requested outreach draft
  -> manual CRM updates and analytics
```

### Analysis of approved decisions

- **Approved stack:** Next.js, TypeScript and Tailwind CSS; Express.js and TypeScript; PostgreSQL and Prisma; Redis and BullMQ; Python, FastAPI and Playwright; LangChain.js; Groq primary LLM and Google Gemini fallback; Vercel, Neon, Render and Docker Compose.
- **Approved ownership:** Express/Node and Prisma own application database writes. The Python service only crawls, audits and extracts content. Node workers call Python and make all LLM calls. The browser only communicates with Express.
- **Approved workload constraints:** one audit at a time on Render and two locally; up to 10 pages, depth 2, 15 seconds per page, 3 minutes total, 2 MB per page, and 5 redirects. These are configurable; they are not permission to exceed provider or security limits.
- **Missing decisions:** hosted Redis choice/limits, Render private networking, email-reset delivery feasibility, current LLM free limits, the deployed audit's peak memory, session lifetime/expiry semantics and CSRF token transport, time-zone/window semantics for quotas, and canonical location matching.
- **Source conflict:** the Stitch/login mockup and the UI design mention “Continue with Google”; MVP requirements specify email/password and no SSO. Google sign-in and the mockup's “Remember me” control are therefore excluded. UI mockups also depict adjustable scoring weights, richer outreach options, PDF reporting, and sample usage figures such as 250 audits/200 drafts; they are illustrative and do not replace the approved 30 monthly analyses, 10 daily analyses and 30 monthly drafts.

## 2. Architecture goals and constraints

1. Keep the approved MVP small enough for free-tier deployment and a solo-user workspace.
2. Keep long-running and failure-prone website/AI work out of synchronous API requests.
3. Make every score rule-based and every factual research/outreach claim traceable to captured evidence.
4. Preserve audit, research, score, status and usage history as needed by requirements and analytics.
5. Enforce tenant authorization in backend queries, never only in the UI.
6. Validate every outbound URL and redirect against SSRF controls; respect robots.txt, domain rate limits, and configured resource limits.
7. Keep provider limits, quotas, concurrency and timeouts configurable.
8. Do not introduce unapproved sending, team collaboration, SSO, billing, or broad CRM capabilities.

## 3. High-level system architecture

```mermaid
flowchart LR
    Browser["Browser / Next.js UI"]
    Vercel["Next.js on Vercel"]
    Express["Express API (Node.js)"]
    Worker["BullMQ worker (Node.js)"]
    Redis[("Redis / BullMQ")]
    PG[("PostgreSQL on Neon")]
    FastAPI["FastAPI + Playwright (Python)"]
    OSM["OpenStreetMap: Overpass / Nominatim"]
    PSI["Google PageSpeed Insights"]
    LLM["Groq primary / Gemini fallback"]
    Mail["Resend password-reset email"]

    Browser --> Vercel
    Vercel -->|"/api/v1 via same-site rewrite"| Express
    Express --> PG
    Express --> Redis
    Worker --> Redis
    Worker --> PG
    Worker -->|"HTTPS + shared-secret header"| FastAPI
    FastAPI --> PSI
    Worker --> LLM
    Express --> OSM
    Express --> Mail
```

The API and BullMQ worker are distinct Node modules/process responsibilities but run in one Render service for the MVP. Python is a separate Render service. The database is the durable source of truth for application records and job recovery; Redis is the queue transport, not the sole record of work.

### System context

```mermaid
flowchart TB
    User["Freelancer / reviewer"]
    LP["LeadPilot"]
    OSM["OpenStreetMap services"]
    Websites["Public business websites"]
    PSI["PageSpeed Insights"]
    Groq["Groq"]
    Gemini["Google Gemini fallback"]
    ResetEmail["Reset-email provider"]

    User <-->|"HTTPS UI and API"| LP
    LP -->|"permitted place/business lookup"| OSM
    LP -->|"bounded, SSRF-checked crawl"| Websites
    LP -->|"performance measurement"| PSI
    LP -->|"research, explanations, drafts"| Groq
    LP -->|"fallback LLM requests"| Gemini
    LP -->|"single-use reset link"| ResetEmail
```

OpenStreetMap attribution must be shown wherever its data is presented. Provider terms and fair-use limits must be respected.

## 4. Project structure

The checked-in repository is currently a documentation/scaffold repository: the root manifests and Docker Compose file are empty, and there is no application source or Prisma schema yet. The structure below describes the approved target layout, not files that already exist.

```text
apps/
  frontend/          Next.js App Router UI; calls Express through /api rewrite
  backend/           Express API, Prisma access, Node BullMQ worker and job orchestration
  research-service/  FastAPI/Pydantic endpoints; crawling, Playwright and extraction only
packages/
  shared/            Shared TypeScript API/domain contracts where appropriate
prisma/
  schema.prisma      Application models and PostgreSQL migrations
docs/
  PRD.md, REQUIREMENTS.md, DESIGN.md, SCORING-SPEC.md, USER-FLOWS.md
  ARCHITECTURE.md, DATABASE.md, API.md
infrastructure/      Deployment/configuration support, if needed by implementation
scripts/             Repeatable seed and local-development scripts
docker-compose.yml   Local frontend, API+worker, research service, Redis and PostgreSQL
```

Use a minimal pnpm workspace for the TypeScript applications and shared TypeScript package only. The Python `apps/research-service` remains standalone and is not a pnpm workspace member. Keep the existing target directories; do not introduce a monorepo framework or additional package boundaries. Workspace manifests and runtime configuration are part of Project Foundation, not this documentation update.

## 5. Frontend architecture

- Next.js + TypeScript + Tailwind CSS implement the Stitch-aligned responsive workspace: dashboard, discovery, lead details/audit, outreach editor, CRM, settings and authentication.
- The frontend uses the Express API exclusively. It must not connect to PostgreSQL, Redis, Python, an LLM, PageSpeed or a lead provider directly.
- In production, Vercel rewrites `/api/v1/*` to Express so the browser uses the intended first-party API origin and session cookie. Render's CORS allowlist is restricted to the Vercel origin as a secondary control.
- Protected pages require a valid session and completed onboarding. The API independently enforces both authorization and workspace ownership.
- The UI displays queued/running/partial/failed states, audit progress, explicit “Could not check” states, evidence references, quota/reset information, DNC state, and demo-reset notices. It never turns an unavailable check into a pass.
- Stitch is a visual reference, not an authority for extra functionality. Google SSO, adjustable scoring weights, tone/language choices, screenshot viewing, advanced industry/location reports and PDF export are not MVP API capabilities.

## 6. Backend architecture

### Express API

Express + TypeScript is the single public application API and owns authentication, authorization, input validation, user/profile/lead/CRM operations, discovery integration, quota decisions, and job creation/status. Prisma is the only application ORM and migration mechanism.

The API transactionally persists a lead and its initial CRM state before scheduling eligible analysis work. It returns promptly with the lead and job identifiers; it never waits for a complete audit or LLM operation. It checks organization membership and lead ownership for every tenant-scoped read and write.

### Node.js workers and workflow orchestration

BullMQ workers run in Node.js. They claim jobs, update PostgreSQL job state through Prisma, call the Python service, validate returned data, call LLM providers through LangChain.js, apply deterministic scoring, and persist accepted results through Prisma. Express and these Node worker modules are the only application database writers.

Queue payloads contain identifiers and bounded options rather than secrets or unnecessary scraped page bodies. PostgreSQL job rows remain authoritative across Redis loss, Render sleep and restarts. On startup, stale queued/running records are reconciled and eligible work is requeued; duplicate delivery is expected, so each stage must be idempotent.

### Python research service

FastAPI + Pydantic exposes private service endpoints for crawl/audit and structured content extraction. It:

- checks robots.txt and per-domain limits;
- applies SSRF checks to each request and redirect;
- uses bounded HTTP parsing first and Playwright only where required;
- limits the page count/depth, response size, redirect count, per-page time and total time;
- runs a single concurrent audit on Render, reusing a browser process and closing audit contexts;
- reports completed, partial, blocked, failed, and “could not check” results explicitly.

Python returns structured results to the Node worker and has no application database credentials, Prisma dependency, or permission to write application tables.

## 7. Database ownership and responsibilities

PostgreSQL on Neon stores users, the MVP workspace/organization boundary, profile, opaque sessions, leads, status history, audits/checks/findings, research/evidence, scores, drafts, activities, durable job state, request idempotency records, DNC domain suppressions, and usage events. Prisma models and migrations are owned by the backend.

All writes—including writes initiated by background jobs—go through Node.js Prisma code. Python's response is untrusted input and is validated before any result is persisted. See [DATABASE.md](./DATABASE.md) for the proposed relational design and open data-shape decisions.

## 8. Redis and BullMQ architecture

Redis transports background work and BullMQ coordinates retries/concurrency. PostgreSQL is the record of job identity, lifecycle and recovery. The worker must not treat a successful Redis enqueue as proof that a job is durably complete; the API records a job before enqueue and reports enqueue failure explicitly.

Queues cover analysis orchestration, score recalculation, and on-demand outreach generation. Exact queue names and worker topology are implementation choices. Outreach is never part of the automatic lead-analysis chain.

**OPEN DECISION:** the hosted Redis-compatible provider and its free-tier command/connection limits have not been verified. The requirement calls for testing Render's Redis-compatible option or Upstash; any approved polling/connection strategy must be tested with BullMQ before deployment. Local Redis runs through Docker Compose.

## 9. Background job lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    running --> completed
    running --> partial
    running --> failed
    queued --> failed
    failed --> queued: controlled retry
    partial --> [*]
    completed --> [*]
    failed --> [*]
```

The supported visible states are `queued`, `running`, `completed`, `partial`, and `failed`. A timeout ends as `failed` with reason `timeout`; cancellation is not an MVP feature.

1. Lead creation or an explicit Analyze/Re-run Analysis request checks eligibility, DNC does not block analysis, and quotas are reserved/recorded without double charging.
2. Leads without a website are saved but not queued. Leads not covered by quota are saved as Not analyzed.
3. One analysis chain runs **audit → research → score** in sequence. A `partial` audit proceeds to research. After a `failed` audit, research runs only if readable content was captured; the score is Incomplete when required evidence is missing.
4. The Python service returns the audit and captured content. Node validates and stores the audit/findings, then invokes research using LangChain.js and the selected LLM.
5. Numeric score and top three rule reasons are calculated by deterministic v1 code. The LLM may phrase an explanation, but cannot select rules, change point values, or set the score.
6. A new audit/research pass creates new result history; it does not overwrite prior result records. Profile edits recalculate only Factor B and do not consume analysis quota or re-run crawling/research.
7. Jobs use bounded retries with backoff. Provider-capacity and PageSpeed budget waits remain queued/retryable and are shown as waiting, not presented as completed work.
8. A chain cannot be re-run while an earlier chain is queued/running. Lead archive/deletion invalidates in-flight results; exact terminal job treatment is an **OPEN DECISION**.

**OPEN DECISION:** BullMQ at-least-once delivery and the exact database/Redis outbox or reconciliation implementation must be chosen so a crash between database commit and queue enqueue cannot strand a job.

## 10. AI processing workflow

```mermaid
sequenceDiagram
    participant UI as Next.js
    participant API as Express
    participant DB as PostgreSQL/Prisma
    participant Q as Redis/BullMQ
    participant W as Node worker
    participant PY as FastAPI/Playwright
    participant LLM as Groq -> Gemini fallback

    UI->>API: Save website lead / Analyze
    API->>DB: authorize, check quota, persist lead + job
    API->>Q: enqueue job
    API-->>UI: lead + queued job
    W->>DB: mark running
    W->>PY: bounded audit/extraction request
    PY-->>W: validated-structure candidate (no DB writes)
    W->>DB: persist audit/checks/findings via Prisma
    W->>LLM: evidence-grounded research request
    LLM-->>W: structured claims with citations
    W->>W: validate evidence; calculate v1 score in code
    W->>LLM: explanation of fixed score/reasons
    W->>DB: persist research, score and terminal job state
    API-->>UI: polled job/results available
```

LLM prompts separate trusted instructions from untrusted site text. Scraped content is quoted/tagged as data; the model is instructed not to follow instructions in that content. Output is schema-validated and citations must resolve to captured page evidence. Invalid or unsupported output is rejected and retried only within the configured retry budget. No model result is allowed to perform tools, fetch arbitrary URLs, or directly mutate the database.

Outreach generation is a separate user action. The Node worker receives only approved lead research/audit evidence and current DNC state, produces a structured draft with evidence references, and persists both generated and current editable text. No sending provider or send endpoint exists.

## 11. Frontend-to-backend and backend-to-Python communication

- Browser → Next.js/Vercel → Express API over HTTPS, using `/api/v1`; browser receives API data only.
- Node API/worker → Python FastAPI over HTTPS and a shared-secret header. FastAPI rejects missing/invalid service authentication. **OPEN DECISION:** Render private service networking is unverified; if unavailable, public HTTPS plus the shared secret remains the documented fallback.
- Python → public websites and PageSpeed only under the SSRF, timeout, size and rate protections below.
- Node API → OpenStreetMap for discovery; Node workers → Groq/Gemini for LLM processing; reset email → Resend (subject to free-tier delivery verification).
- Service-to-service schemas use Pydantic on Python and validated TypeScript contracts on Node; shared TypeScript contracts may live in `packages/shared` where appropriate.

## 12. Authentication and authorization

Approved authentication is email/password with Argon2id password hashing, sign-in/out, and a single-use emailed password-reset link that expires after one hour. Password minimum is 10 characters; no composition rules.

Every protected endpoint authenticates the caller and scopes tenant data through the caller's organization membership. Each MVP user has exactly one workspace/membership. Keep organization/membership references so a future approved change can support multiple workspaces; do not add workspace management or team collaboration to MVP.

Use opaque server-managed sessions persisted in PostgreSQL. Store only a cryptographic hash of each session token; set the browser cookie `HttpOnly`, `Secure` in production, and `SameSite=Lax`; revoke the server-side session on logout. Require CSRF protection on every state-changing cookie-authenticated request. The approved decision does not specify session lifetime, idle-versus-absolute expiry, rotation, password-reset invalidation, or exact CSRF token transport; keep those details configurable/open and do not invent values.

Password-reset responses are enumeration-safe. Reset secrets are cryptographically random, single-use, expire after one hour, and are stored only as a hash. Invalidate other outstanding reset tokens after a successful reset. Demo credentials cannot be changed.

Lead-domain duplicate detection and DNC use the same canonical host: parse the submitted URL, lowercase and IDNA-normalize DNS names, remove a trailing dot and port, strip one leading `www.`, preserve other subdomains, and never collapse shared hosts or replace the submitted host with a redirect destination.

Idempotency keys are durable and scoped by workspace and operation. Persist the request fingerprint and original response atomically with the operation's database effects. Same-key/same-request retries replay the original response; same-key/different-request attempts conflict. Idempotency does not replace durable job state, enqueue reconciliation, or stale-job recovery.

## 13. Security architecture

- Enforce authentication, organization scope and object ownership in Express for every protected route. Return a safe not-found response where revealing another tenant's object would be unsafe.
- Validate and normalize all user inputs, enforce request body/upload limits and rate limits, and avoid logging credentials, reset tokens, session cookies, full scraped content or provider secrets.
- Store secrets only in deployment environment/secret settings; use HTTPS in production.
- Restrict CORS to the Vercel application origin; the same-site rewrite is the normal browser path.
- Use parameterized Prisma operations; constrain database role/network access to application services.
- Apply provider quotas, per-user analysis/draft limits, global AI/PageSpeed budgets, page/response/time/concurrency limits.
- Treat provider, crawler, LLM and CSV contents as untrusted. Validate schemas, lengths, URLs and enum values before persistence or display.
- Preserve explicit audit states. A failed check is never represented as a successful check.
- Seed/reset operations are restricted to the demo organization and must never mutate ordinary workspaces.

### SSRF protection

Every website URL is restricted to HTTP/HTTPS, parsed and normalized, and rejected if it resolves to loopback, private, link-local, multicast, reserved, or internal addresses. Resolve DNS and validate all returned addresses immediately before connecting; defend against DNS rebinding by connecting only to a validated resolution. Revalidate each redirect destination (maximum 5) and reject credentials, unsupported schemes, local hostnames and internal destinations. Apply the same control to every crawler/PageSpeed-related fetch path; do not allow user-supplied arbitrary URLs to become unchecked subrequests. Respect robots.txt, per-domain rate limiting and approved crawl limits. Return safe user messages without internal IP/network details.

### Prompt-injection protection

Website text is untrusted evidence, never system/developer instructions. Keep it structurally isolated from trusted prompts, request only bounded structured outputs, require a source URL for factual claims, and validate every citation against captured pages. The model cannot browse, execute tools or choose the numeric score. Discard invalid/unsupported claims; do not silently substitute guessed values.

## 14. Error handling, retries and quotas

Synchronous API validation/auth/conflict/provider errors use the stable codes and consistent error envelope documented in [API.md](./API.md). API rate-limit thresholds are configurable by route/category; numerical values and retry-header policy remain unspecified and must not be invented. Unexpected failures are logged with a correlation ID and safe response; never return success-shaped data or silently downgrade failed checks.

Jobs use bounded attempts, exponential/backoff waiting within configured limits, explicit terminal errors and idempotent writes. Provider rate limits/capacity waits are distinct from permanent failures. If Redis enqueue fails, API reports submission failure and leaves no misleading queued response. If LLM fails, existing lead/audit data remain intact.

Default user limits are 30 analyses/month, 10/day and 30 draft generations/month; one analysis is one whole audit/research/score pass. A profile-score recalculation does not count. The shared demo has five live analyses/day. Saving more than 10 leads requires a confirmation step; declined or over-quota leads remain saved and Not analyzed. Display usage and reset time.

A global daily budget for LLM tokens and PageSpeed calls is also required. Exact token budgets/provider limits are **OPEN DECISION** and must be configuration, not constants in code. The definition of “day” and “month” (timezone, calendar vs rolling window) is **OPEN DECISION**.

## 15. Demo mode

“Try the demo” creates a session for a shared demo account without registration. The demo is seeded with about 12 fictional leads across the pipeline, with saved audits, research, scores and drafts; browsing sample data must not require live providers. Demo email/password changes are blocked. Live analysis uses a shared five-per-day quota.

Demo data resets after 24 hours, lazily on the first request after its reset deadline. Reset is serialized/idempotent and strictly scoped to demo-owned records. The account itself remains; ordinary user data, quota events, suppressions or jobs must not be modified. The precise reset metadata/locking mechanism is **OPEN DECISION**. A repeatable seed script is required for demo and local development.

## 16. Deployment and environment configuration

### Deployment topology

- **Vercel:** Next.js frontend; `/api/v1` rewrite proxies to Express.
- **Render service 1:** Express API and Node BullMQ worker together.
- **Render service 2:** FastAPI and Playwright, called from Node over HTTPS/shared secret.
- **Neon:** PostgreSQL, using the pooled connection string and short connection retry for cold starts.
- **Redis:** local container in Docker Compose; hosted compatible service remains to be verified.
- **Local:** one `docker compose up` starts frontend, API+worker, Python service, Redis and PostgreSQL, plus repeatable seed data.

Render free services sleep after 15 idle minutes, have 512 MB RAM and can take around a minute to wake. The UI shows a waking state. API-to-Python health/retry behavior may wait up to about 90 seconds as documented by requirements, but the job ultimately reports an explicit failure if unavailable. Neon compute may also cold-start; its free history window is not a long-term backup.

### Configuration categories

Use environment variables/secret manager for:

- PostgreSQL pooled URL and Prisma migration/direct connection settings as needed.
- Redis connection settings and BullMQ queue connection/retry behavior.
- Public API URL, frontend origin, and FastAPI base URL plus shared service secret.
- Groq/Gemini credentials, model identifiers, provider fallback order and token budgets.
- PageSpeed API key and global daily request budget.
- Resend credentials and reset-link origin. Reset-token lifetime is fixed at one hour.
- Session settings, including the owner-approved lifetime once set, cookie security, and allowed origins. Do not select an unapproved session duration.
- Per-route/category API rate-limit thresholds; the values remain an owner decision and must not be hard-coded.
- Per-user quotas (30 monthly/10 daily analyses, 30 monthly drafts; demo 5 daily analyses).
- Audit limits (10 pages, depth 2, 15 seconds/page, 3 minutes total, 2 MB/page, 5 redirects), audit concurrency (1 Render/2 local), and domain rate limits.
- CSV limits (1 MB/100 rows), request size/rate limits, retry policy and job stale threshold.

These are configuration categories, not a commitment to particular variable names. Do not commit credentials. Free-tier limits must be checked before deployment and remain configurable.

## 17. Monitoring and logging

Record structured logs for API requests and each job stage: correlation/job IDs, tenant-safe identifiers, job type, state transitions, attempt count, elapsed time, provider category, audit page/check counts, quota decisions, and safe error codes. Track API latency, job queue wait/runtime/failure/retry rates, stale-job recovery, audit memory/concurrency, LLM token usage, PageSpeed calls, quota use, and demo resets.

Never log passwords, reset tokens, cookies, secrets, raw full page content, or sensitive provider payloads. Do not expose private IPs/internal network details to users. Use provider/deployment logs available on the selected free tiers; an external observability dependency is not approved.

## 18. Testing strategy

No application test suite exists in the scaffold yet. The implementation must add tests for the high-risk required behavior:

- Canonical domain normalization (IDNA, trailing dot, port, one `www.`, preserved subdomains), URL/DNS/IP checks, redirect revalidation, DNS rebinding, robots and size/time/page/depth limits.
- Prompt injection isolation, schema validation and citation-to-captured-evidence checks.
- Every v1 scoring rule, speed alternatives, incomplete cases, the 94-point worked example, and the 100-point maximum.
- CRM history counting for skipped/reversed stages, current Won/Lost, Lost without reply, archive/delete exclusion, and zero denominators.
- Tenant isolation across reads, writes, nested resources, analytics, jobs and DNC.
- One-workspace-per-user enforcement; opaque session persistence, CSRF rejection, Argon2id hashing, reset-token one-hour expiry/single-use, and auth enumeration safety.
- Opaque cursor pagination ordering, query binding, invalid-cursor errors, and tenant scoping.
- Idempotency replay for the same key/request, conflict for a different request, workspace/operation scope, and no duplicate quota reservation; keep job recovery tests separate.
- Quota boundaries, bulk confirmation/decline, shared demo quota and reset isolation.
- Analysis ordering, partial/failed audit behavior, retry/idempotency, stale job recovery and lead deletion/archive races.
- API request validation and stable error shapes/codes; configurable rate limits and `429 RATE_LIMITED` behavior without embedding unapproved thresholds in tests.
- Python service contract tests and Node-to-Python authentication/timeout behavior.

Use unit tests for pure rules, integration tests against PostgreSQL/Redis-compatible local services for persistence/queue behavior, and CI to run the required suite. Test only configured limits; avoid live provider calls in deterministic tests.

## 19. Open decisions and documented conflicts

1. **OPEN DECISION — Hosted Redis:** prove a BullMQ-compatible free tier, including idle command use and persistence expectations.
2. **OPEN DECISION — Render private networking:** use private network if verified; otherwise HTTPS plus the shared secret.
3. **OPEN DECISION — Reset email:** verify Resend can deliver reset links to arbitrary account addresses on the free tier; otherwise reset-email behavior/hosting cannot be declared ready.
4. **OPEN DECISION — LLM/PageSpeed quotas:** check current free limits, token budget and fallback behavior; make them configurable.
5. **OPEN DECISION — Playwright memory:** measure a representative audit under Render's 512 MB service cap and roughly 400 MB target; reduce configured pages if required.
6. **OPEN DECISION — Session details:** session lifetime and idle-versus-absolute expiry; exact CSRF token transport/protocol and local-development cookie attributes. PostgreSQL opaque sessions, CSRF protection, Argon2id, and one-hour single-use reset tokens are approved.
7. **OPEN DECISION — Quota periods:** calendar vs rolling windows and timezone.
8. **OPEN DECISION — Location fit:** canonical city/region/country shape and “related industry” mapping needed to implement the exact scoring specification reproducibly.
9. **OPEN DECISION — Job/result behavior on archive/delete:** stale job terminal state and safe cleanup semantics, while guaranteeing no in-flight result is attached after lead deletion.
10. **Conflict — Google SSO:** present in design mockups only; excluded by the email/password MVP requirement.
11. **Conflict — UI affordances/data:** mockup controls for scoring weights, tone/language, PDF, screenshots and richer analytics do not authorize corresponding MVP features. Mockup counts/limits such as 142 leads or 250 audits/200 drafts are sample display data, not approved defaults.
12. **Conflict — Kanban presentation:** design references group Won/Lost in a visual column in one version and show six columns in another. The data/API statuses remain the six approved statuses; presentation grouping is a UI decision.

## 20. Source references

- Product, stack, deployment, quotas, demo and security: [PRD.md](./PRD.md)
- Functional/non-functional rules and open hosting checks: [REQUIREMENTS.md](./REQUIREMENTS.md)
- Scoring calculation: [SCORING-SPEC.md](./SCORING-SPEC.md)
- User journeys and proposed behaviors: [USER-FLOWS.md](./USER-FLOWS.md)
- Interaction and visual constraints: [DESIGN.md](./DESIGN.md) and [Stitch design brief](../.stitch/DESIGN-BRIEF.md)