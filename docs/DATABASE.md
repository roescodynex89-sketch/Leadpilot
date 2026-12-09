# LeadPilot Database Design

**Status:** Proposed relational design derived from the MVP requirements. This document is not a Prisma schema or migration. Anything labelled **OPEN DECISION** must be settled before its implementation.

## 1. Overview

- **Engine:** PostgreSQL hosted on Neon; local PostgreSQL through Docker Compose.
- **Access and writes:** Prisma from Node.js Express/API and Node.js BullMQ worker code only. Python FastAPI has no application database credentials and does not write application tables.
- **MVP tenancy:** one user per workspace. Tenant-owned rows carry an `organizationId` so future organization membership can be introduced without changing every record. Organization membership is an authorization boundary; it is not team collaboration in MVP.
- **Retention:** user data is retained until user deletion; archive is reversible and does not delete data. Permanently deleting a lead removes its lead-associated history/results, but any matching Do Not Contact suppression remains.
- **History:** audits, research, scores, status transitions and activities are append/history-oriented; a new analysis does not overwrite prior results.

## 2. Database design principles

1. Use UUID primary keys for application entities; external provider IDs are not primary keys.
2. Store timestamps in UTC (`timestamptz`) and normalize user email/domain values before uniqueness checks.
3. Use foreign keys and transactions for lead creation, initial `New` history, analysis job/quota accounting, status changes, draft updates and demo reset.
4. Scope all tenant-owned data by organization in every query, including analytics and nested records.
5. Store machine measurements and evidence separately from LLM prose. Persist score inputs/breakdown and version so a score can be explained later.
6. Preserve DNC state at normalized-domain scope independently from lead lifecycle.
7. Prefer explicit enums for finite business states; preserve provider/check-specific detail in bounded strings/JSON only where the source data is variable.
8. Use JSONB only for naturally variable evidence/breakdown snapshots; do not hide core relations in JSON.
9. Keep the queue record in PostgreSQL for recovery. Redis/BullMQ identifiers do not replace relational job state.
10. Never use cascade deletion from a lead to its organization-level suppressed-domain record.

## 3. Entity relationship diagram

```mermaid
erDiagram
    USER ||--|| ORGANIZATION_MEMBERSHIP : belongs
    ORGANIZATION ||--o{ ORGANIZATION_MEMBERSHIP : has
    USER ||--o| USER_PROFILE : configures
    USER ||--o{ SESSION : authenticates
    ORGANIZATION ||--o{ LEAD : owns
    USER ||--o{ LEAD_STATUS_HISTORY : changes
    LEAD ||--o{ LEAD_STATUS_HISTORY : records
    LEAD ||--o{ AUDIT : has
    AUDIT ||--o{ AUDIT_CHECK : contains
    AUDIT ||--o{ FINDING : reports
    LEAD ||--o{ RESEARCH_SUMMARY : has
    RESEARCH_SUMMARY ||--o{ RESEARCH_CLAIM : contains
    RESEARCH_CLAIM ||--o{ RESEARCH_EVIDENCE : cites
    LEAD ||--o{ LEAD_SCORE : has
    AUDIT o|--o{ LEAD_SCORE : informs
    RESEARCH_SUMMARY o|--o{ LEAD_SCORE : informs
    LEAD ||--o{ OUTREACH_DRAFT : has
    LEAD ||--o{ ACTIVITY : has
    USER ||--o{ ACTIVITY : records
    ORGANIZATION ||--o{ JOB : owns
    ORGANIZATION ||--o{ IDEMPOTENCY_RECORD : scopes
    USER ||--o{ IDEMPOTENCY_RECORD : submits
    USER ||--o{ JOB : requests
    LEAD o|--o{ JOB : concerns
    JOB o|--o{ AUDIT : produces
    JOB o|--o{ RESEARCH_SUMMARY : produces
    JOB o|--o{ OUTREACH_DRAFT : produces
    ORGANIZATION ||--o{ SUPPRESSED_DOMAIN : suppresses
    ORGANIZATION ||--o{ USAGE_EVENT : accounts
    USER o|--o{ USAGE_EVENT : consumes
    LEAD o|--o{ USAGE_EVENT : attributes
    JOB o|--o{ USAGE_EVENT : attributes
```

`USER`, `ORGANIZATION`, and `ORGANIZATION_MEMBERSHIP` are logical names in the diagram; the proposed Prisma model names below use PascalCase.

## 4. Models, fields and relationships

