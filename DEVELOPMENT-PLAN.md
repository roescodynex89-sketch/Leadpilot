# LeadPilot — Development Plan

**Status:** Implementation roadmap derived from the locked product documents. It does not replace them.
**Date:** 9 December 2026
**Sources:** [docs/PRD.md](docs/PRD.md), [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md), [docs/DESIGN.md](docs/DESIGN.md), [docs/SCORING-SPEC.md](docs/SCORING-SPEC.md), [docs/USER-FLOWS.md](docs/USER-FLOWS.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DATABASE.md](docs/DATABASE.md), [docs/API.md](docs/API.md), [.stitch/DESIGN-BRIEF.md](.stitch/DESIGN-BRIEF.md)

`PYTHON-API.md` is not in the repository. The Python service is specified only by behavior in the architecture and requirements. `docs/DEVELOPMENT-PLAN.md` is empty and is not a source.

Anything labelled **OPEN DECISION** is unresolved in the source documents. Do not implement a guess for it.

PRD section 14 gives rough one-developer estimates of about three weeks per phase. Those figures are source estimates, not a schedule this plan adds. No calendar dates are set here.

---

## 1. Project Overview

### Project objective

LeadPilot is an AI-powered B2B lead research platform for people who sell web services. It finds businesses, audits public websites, researches what they do, ranks them by a rule-based opportunity score, drafts personalized outreach the user reviews, and tracks each lead until it is won or lost.

The product goal is: **know whom to contact, why, and what to say.** Every outreach claim must trace to an audit finding or a page on the prospect's site. Scores come from rules. The LLM explains; it does not set the number.

This is a portfolio project. It must run on free tiers with no credit card, stay documented, and let a reviewer try a seeded demo in under two minutes. It is not an enterprise compliance product.

### MVP scope

In scope (PRD section 6, REQUIREMENTS section 4):

| ID | Feature | MVP rule |
|---|---|---|
| F-01 | Authentication | Email/password, sign-out, password reset. No SSO. |
| F-02 | Lead Discovery | OpenStreetMap search, manual entry, CSV import, duplicate detection, edit, archive, delete. |
| F-03 | Website Audit | Broken links, basic SEO, mobile, page speed, HTTPS. Automatic when a website lead is saved. |
| F-04 | AI Business Research | Evidence-linked summary. Missing facts are `not_found`. |
| F-05 | AI Lead Scoring | Rules in SCORING-SPEC.md version `v1`. Score 0–100. |
| F-06 | AI Outreach | User-requested drafts only. Copy or plain-text export. No sending. |
| F-07 | CRM Pipeline | New, Contacted, Replied, Meeting, Won, Lost. Free movement. Notes and communication log. Do Not Contact by domain. |
| F-08 | Analytics | Counts and conversion formulas in PRD section 7.7 / FR-08. |
| F-09 | Background Jobs | Ordered chain: audit, then research, then scoring. Durable job rows. |
| F-10 | Security & Validation | Authz, SSRF, prompt injection, limits, tenant isolation. |
| F-11 | Onboarding & Fit Profile | Services, target industries, target locations. Required before the app. |
| F-12 | Usage Quotas | 30 analyses/month, 10/day, 30 drafts/month. Demo live analyses: 5/day. |
| F-13 | Demo Mode | Shared demo account, about 12 seeded leads, 24-hour reset. |

P1 items (email verification, account deletion, saved searches, screenshots, tone and language, proposals and follow-ups, industry and location breakdowns, PDF export, editable research, follow-up reminders) are out of the MVP implementation. Stitch and DESIGN.md show some of them. They are visual references, not permission to build them.

Out of scope: automated or bulk email, inbox sync, team roles, billing, browser extension, mobile app, login-walled or social scraping, CAPTCHA bypass, learned scoring.

### Core workflow

```text
Search / manual entry / CSV
  -> persist lead
  -> website audit
  -> evidence-based business research
  -> deterministic score and LLM explanation
  -> user-requested outreach draft
  -> user sends mail outside LeadPilot
  -> manual CRM updates and analytics
```

Outreach is never part of the automatic chain. A lead with no website is saved, flagged, and not analyzed. Leads past quota or declined at the bulk confirmation are saved as Not analyzed.

### Approved technology stack

| Layer | Technology | Source |
|---|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS | PRD, REQUIREMENTS, ARCHITECTURE |
| UI components | shadcn/ui, styled to DESIGN.md tokens | REQUIREMENTS §14.1 |
| Charts | Recharts, for approved MVP analytics only | REQUIREMENTS §14.1 |
| API | Express.js, TypeScript | PRD, ARCHITECTURE |
| Data | PostgreSQL (Neon), Prisma | PRD, DATABASE |
| Queue | Redis, BullMQ; workers in Node | PRD, ARCHITECTURE |
| Analysis | Python, FastAPI, Pydantic, Playwright | PRD, REQUIREMENTS §14.7 |
| AI | Groq (Llama) primary, Google Gemini fallback, LangChain.js, in Node workers | PRD §7.8 |
| Discovery | OpenStreetMap Overpass and Nominatim, called from Express | PRD §7.1 |
| Page speed | Google PageSpeed Insights API | PRD §7.2, REQUIREMENTS §14.7 |
| Password reset email | Resend | REQUIREMENTS §14.4 |
| Hosting | Vercel (frontend), Render free tier (API+worker, and Python), Neon, Docker Compose locally | PRD §7.8 |

Icons in the Stitch brief are Lucide. Motion in DESIGN.md is CSS timing. Framer Motion is named only in the Stitch brief. See OPEN DECISION on motion.

---

## 2. Development Strategy

### Development methodology

Build one feature slice at a time, in dependency order, against the written contracts. The repository is a documentation scaffold: there is no application source yet (ARCHITECTURE section 4). The first code must follow DATABASE.md, API.md, and SCORING-SPEC.md rather than invent a parallel model.

PRD section 14 is the approved delivery order. This plan uses those four phases and places every F-01–F-13 feature inside them. F-10 is not a separate product phase. It is implemented inside each phase and verified again before release.

### Feature-wise implementation

A feature is not "done" because a screen exists. It is done when its acceptance criteria in REQUIREMENTS section 12 pass, its API matches API.md, and its data matches DATABASE.md. P1 controls that appear in Stitch stay unwired.

### Dependency-first execution

Do not start a later phase's live provider calls before the earlier phase's persistence and security checks exist.

