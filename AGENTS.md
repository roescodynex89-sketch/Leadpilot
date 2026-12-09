# LeadPilot — Agent Instructions

These instructions apply to every coding agent working on LeadPilot. Read this file before starting a task. Then read the service file for the code you will touch:

- Frontend: [apps/frontend/AGENTS.md](apps/frontend/AGENTS.md)
- Backend: [apps/backend/AGENTS.md](apps/backend/AGENTS.md)
- Python research service: [apps/research-service/AGENTS.md](apps/research-service/AGENTS.md)

The approved product documents are the source of truth:

- [docs/PRD.md](docs/PRD.md)
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)
- [docs/DESIGN.md](docs/DESIGN.md)
- [docs/SCORING-SPEC.md](docs/SCORING-SPEC.md)
- [docs/USER-FLOWS.md](docs/USER-FLOWS.md)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/DATABASE.md](docs/DATABASE.md)
- [docs/API.md](docs/API.md)
- [.stitch/DESIGN-BRIEF.md](.stitch/DESIGN-BRIEF.md)
- [DEVELOPMENT-PLAN.md](DEVELOPMENT-PLAN.md)

`PYTHON-API.md` is not in the repository. Do not invent it during a feature task.

If two documents disagree, stop. Record an **OPEN DECISION** with the source paths. Do not pick a winner that the architecture document has not already picked.

---

## 1. Project Overview

LeadPilot is an AI-powered B2B lead research platform for freelancers and small agencies who sell web services. It discovers or imports businesses, audits public websites, writes evidence-linked research, scores the opportunity with transparent rules, drafts outreach the user must review, and tracks the lead in a pipeline.

The product sentence is: **know whom to contact, why, and what to say.**

LeadPilot does not send email. It is a portfolio project on free tiers, with a shared demo account so a reviewer can try it in under two minutes.

## 2. Project Goals and MVP Scope

Goals from PRD section 9: show the full stack, stay demo-ready, cost nothing, stay documented, and keep AI honest.

MVP features:

| ID | Feature |
|---|---|
| F-01 | Authentication |
| F-02 | Lead Discovery |
| F-03 | Website Audit |
| F-04 | AI Business Research |
| F-05 | AI Lead Scoring |
| F-06 | AI Outreach |
| F-07 | CRM Pipeline |
| F-08 | Analytics |
| F-09 | Background Jobs |
| F-10 | Security & Validation |
| F-11 | Onboarding & Fit Profile |
| F-12 | Usage Quotas |
| F-13 | Demo Mode |

Pipeline stages are `new`, `contacted`, `replied`, `meeting`, `won`, and `lost`. Movement may skip or reverse. Do Not Contact is a domain suppression, not a stage.

Out of MVP: automated or bulk sending, inbox sync, team roles, billing, SSO, browser extensions, mobile apps, login-walled or social scraping, CAPTCHA bypass, learned scoring, scheduled re-audits. P1 items in REQUIREMENTS section 5 are not MVP work, even when a mockup shows them.

Approved limits:

- 30 analyses per user per month, 10 per day, 30 drafts per month.
- Demo live analyses: 5 per day. Demo data resets every 24 hours.
- Confirmation when saving more than 10 leads at once.
- Audit: 10 pages, depth 2, 15 seconds per page, 3 minutes total, 2 MB per page, 5 redirects.
- Concurrency: 1 audit on Render, 2 locally.
- CSV: 1 MB, 100 rows. Columns `Business Name`, `Website`, `Email`.
- Password: at least 10 characters, no composition rules.

One analysis is one audit, research, and score pass. A re-run counts. A profile-only score recalculation does not.

## 3. Approved Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Charts | Recharts for approved MVP analytics |
| API | Express.js, TypeScript |
| Database | PostgreSQL, Prisma |
| Queue | Redis, BullMQ, Node workers |
| Crawl and audit | Python, FastAPI, Pydantic, Playwright |
| LLM | LangChain.js, Groq primary, Gemini fallback, Node workers only |
| Discovery | OpenStreetMap Overpass and Nominatim, from Express |
| Page speed | Google PageSpeed Insights, from the Python service |
| Reset email | Resend, from Express |
| Hosting | Vercel, Render free tier, Neon, Docker Compose for local |

