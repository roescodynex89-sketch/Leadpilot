# LeadPilot Express API Contract

**Status:** MVP contract derived from the approved product requirements and user flows. Routes and envelope conventions are a proposed technical contract, not evidence that the API is implemented. **OPEN DECISION** items are called out explicitly.

## 1. Scope and conventions

- **API:** Express.js + TypeScript.
- **Version/base path:** `/api/v1`. Production browser traffic uses the Vercel same-site rewrite `/api/v1/*` to Express. Direct service URL is deployment-specific and remains **OPEN DECISION**. Local base URL is `http://localhost:<configured-api-port>/api/v1`.
- **Content types:** JSON request/response by default; `multipart/form-data` for CSV import; `text/plain; charset=utf-8` for draft export.
- **Time:** RFC 3339 UTC timestamps.
- **IDs:** opaque UUID strings (type-prefixed short forms in examples are illustrative only). Never accept an organization ID from a client as authorization.
- **Authentication:** email/password with a PostgreSQL-backed opaque session cookie and CSRF protection; see Authentication below. No OAuth/Google SSO endpoint is in MVP.
- **Writes:** all API mutations and worker result writes are performed by Node.js through Prisma. Browser never calls Python, Redis, PostgreSQL, LLM providers, PageSpeed or OSM directly.
- **Protected resources:** every request independently authenticates, checks onboarding where appropriate, resolves the caller's organization membership, and scopes the resource query to that organization. UI checks are not authorization.
- **Success status:** `200` read/update, `201` created, `202` accepted/queued, `204` successful deletion with no response body.
- **Idempotency:** `Idempotency-Key` is required on requests that create leads, import leads, create jobs, or append status/history effects. The client creates a new opaque key per logical operation and reuses it only for retries of the same request. Keys are durable and scoped to the authenticated workspace and operation. Same key and same canonical request replays the original status/body; same key with a different request returns `409 IDEMPOTENCY_CONFLICT`. A missing/empty key on a required operation returns `400 VALIDATION_ERROR`. See the persistence and recovery boundary in [DATABASE.md](./DATABASE.md).

### API decisions not fixed by source docs

The precise public Render URL, session lifetime and idle-versus-absolute expiry, CSRF token transport, rate-limit thresholds/retry policy, idempotency-record retention/key format/fingerprint canonicalization, import confirmation token strategy, per-route default list ordering, score-null ordering/snapshot consistency for cursors, and time-window timezone remain **OPEN DECISION**. This document defines the approved session, cursor-pagination, error-code, and idempotency behavior without inventing those remaining values.

## 2. Authentication and session

After register/login/demo entry, Express sets a server-managed opaque session cookie backed by a PostgreSQL session row. Store only a cryptographic hash of the session token. Set the cookie `HttpOnly`, `Secure` in production, and `SameSite=Lax`; browser calls use credentials through Vercel's `/api` rewrite. Every state-changing cookie-authenticated request requires CSRF protection. Logout revokes the server session and clears the cookie. Passwords are at least 10 characters and hashed with Argon2id.

Reset tokens are single-use, stored only as a hash, and expire one hour after issuance. Successful reset invalidates other outstanding reset tokens for the account.

**OPEN DECISION:** session lifetime and idle-versus-absolute expiry, rotation, password-reset invalidation, CSRF token transport/protocol, and exact cookie name/local-development attributes. Do not invent session rules or omit CSRF protection while these details are being resolved.

All authenticated endpoints below require a valid session unless marked **Public**. For application-data endpoints, onboarding must also be complete; `/me/profile` remains available to complete onboarding. Demo account email/password changes are forbidden.

## 3. Request/response and error format

JSON object requests and responses use `camelCase`. Nullable values are returned as `null`; absent optional properties may be omitted. Responses include no password hash, reset secret, cookie/session token, internal IP, secret, or raw full-page capture.