- No protected data route before F-01 and organization-scoped queries.
- No application pages before F-11 can block them.
- No crawl before SSRF checks (F-10) and the audit limits.
- No LLM research before captured content is validated and isolated from the prompt.
- No numeric score from a model.
- No draft generation inside the analysis chain.
- No deployed Groq, Gemini, or PageSpeed use before quota reservation exists. See the sequencing note in Phase 3.

### Integration strategy

- The browser talks only to Express at `/api/v1`, through the Vercel rewrite in production.
- Express and the Node worker are the only Prisma writers.
- The Node worker calls Python over HTTPS with a shared-secret header. Private networking is not verified.
- Python returns structured audit and extraction results. It does not write PostgreSQL and does not call the LLM.
- LLM calls stay in the Node worker.
- OpenStreetMap and Resend are called from Express. PageSpeed is called from the Python service (ARCHITECTURE diagram).
- PostgreSQL is the job source of truth. Redis is transport.

The Python HTTP paths and JSON fields are not specified. **OPEN DECISION — Python API contract.** Agree that contract before either side hard-codes a client. Do not create `PYTHON-API.md` until the owner asks for that document. Until the contract is approved, implement only the behaviors named in ARCHITECTURE section 6 and REQUIREMENTS section 14.7, and keep request and response types in one place that can change.

### Testing strategy

From ARCHITECTURE section 18 and REQUIREMENTS section 3.8:

- Unit tests for scoring rules, including the 94-point example, speed alternatives, incomplete cases, and the 100-point maximum.
- Unit tests for URL normalization, DNS and IP checks, redirect revalidation, and DNS rebinding.
- Tests that scraped text cannot override system instructions, and that citations must match captured pages.
- Integration tests for CRM "reached" math, tenant isolation, quota edges, analysis order, retries, and stale-job recovery.
- API tests for validation and the error envelope in API.md.
- Python contract tests and Node-to-Python authentication and timeout tests, once the contract exists.
- CI on GitHub Actions. Deterministic tests must not call live Groq, Gemini, PageSpeed, Resend, or Overpass.

There is no test suite in the scaffold yet. Add tests with the feature that introduces the risk, not in a final batch.

---

## 3. Implementation Phases

### Phase 1 — Identity, workspace, leads, and pipeline

**Objective.** A user can register, reset a password, finish onboarding, save and import leads, and move them through the pipeline. No crawling and no LLM.

**Maps to PRD section 14, phase 1.** Source estimate: about three weeks for one developer, described as rough.

**Features.** F-01, F-11, F-02 (manual entry, CSV, edit, archive, delete, duplicate detection), F-07, F-10 (authn, authz, input validation, secret handling). OpenStreetMap search waits for Phase 4.

#### Frontend tasks

- App Router shell for public auth and protected workspace, using DESIGN.md tokens, type scale, and spacing.
- Register, sign in, sign out, forgot password, reset password. Email and password only.
- One-step onboarding. Redirect protected pages until the profile is saved.
- Manual add-lead, CSV upload with row errors, lead list, lead edit, archive, restore, delete confirmation.
- Pipeline status change, status history, notes, communication log, Do Not Contact control.
- Loading, empty, error, and success states from USER-FLOWS sections 9–11.
- Do not build Google sign-in, even though the Stitch login screen shows it.

#### Backend tasks

- Express `/api/v1` routes in API.md sections 5, 6, 7, 10, and 14 that do not need the queue: auth, profile, lead CRUD, archive, restore, delete, activities, status, Do Not Contact.
- Password policy: at least 10 characters, no composition rules, Argon2id hashing.
- Use PostgreSQL-backed opaque sessions with CSRF protection. Persist only a hash of the session token; use the approved cookie security attributes and revoke the session on logout. Session lifetime/expiry, rotation, password-reset invalidation, and exact CSRF token transport remain unspecified; do not invent session rules or omit CSRF.
- Password-reset tokens are single-use, stored only as hashes, and expire after one hour. Invalidate other outstanding reset tokens after a successful reset.
- Create the user, one organization, and one membership on registration. Scope every query by organization.
- Use the approved canonical domain normalizer for lead duplicates and DNC: submitted URL host, lowercase IDNA ASCII DNS name, no trailing dot or port, strip one leading `www.`, preserve other subdomains, and do not merge shared hosts or substitute a redirect host.
- Enumeration-safe password reset. Store only a hash of the reset token. Resend delivery to arbitrary addresses is a check before coding (REQUIREMENTS section 15), not a reason to skip the endpoint.

#### Python service tasks

None. Authentication and CRM do not use crawling.

#### Database tasks

- Initial Prisma schema for User, Organization, OrganizationMembership, UserProfile, PasswordResetToken, Session, Lead, LeadStatusHistory, Activity, SuppressedDomain, IdempotencyRecord, as in DATABASE.md.
- Migrations committed. No production `db push`.
- Unique email, one membership per user in MVP, unique session-token hash, unique idempotency key per workspace/operation, unique `(organizationId, normalizedDomain)` when a domain exists, and unique suppression key.
- Lead create and initial `NEW` history row in one transaction. Status change and history insert in one transaction.
- Permanent delete must not delete `SuppressedDomain`.

#### API integration tasks

- Frontend uses only the Express routes above.
- CSV is `multipart/form-data`, 1 MB and 100 rows, columns `Business Name`, `Website`, `Email`.
- Bulk confirmation (more than 10 leads) can return `409 BULK_CONFIRMATION_REQUIRED` now, even though analysis jobs do not run yet. Saving still succeeds. Require durable workspace-scoped idempotency keys for retry-sensitive writes; use a distinct key if the final request body changes to include confirmation.

#### Testing tasks

- Auth validation, generic invalid-credentials error, Argon2id password hashing, CSRF-protected session mutations, reset-token single use and one-hour expiry.
- Tenant isolation on lead, activity, and suppression reads and writes.
- Duplicate domain, unsafe URL rejection, CSV row reporting.
- Status history for skip and reverse. Archive excluded from default lists.

#### Dependencies

Approved docs only. Local PostgreSQL via Docker Compose can start in this phase so later phases share it. Full Compose (Redis, Python, frontend) is a Phase 4 deliverable in the PRD; a partial Compose file is acceptable if it does not pretend the full one-command demo exists.

#### Deliverables

- Working local auth, onboarding, lead records, and pipeline.
- Prisma migration for the Phase 1 models.
- Tests listed above in CI, or a CI workflow that runs them.