The table below gives an implementable design baseline. `String` means PostgreSQL `text` unless a maximum length is specified by API validation. `DateTime` is stored as UTC `timestamptz`; Prisma `Json` maps to JSONB. Prisma's `String[]` maps to PostgreSQL arrays. Requiredness is shown as required/optional. IDs are UUID unless otherwise stated.

### 4.1 Identity, workspace and fit profile

#### `User`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `email` | String | Required, lower-case normalized, unique |
| `passwordHash` | String | Required for password account; never expose |
| `createdAt`, `updatedAt` | DateTime | Required |

Authentication flags such as verified-email state are not included because email verification is P1.

#### `Organization`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `isDemo` | Boolean | Required; identifies the shared demo workspace |
| `demoResetAt` | DateTime? | Next/last reset deadline; used only for demo reset coordination |
| `createdAt` | DateTime | Required |

`isDemo` and reset metadata are operational markers implied by the demo requirements; exact reset locking/metadata semantics are **OPEN DECISION**.

#### `OrganizationMembership`

| Field | Type | Constraints / purpose |
|---|---|---|
| `organizationId` | UUID | FK to Organization |
| `userId` | UUID | FK to User |
| `createdAt` | DateTime | Required |

Composite primary key `(organizationId, userId)`; unique `(userId, organizationId)` is inherent. MVP registration creates one workspace and its single membership. Enforce one membership per user in MVP with a unique constraint on `userId`. Preserve the membership relation so a future approved schema change can allow multiple workspaces; do not add workspace-management UI or API. No role column is included because team roles are out of MVP scope.

#### `UserProfile`

| Field | Type | Constraints / purpose |
|---|---|---|
| `userId` | UUID | Primary key and FK to User; one profile/user |
| `services` | String[] | Required after onboarding; at least one value |
| `targetIndustries` | String[] | Required after onboarding; at least one value |
| `targetLocations` | String[] | Required after onboarding; at least one value |
| `updatedAt` | DateTime | Required; used to identify profile version used by a score |

The list representation matches onboarding input. City/region/country normalization for scoring is not defined by the source and remains an **OPEN DECISION**; do not silently infer geography from a free-text label.

#### `PasswordResetToken`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `userId` | UUID | FK to User |
| `tokenHash` | String | Required, unique; only a hash is stored |
| `expiresAt` | DateTime | Required |
| `usedAt` | DateTime? | Null until consumed; single-use enforcement |
| `createdAt` | DateTime | Required |

Reset tokens expire one hour after creation, are generated from cryptographically secure randomness, and are stored only as a hash. Consumption must be atomic and single-use. A successful password reset invalidates all other unused reset tokens for that user.

#### `Session`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `userId` | UUID | Required FK to User |
| `sessionTokenHash` | String | Required, unique; only the hash of the opaque session token is stored |
| `createdAt` | DateTime | Required |
| `lastSeenAt` | DateTime | Required |
| `expiresAt` | DateTime | Required; a session at or past this time is invalid |
| `revokedAt` | DateTime? | Set on logout or other explicitly approved session invalidation |

Sessions are persisted in PostgreSQL and refer to a User, not directly to an Organization. Resolve the user's one MVP membership for each protected request; do not accept an organization ID from the client. Never store or log the opaque token in plaintext.

CSRF protection is required, but the approved decision does not specify token transport or protocol. This Session model defines the opaque session only; do not assume a CSRF persistence shape until that detail is approved.

The approved session lifetime, idle-versus-absolute expiry behavior, rotation policy, and whether password reset invalidates existing sessions were not specified. Keep expiry configurable and do not invent a duration or silently choose those semantics.

### 4.2 Lead and CRM

#### `Lead`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `createdByUserId` | UUID | Required FK to User in MVP |
| `name` | String | Required business name |
| `websiteUrl` | String? | Optional; validated public HTTP(S) URL |
| `normalizedDomain` | String? | Optional; normalized for duplicate/DNC matching |
| `industry` | String? | Optional |
| `location` | String? | Optional source/user-provided location label |
| `businessEmail` | String? | Optional public business contact |
| `businessPhone` | String? | Optional public business contact |
| `status` | PipelineStatus | Required, default `NEW` |
| `archivedAt` | DateTime? | Null means active; archived leads excluded from normal lists and analytics |
| `createdAt`, `updatedAt` | DateTime | Required |

`normalizedDomain` is unique per organization when non-null, including archived leads. PostgreSQL permits multiple nulls in the ordinary composite unique constraint.

Use one canonical host normalizer for lead duplicate detection and `SuppressedDomain`:

