# LeadPilot Backend — Agent Instructions

Read [AGENTS.md](../../AGENTS.md) first. Then read this file. Implement against [docs/API.md](../../docs/API.md), [docs/DATABASE.md](../../docs/DATABASE.md), [docs/SCORING-SPEC.md](../../docs/SCORING-SPEC.md), and [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md).

The backend is `apps/backend`. It is the Express API, the Prisma access layer, and the Node BullMQ worker. Those are separate modules. On Render they run in one service because the free tier has no separate worker service. Locally they share one codebase and may be one process or two, as long as the worker is not inside a request handler.

---

## 1. Backend Service Overview

The backend is the only public application API and the only writer of application data. It authenticates users, scopes every tenant query, stores leads and CRM history, decides quotas, creates jobs, calls OpenStreetMap and Resend, calls the Python service from the worker, calls Groq and Gemini through LangChain.js, calculates scores, and stores drafts.

It returns from lead-create and analysis requests as soon as the job row is saved and enqueue is attempted. It does not wait for a crawl or an LLM call inside the HTTP request.

## 2. Approved Stack

- Node.js with Express and TypeScript
- Prisma and PostgreSQL
- Redis and BullMQ
- LangChain.js for LLM calls
- Groq as the primary chat model, Google Gemini as the fallback
- Resend for password-reset email only
- HTTP client for Overpass, Nominatim, and the Python service

Do not add another ORM, another queue, or another model SDK. Do not add Playwright to Node. Browser automation stays in Python.

## 3. Folder Structure

Keep these roles in separate modules. Names can match the repo once it exists; the roles cannot be merged into one file as the app grows.

```text
apps/backend/
  src/routes/           HTTP routing only
  src/schemas/          Request and response validation
  src/services/         Business rules and transactions
  src/repositories/     Prisma queries, always organization-scoped
  src/workers/          BullMQ processors
  src/integrations/     Python client, LLM, OSM, Resend
  src/security/         URL and SSRF checks, password hashing, session helpers
  src/scoring/          Deterministic v1 score
```

Routes do not call Prisma directly. Workers do not parse HTTP. Scoring does not import LangChain. The LLM integration does not write the numeric score.

Shared response types used by the frontend go in `packages/shared` when both sides need them. Prisma types stay in the backend.

## 4. Express API Conventions