#### Acceptance criteria

- AC-01.
- AC-02 except provider search.
- AC-07.
- AC-10 items for onboarding gate, profile edit, and password-reset links.
- Demo users are not required yet. If a demo flag exists, email and password changes for that account stay blocked.

#### Completion checklist

- [ ] Protected routes and API routes reject anonymous callers.
- [ ] Onboarding blocks application data routes.
- [ ] Passwords are hashed; hashes and reset tokens are never logged or returned.
- [ ] Leads without websites save and are flagged.
- [ ] Archived leads are hidden and restorable. Delete asks for confirmation.
- [ ] Do Not Contact is stored by domain and survives archive and delete.
- [ ] No Google SSO route or button that submits to a provider.
- [ ] Approved session, password-hash, reset-token, domain-normalization, and idempotency behavior matches the API and database contracts. Unspecified session lifetime/expiry, rotation/reset invalidation, CSRF transport, and idempotency retention remain explicit blockers; do not guess them.

---

### Phase 2 — Queue and website audit

**Objective.** Saving a lead with a website creates a durable job. The Node worker asks Python to audit the site under the approved limits. Findings are stored by Prisma. Research and scoring are not implemented yet.

**Maps to PRD section 14, phase 2.** Source estimate: about three weeks, rough.

**Features.** F-09 (job row, queue, status, retries, recovery), F-03, F-10 (SSRF, robots.txt, size and time limits).

#### Frontend tasks

- Job status on the lead: queued, running, completed, partial, failed.
- Audit findings with severity, affected URL, method, and time.
- "Could not check" is distinct from passed. Never render a failed check as a pass.
- Progress and the "Waking up the server" state when the API reports the Python service is waking.
- Re-run control can be present but must stay disabled until Phase 3 owns the full chain, unless it is explicitly limited to audit-only and labeled so. The approved user action is Re-run Analysis for the whole chain (PRD section 7.9). Prefer a disabled control over an audit-only action that the API does not define.

#### Backend tasks

- `Job` model writes from Express before enqueue. If Redis enqueue fails, return submission failure and do not claim the job is queued.
- Worker process starts beside Express (one Render service later). Locally it is a separate module in the same codebase.
- Worker calls Python, validates the payload, and persists `Audit`, `AuditCheck`, and `Finding` through Prisma.
- States: queued, running, completed, partial, failed. Timeout is failed with reason `timeout`. No cancel endpoint.
- Bounded retries. Startup reconciliation for stale queued and running jobs. Stale threshold and the crash window between database commit and enqueue are **OPEN DECISION**.
- `GET /jobs` and `GET /jobs/{jobId}` from API.md section 12.
- Audit read routes from API.md section 8.
- Do not call an LLM in this phase.

#### Python service tasks

Implement the approved audit behavior. Do not invent extra checks.

- HTTP fetch and HTML parse for links and SEO. Playwright only for the mobile-layout check and for pages that need JavaScript to show content.
- Checks: broken internal links, broken external links, title, meta description, headings, image alt text, sitemap, robots.txt, mobile viewport and overflow, page speed, HTTPS, certificate validity.
- PageSpeed Insights for speed. Playwright memory settings in REQUIREMENTS section 14.7. One browser per process, new context per audit, close pages and contexts, restart the browser after five audits or when memory is high.
- Concurrency: 1 on Render, 2 locally. Limits: 10 pages, depth 2, 15 seconds per page, 3 minutes total, 2 MB per page, 5 redirects.
- Respect robots.txt and per-domain rate limits. Do not bypass CAPTCHAs or logins.
- If memory is near the limit, return busy so the job retries.
- Health check so Express can wait up to about 90 seconds while the free instance wakes. The path is part of the Python contract **OPEN DECISION**.
- Shared-secret authentication. Reject missing or invalid secrets.
- No database credentials. No LLM client. No application business rules such as quotas, CRM, or scores.

**Conflict — speed fallback.** PRD section 7.2 says Playwright timings are a fallback when PageSpeed is unavailable. USER-FLOWS section 6.2 says an unavailable PageSpeed check is "Could not check." REQUIREMENTS section 14.7 says speed comes from PageSpeed, not from Lighthouse on the server. Do not implement a silent timing fallback. Leave the fallback as **OPEN DECISION** and return "Could not check" until the owner picks one behavior.

#### Database tasks

- Add Audit, AuditCheck, Finding, and Job as specified in DATABASE.md sections 4.3 and 4.7.
- New runs append history. They do not overwrite earlier audits.
- `verificationStatus` allowed values are **OPEN DECISION**. An unavailable check must still be stored so it cannot be read as a pass.
- Audit measurement JSON shape is **OPEN DECISION** (DATABASE section 12). Store only the approved checks.

#### API integration tasks

- Worker and Python share one versioned contract module once the **OPEN DECISION** is closed.
- SSRF on every hop: scheme, DNS, private and internal addresses, redirect revalidation, DNS rebinding. Safe errors with no internal IPs.
- Screenshot capture is P1. Do not add it.

#### Testing tasks

- SSRF cases: localhost, private IP, redirect to private IP, DNS rebinding fixture.
- Failed check is not persisted or displayed as passed.
- Partial audit keeps successful findings.
- Timeout marks the job failed.
- Python rejects calls without the shared secret.
- Peak memory is a pre-deploy measurement (REQUIREMENTS section 15), not a unit test. Target under about 400 MB.

#### Dependencies

Phase 1 lead and URL validation. Redis in Docker Compose. Python runtime and Playwright Chromium. Hosted Redis remains **OPEN DECISION**.

#### Deliverables

- End-to-end local audit for one public fixture site, with job status and stored findings.
- SSRF tests.
- Python service with no database URL in its environment example.

#### Acceptance criteria

- AC-03, except the full Re-run Analysis chain (Phase 3).
- AC-09 items for retries, timeout, URL and redirect tests, job survival across worker restart, and the memory target as a recorded measurement before deploy.
- A lead with no website still does not queue an audit.

#### Completion checklist

- [ ] API returns before the audit finishes.
- [ ] Job row exists in PostgreSQL even if Redis is flushed, and startup can requeue stale work.
- [ ] Python process has no Prisma client and no application database writes.
- [ ] Limits are configuration, not scattered constants.
- [ ] PageSpeed fallback conflict is still marked, not coded as an unapproved second speed engine.
- [ ] Logs omit page bodies, secrets, and internal addresses.

---