1. Parse the submitted website URL and use its host; do not replace it with a redirect destination.
2. Convert DNS names to lowercase IDNA ASCII and remove a trailing dot.
3. Remove the port from the canonical domain key.
4. Strip exactly one leading `www.` label.
5. Preserve every other subdomain. Do not collapse to a public suffix/registrable domain or merge shared-hosting tenants.

Apply the same normalized value for lead create/update/import, DNC enable/disable, duplicate checks, and DNC lookups. The canonical key excludes scheme, path, query, and fragment.

Contact-form evidence is retained with the relevant audit/research evidence, not treated as an invented editable lead contact field. The `businessEmail` field may originate in the CSV Email column, approved source, or public business website.

#### `LeadStatusHistory`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization, for tenant-safe query |
| `leadId` | UUID | Required FK to Lead |
| `actorUserId` | UUID | Required FK to User |
| `fromStatus` | PipelineStatus? | Null for initial New record |
| `toStatus` | PipelineStatus | Required |
| `changedAt` | DateTime | Required |

Create an initial history row when the lead is created. Every actual stage move adds a row; do not delete or rewrite earlier rows when status moves backward. This history is the source for “ever reached” analytics.

#### `Activity`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `leadId` | UUID | Required FK to Lead |
| `actorUserId` | UUID | Required FK to User |
| `type` | ActivityType | `NOTE` or `COMMUNICATION` |
| `details` | String | Required user-entered note/log detail |
| `occurredAt` | DateTime | Required, defaults to now if not supplied |
| `createdAt` | DateTime | Required |

Communication subtypes/channels are not specified and are not added as fixed enums. Editing/deleting timeline entries is not an approved MVP capability.

#### `SuppressedDomain`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `normalizedDomain` | String | Required; suppression key |
| `createdByUserId` | UUID | Required FK to User |
| `createdAt` | DateTime | Required |

Unique `(organizationId, normalizedDomain)`. This is the canonical Do Not Contact record; do not rely only on a boolean on Lead. Every draft-generation operation checks it using the lead's current normalized domain. Archiving, permanently deleting and re-importing a lead never deletes or bypasses this row. Removal is an explicit user action after confirmation. Domain normalization must use the canonical host rule above.

### 4.3 Website audits and findings

#### `Audit`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `leadId` | UUID | Required FK to Lead |
| `jobId` | UUID? | Optional FK to producing Job |
| `websiteUrl` | String | Required URL snapshot that was audited |
| `status` | AuditStatus | `QUEUED`, `RUNNING`, `COMPLETED`, `PARTIAL`, `FAILED` |
| `summary` | String? | Bounded human-readable result |
| `pagesChecked` | Int | Required, non-negative |
| `startedAt`, `completedAt` | DateTime? | Lifecycle times |
| `createdAt` | DateTime | Required; audit history ordering |

Each analysis/re-run creates a new Audit. A failed/partial result is preserved and cannot overwrite earlier successful data.

#### `AuditCheck`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `auditId` | UUID | Required FK to Audit |
| `checkKey` | String | Required check identifier used by scoring |
| `category` | String | Required category such as SEO, mobile, speed, HTTPS or links |
| `outcome` | AuditCheckOutcome | `PASSED`, `FINDINGS`, `COULD_NOT_CHECK`, `FAILED` |
| `affectedUrl` | String? | Optional checked URL |
| `details` | String? | Safe outcome/detail |
| `checkedAt` | DateTime | Required |

This records checks even when they produce no finding, so an unavailable check cannot be confused with a passing check.

#### `Finding`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `auditId` | UUID | Required FK to Audit |
| `checkKey` | String | Required scoring/check rule reference |
| `title` | String | Required |
| `description` | String | Required |
| `severity` | FindingSeverity | `HIGH`, `MEDIUM`, `LOW`, `INFO` |
| `affectedUrl` | String? | Optional |
| `method` | String | Required detection method/category |
| `detectedAt` | DateTime | Required |
| `verificationStatus` | VerificationStatus | Explicit verification or inability-to-check state |

**OPEN DECISION:** allowed `verificationStatus` values and whether a “Could not check” item should be represented only as `AuditCheck` or also as a Finding must be fixed from the implementation contract. In all cases it must never be shown as passed.

#### Audit data constraints

Audit findings/checks are immutable snapshots after completion except for correction by a new audit. Store relevant performance metrics (including PageSpeed score/LCP), link counts and mobile/HTTPS/SEO result values in structured `AuditCheck.details` JSON or typed fields only after finalizing the Python/Node contract. Do not invent a measurement set beyond the approved audit checks.