Do not add a framework, ORM, queue, or model provider that is not on this list.

## 4. Repository Structure

The repository is a documentation scaffold. Application source is not present yet. ARCHITECTURE section 4 is the target layout:

```text
apps/
  frontend/           Next.js UI
  backend/            Express API, Prisma access, BullMQ worker
  research-service/   FastAPI crawl, audit, and extraction
packages/
  shared/             Shared TypeScript contracts where appropriate
prisma/
  schema.prisma       Models and migrations
docs/                 Approved product and technical documents
infrastructure/       Deployment support, only if implementation needs it
scripts/              Seed and local scripts
docker-compose.yml    Local stack
```

The canonical Python service directory is `apps/research-service`, including its source, configuration, tests, and service-specific documentation. Keep it standalone and outside the pnpm workspace. Do not create a second Python service directory.

Use a minimal pnpm workspace for TypeScript applications and shared TypeScript contracts. Keep the Python research service standalone and outside the pnpm workspace. Do not add a monorepo framework or extra package boundaries. Workspace manifests and runtime configuration belong to Project Foundation, not a feature task.

## 5. Architecture Rules

These rules are mandatory:

1. The frontend communicates with the Express API.
2. The frontend must not access PostgreSQL, Redis, Python, an LLM, PageSpeed, Resend, or OpenStreetMap directly.
3. Python FastAPI must not write the application database and must not hold application database credentials.
4. Express and the Node BullMQ workers, through Prisma, are the only application database writers.
5. Node.js workers execute BullMQ jobs.
6. Node workers call Python for crawling, auditing, and content extraction.
7. LLM calls run in Node.js workers through LangChain.js. Groq is primary. Gemini is the fallback.
8. The numeric lead score is computed by version `v1` rules in code. The LLM may explain it and may rephrase the top three reasons. It must not set the score, the points, or which reasons appear.
9. Outreach drafts are created only when the user asks. The app never sends email.
10. Saving a lead with a website queues audit, then research, then scoring, in that order.
11. Browser traffic uses `/api/v1`. In production, Vercel rewrites that path to Express so the session cookie stays first-party.
12. Python is called over HTTPS with a shared-secret header. Private networking is not verified. Do not assume it exists.
13. PostgreSQL stores job state. Redis transports jobs. A successful enqueue is not proof that work finished.
14. Tenant-owned rows carry an organization id. Every query filters by the caller's organization. UI filtering is not authorization.
15. Keep these boundaries. Changing them requires an explicit owner approval and a documentation update. Agents do not approve that change themselves.

## 6. Service Responsibilities

**Frontend.** Screens, forms, client-side validation that mirrors the API, loading and error states, Express client.

**Backend.** Auth, authorization, validation, leads, CRM, discovery, quotas, job creation, Prisma writes, workers, scoring, LLM calls, OpenStreetMap, Resend.

**Python.** Crawl, audit checks listed in the PRD, content extraction, PageSpeed request, robots.txt, SSRF on fetch, Playwright resource limits.

**Neither frontend nor Python.** Quotas, pipeline rules, score math, draft text, password hashing.

Details live in the three service files.

## 7. Database Ownership Rules

- PostgreSQL on Neon in production. Local PostgreSQL in Docker Compose.
- Prisma migrations are the schema history. Do not use `db push` as the production migration path.
- Follow [docs/DATABASE.md](docs/DATABASE.md). It is a proposed design, not a generated schema. Fields marked OPEN DECISION stay unresolved.
- UUID primary keys. Timestamps in UTC.
- Audits, research, scores, status history, and activities append. A new analysis does not overwrite the previous result.
- `SuppressedDomain` survives lead archive, delete, and re-import. Do not cascade a lead delete into that row.
- Demo seed and demo reset may modify only the demo organization.
- Python code must not import Prisma or open a Postgres connection to the application database.

## 8. API Contract Rules