### Phase 3 — Research, scoring, analysis chain, and outreach

**Objective.** The analysis chain runs audit, then research, then scoring. The user can generate, edit, copy, and export a draft. Nothing is emailed.

**Maps to PRD section 14, phase 3.** Source estimate: about three weeks, rough.

**Features.** F-04, F-05, F-06, the rest of F-09 (ordered chain, score recalculation job, outreach job), F-10 (prompt injection and LLM output validation), and the quota reservation required before live model calls (F-12 enforcement; F-12 UI remains Phase 4).

**Sequencing note.** PRD places the usage UI and demo quotas in phase 4, and the chain in phase 3. REQUIREMENTS section 3.7 forbids unlimited automatic analysis. Live Groq, Gemini, and PageSpeed calls in this phase must check the approved limits (30/month, 10/day, 30 drafts/month) and the global daily budget switches. The Settings usage screen and demo quota can finish in Phase 4. This does not add a quota feature that the PRD does not already require.

#### Frontend tasks

- Lead detail layout from DESIGN.md section 6 item 4, without P1 screenshots as a working feature. If the layout reserves a preview area, show an explicit unavailable state rather than fake images.
- Research summary with source links, uncertain labels, and "Not found."
- Score, factor breakdown, top three reasons, incomplete state, rule version.
- Generate draft, edit subject and body, keep generated and edited text, copy and plain-text export, warn on unfilled placeholders, block generation when Do Not Contact is set.
- Re-run Analysis disabled while a chain is queued or running. Analyze for a lead that was never analyzed.
- Profile save shows that scores are recalculating and does not claim a new audit started.
- Do not ship tone, language, proposal, or follow-up controls as working MVP features (P1). DESIGN.md and the Stitch brief show them.

**Conflict — copying an old draft after Do Not Contact.** REQUIREMENTS block generation. DESIGN.md and the Stitch brief also block copying. USER-FLOWS section 12.3 says disable copy on old drafts. API.md section 18 leaves copy and export of an existing draft as **OPEN DECISION**. Disable generation now. Do not also disable copy and export unless the owner closes that decision. Surface the conflict in the UI task list rather than picking a side.

#### Backend tasks

- One `ANALYSIS` job sequences audit, research, and score. Partial audit continues. Failed audit runs research only when readable content was captured. Missing evidence makes the score Incomplete.
- Research uses LangChain.js. Groq primary, Gemini fallback. Prompts separate instructions from untrusted page text. Validate the schema. Reject claims whose citations are not in the captured pages. Do not let the model fetch URLs or choose the score.
- Scoring is deterministic TypeScript implementing SCORING-SPEC.md `v1`, including the worked 94-point example. The LLM may rephrase the top three reasons and must not change which three or their points.
- Profile updates enqueue `SCORE_RECALCULATION` only. Factor B is recalculated. Other factors are reused. This does not consume an analysis quota event.
- `OUTREACH_DRAFT` is a separate user-triggered job. Persist `originalSubject` and `originalBody` and the current editable pair. Include the opt-out line and sender-name and business-address placeholders.
- Re-run creates new audit, research, and score rows.
- Explanation refresh when the lead is next opened, per PRD section 7.4. If explanation generation fails, still return the numeric score and rule reasons (USER-FLOWS marks this proposed; it matches "the LLM must not determine the score").
- Quota reservation is idempotent under BullMQ redelivery. Provider rate limits wait and retry and are shown as waiting, not as success.
- Location match and related-industry match are **OPEN DECISION**. Factor B must not invent a city parser or industry taxonomy. Block those two sub-rules on the decision, or score them as not computable and Incomplete-or-zero only in the way SCORING-SPEC already allows for missing evidence, and record the gap. Do not silently map free text to cities.

#### Python service tasks

- Return bounded extracted content the worker needs for research: page URL, title, visible text excerpt, and the audit evidence already required. Excerpt length and page retention are **OPEN DECISION** (DATABASE section 12).
- Do not summarize the business and do not score the lead in Python.

#### Database tasks

- Add ResearchSummary, ResearchClaim, ResearchEvidence, LeadScore, OutreachDraft, UsageEvent.
- Score snapshot stores rule version, breakdown, top reasons, band, and incomplete flag.
- Bands: 60–100 Qualified, 40–59 Maybe, 0–39 Low.
- Usage events are append-only. Day and month window definitions are **OPEN DECISION**. Store `occurredAt` in UTC and keep the window rule in configuration once approved.

#### API integration tasks

- Wire API.md section 8 analysis, research, and score reads, and section 9 draft routes.
- `POST /leads/{leadId}/analysis` for Analyze and Re-run.
- Draft routes reject suppressed domains with the documented error.
- No send endpoint.

#### Testing tasks

- Every v1 scoring rule, speed double-count guard, unreachable site, 94-point example, maxima sum to 100.
- Prompt-injection fixture does not change the score or add an unsourced claim.
- Chain order and the failed-audit branch.
- Draft blocked for Do Not Contact. No outbound mail assertion.
- Profile edit does not create an analysis usage event.
- Duplicate job delivery does not double-charge quota or duplicate score rows for the same attempt.

#### Dependencies

Phase 2 audit output. Approved LLM keys in the environment, still optional in tests. SCORING-SPEC.md.

#### Deliverables

- One lead can go from save to score to copied draft on a local stack.
- Scoring unit tests.
- Research and draft outputs that cite stored evidence only.

#### Acceptance criteria

- AC-04, AC-05, AC-06.
- AC-10 chain items: ordered chain, failed audit still finishes with an incomplete score, re-run disabled while active, bulk limits respected once quota reservation is on.
- Changing the profile recalculates scores and does not re-run audits.

#### Completion checklist

- [ ] Numeric score is computed in code and covered by tests.
- [ ] LLM output that fails validation is rejected and does not overwrite a previous good summary.
- [ ] Draft generation is absent from the automatic chain.
- [ ] Original and edited draft text are both stored.
- [ ] Copy and export warn when placeholders are unfilled.
- [ ] Factor B geography and related-industry gaps are still marked OPEN DECISION.
- [ ] Live providers are off or quota-gated.

---

### Phase 4 — Discovery, analytics, quotas, demo, and release

**Objective.** A reviewer can open the demo, a user can search OpenStreetMap, the dashboard shows the approved metrics, quotas are visible, and the app can be deployed on the free stack.

**Maps to PRD section 14, phase 4.** Source estimate: about three weeks, rough.