### 4.4 AI business research and evidence

#### `ResearchSummary`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `leadId` | UUID | Required FK to Lead |
| `jobId` | UUID? | Optional FK to producing Job |
| `status` | ResearchStatus | `COMPLETED`, `PARTIAL`, `FAILED`, `NOT_RUN` |
| `summaryText` | String? | Optional summary; no unsupported details |
| `createdAt` | DateTime | Required; history ordering |

#### `ResearchClaim`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `researchSummaryId` | UUID | Required FK to ResearchSummary |
| `claimType` | String | Required category (business, service, customer, etc.) |
| `claimText` | String? | Required for an asserted claim; null only for explicit missing result |
| `verificationStatus` | ResearchVerification | `VERIFIED`, `UNCERTAIN`, `NOT_FOUND` |

#### `ResearchEvidence`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `claimId` | UUID | Required FK to ResearchClaim |
| `sourceUrl` | String | Required captured public page URL |
| `excerpt` | String? | Optional bounded supporting excerpt |

Factual claims require at least one evidence row. `NOT_FOUND` is explicit and must not be rendered as a guessed value. Evidence is associated with a captured page; the model cannot cite arbitrary URLs returned by an LLM.

**OPEN DECISION:** source page retention and excerpt length are not specified. Persist only the bounded evidence needed to substantiate claims; do not retain full page bodies without an approved need.

### 4.5 Rule-based lead scores

#### `LeadScore`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `leadId` | UUID | Required FK to Lead |
| `auditId` | UUID? | Optional FK to evidence audit |
| `researchSummaryId` | UUID? | Optional FK to research evidence |
| `profileUpdatedAt` | DateTime? | Profile version used for Factor B |
| `ruleVersion` | String | Required; MVP v1 is `v1` |
| `score` | Int | Required, 0..100 |
| `band` | ScoreBand | `QUALIFIED`, `MAYBE`, `LOW` |
| `isIncomplete` | Boolean | Required |
| `breakdown` | Json | Required per-rule/factor points, evidence and missing-evidence reasons |
| `topReasons` | Json | Required; exactly the top three earned rules when available, ordered by spec tie-break |
| `explanation` | String? | Optional LLM wording; cannot change numeric rules/reasons |
| `createdAt` | DateTime | Required |

Each analysis or score recalculation creates a score snapshot. The required v1 factors and maxima are Website problems 40, Fit 30, Activity 20, Public contact 10. The JSON snapshot must preserve the rule-level points and source evidence references needed to explain the total and incomplete state. Store 0..100 integer total and use the exact bands 60–100 Qualified, 40–59 Maybe, 0–39 Low.

Profile edits recalculate Factor B only; previous non-Fit factors are reused. The new snapshot records profile version and resulting breakdown. Audit/research history is not re-run. Exact location hierarchy and “related industry” mapping remain **OPEN DECISIONS** and must not be guessed in code.

The v1 breakdown must be able to represent these exact rules, not just four aggregate numbers:

| Factor | Rule keys and points |
|---|---|
| Website problems (max 40) | HTTPS missing/certificate invalid 10; mobile viewport missing/overflow 10; mobile PageSpeed below 50 or LCP >4s 10; alternative speed band 50–89 or LCP 2.5–4s 5; 5+ broken links 6 or 1–4 broken links 3; missing title/meta/no H1 (any) 4 |
| Fit (max 30) | Industry match/related/none: 10/5/0; location same city/region/country/none: 10/6/3/0; service fixes a scored finding / unmapped service with finding / none: 10/5/0 |
| Activity (max 20) | Copyright year or dated post within last 12 months 8; home page loads 4; social profile links present (links only, not scraped) 4; address/opening hours on site or OSM 4 |
| Public contact (max 10) | Public business email 6; phone 2; contact form 2 |

Service mapping is part of the v1 breakdown: services containing “web”, “development” or “design” can match HTTPS, mobile, speed and broken-link findings; services containing “SEO” can match SEO, speed and mobile findings. A site that is unreachable scores zero for Website problems and makes the score Incomplete. Missing evidence earns zero; missing audit/research evidence needed by a rule makes the score Incomplete, but missing industry/location details alone do not. Speed alternatives must not double count. Rule-level values are configurable only as permitted by the scoring specification; they must sum to the approved factor maxima. Top three reasons are selected in code by points, with ties in specification order; the LLM only rephrases them.

### 4.6 Outreach drafts