Proposed consistent error shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": [
      { "field": "websiteUrl", "reason": "A public HTTP or HTTPS URL is required." }
    ],
    "requestId": "req_01J..."
  }
}
```

`details` is optional and contains only safe field/rule information. The API must not return stack traces, database details, private-network addresses or provider secrets. `requestId` correlates with safe server logs.

| HTTP | Meaning |
|---|---|
| `400` | Malformed request, invalid query/path or invalid JSON |
| `401` | Missing/expired/invalid authentication |
| `403` | Authenticated but action prohibited (including demo-account restrictions or incomplete onboarding where contract requires) |
| `404` | Missing resource or safe not-found for an object outside caller scope |
| `409` | Duplicate/conflict, active job, bulk confirmation required, or idempotency conflict |
| `413` | Request or CSV exceeds configured size |
| `415` | Unsupported content type/file type |
| `422` | Syntactically valid request violates domain rules (unsafe URL, DNC, quota-specific rule, no website, invalid CSV rows) |
| `429` | API request rate limit; includes safe retry information |
| `500` | Unexpected server failure |
| `502` / `503` | Required dependency unavailable or job submission could not be accepted |

Error codes referenced below are the stable MVP API codes. Use the same code for the same failure across routes; do not parse human-readable messages in clients. A changed payload under an existing idempotency key returns `409 IDEMPOTENCY_CONFLICT`. Record a response only with the corresponding committed operation effects; a failed enqueue must not be stored as successful acceptance. Rate-limit thresholds are configurable by route/category and must not be hard-coded in handlers. Their numerical values and `Retry-After` policy remain **OPEN DECISION**; a rate-limited response uses `429 RATE_LIMITED`.

## 4. Validation, pagination, filtering and sorting

- Every paginated list endpoint uses opaque cursor pagination, defines a deterministic default order, and appends the unique row ID as the final tie-breaker. Bind the cursor to the effective filters/order and the authenticated organization; reject malformed or query-mismatched cursors with `400 INVALID_QUERY`.
- Reject unknown/invalid enum values and malformed UUIDs.
- Trim required user-entered strings; reject empty business names/notes. Apply configured field lengths.
- Website URLs accept only HTTP/HTTPS and must pass DNS/IP, redirect and SSRF validation before any request.
- Lead domains are normalized server-side. Duplicate detection is scoped to the caller's organization and includes archived leads.
- Onboarding services, target industries and target locations each require at least one non-empty value.
- CSV: `.csv`/text CSV only, maximum 1 MB and 100 rows; headers are case-insensitive with extra spaces ignored; required `Business Name`; optional `Website` and `Email`; other columns ignored. Validate each row, normalize domains, report invalid/duplicate rows, and do not silently import malformed rows.
- Audit limits are server configuration: 10 pages, depth 2, 15 seconds/page, 3 minutes total, 2 MB/page and 5 redirects. Worker concurrency: one hosted audit on Render, two locally, configurable.
- Lead list query supports `limit` (default 25, max 100), `cursor`, `status`, `q`, `industry`, `location`, `hasWebsite`, `analysisStatus`, `minScore`, `includeArchived`, and `sort` (`createdAt`, `updatedAt`, `name`, `score`) with `order` (`asc`, `desc`). Filtering/sorting remains organization-scoped.
- The cursor must not expose internal tenant data. Use deterministic ordering by the requested sort value followed by the unique row ID in the same direction as a tie-breaker. Every page query remains organization-scoped. Null ordering for score-sorted results and snapshot consistency while rows change remain unspecified.
- Lead search results are external candidate data, not saved leads, until the user imports selected results.

## 5. Authentication endpoints

### `POST /auth/register` — Public

Create a password account, its single-user workspace and session. Onboarding is required before application-data routes.

Request:
```json
{ "email": "alex@example.com", "password": "correct horse battery" }
```
Validation: valid email; password minimum 10 characters; email unique after normalization; demo account cannot be created through this route.

Response `201`:
```json
{
  "user": { "id": "usr_...", "email": "alex@example.com" },
  "profileComplete": false,
  "next": "/onboarding"
}
```
Sets the approved PostgreSQL-backed opaque session cookie.

Errors: `400 VALIDATION_ERROR`, `409 EMAIL_ALREADY_REGISTERED`, `429 RATE_LIMITED`, `500 INTERNAL_ERROR`.

### `POST /auth/session` — Public

Sign in and start a session.

Request:
```json
{ "email": "alex@example.com", "password": "correct horse battery" }
```
Response `200`:
```json
{
  "user": { "id": "usr_...", "email": "alex@example.com" },
  "profileComplete": true
}
```
Sets session cookie. Invalid email/password use the same safe error.

Errors: `400 VALIDATION_ERROR`, `401 INVALID_CREDENTIALS`, `429 RATE_LIMITED`, `500 INTERNAL_ERROR`.

### `GET /auth/session` — Authenticated

Return current session identity and onboarding state.

Request: no body.

Response `200`:
```json
{
  "user": { "id": "usr_...", "email": "alex@example.com" },
  "profileComplete": true,
  "isDemo": false
}
```

Errors: `401 UNAUTHENTICATED`.

### `DELETE /auth/session` — Authenticated

Invalidate the current session and clear its cookie.

Request: no body.

Response: `204`.

Errors: `401 UNAUTHENTICATED`.

### `POST /auth/password-reset-requests` — Public

Request a single-use, expiring password-reset link. Response must not reveal whether the email is registered.

Request:
```json
{ "email": "alex@example.com" }
```
Response `202` (same whether account exists):
```json
{ "message": "If an account exists, a reset link has been sent." }
```

Errors: `400 VALIDATION_ERROR`, `429 RATE_LIMITED`, `503 EMAIL_UNAVAILABLE` only when request processing itself cannot be accepted; response must not disclose account existence.

### `POST /auth/password-resets` — Public

Consume a single-use reset token and set a new password.

Request:
```json
{ "token": "one-time-secret-from-email", "newPassword": "a new long password" }
```
Validation: token valid, unused and unexpired; password minimum 10 characters.

Response `200`:
```json
{ "message": "Password updated. Please sign in." }
```

The reset token is consumed atomically and cannot be reused. Whether existing authenticated sessions are invalidated by a password reset remains an **OPEN DECISION**.

Errors: `400 VALIDATION_ERROR`, `422 RESET_TOKEN_INVALID_OR_EXPIRED`, `429 RATE_LIMITED`.

## 6. Onboarding and profile endpoints

### `GET /me/profile` — Authenticated

Read fit profile and completion state. Available before onboarding completion.

When onboarding has not been completed and no profile exists, return `profile: null` and `complete: false`.

Response `200`:
```json
{
  "profile": {
    "services": ["Web development", "SEO"],
    "targetIndustries": ["Dental"],
    "targetLocations": ["Austin, TX"]
  },
  "complete": true,
  "updatedAt": "2026-12-09T12:00:00Z"
}
```

Errors: `401 UNAUTHENTICATED`.

### `PUT /me/profile` — Authenticated

Create/replace the fit profile during onboarding or Settings. Saving changes schedules score recalculation only; it does not trigger audits/research and does not consume analysis quota.

Request:
```json
{
  "services": ["Web development", "SEO"],
  "targetIndustries": ["Dental", "Restaurants"],
  "targetLocations": ["Austin, TX"]
}
```
Validation: all three arrays contain at least one non-empty value. Duplicate/canonicalization rules for profile strings are **OPEN DECISION**.

Response `200`:
```json
{
  "profile": {
    "services": ["Web development", "SEO"],
    "targetIndustries": ["Dental", "Restaurants"],
    "targetLocations": ["Austin, TX"]
  },
  "complete": true,
  "scoreRecalculation": { "status": "queued", "jobCount": 3 }
}
```

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `403 DEMO_ACCOUNT_RESTRICTED`, `503 JOB_SUBMISSION_FAILED`.

## 7. Lead CRUD and search

### `POST /leads` — Authenticated, onboarding complete

Create one manual lead. Saving a valid website lead automatically queues the analysis chain when quota permits; no-website leads are saved without analysis.

Request:
```json
{
  "name": "Northstar Dental",
  "websiteUrl": "https://northstar.example",
  "industry": "Dental",
  "location": "Austin, TX",
  "businessEmail": "hello@northstar.example",
  "businessPhone": null
}
```
`websiteUrl`, industry, location and contacts are optional. Validate domain and check duplicate before create.

Response `201`:
```json
{
  "lead": {
    "id": "lead_...",
    "name": "Northstar Dental",
    "websiteUrl": "https://northstar.example",
    "normalizedDomain": "northstar.example",
    "status": "new",
    "archivedAt": null,
    "doNotContact": false,
    "analysisStatus": "queued",
    "createdAt": "2026-12-09T12:00:00Z"
  },
  "job": { "id": "job_...", "type": "analysis", "status": "queued" }
}
```
For a lead without website, `analysisStatus` is `not_analyzed` and `job` is `null`. If quota is exhausted, save lead as `not_analyzed`, return `job: null` and include quota/reset details.

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `403 ONBOARDING_REQUIRED`, `409 DUPLICATE_DOMAIN` (includes existing lead ID only within caller's workspace), `422 UNSAFE_URL`, `429 RATE_LIMITED`, `503 JOB_SUBMISSION_FAILED`.

### `GET /leads` — Authenticated, onboarding complete

List/filter/sort tenant-owned leads. Archived leads are excluded unless `includeArchived=true`.

Query: `limit`, `cursor`, `status`, `q`, `industry`, `location`, `hasWebsite`, `analysisStatus`, `minScore`, `includeArchived`, `sort`, `order`.

Response `200`:
```json
{
  "items": [
    {
      "id": "lead_...",
      "name": "Northstar Dental",
      "websiteUrl": "https://northstar.example",
      "normalizedDomain": "northstar.example",
      "industry": "Dental",
      "location": "Austin, TX",
      "status": "new",
      "doNotContact": false,
      "analysisStatus": "completed",
      "latestScore": { "value": 82, "band": "qualified", "incomplete": false },
      "createdAt": "2026-12-09T12:00:00Z"
    }
  ],
  "page": { "nextCursor": null, "hasMore": false }
}
```

Errors: `400 INVALID_QUERY`, `401 UNAUTHENTICATED`, `403 ONBOARDING_REQUIRED`.

### `GET /leads/{leadId}` — Authenticated

Read one lead and current related status/DNC/analysis summary.

Response `200`:
```json
{
  "lead": {
    "id": "lead_...",
    "name": "Northstar Dental",
    "websiteUrl": "https://northstar.example",
    "normalizedDomain": "northstar.example",
    "industry": "Dental",
    "location": "Austin, TX",
    "businessEmail": "hello@northstar.example",
    "businessPhone": null,
    "status": "new",
    "archivedAt": null,
    "doNotContact": false,
    "analysisStatus": "completed",
    "latestAuditId": "audit_...",
    "latestResearchId": "research_...",
    "latestScore": { "id": "score_...", "value": 82, "band": "qualified", "incomplete": false },
    "createdAt": "2026-12-09T12:00:00Z",
    "updatedAt": "2026-12-09T12:00:00Z"
  }
}
```
All nested records are organization-scoped. A matching DNC suppression is returned as `doNotContact: true`, including after lead re-import.

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `PATCH /leads/{leadId}` — Authenticated

Update name, website URL, industry, location, business email or phone. Changing website marks old analysis as stale and queues a new ordered chain; unchanged website does not trigger it. Do not accept `organizationId`, status or DNC as fields here.

Request:
```json
{ "name": "Northstar Dental Clinic", "websiteUrl": "https://northstar.example", "businessEmail": "team@northstar.example" }
```
Response `200`:
```json
{
  "lead": { "id": "lead_...", "name": "Northstar Dental Clinic", "websiteUrl": "https://northstar.example", "status": "new" },
  "previousResults": "stale",
  "job": null
}
```
When the URL changes and analysis is permitted, `job` contains its queued job; if not permitted, lead remains saved and `analysisStatus` is `not_analyzed`.

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 DUPLICATE_DOMAIN`, `422 UNSAFE_URL`, `503 JOB_SUBMISSION_FAILED`.