**Features.** F-02 provider search, F-08, F-12 UI and global budget behavior, F-13, remaining F-10 tests, portfolio documentation and deployment.

#### Frontend tasks

- Discover Leads: search, attribution "© OpenStreetMap contributors", duplicate marks, select, import. Manual and CSV stay available when the provider fails.
- Dashboard KPIs and conversion rates from `GET /analytics/summary`. Zero denominators show "No data."
- Usage meter: analyses left today and this month, draft usage, reset time.
- Bulk confirmation copy: how many analyses will start and how many remain.
- Landing page with "Try the demo" and a demo banner. Demo users cannot open email or password editors that would succeed.
- "Waiting for AI capacity" when the API reports a provider wait.
- Stitch Reports page includes industry breakdown, PDF export, and date range. Those are P1 and are not on `GET /analytics/summary`. Do not add them as working controls. The MVP analytics surface is the dashboard summary.
- Recharts may render the approved funnel and counts. It is not a reason to add unapproved breakdown charts.

#### Backend tasks

- `POST /discovery/search` and `POST /discovery/import` using Overpass and Nominatim. Provider references are short-lived. Their storage lifetime is **OPEN DECISION**.
- Discovery failures return the documented 502 and must not break manual entry or CSV.
- `GET /analytics/summary` implements PRD section 7.7 exactly. "Reached" comes from status history. A later stage counts the earlier stages. Lost alone is not a reply. Won and Lost totals use current status. Archived and deleted leads are excluded.
- `GET /usage` and quota enforcement for the demo shared cap of 5 analyses per day.
- `POST /demo/session` and `GET /demo/status`. Lazy reset on the first request after 24 hours, scoped to the demo organization only. Locking details are **OPEN DECISION**.
- Global daily LLM token and PageSpeed budgets. Exact numbers are **OPEN DECISION** and must be configuration.
- Seed script, idempotent, demo-scoped, about 12 fictional leads across every pipeline stage, each with stored audit, research, score, and draft. Seed must not call live providers.

**Conflict — reply-rate wording.** USER-FLOWS section 6.7 says "further" means Meeting or Won. PRD section 7.7 and FR-08 say leads that reached Replied or later, and a lead that was Replied and then Lost still counts. Implement PRD and FR-08.

#### Python service tasks

No new product behavior. Confirm one-audit concurrency and the memory measurement on a 512 MB-class limit before the Render deploy.

#### Database tasks

- Seed and reset touch only the demo organization.
- Usage events survive lead deletion with `leadId` cleared, per DATABASE.md section 10.
- Job rows after lead delete are **OPEN DECISION**. Results of in-flight jobs must not attach to a deleted lead.

#### API integration tasks

- Frontend discovery, analytics, usage, and demo calls use only API.md.
- OSM attribution on every search result view.
- CORS limited to the frontend origin. Browser uses the same-site `/api/v1` rewrite.

#### Testing tasks

- Conversion fixtures: skip, reverse, Lost without reply, Replied then Lost, reopen Won, archive exclusion, zero denominator.
- Demo reset does not modify a normal user's rows.
- Demo credential change is rejected.
- Quota: 11th daily analysis does not start; the lead still saves as Not analyzed; confirmation above 10 leads.
- Provider failure test for discovery with manual create still succeeding.
- CI runs the security, scoring, conversion, and tenant suites.

#### Dependencies

Phases 1–3. Hosting checks in REQUIREMENTS section 15: hosted Redis, Resend to an unverified recipient, current Groq and Gemini limits, audit peak memory, Render private networking.

#### Deliverables

- `docker compose up` starts frontend, API with worker, Python service, Redis, and PostgreSQL, applies migrations, and seeds demo data.
- README with architecture diagram, setup, and a short demo walkthrough. `.env.example` with names and empty secrets.
- Deployed frontend on Vercel, API and worker on one Render service, Python on a second Render service, database on Neon, when the hosting checks are recorded.
- OpenAPI for the Express API (REQUIREMENTS section 3.8).

#### Acceptance criteria

- AC-02 provider search.
- AC-08.
- AC-11.
- AC-09 secrets, logs, and tenant tests.
- Reviewer path: Try the demo, open a sample lead, see audit, research, score, and draft without a live provider call.

#### Completion checklist

- [ ] README matches the running Compose file.
- [ ] Seed is repeatable and refuses to touch non-demo organizations.
- [ ] Quotas and reset times are visible.
- [ ] Hosting checks are written down with pass or fail. A failed check stays an OPEN DECISION, not a hidden workaround.
- [ ] No send-mail code path exists.
- [ ] P1 UI actions are absent or clearly disabled, not fake-successful.

---

## 4. Feature Dependency Map

```mermaid
flowchart TD
    F10["F-10 Security and validation"]
    F01["F-01 Authentication"]
    F11["F-11 Onboarding and fit profile"]
    F02["F-02 Lead discovery"]
    F07["F-07 CRM pipeline"]
    F09["F-09 Background jobs"]
    F03["F-03 Website audit"]
    F04["F-04 AI business research"]
    F05["F-05 AI lead scoring"]
    F06["F-06 AI outreach"]
    F12["F-12 Usage quotas"]
    F08["F-08 Analytics"]
    F13["F-13 Demo mode"]

    F10 --> F01
    F10 --> F03
    F10 --> F04
    F01 --> F11
    F11 --> F02
    F11 --> F05
    F02 --> F07
    F02 --> F09
    F09 --> F03
    F03 --> F04
    F04 --> F05
    F03 --> F05
    F12 --> F09
    F05 --> F06
    F07 --> F06
    F12 --> F06
    F07 --> F08
    F01 --> F13
    F07 --> F13
    F03 --> F13
    F04 --> F13
    F05 --> F13
    F06 --> F13
```

Reading the edges:

- F-10 is a precondition for authentication and for any outbound crawl or prompt.
- F-11 sits in front of lead and scoring fit. The API allows `/me/profile` before onboarding is complete and blocks other application routes.
- F-02 manual and CSV entry feed F-07 and F-09. OpenStreetMap is part of F-02 but is not required to build the lead record.
- F-03 depends on F-09 and a website lead. F-04 depends on captured content from F-03. F-05 depends on audit evidence, research evidence, and the fit profile.
- F-06 depends on evidence, the CRM Do Not Contact flag, and draft quota. It does not depend on a pipeline stage.
- F-08 depends on status history from F-07, not on AI.
- F-12 gates F-09 and F-06. Score recalculation is not an analysis.
- F-13 needs the data shapes of the earlier features so seeded rows look complete. It does not need live Python or LLM calls for browsing.