- Base path `/api/v1`.
- Follow API.md for paths, status codes, and bodies. Do not add a second route for the same action.
- Success: `200` read or update, `201` created, `202` accepted for the reset-request style responses documented that way, `204` delete with an empty body.
- Analysis and draft creation that only enqueue work use the status API.md gives for that route (`202` or `201` as written). Do not switch them.
- JSON is camelCase. Timestamps are UTC RFC 3339. IDs are UUIDs. Example prefixes in API.md (`lead_...`) are illustrative. Do not require a prefix unless you add one in the contract. Opaque UUID strings are the rule in API.md section 1.
- Error body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": [{ "field": "websiteUrl", "reason": "A public HTTP or HTTPS URL is required." }],
    "requestId": "..."
  }
}
```

- Never return stack traces, SQL, internal IPs, or secrets.
- Unknown JSON fields that would let a client set `organizationId`, role, score, or job status are rejected.
- List endpoints use opaque cursor pagination as specified in API.md. Bind cursors to sort/filter query and use the unique row ID as the final deterministic sort key. Scope every page query to the authorized organization.
- API error codes in API.md are stable. Return the documented code/status and error envelope; clients must not depend on message text.
- Documented MVP routes are in API.md sections 5 through 15. Section 16 is the exclusion list. Do not implement those endpoints.

## 5. Prisma and Database Rules

- Schema follows DATABASE.md. Do not add models for team roles, billing, inbox sync, or SSO.
- Migrations are committed SQL from Prisma. No production `db push`.
- UUID keys. `timestamptz` in UTC.
- Every tenant query includes the caller's `organizationId`, including nested audits, findings, research, scores, drafts, jobs, and activities.
- Transactions required for: lead create plus initial `NEW` history; status change plus history; analysis job plus quota reservation; draft persistence; demo reset.
- Append-only history for audits, research, scores, status, and activities. Profile recalculation inserts a new score row. It does not rewrite the old one.
- Unique constraints: normalized email, one `OrganizationMembership` per user in MVP, `(organizationId, normalizedDomain)` for leads when the domain is non-null, `(organizationId, normalizedDomain)` for suppressions, reset token hash, session-token hash, and `(organizationId, operation, key)` for idempotency records.
- Lead delete must not delete `SuppressedDomain`. Usage events remain, with `leadId` cleared if the lead row goes away.
- Use one canonical domain normalizer: submitted URL host, lowercase IDNA ASCII DNS name, no trailing dot or port, strip one leading `www.`, preserve other subdomains, and do not merge shared hosts or substitute a redirect host. Use it for leads and DNC.
- PostgreSQL opaque sessions are approved. Persist only a hash of the session token and revoke on logout. Session lifetime, idle-versus-absolute expiry, rotation, password-reset invalidation, and CSRF token transport remain unspecified.
- Persist idempotency keys by workspace and operation with a request fingerprint and original response. Same key/request replays; same key/different request returns `409 IDEMPOTENCY_CONFLICT`. This does not replace job recovery or enqueue reconciliation.
- `verificationStatus` values and audit JSON shape are OD-13. Store checks so a missing result cannot be read back as `passed`.

## 6. Authentication and Authorization

Approved method: email and password.

- Register creates the user, one organization, and one membership.
- Password length at least 10. No composition rules. Hash with Argon2id in `src/security`.
- Invalid login returns one generic `401 INVALID_CREDENTIALS`.
- Reset request returns the same `202` body whether or not the email exists. Store only a hash of the token. Single use. Demo accounts cannot complete a reset that changes their password, and cannot change email.
- Use PostgreSQL-backed opaque sessions with an `HttpOnly`, `Secure` in production, `SameSite=Lax` cookie and CSRF protection for state-changing cookie-authenticated requests. CSRF token transport/protocol, cookie name/local-development attributes, session expiry, rotation, and reset invalidation remain unspecified; do not omit CSRF or invent session rules.
- `GET /auth/session` returns `profileComplete` and `isDemo`.
- Protected routes require a session. Application routes other than profile read and write also require a completed profile (`403 ONBOARDING_REQUIRED`).
- Resolve the organization from membership. Never trust a client-supplied organization id.
- Cross-tenant access returns `404` when a `403` would confirm that the id exists.
- There is no admin role and no team invite.

Resend is used only to send the reset link. If Resend cannot send to arbitrary recipients (REQUIREMENTS section 15), report that check. Do not switch to another email product.

## 7. Request Validation

Validate every external payload before a service runs.

- Email format, password length, non-empty business name, non-empty notes.
- Website URLs: `http` or `https` only, then the SSRF checks in section 13 before any outbound use.
- Onboarding arrays: at least one non-empty string each. Canonicalization of those strings is **OPEN DECISION** (OD-32).
- Pipeline status: the six enum values only.
- CSV: file type, 1 MB, 100 rows, headers matched without case or extra spaces, required `Business Name`, optional `Website` and `Email`, other columns ignored. Report invalid rows. Do not import a malformed row. Neutralize spreadsheet formula prefixes if a cell is later exported.
- Field length limits: apply a configured maximum. Do not invent product copy limits that contradict API.md.
- Job and lead ids are UUIDs and must belong to the organization.

## 8. Business Logic

Put rules in services, not in route handlers.

Leads:

- Website optional. No website means no analysis job and `analysisStatus` of not analyzed.
- Duplicate domain in the same organization, including archived leads, is `409 DUPLICATE_DOMAIN`.
- Website change marks previous results stale and starts a new chain when quota allows.
- Archive sets `archivedAt` and excludes the lead from default lists and analytics. Restore does not start an analysis.
- Delete is permanent for the lead and its dependent results. In-flight results must not attach. The job row's terminal state is **OPEN DECISION** (OD-15).

Analysis chain:

- Order is audit, then research, then score.
- `partial` audit continues to research.
- `failed` audit runs research only when readable content was captured. The score is Incomplete when required evidence is missing.
- Re-run is rejected while a chain is queued or running.
- Outreach is a different job type. Never enqueue it from lead save.
- DNC does not block analysis. It blocks draft generation.

Scoring and research rules are in sections 11 and 12.

Quotas:

- Reserve one analysis for the whole chain. Redelivery must not reserve a second time for the same job.
- Over quota: save the lead, do not enqueue, return the reset information.
- More than 10 leads: return `409 BULK_CONFIRMATION_REQUIRED` with counts when `analysisDecision` is absent. `skip` saves them as Not analyzed. Use a distinct idempotency key when the final request body adds `analysisDecision`; retries of an unchanged final request reuse that key. The precise confirmation-token strategy remains open.
- Profile recalculation does not write an `ANALYSIS` usage event.
- Draft generation writes a draft usage event.
- Global LLM and PageSpeed waits stay queued and surface as waiting. Budget numbers are configuration and **OPEN DECISION** (OD-4).
- Day and month windows are **OPEN DECISION** (OD-8). Store events in UTC. Do not hard-code a timezone and call it approved.

CRM:

- Any status to any status. Insert history. Reaching a later stage does not rewrite earlier history. Analytics infers "reached" at read time.
- Activities are `note` or `communication`. Editing or deleting activities is not an MVP feature.
- DNC is `SuppressedDomain` for the normalized domain. Enabling it applies to every lead in the organization with that domain. Disabling requires `confirmed: true`.

Analytics:

- Implement PRD section 7.7 and FR-08, not the shorter gloss in USER-FLOWS section 6.7.
- Overall conversion: current Won / total leads added.
- Reply rate: reached Replied or later / reached Contacted or later. Replied then Lost counts. Lost alone does not.
- Stage rates: Contacted to Replied, Replied to Meeting, Meeting to Won, using reached history.
- A later stage implies the earlier ones. New straight to Meeting counts as Contacted, Replied, and Meeting.
- Won and Lost counts use the current status.
- Exclude archived and deleted leads.
- Zero denominator: `value: null`, `state: "no_data"`.
- No date-range or industry breakdown parameters. Those are not in `GET /analytics/summary`.

Demo:

- `POST /demo/session` starts the shared demo session and does not return a password.
- Lazy reset after 24 hours, only demo-owned rows. Locking is **OPEN DECISION** (OD-16). Two concurrent resets must not corrupt non-demo data. If you cannot guarantee that without the decision, stop and report it before writing the reset.
- Demo live analysis cap is 5 per day, shared.
- Seed is idempotent, creates about 12 fictional leads across all six stages, and includes stored audit, research, score, and draft rows. It must not call Python or an LLM.

Discovery:

- Overpass and Nominatim only. No `duckduckgo-search`.
- Results are not saved until import. Include attribution.
- Provider down: `502 DISCOVERY_PROVIDER_UNAVAILABLE`. Manual create and CSV still work.
- `providerRef` lifetime is **OPEN DECISION** (OD-18).

## 9. BullMQ and Redis

- Create the PostgreSQL `Job` row before enqueue. If enqueue fails, return `503 JOB_SUBMISSION_FAILED` and do not tell the client the job is queued.
- Payload carries ids and small options. It does not carry secrets or full HTML.
- Job types: `analysis`, `score_recalculation`, `outreach_draft`.
- Visible statuses: `queued`, `running`, `completed`, `partial`, `failed`.
- Timeout becomes `failed` with reason `timeout`. There is no cancel route.
- Retries are bounded with backoff. Retries must be idempotent.
- On startup, requeue jobs left `queued` or `running` past the stale threshold. The threshold and the outbox between commit and enqueue are **OPEN DECISION** (OD-15). Implement a single reconciliation function and keep the threshold in configuration. Do not pretend a guessed threshold is the approved product number.
- Hosted Redis is **OPEN DECISION** (OD-1). Local Redis comes from Docker Compose. Do not add a second queue product to avoid the check.
- Worker concurrency for audits follows the Python limit: one hosted audit at a time, two locally. The Node side must not fan out more audit calls than that.

## 10. Python Service Integration

- Call the Python service only from the worker, over HTTPS, with the shared-secret header.
- Reject and do not persist a response that fails schema validation.
- Python has no database access. Persist audits, checks, findings, and extracted evidence with Prisma after validation.
- Before failing a job because Python is down, retry health for up to about 90 seconds so a sleeping Render service can wake. Then fail explicitly.
- The URL paths and JSON fields are **OPEN DECISION** (OD-12). `PYTHON-API.md` does not exist. Keep the client in `src/integrations` and do not copy path strings into workers and tests separately.
- Do not send the Python service an unrestricted URL. Apply SSRF checks in Node first. Python checks again.
- PageSpeed is called by Python, not by the Express request path. The fallback when PageSpeed is missing is **OPEN DECISION** (OD-23). Until it is closed, store the speed check as could not check. Do not invent a Node-side Lighthouse run.

## 11. LangChain and LLM Integration

- All LLM calls are in the worker, through LangChain.js.
- Order: Groq, then Gemini if Groq fails or is unavailable. Model ids and token budgets are configuration.
- Tasks that may call the model: research summary, score explanation, outreach draft. Nothing else.
- System instructions and page text are separate. Page text is data. The prompt tells the model to ignore instructions inside the page.
- Ask for a structured object. Validate it. Drop claims whose source URL is not in the captured page set. Missing facts are `not_found`. Do not substitute a guess.
- The model has no tool that fetches URLs, runs code, or writes the database.
- If the model fails, keep the previous research or draft. A failed explanation still leaves the numeric score and the rule-based top three reasons in place.
- Outreach prompt input is the stored audit findings and research claims, plus DNC state. Re-check DNC immediately before persisting a new draft.
- Every draft includes a standard opt-out line and placeholders for sender name and business address.
- Store `originalSubject` and `originalBody` separately from `currentSubject` and `currentBody`.
- Copy and export warn when placeholders remain. Whether DNC also blocks copy of an old draft is **OPEN DECISION** (OD-19). Generation stays blocked either way.
- Do not log prompts that contain secrets. Avoid logging full page text.

## 12. Scoring Engine

Implement SCORING-SPEC.md version `v1` in `src/scoring` as pure functions.

| Factor | Max |
|---|---|
| A. Website problems | 40 |
| B. Fit | 30 |
| C. Activity | 20 |
| D. Public contact | 10 |

Rules:

- HTTPS missing or invalid certificate: 10.
- No viewport or mobile overflow: 10.
- Speed: PageSpeed mobile below 50, or LCP over 4 s: 10. Alternative band, score 50–89 or LCP 2.5–4 s: 5. Never both.
- Broken links: 5 or more is 6, 1 to 4 is 3.
- Missing title, meta description, or H1: 4, once.
- Industry: target 10, related 5, else 0. Related mapping is **OPEN DECISION** (OD-10). Do not invent a taxonomy. Until it exists, do not award the 5 points.
- Location: same city 10, region 6, country 3, else 0. Canonical location is **OPEN DECISION** (OD-9). Do not geocode with a new provider. Until the decision exists, do not award location points from a guessed parser.
- Service match: a listed service that can fix a Factor A finding is 10. An unmapped service with a finding is 5. Map "web", "development", or "design" to HTTPS, mobile, speed, and broken links. Map "SEO" to SEO, speed, and mobile.
- Activity: recent copyright or dated post 8, home page loads 4, social links present 4, address or hours on the site or in OSM 4. Links only. Do not scrape social networks.
- Contact: public business email 6, phone 2, contact form 2. Never guess personal addresses.
- Unreachable site: Factor A is 0 and the score is Incomplete.
- Missing evidence is 0. Missing audit or research evidence marks Incomplete. Missing industry or location is 0 and is listed, and does not by itself mark Incomplete.
- Top three reasons: highest points, tie-break by the order in the spec. Code chooses them.
- Bands: 60–100 qualified, 40–59 maybe, 0–39 low.
- Persist rule version, breakdown, reasons, incomplete flag, and optional explanation text.
- The worked example totals 94. Unit tests must cover it, each rule, both speed bands, and the four maxima summing to 100.
- Point values may be configuration only if a change still respects the factor maxima and the spec. Do not change the maxima.

Profile edits recalculate Factor B only and reuse the other factors from the latest evidence. They do not crawl again.

## 13. Security and SSRF Protection

Apply this to every user or provider URL before it is stored for fetch or passed to Python, and require Python to repeat it:

- Parse the URL. Allow only `http` and `https`.
- Reject credentials in the URL, localhost names, and unsupported schemes.
- Resolve DNS and check every returned address. Reject loopback, private, link-local, multicast, reserved, and internal ranges.
- Connect only to an address that was just validated, to limit DNS rebinding.
- Follow at most 5 redirects. Validate each target the same way.
- Return a safe `422 UNSAFE_URL` with no internal address in the message.
- Cap response size at 2 MB per page via the Python contract. Do not pull a full body into the API process to "preview" a site.
- Rate-limit auth, reset, and discovery routes using configurable thresholds. Numerical values and `Retry-After` policy remain **OPEN DECISION** (OD-22); do not invent or scatter thresholds.
- Organization checks on every read and write, including exports and job status.
- Demo reset queries are hard-scoped to the demo organization id.

## 14. Error Handling

- Validation errors are `400` or `422` as API.md assigns.
- Auth failures are `401`. Forbidden demo or onboarding cases are `403`.
- Conflicts (duplicate, active job, confirmation required) are `409`.
- Dependency failures are `502` or `503` as documented. Do not convert them to `200` with an empty audit.
- Job processor errors mark the job `failed` or leave it waiting when the failure is provider capacity. They must not delete the lead.
- Log the `requestId` and the safe error code.

## 15. Logging

Log method, path, status, duration, request id, job id, organization id, job transition, and attempt count.

Do not log passwords, token values, cookie headers, the shared Python secret, LLM keys, PageSpeed keys, Resend keys, or raw HTML.

## 16. Testing

Use unit tests for scoring, URL classification, and conversion math. Use database integration tests for tenancy, history, quota idempotency, and DNC survival across delete.

Required cases:

- The 94-point score and the incomplete unreachable site.
- Redirect to a private IP is blocked.
- User A cannot read user B's lead, audit, draft, or job.
- Analysis chain does not create a draft.
- Second delivery of the same job does not create a second analysis usage event.
- Reply-rate fixture: Replied then Lost counts; Lost from New does not.
- Reset request for an unknown email matches the known-email response shape.

Stub Python and the LLM in these tests. Do not call live providers.

## 17. Database Migration Rules

- Edit the Prisma schema, generate a migration, and commit both.
- Review the SQL for foreign keys, unique nullable domains, and indexes from DATABASE.md section 6.
- Do not edit a migration that has already been applied to a shared database. Add a new one.
- Seed is a script, not a migration.
- Neon is not a long-term backup. Do not write a migration that assumes point-in-time restore beyond the host window.
- Account deletion is P1. Do not add cascade deletes from user to organization "for later" without the requirement.

## 18. Forbidden Actions

- Do not let Python, the frontend, or a migration script outside this service become a second writer.
- Do not call the LLM from a route handler on the request/response cycle for research or drafts. Queue a job.
- Do not let the model return the official score.
- Do not send outreach with Resend or any other mailer.
- Do not add SSO, billing, team roles, or the API.md section 16 endpoints.
- Do not disable SSRF checks for local convenience against user-supplied hosts. Tests may use explicit fixtures and a test double.
- Do not log or return secrets.
- Do not swallow a failed check into a pass.
- Do not change scoring maxima or band cutoffs.
- Do not implement related-industry or city matching by guessing.
- Do not add Playwright or a headless browser to the Node service.
- Do not store full page bodies until OD-14 is approved. Store bounded evidence only.
- Do not commit `.env` files.

## 19. Definition of Done

- The route matches API.md, including error codes.
- Writes go through Prisma and are organization-scoped.
- The worker path is idempotent and does not hold the HTTP request open.
- SSRF and auth tests cover the change when it accepts a URL or a protected id.
- Scoring changes include the spec tests.
- Quota and DNC behavior stay intact.
- Configuration holds limits that the docs say are configurable.
- OPEN DECISIONS touched by the change are named in the hand-off and are not marked resolved.
- No frontend or Python database code was added to finish the task.