#### `OutreachDraft`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `leadId` | UUID | Required FK to Lead |
| `jobId` | UUID? | Optional FK to generation Job |
| `originalSubject` | String | Required generated version |
| `originalBody` | String | Required generated version, with opt-out and placeholders |
| `currentSubject` | String | Required current user-visible version |
| `currentBody` | String | Required current user-visible version |
| `evidenceRefs` | Json | Required references to supporting findings/claims |
| `status` | OutreachDraftStatus | `GENERATED`, `EDITED`, `COPIED` |
| `copiedAt` | DateTime? | Set when user confirms copy action |
| `createdAt`, `updatedAt` | DateTime | Required |

The generated original and latest edited version are both preserved. A full edit-version history is not specified. Every draft is a user-triggered operation, counts against the draft quota, and is forbidden when its domain is currently suppressed. The opt-out line, sender-name placeholder and business-address placeholder are required; copy/export warns when placeholders remain.

**OPEN DECISION / source conflict:** requirements explicitly block draft generation for DNC domains, while DESIGN.md and the Stitch Settings screen say generation and copying are blocked. Whether an existing draft may be copied/exported after its domain becomes DNC must be approved; generation is always blocked.

### 4.7 Background jobs

#### `Job`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key and public job identifier |
| `organizationId` | UUID | Required FK to Organization |
| `requestedByUserId` | UUID | Required FK to User |
| `leadId` | UUID? | Optional FK to Lead; null for workspace-level work |
| `type` | JobType | `ANALYSIS`, `SCORE_RECALCULATION`, `OUTREACH_DRAFT` |
| `status` | JobStatus | `QUEUED`, `RUNNING`, `COMPLETED`, `PARTIAL`, `FAILED` |
| `currentStep` | String? | Audit/research/scoring stage when applicable |
| `progress` | Int? | Optional 0..100 estimate; null if unavailable |
| `attempts` | Int | Required, non-negative |
| `bullJobId` | String? | Optional BullMQ correlation/idempotency key |
| `errorCode` | String? | Safe terminal/wait reason; no secrets |
| `createdAt`, `startedAt`, `updatedAt`, `completedAt` | DateTime | Lifecycle timestamps |

The job row survives API/worker restarts and Redis loss. Stale queued/running jobs are reconciled on startup and eligible work is requeued. An active analysis chain has one job record and sequences audit → research → score. Timeout is `FAILED` with reason `timeout`; there is no cancel endpoint.

**OPEN DECISION:** exact state when a lead is archived/deleted during processing, queue outbox/reconciliation mechanism, stale threshold, and retry-attempt policy.

#### `IdempotencyRecord`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `userId` | UUID | Required FK to the submitting User |
| `operation` | String | Required stable operation identifier |
| `key` | String | Required client-provided idempotency key |
| `requestFingerprint` | String | Required digest of the canonical request payload |
| `responseStatus` | Int | Required original HTTP status |
| `responseBody` | Json | Required replayable response body; never contains credentials or secrets |
| `createdAt` | DateTime | Required |

Unique `(organizationId, operation, key)`. Keys are scoped to the authenticated workspace and operation. A retry with the same key and fingerprint replays the original status and response without repeating writes or quota reservations. Reusing the key with a different fingerprint returns `409 IDEMPOTENCY_CONFLICT`. Persist the record atomically with the operation's database effects.

The unique constraint is the concurrency guard: concurrent submissions with the same key must result in one set of database effects, with the losing request reading and replaying the committed record. Do not execute the business operation again after a uniqueness conflict.

Idempotency protects request retries only. It does not replace PostgreSQL job state, an outbox, Redis enqueue reconciliation, or stale-job recovery. Record-retention duration and cleanup policy remain unspecified; do not add expiry or cleanup until approved.

### 4.8 Usage quota tracking

#### `UsageEvent`

| Field | Type | Constraints / purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `organizationId` | UUID | Required FK to Organization |
| `userId` | UUID? | User attribution; null only for truly global provider event |
| `leadId` | UUID? | Optional lead attribution |
| `jobId` | UUID? | Optional job attribution |
| `kind` | UsageKind | `ANALYSIS`, `DRAFT`, `LLM_TOKENS`, `PAGESPEED_CALL` |
| `quantity` | BigInt | Required positive units; analyses/drafts/calls in units, tokens in tokens |
| `provider` | String? | Provider attribution for global/provider accounting |
| `occurredAt` | DateTime | Required, UTC |

Quota windows are counted from append-only events for the owning user; demo analysis events count against the shared demo workspace/account. A single `ANALYSIS` event represents the whole audit/research/score pass. Profile score recalculation does not create an analysis event. Global daily LLM-token and PageSpeed call budgets are aggregated from provider events. Exact timezone/window rules are **OPEN DECISION**.