F-01 does not need Python. F-08 does not need Python or an LLM. F-03 needs Python. F-04 and F-06 need the Node LLM path. F-05 needs Node scoring code and may call the LLM only for wording.

---

## 5. Service Responsibility Matrix

### Frontend — `apps/frontend`

- Next.js, TypeScript, Tailwind CSS, shadcn/ui aligned to DESIGN.md.
- Screens, forms, navigation, and the states in USER-FLOWS.
- Calls Express `/api/v1` only.
- Does not open PostgreSQL, Redis, Python, Groq, Gemini, PageSpeed, Resend, or Overpass.

### Backend — `apps/backend`

- Express.js and TypeScript.
- Prisma and PostgreSQL writes, including writes from workers.
- Authentication, authorization, and organization scoping.
- Lead, CRM, discovery, quota, and job APIs.
- BullMQ workers in Node: orchestration, Python client, LangChain.js, rule-based scoring, draft generation.
- Validation and the SSRF policy for any URL the API accepts before it is sent to Python. Python repeats SSRF checks on every fetch. Both layers are required.
- OpenStreetMap and Resend clients.

### Data collection — approved path `apps/research-service`

The canonical Python service directory is `apps/research-service` (ARCHITECTURE section 4). Source code, configuration, tests, and service-specific documentation belong there. The Python service remains standalone and outside the pnpm workspace. There is one Python service, not two.

- Python, FastAPI, Pydantic, Playwright.
- Crawling, auditing, content extraction, PageSpeed call, robots.txt, resource limits.
- No application database writes. No LLM. No CRM, quota, or scoring decisions.

---

## 6. Agent Collaboration Workflow

### Manager / architect agent

- Reads the root `AGENTS.md` and the source document for the feature before assigning work.
- Splits work on service boundaries: UI, Express and workers, Python crawl.
- Rejects changes that add sending, SSO, a second database writer, or an LLM score.
- Records blockers as OPEN DECISION. Does not close them.
- Sends integration work only after the Express contract and, for audits, the Python contract are identified.

### Frontend agent

- Implements screens against API.md and DESIGN.md.
- Works alone on layout and component states using fixtures that are labeled mock data and are not imported by production API modules.
- Stops and integrates when the task needs a real job status, quota, or error code from Express.

### Backend agent

- Owns Prisma, Express, workers, scoring, and LLM calls.
- Can unit-test scoring without Python.
- Must integrate with the frontend for every new route and with Python for audit and extraction. Does not stub Python in a way that writes fake findings through Prisma in deployed code.

### Data collection agent

- Owns crawl and audit behavior inside the single Python service.
- Works alone on parsers and Playwright limits using fixture HTML.
- Integrates when the Node worker needs a response. Does not add database URLs to finish a task faster.

### QA / review agent

- Checks the feature Definition of Done and the acceptance criteria for that ID.
- Runs or writes the high-risk tests in ARCHITECTURE section 18.
- Treats a green UI with mocked audits as incomplete for F-03, F-04, and F-05.
- Files boundary violations (frontend calling Python, Python importing Prisma, draft sent by SMTP) as defects.

### Independent work vs integration

| Situation | Mode |
|---|---|
| Scoring rules, conversion math, URL validator | Independent unit tests |
| Visual components with labeled fixtures | Frontend alone |
| HTML parsers and Playwright limits | Python alone |
| Any persisted audit, research, score, or draft | Backend plus the producing service |
| Job status on a lead page | Frontend, backend, and Python together |
| Demo seed | Backend seed script; frontend only displays API data |

---

## 7. Feature Completion Definition

A feature is done when all of the following are true:

1. **Implementation complete.** The P0 behavior in REQUIREMENTS for that feature ID is present. P1 behavior is absent.
2. **Validation complete.** Inputs use the rules in REQUIREMENTS section 10 and API.md. Unsafe URLs never leave the process.
3. **Tests passed.** The tests named for that feature in this plan pass locally and in CI.
4. **API integration verified.** The frontend uses the Express route. Where Python is involved, the worker uses the approved contract and Prisma performs the write.
5. **UI states handled.** Loading, empty, error, success, partial, and "Could not check" or "Not found" where that feature produces them.
6. **Documentation updated.** If behavior changed an approved rule, the source document was updated with approval. Agents do not silently edit PRD, REQUIREMENTS, DESIGN, SCORING-SPEC, USER-FLOWS, ARCHITECTURE, DATABASE, or API.
7. **Acceptance criteria satisfied.** The matching AC items in REQUIREMENTS section 12 are checked.

Feature-specific done lines:

| Feature | Done when |
|---|---|
| F-01 | Register, sign in, sign out, and reset work. Passwords are hashed. Sessions expire safely once the session decision exists. |
| F-02 | Manual, CSV, and OSM search save leads. Duplicates are caught. No-website leads are flagged. Provider failure still allows manual entry. |
| F-03 | Automatic audit, visible job state, findings with URL and time, failed checks not marked passed, SSRF tests green. |
| F-04 | Summary, services, and customers cite captured pages or say not found. Invalid model output is rejected. |
| F-05 | Score matches v1 rules. Breakdown and top three reasons show. Profile edits recalculate Factor B only. |
| F-06 | User can generate, edit, copy, and export. Opt-out and placeholders exist. DNC blocks generation. No email is sent. |
| F-07 | Any-to-any stage moves record history. Notes and communication logs save. DNC is domain-scoped. |
| F-08 | Counts and rates match FR-08 on the fixtures, including skip, reverse, and empty data. |
| F-09 | Chain order holds. Jobs survive restart. Retries are bounded. Timeout is a failure. |
| F-10 | Authz, SSRF, prompt injection, and tenant tests exist and pass. Secrets stay in the environment. |
| F-11 | Onboarding is mandatory. Settings edits the same three lists. |
| F-12 | Daily and monthly analysis caps and the draft cap stop new work, show reset time, and still save the lead. |
| F-13 | Try the demo needs no registration. Sample leads look complete offline. Reset ignores other users. |

---

## 8. Risk Management