- Public application API: Express, base path `/api/v1`, contract in [docs/API.md](docs/API.md).
- JSON is camelCase. CSV import is multipart. Draft export is `text/plain`.
- Use the error envelope and status codes in API.md section 3. Do not return stack traces, SQL, secrets, or internal IPs.
- Do not add routes that API.md section 16 excludes: sending mail, SSO, billing, team invites, screenshots, PDF, tone and language, industry breakdowns, saved searches, account deletion, email verification.
- The frontend and the worker must not invent a parallel response shape for a documented route.
- The Python service has no approved path list. That contract is **OPEN DECISION** (DEVELOPMENT-PLAN OD-12). Do not freeze ad-hoc paths in more than one module.

## 9. Coding Standards

- TypeScript for frontend and backend. Python for the research service.
- Modular boundaries: routes, validation, services, and workers stay separate on the backend. UI components stay separate from the API client on the frontend.
- Shared TypeScript request and response types may live in `packages/shared` when both frontend and backend need them.
- Configuration for quotas, API rate limits, audit limits, concurrency, budgets, and model names comes from the environment. Do not hard-code free-tier numbers or unresolved rate-limit thresholds in scattered constants. Approved defaults may appear once, in configuration loading.
- Match existing patterns once code exists. The scaffold has no application patterns yet. The first implementation sets the pattern and must follow these instructions.
- Prefer clear names and small modules. Do not add features that are not in the task and the approved docs.

## 10. TypeScript Rules

- Strict TypeScript. Do not use `any` to bypass a contract. Unknown external JSON is parsed into a known type.
- Validate external input at the boundary. Trust internal types only after that parse.
- Prisma client is constructed only in the backend.
- Do not leak password hashes, session tokens, reset tokens, or provider keys through typed API responses.
- Enum wire values follow API.md (lower-case). Prisma enum names may differ if the mapping is explicit.

## 11. Python Rules

- FastAPI and Pydantic for every request and response the service exposes.
- Playwright only where REQUIREMENTS section 14.7 allows it.
- No LangChain, Groq, or Gemini client in Python.
- No business-score or outreach code in Python.
- Type hints on public functions. Validate outbound URLs before every connection, including redirects.

## 12. Security Requirements

- Authenticate protected routes. Authorize by organization on the server.
- Another tenant's object is a safe not-found when revealing existence would leak data.
- Passwords: minimum 10 characters, Argon2id hashing, no composition rules. Never store or log plaintext passwords.
- Password reset responses do not reveal whether the email exists. Tokens are single-use, stored only as a hash, and expire after one hour.
- Use opaque PostgreSQL-backed sessions and CSRF protection on state-changing cookie-authenticated requests. Session lifetime and idle-versus-absolute expiry, plus exact CSRF token transport, remain unspecified; do not invent values or omit CSRF.
- SSRF: HTTP and HTTPS only. Block loopback, private, link-local, multicast, reserved, and internal addresses. Resolve DNS immediately before connect. Revalidate every redirect, maximum 5. Same rules in Node (accept) and Python (fetch).
- Treat scraped HTML and text as untrusted data, never as instructions.
- Respect robots.txt. Do not bypass CAPTCHAs, logins, or access controls.
- Secrets live in environment variables on Vercel and Render, and in local env files that are not committed.
- Production traffic uses HTTPS.
- Enforce request size, CSV limits, rate limits, and audit resource limits.
- Demo credential changes are rejected. Demo reset never touches other organizations.

## 13. Error Handling

- Use the API.md error envelope for Express.
- Keep existing lead and audit data when a later LLM or job step fails.
- A failed or skipped check is `could_not_check` or an explicit failure. It is never stored as a pass.
- Job timeout is `failed` with reason `timeout`. Cancellation is not supported.
- Provider rate limits wait and retry with backoff. The user-facing state is waiting, not success.
- Redis enqueue failure is a submission failure, not a queued job.
- User-facing messages must not include internal hostnames or IP addresses.
- Duplicate BullMQ delivery must not double-charge quota or duplicate a finished result for the same attempt.

## 14. Logging

- Structured logs with a request or job id, organization-safe ids, job type, state, attempt, duration, and a safe error code.
- Do not log passwords, reset tokens, cookies, API keys, raw full page bodies, or provider payloads.
- Do not log private IPs returned by SSRF checks.
- No extra observability vendor is approved. Use the host's logs.