### 4.9 Enums

| Enum | Values |
|---|---|
| `PipelineStatus` | `NEW`, `CONTACTED`, `REPLIED`, `MEETING`, `WON`, `LOST` |
| `AuditStatus` | `QUEUED`, `RUNNING`, `COMPLETED`, `PARTIAL`, `FAILED` |
| `AuditCheckOutcome` | `PASSED`, `FINDINGS`, `COULD_NOT_CHECK`, `FAILED` |
| `FindingSeverity` | `HIGH`, `MEDIUM`, `LOW`, `INFO` |
| `VerificationStatus` | `VERIFIED`, `COULD_NOT_CHECK` (final values **OPEN DECISION**) |
| `ResearchStatus` | `COMPLETED`, `PARTIAL`, `FAILED`, `NOT_RUN` |
| `ResearchVerification` | `VERIFIED`, `UNCERTAIN`, `NOT_FOUND` |
| `ScoreBand` | `QUALIFIED`, `MAYBE`, `LOW` |
| `OutreachDraftStatus` | `GENERATED`, `EDITED`, `COPIED` |
| `ActivityType` | `NOTE`, `COMMUNICATION` |
| `JobType` | `ANALYSIS`, `SCORE_RECALCULATION`, `OUTREACH_DRAFT` |
| `JobStatus` | `QUEUED`, `RUNNING`, `COMPLETED`, `PARTIAL`, `FAILED` |
| `UsageKind` | `ANALYSIS`, `DRAFT`, `LLM_TOKENS`, `PAGESPEED_CALL` |

API enum spellings are lower-case as documented in [API.md](./API.md); Prisma enum identifiers may be mapped to those wire values.

## 5. Primary keys, foreign keys and cardinality

- User → UserProfile: one-to-zero/one until onboarding is complete; exactly one complete profile is required before protected application use.
- User → Session: one-to-many; sessions are revocable and expire.
- User → Organization: exactly one OrganizationMembership in MVP. Preserve the relation so future approved multi-tenancy can allow multiple memberships.
- Organization → all tenant-owned records: one-to-many. Every API query filters by an authorized organization ID.
- Organization → Lead: one-to-many; Lead → status history, audits, research summaries, scores, drafts and activities: one-to-many.
- Audit → checks/findings and ResearchSummary → claims → evidence: one-to-many.
- Lead → SuppressedDomain is a lookup by `(organizationId, normalizedDomain)`, not an ownership cascade. Multiple leads can resolve to the same suppression key.
- Organization/User/Lead/Job → UsageEvent: optional attribution as shown; usage rows are never used as a substitute for lead/job ownership.
- User → PasswordResetToken: one-to-many; consumed/expired tokens are not reusable.
- Organization/User → IdempotencyRecord: records are workspace-scoped and attributable to the submitting user.

Use explicit `onDelete` behavior per relation. Organization deletion/account deletion is P1 and not specified. Permanent lead deletion must remove lead-dependent results/history and invalidate in-flight output, but it must not delete the organization-level SuppressedDomain. The policy for retaining terminal Job rows after a lead deletion is **OPEN DECISION**.

## 6. Unique constraints and indexes

### Required unique constraints

- `User.email` unique after canonical lowercase normalization.
- `OrganizationMembership(organizationId, userId)` composite primary key.
- `OrganizationMembership.userId` unique in MVP.
- `UserProfile.userId` primary key/unique.
- `PasswordResetToken.tokenHash` unique.
- `Session.sessionTokenHash` unique.
- `Lead(organizationId, normalizedDomain)` unique when domain is present; archived leads remain in duplicate detection.
- `SuppressedDomain(organizationId, normalizedDomain)` unique.
- `Job.bullJobId` unique when present for BullMQ job identity/correlation.
- `IdempotencyRecord(organizationId, operation, key)` unique.

### Recommended indexes