| Risk | Why it is real here | What to do |
|---|---|---|
| API contract mismatch | API.md is a proposed contract. The frontend and worker can drift. | Change a route only by updating the contract with approval. Add a test that asserts the documented status codes. |
| Database inconsistency | History, quota, and DNC must survive archive, delete, and redelivery. | Use the transactions in DATABASE.md section 10. Test duplicate delivery. |
| Python/Node integration failure | No PYTHON-API.md. Render services sleep. | Approve the contract before coding clients. Health-check and retry for about 90 seconds, then fail the job explicitly. |
| Redis/BullMQ job recovery | Hosted Redis is unverified. Free Redis may bill by command count. BullMQ polls. | PostgreSQL job rows are authoritative. Requeue stale jobs on startup. Record the hosted Redis check before deploy. |
| SSRF | The product fetches user-supplied URLs, then follows redirects. | Validate scheme, DNS, and every redirect in both Node and Python. Tests must cover private redirects. |
| Prompt injection | Page text is untrusted. | Isolate it from instructions. Schema-validate. Drop unsourced claims. The model has no tools and no score authority. |
| LLM provider failures | Free Groq and Gemini limits change. | Configurable budgets. Fallback provider. Wait and retry on rate limit. Keep prior research if the new call fails. |
| Free-tier hosting | Render sleeps after 15 idle minutes and has 512 MB. Neon compute suspends. Neon history is about six hours. | Waking state in the UI. One audit at a time. Pooled Neon connection and a short retry. Do not describe Neon history as a backup. |
| Memory and concurrency | Playwright on 512 MB. | Headless shell, one page at a time, image and font blocking, browser recycle, busy response when memory is high. Measure before deploy. |

---

## 9. Final MVP Release Checklist

### Functional verification

- [ ] The core workflow runs from lead save through score, then a separate draft.
- [ ] Demo browse needs no live OSM, PageSpeed, or LLM call.
- [ ] Pipeline moves, notes, and analytics match the fixtures.
- [ ] Quotas and the 10-lead confirmation behave as in FR-11.

### Security verification

- [ ] Tenant isolation tests pass.
- [ ] SSRF and redirect tests pass.
- [ ] Prompt-injection fixture does not change scores or instructions.
- [ ] Secrets are only in the environment. Logs are clean.
- [ ] Demo reset cannot see another organization.

### Integration testing

- [ ] Frontend to Express for each MVP route used by a screen.
- [ ] Worker to Python with the shared secret, including wake-up failure.
- [ ] Worker to Groq with Gemini fallback disabled in tests via stubs.
- [ ] Compose stack matches the hosted process split: API and worker together, Python separate.

### Deployment

- [ ] Vercel frontend with `/api/v1` rewrite.
- [ ] Render service for Express and the BullMQ worker.
- [ ] Render service for FastAPI and Playwright.
- [ ] Neon pooled Postgres.
- [ ] Hosted Redis decision recorded.
- [ ] CORS restricted to the frontend origin.

### Environment variables

Categories from ARCHITECTURE section 16, names not yet fixed:

- [ ] Postgres URL, Redis URL, public API origin, frontend origin, Python base URL, shared secret.
- [ ] Groq and Gemini credentials, model ids, budgets.
- [ ] PageSpeed key and daily budget.
- [ ] Resend key and reset-link settings.
- [ ] Session and hash settings once decided.
- [ ] Quota numbers, audit limits, CSV limits, concurrency, retry and stale-job settings.
- [ ] `.env.example` committed with empty values.

### Demo mode

- [ ] "Try the demo" on the landing page.
- [ ] About 12 leads, all stages, stored results and drafts.
- [ ] Banner and 24-hour lazy reset.
- [ ] Demo password and email changes rejected.
- [ ] Shared live analysis cap of 5 per day.

### README

- [ ] Architecture diagram, setup, demo script, and the free-tier limits as configuration.
- [ ] OpenAPI available.
- [ ] CI listed.

### Final acceptance criteria

AC-01 through AC-11 in REQUIREMENTS section 12 are the release gate. P1 items stay out. Hosting checks that failed stay listed as OPEN DECISION in the README so a reviewer knows what was not proven.

---

## 10. Decision Register

Rows prefixed **APPROVED** record owner-approved decisions; other rows remain open and block only the work named in the last column. Residual details stated in an approved row remain unresolved and must not be guessed.