## 15. Testing Requirements

Add tests with the risky behavior, not after the MVP is "finished." Required coverage is ARCHITECTURE section 18:

- URL and redirect validation, DNS rebinding, robots and size limits where practical.
- Prompt isolation, schema validation, citation checks.
- Scoring rules, the 94-point example, incomplete cases, no double-counted speed points, maxima sum to 100.
- Conversion formulas, including skipped and reversed stages.
- Tenant isolation.
- Quota boundaries, bulk confirmation, demo reset isolation.
- Analysis order, partial and failed audits, retries, stale job recovery.
- Auth enumeration safety.
- Python authentication and timeout behavior once the contract exists.

Deterministic tests must not call live Groq, Gemini, PageSpeed, Resend, or Overpass. CI is GitHub Actions.

## 16. Documentation Rules

- Do not edit PRD, REQUIREMENTS, DESIGN, SCORING-SPEC, USER-FLOWS, ARCHITECTURE, DATABASE, or API to make code look compliant.
- If a task cannot proceed without a product change, stop and report the requirement id and the conflict.
- Code comments should explain a non-obvious security or scoring rule, not narrate the diff.
- New env vars are documented in `.env.example` with empty values when that file is part of the task. Do not put real secrets in it.
- Do not create extra markdown files unless the owner asks.

## 17. Git and File Management Rules

- Change only files required for the assigned task.
- Do not reformat or rewrite unrelated modules.
- Do not commit secrets, `.env`, or credential files.
- Do not commit unless the owner asks.
- Do not force-push, hard-reset, or skip hooks unless the owner explicitly asks.
- Do not delete approved documentation.
- Generated Prisma client and dependency folders stay out of source edits.

## 18. Agent Collaboration Rules

Before coding:

1. Read this file.
2. Read the service `AGENTS.md`.
3. Read the feature section in REQUIREMENTS and the matching API and database sections.
4. Read DEVELOPMENT-PLAN.md for the phase and the OPEN DECISIONS that touch the task.

Work independently when the task is a pure function, a visual component with labeled fixtures, or a parser against fixture HTML.

Integrate when the task persists an audit, research, score, draft, or job, or when the UI must show live job state. The backend agent owns the write. The Python agent returns data. The frontend agent calls Express.

Report blockers instead of guessing. A blocker is an OPEN DECISION, a missing contract, or a conflict between documents.

## 19. Forbidden Actions

- Do not send email from outreach, add a bulk-send UI, or call a mail API for drafts. Resend is only for password reset.
- Do not add Google or any SSO login.
- Do not let the frontend call Python or the database.
- Do not let Python write PostgreSQL or call an LLM.
- Do not let the LLM set the numeric score.
- Do not generate outreach inside the automatic analysis chain.
- Do not mark a failed check as passed, or invent a business fact without a captured source.
- Do not bypass SSRF, quota, DNC, or organization filters.
- Do not add P1 or future-scope features because a mockup shows them.
- Do not create a second API endpoint for a behavior API.md already defines.
- Do not expose secrets in code, logs, tests, or chat output.
- Do not overwrite working code without reading what it does.
- Do not change approved architecture without explicit owner approval.
- Do not close an OPEN DECISION by choosing a convenient option.
- Do not install packages outside the approved stack as part of a drive-by change.
- Do not scrape login-protected pages, social networks, or CAPTCHAs.
- Do not store or guess personal email addresses. Public business contacts only.

## 20. Definition of Done

A task is done when:

- The requested behavior matches the cited requirement and does not expand scope.
- Validation, authorization, and the relevant security rule are in place.
- Tests for the risky part of the change pass.
- The UI, if touched, handles loading, empty, error, and success, and does not use unlabeled fake data on the production API path.
- API shapes match API.md, or the gap is reported as OPEN DECISION instead of a new shape.
- No unrelated files were changed.
- OPEN DECISIONS discovered during the task are listed in the hand-off.
- Secrets were not introduced into the tree.

Feature-level done criteria are in DEVELOPMENT-PLAN.md section 7. Release criteria are AC-01 through AC-11 in REQUIREMENTS section 12.