- Every tenant table: `(organizationId, id)` or equivalent composite access path to support scoped lookups.
- `Lead(organizationId, archivedAt, status, createdAt)` for default active lists and pipeline.
- `Lead(organizationId, normalizedDomain)` for duplicate and DNC checks.
- `LeadStatusHistory(organizationId, leadId, changedAt)` for history and “reached” analytics.
- `Audit(organizationId, leadId, createdAt DESC)`; `AuditCheck(auditId, checkKey)`; `Finding(auditId, severity)`.
- `ResearchSummary(organizationId, leadId, createdAt DESC)`, claims by summary, evidence by claim.
- `LeadScore(organizationId, leadId, createdAt DESC)` for latest/history and score ordering.
- `OutreachDraft(organizationId, leadId, createdAt DESC)`.
- `Activity(organizationId, leadId, occurredAt DESC)`.
- `Job(organizationId, status, createdAt)` and `Job(status, updatedAt)` for polling/recovery.
- `UsageEvent(organizationId, userId, kind, occurredAt)` and `(kind, provider, occurredAt)` for quota/global-budget windows.
- `PasswordResetToken(userId, expiresAt)` for reset-token validation/cleanup.
- `Session(userId, expiresAt)` for session lookup and expiry.
- `IdempotencyRecord(organizationId, operation, key)` for retry lookup.

Avoid adding an index without checking query plans/usage; no index should substitute for an organization authorization predicate.

## 7. Tenant and organization ownership

All user-generated and derived product data is owned by an organization. User-facing authorization resolves the authenticated user to an organization membership, then scopes the requested row and all related rows to that organization. `createdByUserId`/actor references support attribution, not cross-tenant access.

The MVP workspace has one user. Future organization memberships/team roles are architectural support only; no invitation, role-management, sharing or assignment endpoints/models are in the MVP. Tenant isolation is tested at the API/service layer and with database query helpers.

## 8. Required data coverage

### Authentication

User email, password hash, workspace membership, profile completeness, PostgreSQL-backed opaque sessions, and reset tokens support email/password signup, login, and password reset. Session lifetime, idle-versus-absolute expiry, rotation, password-reset invalidation, and CSRF token transport remain an **OPEN DECISION**. Google OAuth/SSO is excluded.

### Lead and CRM

Lead supports optional website, normalized domain, industry/location, public business email/phone, active/archive lifecycle and current pipeline status. StatusHistory records every movement, including skipped and reversed stages. The history is necessary to compute `Reached` stage metrics. Notes and manual communication logs use Activity.

### Website audit and findings

Audit retains every run and its `completed`/`partial`/`failed` outcome. AuditCheck stores both successful and failed/unavailable checks, while Finding stores issue evidence with severity, affected URL, detection method and time. “Could not check” is represented explicitly and never as a pass.

### AI research and scoring

ResearchSummary/Claim/Evidence represent business summary and claim-level citations. LeadScore stores version `v1`, 0–100 total, factor/rule breakdown, top three reasons, incomplete state, evidence references, and explanation. Required scoring supports:

- Website problems (40), Fit (30), Activity (20), Public Contact (10).
- HTTPS/certificate; mobile viewport/overflow; speed alternatives; broken-link counts; SEO findings.
- Industry/location/service fit against the profile; public activity/contact signals.
- Missing evidence scoring zero and Incomplete marking when required audit/research evidence could not be collected.
- LLM explanation only; numeric points/reasons remain deterministic.

Location hierarchy and related-industry taxonomy are **OPEN DECISIONS** because their matching semantics are not defined by the sources.

### Outreach drafts

Original generated text and current edited text remain separately persisted. Evidence references, generated/edited/copied state and copy timestamp support the user-reviewed workflow. DNC is checked by domain at generation.

### Job persistence

PostgreSQL Job persists queue lifecycle and recovery details. It supports queued/running/terminal status, step/progress when available, bounded retries and association with a lead. It is not a complete BullMQ payload store.

### Request idempotency

IdempotencyRecord stores a workspace-scoped request key, fingerprint, and original response for safe retries. It does not recover work after a process crash or replace durable Job state.

### Usage quotas

UsageEvent supports per-user daily/monthly analysis and draft counts and global daily token/PageSpeed budgets. Counters need timezone/window configuration; exact period semantics are not specified.

## 9. Demo data and reset strategy

- A repeatable seed script creates/updates only a specifically identified demo organization and its shared demo user.
- Seed approximately 12 fictional leads across every status, with representative audit/check/finding, research/evidence, score and draft history. Seeded results do not depend on external providers.
- On the first demo request after the 24-hour deadline, acquire a reset lock/transaction scoped to the demo organization, discard only that workspace's demo dataset and active result-producing work, reseed fixtures, and advance reset metadata.
- Ordinary organizations, user data and suppressions are never part of a demo reset query.
- Demo live analysis uses five-per-day shared quota; demo account email/password mutation is rejected.
- Exact concurrency lock and event-retention behavior across reset is **OPEN DECISION**. Preserve enough reset/usage metadata to avoid two concurrent requests resetting twice or bypassing the daily cap.