| ID | Issue | Source | Blocks |
|---|---|---|---|
| OD-1 | Hosted Redis provider and BullMQ command use | REQUIREMENTS §15, ARCHITECTURE §8 | Production queue |
| OD-2 | Render private networking. Until it is verified, use HTTPS and the shared secret | REQUIREMENTS §14.6, ARCHITECTURE §11 | Production service-to-service network, not local HTTPS |
| OD-3 | Resend delivery to arbitrary recipients without a verified domain | REQUIREMENTS §15 | Calling password reset done in production |
| OD-4 | Current Groq, Gemini, and PageSpeed free limits and token budgets | REQUIREMENTS §15, ARCHITECTURE §14 | Production budget numbers |
| OD-5 | Peak memory of one audit on 512 MB | REQUIREMENTS §14.7 | Render page-limit setting |
| OD-6 | **APPROVED:** PostgreSQL-backed opaque sessions with CSRF protection. Session lifetime/idle-versus-absolute expiry, rotation, password-reset invalidation, and exact CSRF token transport remain unspecified | ARCHITECTURE §12, API.md §2, DATABASE §4.1 | Auth implementation; residual session details before production |
| OD-7 | **APPROVED:** Argon2id password hashing; one-hour, single-use, hash-only reset tokens | REQUIREMENTS §2.1, DATABASE §4.1 | None for algorithm/TTL; reset email delivery check remains OD-3 |
| OD-8 | Quota day and month: calendar or rolling, and timezone | ARCHITECTURE §14, API.md §13 | Quota enforcement correctness |
| OD-9 | Location canonical form for same city, region, and country | SCORING-SPEC §3, DATABASE §12 | Factor B location points |
| OD-10 | Related-industry mapping for the 5-point rule | SCORING-SPEC §3, DATABASE §12 | Factor B industry "related" points |
| OD-11 | **APPROVED:** canonical submitted-URL host; lowercase IDNA ASCII, no trailing dot/port, strip one `www.`, preserve other subdomains, do not merge shared hosts or use redirect host | DATABASE §4.2, §12 | Duplicate detection and DNC |
| OD-12 | Python HTTP contract: paths, health path, request and response fields. `PYTHON-API.md` is absent | ARCHITECTURE §6, DATABASE §4.3 | Worker and Python integration |
| OD-13 | Audit `verificationStatus` enum and whether "Could not check" is only an AuditCheck | DATABASE §4.3 | Audit persistence shape |
| OD-14 | Evidence excerpt length and page retention | DATABASE §4.4 | What Python returns and what Node stores |
| OD-15 | Job terminal state when a lead is archived or deleted; outbox between commit and enqueue; stale threshold; retry counts | ARCHITECTURE §9, DATABASE §4.7 | Job recovery edge cases |
| OD-16 | Demo reset lock and whether quota events survive reset | DATABASE §9 | Demo correctness under concurrency |
| OD-17 | **APPROVED:** durable idempotency keys scoped by workspace and operation; bind to request fingerprint and replay original response. Key format, fingerprint canonicalization, and retention/cleanup duration remain unspecified | API.md §1, DATABASE §4.7 | Safe retries; resolve key/fingerprint rules and retention before cleanup |
| OD-18 | Discovery `providerRef` lifetime | API.md §7 | Search-then-import |
| OD-19 | Copy and export of an existing draft after the domain is suppressed | API.md §18, DATABASE §4.6 | Outreach UI after DNC |
| OD-20 | **APPROVED:** exactly one workspace per user in MVP; preserve organization membership for future multi-tenancy; no workspace-management UI/API | REQUIREMENTS §1.4, DATABASE §5, §12 | None for MVP cardinality |
| OD-21 | **APPROVED:** opaque cursor pagination, query-bound cursor and stable sort with unique-ID tie-breaker. Per-route default ordering, score-null ordering, and snapshot consistency remain unspecified | API.md §4 | List API stability; resolve defaults and concurrent-change semantics before production |
| OD-22 | **APPROVED:** stable API error codes and configurable rate limits. Numerical thresholds and retry-header policy remain unspecified; do not invent values | API.md §3, §18 | Error-code mapping ready; numerical rate-limit policy before enforcement/deployment |
| OD-23 | PageSpeed unavailable: Playwright timings (PRD §7.2) or "Could not check" (USER-FLOWS §6.2 and REQUIREMENTS §14.7) | PRD, USER-FLOWS, REQUIREMENTS | Speed check failure behavior |
| OD-24 | Primary CTA color: DESIGN.md `#494BD6` versus Stitch brief `#6366F1` | DESIGN.md §2.2, Stitch brief §7 | Visual implementation |
| OD-25 | Score color thresholds: DESIGN.md 80/60 and Stitch 80/50 versus scoring bands 60/40 | DESIGN.md §2.3, Stitch brief §7, SCORING-SPEC §6 | Badge colors, not the numeric score |
| OD-26 | Navigation and routes: DESIGN.md sidebar versus USER-FLOWS §7 proposed routes. Route names are marked proposed | DESIGN.md §4, USER-FLOWS §7 | Information architecture |
| OD-27 | Kanban: DESIGN.md groups Won/Lost in one column; Stitch brief shows six columns. Status values stay six | ARCHITECTURE §19 | Board layout only |
| OD-28 | Motion library: DESIGN.md CSS durations versus Framer Motion in the Stitch brief | DESIGN.md §7, Stitch brief §10 | Animation implementation |
| OD-29 | Light mode toggle is in the Stitch brief and is not a PRD or REQUIREMENTS MVP feature | Stitch brief §5 | Whether light mode is built |
| OD-30 | **APPROVED:** `apps/research-service/` is the canonical Python service directory for code, configuration, tests, and service-specific documentation; Python remains outside pnpm | ARCHITECTURE §4, owner approval | None; follow canonical path |
| OD-31 | **APPROVED:** minimal pnpm workspace for TypeScript applications/shared package; Python research service remains standalone | ARCHITECTURE §4 | Project Foundation setup (not part of this documentation task) |
| OD-32 | Profile string canonicalization | API.md §6 | Fit matching |
| OD-33 | Operational backup beyond Neon's short history window | DATABASE §11 | Cannot be claimed as a backup |
| OD-34 | **APPROVED with OD-20:** one workspace per user in MVP; retain organization-based ownership for future multi-tenancy | DATABASE §5, §12 | None for MVP cardinality |

### Conflicts found in existing documentation

1. **Google sign-in and Remember me** appear on the Stitch login description and in DESIGN.md section 6. MVP auth is email and password. No SSO (ARCHITECTURE section 19).
2. **Mockup product scope.** Adjustable scoring weights, tone and language, PDF export, screenshots, industry and location reports, and sample limits such as 250 audits are not the approved MVP quotas or APIs.
3. **Kanban columns.** Five grouped columns versus six columns. Data model has six statuses.
4. **Primary color and score color scales.** DESIGN.md, the Stitch brief, and SCORING-SPEC.md disagree. Numeric bands in SCORING-SPEC.md win for the score value and label. Colors stay OD-24 and OD-25.
5. **Page speed fallback.** PRD allows Playwright timings. Later requirements say not to run Lighthouse and the user flow says "Could not check."
6. **Private network.** PRD section 7.8 says workers call FastAPI over a private network. REQUIREMENTS section 14.6 says private networking was not checked and specifies HTTPS plus a shared secret.
7. **Do Not Contact copy behavior.** Generation is forbidden. Copy blocking is required by design text and left open by API.md.
8. **Reply-rate gloss in USER-FLOWS section 6.7** is narrower than PRD section 7.7. Use the PRD.
9. **USER-FLOWS.md status line says Draft**, while its reading guide says proposed UX is part of the locked baseline. Unmarked behavior that repeats PRD and REQUIREMENTS is required. Proposed text that conflicts with those documents does not override them.
10. **Navigation.** DESIGN.md lists Reports, Website Audit, and AI Outreach as primary nav. USER-FLOWS section 7 lists Dashboard, Leads, Find leads, and Settings, and marks routes as proposed.
11. **Analytics formulas in USER-FLOWS** are marked proposed even though PRD and REQUIREMENTS already lock them. The locked formulas apply.
12. **Shadcn/ui and Recharts** are in REQUIREMENTS section 14.1 and are not repeated in the PRD stack table. They are approved by the requirements document. Framer Motion is only in the Stitch brief (OD-28).
13. **Confirmation-required status code.** API.md uses `409 CONFIRMATION_REQUIRED` when enabling DNC without confirmation and `400 CONFIRMATION_REQUIRED` when removing a suppressed domain without confirmation. The owner must approve a consistent status before clients assume one.

These conflicts remain open and must not be resolved by implementation changes without owner approval.