### `POST /leads/{leadId}/archive` — Authenticated

Archive/hide a lead and exclude it from analytics; its data and DNC suppression remain. In-flight work must not attach results after the lead is unavailable.

Request: no body.
Response `200`: `{ "id": "lead_...", "archivedAt": "2026-12-09T12:00:00Z" }`.

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `POST /leads/{leadId}/restore` — Authenticated

Restore an archived lead; it becomes visible and is included in analytics again. This endpoint does not implicitly rerun analysis.

Request: no body.
Response `200`: `{ "id": "lead_...", "archivedAt": null }`.

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 LEAD_NOT_ARCHIVED`.

### `DELETE /leads/{leadId}` — Authenticated

Permanently delete the lead after client-side confirmation. Dependent lead history/results are removed or invalidated. Organization-level DNC suppression by normalized domain is retained.

Request: no body.
Response: `204`.

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`. Deletion does not require waiting for a running analysis; its result must be discarded. The terminal state/retention of the associated job is an **OPEN DECISION**.

### `POST /discovery/search` — Authenticated, onboarding complete

Search the approved OpenStreetMap sources (Overpass; Nominatim for place names). Results are not saved and do not consume analysis quota until selected/imported. Return OpenStreetMap attribution.

Request:
```json
{ "name": "dentist", "industry": "Dental", "location": "Austin, TX", "keyword": "family clinic", "limit": 20 }
```
At least one search term/location is required; provider-specific query limits apply.