## 10. Data integrity and analytics rules

1. A lead with no website is valid and has no automatic audit/research/score job.
2. A lead with a website queues the ordered analysis chain only after successful persistence and quota/bulk decision.
3. Duplicate detection is based on normalized domain within organization; a DNC domain remains suppressed after a lead is permanently deleted and re-imported.
4. Status change and history insert are one transaction. Initial status history records `null → NEW`.
5. Reaching a later stage implies prior stages for analytics: New → Meeting counts as reaching Contacted, Replied and Meeting. Lost alone does not count as a reply.
6. Won/Lost dashboard totals use current status; an earlier Won/Lost history row does not keep a lead in that current-status total.
7. Overall conversion = current Won / total leads added × 100. Reply rate = leads that reached Replied or later / leads that reached Contacted or later × 100. Stage conversions are Contacted→Replied→Meeting→Won using reached history. Archived and deleted leads are excluded. Zero denominators return “No data”.
8. Archive sets `archivedAt`; it does not delete data and may be restored. Permanent deletion is irreversible for the lead and its dependent history/results. Usage events remain for quota/accounting and clear `leadId` attribution if the lead is removed.
9. DNC is not a pipeline status and does not depend on Lead existence.
10. Score and audit history are immutable snapshots; profile updates do not alter old audit/research or rewrite old scores.
11. Failed/unavailable checks remain distinguishable; no null/empty result may be interpreted as a pass.
12. Job retries and duplicate delivery must not duplicate analysis quota events, status transitions, audit results or drafts.

## 11. Migration strategy

- Define the initial schema in Prisma and commit versioned Prisma migrations. Do not use production `db push` as a migration strategy.
- Review generated SQL for foreign keys, delete policies, nullable unique domains, JSONB fields and indexes before applying.
- Run migrations against local PostgreSQL and a disposable/test database in CI before deployment.
- Backfill new non-null values in stages (nullable column → populate → validate → constrain) if real data exists.
- Ensure app and worker versions are compatible with the migration during Render deploy/sleep/restart.
- Run seed separately from migration; seed must be idempotent and demo-scoped.
- Neon free-plan history is about six hours and is not a long-term backup. Operational restore/backup requirements beyond that are **OPEN DECISION** and must not be represented as guaranteed retention.

## 12. Open decisions and assumptions requiring approval

1. **APPROVED — Domain normalization:** use the canonical host from the submitted URL; lowercase IDNA ASCII DNS name, no trailing dot or port, strip one leading `www.`, preserve other subdomains, and do not merge shared hosts. Apply to lead uniqueness and DNC.
2. **OPEN DECISION — Location shape:** how target location labels and lead locations map to same city/region/country scoring.
3. **OPEN DECISION — Related industry:** approved taxonomy/mapping for the 5-point related-industry rule.
4. **OPEN DECISION — Session details:** lifetime, idle-versus-absolute expiry, rotation, password-reset invalidation, and CSRF token transport. PostgreSQL opaque sessions and CSRF protection, Argon2id, and one-hour single-use reset tokens are approved.
5. **OPEN DECISION — Audit payload:** exact typed measurements/check outcomes versus bounded JSON details; verification-state enum.
6. **OPEN DECISION — Evidence retention:** captured content/excerpt length and source-page data retention.
7. **OPEN DECISION — Quotas:** calendar or rolling daily/monthly windows and timezone; global budget reset timezone.
8. **OPEN DECISION — Job deletion/archive race:** terminal job state and whether orphan job metadata survives permanent lead deletion.
9. **OPEN DECISION — Demo reset locking:** exact durable lock, reset marker and shared quota event behavior.
10. **APPROVED — Tenant cardinality:** one workspace/membership per user in MVP; preserve organization membership for future multi-tenancy. No workspace-management UI/API in MVP.
11. **OPEN DECISION — Existing draft under DNC:** requirements prohibit generation; DESIGN.md and Stitch say to block copying too. Approve whether copy/export of an already-created draft is blocked after suppression is added.
12. **OPEN DECISION — Idempotency retention:** retention duration and cleanup policy for completed request keys and replayable responses.

## 13. Source references

- Core entities, tenancy and product retention: [PRD.md](./PRD.md)
- Required data, status formulas, audit states, quotas, demo and security: [REQUIREMENTS.md](./REQUIREMENTS.md)
- Point rules, bands, incomplete conditions and versioning: [SCORING-SPEC.md](./SCORING-SPEC.md)
- User actions, archive/delete/DNC and analysis ordering: [USER-FLOWS.md](./USER-FLOWS.md)