Response `200`:
```json
{
  "attribution": "© OpenStreetMap contributors",
  "results": [
    {
      "providerRef": "opaque-short-lived-reference",
      "name": "Northstar Dental",
      "websiteUrl": "https://northstar.example",
      "industry": "Dental",
      "location": "Austin, TX",
      "businessEmail": null,
      "duplicateLeadId": null,
      "hasWebsite": true
    }
  ]
}
```
Provider reference storage/lifetime is **OPEN DECISION**.

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `403 ONBOARDING_REQUIRED`, `429 PROVIDER_RATE_LIMITED`, `502 DISCOVERY_PROVIDER_UNAVAILABLE`.

### `POST /discovery/import` — Authenticated, onboarding complete

Save selected search results. Deduplicate normalized domains, save no-website leads, and apply normal bulk confirmation/quota rules.

Require `Idempotency-Key`. If the request body changes to add `analysisDecision=confirm` or `skip`, use a distinct key for that final request; retries of an unchanged final request reuse its key.

Request:
```json
{ "providerRefs": ["opaque-short-lived-reference"], "analysisDecision": "confirm" }
```
`analysisDecision` is `confirm` or `skip`; if omitted and more than 10 leads would be analyzed, return confirmation-required without saving.

Response `201`:
```json
{
  "created": 1,
  "duplicates": 0,
  "notAnalyzed": 0,
  "leadIds": ["lead_..."],
  "jobs": [{ "id": "job_...", "status": "queued" }]
}
```

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `409 BULK_CONFIRMATION_REQUIRED` (counts and remaining quota in details), `410 SEARCH_RESULTS_EXPIRED`, `422 INVALID_SELECTION`, `503 JOB_SUBMISSION_FAILED`.

### `POST /leads/import` — Authenticated, onboarding complete

Import CSV. One request validates rows and, if required, returns a no-write confirmation response; repeat the content with `analysisDecision=confirm` or `skip`. A declined analysis still saves valid leads as Not analyzed. Invalid/duplicate rows are reported. Use a distinct idempotency key for the final request when its body changes to include the confirmation decision; retries of that final request reuse its key. A same-key retry of an unchanged confirmation-required request replays the no-write response. The precise confirmation token strategy remains **OPEN DECISION**.

Request: `multipart/form-data`
```text
file=<CSV>
analysisDecision=confirm|skip   # optional until confirmation is requested
```

Response `201`:
```json
{
  "created": 2,
  "duplicates": 1,
  "invalidRows": [{ "row": 4, "reason": "Website URL is not valid." }],
  "analyzed": 1,
  "notAnalyzed": 1,
  "jobs": [{ "id": "job_...", "status": "queued" }]
}
```

Errors: `400 CSV_INVALID`, `401 UNAUTHENTICATED`, `409 BULK_CONFIRMATION_REQUIRED`, `413 CSV_TOO_LARGE`, `415 UNSUPPORTED_MEDIA_TYPE`, `422 CSV_NO_VALID_ROWS`, `503 JOB_SUBMISSION_FAILED`.

## 8. Analysis, audit, research and scoring

### `POST /leads/{leadId}/analysis` — Authenticated

Start Analyze/Re-run Analysis. Runs the whole audit → research → score chain; it does not create an outreach draft. Disabled while an analysis chain is queued/running. One chain counts as one analysis.

Request:
```json
{ "reason": "user_requested_rerun" }
```
`reason` is optional; no client-supplied crawl limits are accepted.

Response `202`:
```json
{ "job": { "id": "job_...", "type": "analysis", "status": "queued", "currentStep": "audit" } }
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 ANALYSIS_ALREADY_ACTIVE`, `422 WEBSITE_REQUIRED`, `429 ANALYSIS_QUOTA_EXCEEDED` (reset details; lead remains saved/not analyzed), `503 JOB_SUBMISSION_FAILED`.

### `GET /leads/{leadId}/audits` — Authenticated

List audit history, newest first.

Response `200`:
```json
{
  "items": [
    {
      "id": "audit_...",
      "status": "partial",
      "websiteUrl": "https://northstar.example",
      "pagesChecked": 4,
      "createdAt": "2026-12-09T12:00:00Z",
      "completedAt": "2026-12-09T12:01:20Z",
      "isCurrent": true
    }
  ]
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `GET /audits/{auditId}` — Authenticated

Read audit summary and checks, scoped through the owning organization.

Response `200`:
```json
{
  "id": "audit_...",
  "leadId": "lead_...",
  "status": "partial",
  "pagesChecked": 4,
  "checks": [
    { "key": "https", "outcome": "passed", "affectedUrl": "https://northstar.example", "checkedAt": "2026-12-09T12:00:10Z" },
    { "key": "mobile_viewport", "outcome": "could_not_check", "details": "Browser check timed out.", "checkedAt": "2026-12-09T12:00:30Z" }
  ]
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `GET /audits/{auditId}/findings` — Authenticated

Read findings for one audit, optionally filtered by `severity` and `checkKey`.

Response `200`:
```json
{
  "items": [
    {
      "id": "finding_...",
      "title": "Missing meta description",
      "description": "The page does not include a meta description.",
      "severity": "medium",
      "affectedUrl": "https://northstar.example/",
      "method": "seo_metadata",
      "detectedAt": "2026-12-09T12:00:12Z",
      "verificationStatus": "verified"
    }
  ]
}
```

Errors: `400 INVALID_QUERY`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `GET /leads/{leadId}/research` — Authenticated

Read latest evidence-based research and retained research history, newest first. This is a read endpoint; users rerun the full analysis chain rather than triggering a standalone research pass.

Response `200`:
```json
{
  "latest": {
    "id": "research_...",
    "status": "completed",
    "summary": "Northstar Dental provides general and family dental care.",
    "claims": [
      {
        "text": "The clinic offers family dental care.",
        "verificationStatus": "verified",
        "evidence": [{ "sourceUrl": "https://northstar.example/services", "excerpt": "Family dentistry..." }]
      },
      { "text": null, "verificationStatus": "not_found", "evidence": [] }
    ],
    "createdAt": "2026-12-09T12:01:00Z"
  },
  "history": []
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND` when no research result exists or lead is outside scope.

### `GET /leads/{leadId}/scores` — Authenticated

Return latest score plus history (query `limit`, default 10, maximum 100). Scores are deterministic rules; explanations cannot change points/reasons.

Response `200`:
```json
{
  "latest": {
    "id": "score_...",
    "value": 82,
    "band": "qualified",
    "incomplete": false,
    "ruleVersion": "v1",
    "factors": {
      "websiteProblems": { "points": 30, "max": 40 },
      "fit": { "points": 25, "max": 30 },
      "activity": { "points": 17, "max": 20 },
      "publicContact": { "points": 10, "max": 10 }
    },
    "topReasons": [
      { "rule": "https_missing", "points": 10, "evidenceRef": "finding_..." },
      { "rule": "mobile_overflow", "points": 10, "evidenceRef": "finding_..." },
      { "rule": "speed_mobile_severe", "points": 10, "evidenceRef": "finding_..." }
    ],
    "explanation": "The website has important mobile and security issues and matches your target market.",
    "createdAt": "2026-12-09T12:02:00Z"
  },
  "history": []
}
```

Errors: `400 INVALID_QUERY`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

## 9. Outreach drafts

### `POST /leads/{leadId}/outreach-drafts` — Authenticated

Generate one user-requested email draft from current audit/research evidence. Never sends email. Block if domain is DNC. Counts against monthly draft quota. Tone/language selection and proposals/follow-ups are not MVP.

Request:
```json
{ "evidenceRefs": ["finding_...", "claim_..."] }
```
Evidence selection may be omitted to use eligible current evidence. The server validates every reference belongs to this lead and organization. The exact minimum-evidence rule before draft generation is **OPEN DECISION**; do not generate unsupported claims or invent a finding when evidence is unavailable.

Response `202`:
```json
{
  "job": { "id": "job_...", "type": "outreach_draft", "status": "queued" }
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 DO_NOT_CONTACT`, `422 ANALYSIS_EVIDENCE_REQUIRED`, `429 DRAFT_QUOTA_EXCEEDED`, `503 JOB_SUBMISSION_FAILED`.

### `GET /leads/{leadId}/outreach-drafts` — Authenticated

List saved drafts newest first.

Response `200`:
```json
{
  "items": [
    {
      "id": "draft_...",
      "subject": "A few website improvements for Northstar Dental",
      "body": "Hello ...\n\n[Opt-out line]\n[Sender name]\n[Business address]",
      "status": "generated",
      "evidenceRefs": ["finding_...", "claim_..."],
      "createdAt": "2026-12-09T12:05:00Z"
    }
  ]
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `GET /outreach-drafts/{draftId}` — Authenticated

Read original and current saved content for editing/review.

Response `200`:
```json
{
  "id": "draft_...",
  "original": { "subject": "A few website improvements", "body": "Generated version..." },
  "current": { "subject": "A few website improvements", "body": "Current version..." },
  "status": "edited",
  "evidenceRefs": ["finding_..."],
  "placeholders": { "senderNameFilled": false, "businessAddressFilled": false, "optOutPresent": true }
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `PATCH /outreach-drafts/{draftId}` — Authenticated

Save user-edited subject/body; original remains unchanged.

Request:
```json
{ "subject": "One thought about your website", "body": "Hello ...\n\n[Opt-out line]\n[Sender name]\n[Business address]" }
```
Validate bounded text; preserve required opt-out line/placeholders. Exact maximum lengths, the standard opt-out wording and placeholder tokens are **OPEN DECISION**; implementations must not invent compliance wording as a product decision.

Response `200`: `{ "id": "draft_...", "status": "edited", "current": { "subject": "...", "body": "..." } }`.

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `422 REQUIRED_OPT_OUT_MISSING`.

### `GET /outreach-drafts/{draftId}/export` — Authenticated

Return current draft as plain text with subject and body. Response headers include `Content-Type: text/plain; charset=utf-8` and an attachment filename. Return placeholder warnings in `X-LeadPilot-Warnings` or an equivalent documented response mechanism; exact header/body handling is **OPEN DECISION**. The client must warn before copy/export if sender name or business address is unfilled.

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 DO_NOT_CONTACT` is **OPEN DECISION** for existing drafts after suppression. Requirements block generation; DESIGN.md and the Stitch Settings design also say to block copying.

### `POST /outreach-drafts/{draftId}/copied` — Authenticated

Record that the user copied the current version after browser clipboard success. This is a user action, not an email send; it does not automatically move the lead to Contacted.

Request: `{ "version": "current" }`
Response `200`: `{ "id": "draft_...", "status": "copied", "copiedAt": "2026-12-09T12:06:00Z" }`.

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 DO_NOT_CONTACT` if policy blocks historical drafts (**OPEN DECISION**).

## 10. CRM, status history, notes and communication activity

### `PATCH /leads/{leadId}/status` — Authenticated

Move a lead to any approved stage. Skips, reversals, Won and Lost from any stage are allowed. Each actual move inserts status history; same-status no-op/history behavior is **OPEN DECISION**.

Request:
```json
{ "status": "meeting" }
```
Response `200`:
```json
{
  "leadId": "lead_...",
  "status": "meeting",
  "historyEntry": {
    "fromStatus": "new",
    "toStatus": "meeting",
    "changedAt": "2026-12-09T12:10:00Z"
  }
}
```

Errors: `400 INVALID_STATUS`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `GET /leads/{leadId}/status-history` — Authenticated

Return transitions oldest-first or newest-first using `order` (default newest first). History is never erased by moving backward.

Response `200`:
```json
{
  "items": [
    { "fromStatus": null, "toStatus": "new", "changedAt": "2026-12-09T12:00:00Z" },
    { "fromStatus": "new", "toStatus": "meeting", "changedAt": "2026-12-09T12:10:00Z" }
  ]
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `GET /leads/{leadId}/activities` — Authenticated

List notes and communication log entries newest first.

Response `200`:
```json
{
  "items": [
    {
      "id": "activity_...",
      "type": "communication",
      "details": "Sent the reviewed email outside LeadPilot.",
      "occurredAt": "2026-12-09T12:12:00Z",
      "createdAt": "2026-12-09T12:13:00Z"
    }
  ]
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

### `POST /leads/{leadId}/activities` — Authenticated

Add a note or manually recorded communication. This records user-entered history only; LeadPilot does not send communications.

Request:
```json
{ "type": "note", "details": "Ask about the new location next week.", "occurredAt": "2026-12-09T12:12:00Z" }
```
`occurredAt` is optional and defaults to now.

Response `201`:
```json
{ "id": "activity_...", "type": "note", "details": "Ask about the new location next week.", "occurredAt": "2026-12-09T12:12:00Z" }
```

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

## 11. Analytics

### `GET /analytics/summary` — Authenticated

Return the MVP dashboard counts and conversion rates. Archived leads are excluded. “Reached” derives from status history and implies earlier stages when a later stage was reached. Won/Lost counts use current status; Lost alone is not a reply. Zero denominator returns `value: null`, `state: "no_data"`.

Query: no required parameters. Date range or industry/location breakdown is not in approved MVP.

Response `200`:
```json
{
  "counts": {
    "totalAdded": 24,
    "contacted": 12,
    "replied": 7,
    "meetings": 4,
    "won": 2,
    "lost": 3
  },
  "conversionRates": {
    "overall": { "value": 8.33, "state": "available" },
    "reply": { "value": 58.33, "state": "available" },
    "contactedToReplied": { "value": 58.33, "state": "available" },
    "repliedToMeeting": { "value": 57.14, "state": "available" },
    "meetingToWon": { "value": 50.0, "state": "available" }
  }
}
```

Errors: `401 UNAUTHENTICATED`, `403 ONBOARDING_REQUIRED`.

## 12. Background job status

### `GET /jobs` — Authenticated

List caller-organization jobs; optional filters `leadId`, `type`, `status`, `limit`, `cursor`. Do not expose queue payload, credentials, raw provider errors or internal network details.

Response `200`:
```json
{
  "items": [
    {
      "id": "job_...",
      "leadId": "lead_...",
      "type": "analysis",
      "status": "running",
      "currentStep": "research",
      "progress": null,
      "createdAt": "2026-12-09T12:00:00Z",
      "error": null
    }
  ],
  "page": { "nextCursor": null, "hasMore": false }
}
```

Errors: `400 INVALID_QUERY`, `401 UNAUTHENTICATED`.

### `GET /jobs/{jobId}` — Authenticated

Read one job belonging to caller's organization.

Response `200`:
```json
{
  "id": "job_...",
  "leadId": "lead_...",
  "type": "analysis",
  "status": "failed",
  "currentStep": "audit",
  "progress": null,
  "createdAt": "2026-12-09T12:00:00Z",
  "completedAt": "2026-12-09T12:03:00Z",
  "error": { "code": "timeout", "message": "The audit took too long." }
}
```

Errors: `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

Job timeout is `failed`; cancellation is unsupported. Job status does not imply a successful audit if the audit is partial/failed.

## 13. Usage quota endpoints

### `GET /usage` — Authenticated

Return per-user quota use and reset timestamps plus safe shared demo usage when applicable. Analysis means an entire audit/research/score pass; profile score recalculation does not count.

Response `200`:
```json
{
  "analyses": {
    "daily": { "used": 3, "limit": 10, "resetsAt": "2026-12-10T00:00:00Z" },
    "monthly": { "used": 8, "limit": 30, "resetsAt": "2027-01-01T00:00:00Z" }
  },
  "drafts": {
    "monthly": { "used": 4, "limit": 30, "resetsAt": "2027-01-01T00:00:00Z" }
  },
  "globalCapacity": { "state": "available" }
}
```

Response does not disclose global provider secrets/budget internals. Reset timezone/window semantics are **OPEN DECISION**; example timestamps are illustrative.

Errors: `401 UNAUTHENTICATED`.

## 14. Do Not Contact endpoints

### `GET /do-not-contact` — Authenticated

List the caller's organization-level suppressed domains. This is not limited to domains with an active lead.

Response `200`:
```json
{
  "items": [
    { "normalizedDomain": "northstar.example", "createdAt": "2026-12-09T12:00:00Z" }
  ]
}
```

Errors: `401 UNAUTHENTICATED`.

### `PUT /leads/{leadId}/do-not-contact` — Authenticated

Enable or disable suppression for the lead's normalized domain. Enabling affects all leads in the workspace with the same normalized domain and blocks new draft generation. Disabling requires explicit confirmation. A lead without a normalized domain cannot be suppressed by this domain-based control.

Request:
```json
{ "enabled": true }
```
For disable: `{ "enabled": false, "confirmed": true }`.

Response `200`:
```json
{
  "leadId": "lead_...",
  "normalizedDomain": "northstar.example",
  "doNotContact": true,
  "affectedLeadCount": 2
}
```

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`, `409 CONFIRMATION_REQUIRED`, `422 DOMAIN_REQUIRED`.

### `DELETE /do-not-contact/{normalizedDomain}` — Authenticated

Remove a domain suppression after explicit confirmation; this is the same organization-level action as disabling it through a lead. Domain is URL-encoded and normalized by server.

Request: query `confirmed=true`.
Response: `204`.

Errors: `400 CONFIRMATION_REQUIRED`, `401 UNAUTHENTICATED`, `404 NOT_FOUND`.

## 15. Demo endpoints

### `POST /demo/session` — Public

Create a session for the shared seeded demo account without registration. Must not expose demo credentials. The first request after a 24-hour reset deadline may serialize and perform demo-only reset before returning.

Request: no body.
Response `200`:
```json
{
  "user": { "id": "usr_demo", "email": "demo account" },
  "isDemo": true,
  "dataResetsAt": "2026-12-10T12:00:00Z",
  "notice": "Demo data resets every 24 hours."
}
```
Sets the approved PostgreSQL-backed opaque session cookie.

Errors: `429 DEMO_QUOTA_EXCEEDED` only for live analysis, not browsing; `503 DEMO_RESET_FAILED`.

### `GET /demo/status` — Authenticated demo user

Return demo banner/reset status and shared daily analysis quota state.

Response `200`:
```json
{
  "isDemo": true,
  "dataResetsAt": "2026-12-10T12:00:00Z",
  "liveAnalyses": { "used": 2, "limit": 5, "resetsAt": "2026-12-10T00:00:00Z" }
}
```

Errors: `401 UNAUTHENTICATED`, `403 DEMO_ACCOUNT_REQUIRED`.

Demo email/password mutation is rejected by account/profile credential routes. No endpoint resets demo data on demand; reset is automatic after the deadline.

## 16. Out of MVP API scope

Do not implement endpoints for automated/bulk email sending, inbox sync/reply detection, team invites/roles, billing, SSO/Google login, account deletion, email verification, saved searches, scheduled audits, screenshots, PDF audit reports, advanced industry/location breakdowns, follow-up reminders, outreach tone/language/proposal options, or arbitrary LLM/model configuration. Some appear in Stitch/UI design or are P1/future scope, but are not approved MVP API behavior.

## 17. API/database and requirements cross-check

- All data routes map to tenant-scoped models in [DATABASE.md](./DATABASE.md); status writes create history, suppression writes domain-level records, and usage reads ledger events.
- Analysis creates one ordered background chain and exposes durable job state; draft generation is separate and user-triggered.
- Audit/findings, research/evidence and scores have dedicated read endpoints; unavailable checks and incomplete scores remain explicit.
- Conversion responses use status-history “reached” formulas, current Won/Lost counts, archived/deleted exclusions, and no-data zero denominators.
- DNC is enforced at draft generation and remains after archive/delete/re-import.
- API never exposes direct browser-to-Python/database behavior; Node/Prisma is the only writer.
- Numeric score semantics and band thresholds are from [SCORING-SPEC.md](./SCORING-SPEC.md), not LLM output.

## 18. Open decisions and conflicts

1. **OPEN DECISION — Session details:** session lifetime and idle-versus-absolute expiry; rotation; password-reset invalidation; CSRF token transport/protocol; exact cookie name and local-development attributes. PostgreSQL opaque sessions, CSRF protection, Argon2id, and one-hour single-use reset tokens are approved.
2. **APPROVED — Pagination:** opaque cursor-based pagination, bound to sort/filter query and ordered by requested sort value plus unique ID tie-breaker.
3. **OPEN DECISION — CSV bulk confirmation:** exact confirmation-token strategy. Idempotency keys protect retries; a final request whose body changes to include confirmation uses a distinct key.
4. **OPEN DECISION — Quotas:** calendar/rolling periods and timezone; global budget reset window and thresholds.
5. **OPEN DECISION / conflict — Historical DNC drafts:** requirements block generation, while DESIGN.md and Stitch say to block copying too; approve whether an existing draft can still be exported/copied after suppression is added.
6. **OPEN DECISION — Analysis job deletion:** behavior when a lead is archived/deleted while work is running.
7. **OPEN DECISION — API host and CORS:** exact deployed API origin; Render private networking is unverified.
8. **OPEN DECISION — Rate-limit policy:** thresholds by route/category and `Retry-After` behavior. Stable API error codes are approved and codes used in this contract are normative.
9. **Conflict — Google SSO:** visible in the Stitch login screen but not in email/password MVP requirements; no route is included.
10. **Conflict — Mockup-only controls/data:** adjustable scoring weights, tone/language, PDF, screenshot and advanced analytics controls are not MVP endpoints. Mockup figures such as 142 leads and 250 audit/200 draft limits are illustrative, not the approved 30 monthly analyses, 10 daily analyses and 30 monthly drafts.
11. **OPEN DECISION / contract conflict — Confirmation status:** `CONFIRMATION_REQUIRED` is documented as `409` for enabling DNC but `400` for removing a suppressed domain without confirmation. Do not normalize these statuses without owner approval.

## 19. Source references

- Approved API-visible behavior and exclusions: [PRD.md](./PRD.md), [REQUIREMENTS.md](./REQUIREMENTS.md)
- Screen flow and proposed interaction details: [USER-FLOWS.md](./USER-FLOWS.md)
- Score fields and rules: [SCORING-SPEC.md](./SCORING-SPEC.md)
- Proposed relational contract: [DATABASE.md](./DATABASE.md)
- Stitch visual references: [DESIGN.md](./DESIGN.md), [Stitch design brief](../.stitch/DESIGN-BRIEF.md)