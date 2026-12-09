# LeadPilot — Software Requirements Specification (SRS)

**Product:** LeadPilot — AI Lead Research & Website Intelligence Platform  
**Document:** REQUIREMENTS.md  
**Version:** 1.0  
**Status:** Locked for final review  
**Date:** 9 December 2026

---

## 1. Requirements Overview

### 1.1 Purpose

This document defines the functional and non-functional requirements for LeadPilot MVP.

It describes what the system must do, how users interact with its features, what data is accepted and returned, and which conditions must be satisfied before a feature is considered complete.

The requirements are based on the LeadPilot Product Requirements Document (PRD).

### 1.2 Product Overview

LeadPilot is an AI-powered B2B lead research and website intelligence platform.

It helps freelancers and small agencies:

- Discover potential business leads.
- Audit business websites.
- Research business services and target customers.
- Identify website-related business opportunities.
- Generate personalized outreach drafts.
- Track leads through a CRM pipeline.
- Monitor lead and conversion analytics.

### 1.3 MVP Objectives

1. Allow users to discover and import business leads.
2. Audit websites and identify technical and SEO issues.
3. Generate evidence-based business research summaries.
4. Calculate transparent lead opportunity scores.
5. Generate personalized outreach drafts.
6. Manage leads through a CRM pipeline.
7. Display basic business and lead analytics.

### 1.4 MVP Product Boundary

The MVP will provide a single-user workspace experience.

The underlying data model should support future organization-based multi-tenancy without requiring a complete architectural redesign.

The MVP will not include team collaboration, billing, automated email sending, or a general-purpose CRM.

### 1.5 Project Context

LeadPilot is a portfolio project. It must:

- Run on free-tier services only, with no credit card.
- Be easy for a reviewer to try, through a demo account with sample data.
- Stay clean, tested and documented, without enterprise compliance programs.

---

## 2. Functional Requirements

Functional requirements describe the actions and capabilities the system must provide.

### FR-01: Authentication

- Users must be able to register using email and password.
- Users must be able to sign in and sign out.
- Protected application routes must require authentication.
- Invalid credentials must produce a clear error.
- Authentication credentials must never be exposed to the frontend.
- Passwords must be securely hashed.
- Password hashes must use Argon2id. Passwords must be at least 10 characters; no composition rules are imposed.
- Users must only access their own authorized workspace data.
- Users must be able to reset a forgotten password through an emailed, single-use, expiring link. The response must not reveal whether the email has an account.
- Password-reset tokens must expire after one hour, be stored only as a hash, and be invalidated atomically on use.
- Browser authentication uses an opaque PostgreSQL-backed session and CSRF protection for state-changing requests.
- Email verification and account deletion are P1.

### FR-02: Lead Discovery

- Users must be able to search businesses by name, industry, location, and keyword.
- Users must be able to add a lead manually using a business name. The website URL is optional.
- A lead without a website must be saved and flagged "No website". It is not audited or scored until a website is added.
- Users must be able to import leads through CSV.
- The system must normalize website domains before duplicate detection.
- Use one canonical host normalizer for lead duplicates and Do Not Contact; use the submitted URL host, remove a trailing dot and port, lowercase/IDNA-normalize DNS names, strip one leading `www.`, preserve other subdomains, and do not merge shared hosts.
- Duplicate leads must be identified before saving.
- Users must be able to review search results before importing them.
- Lead discovery must use an approved and permitted data provider.
- Provider integration must be replaceable without changing core lead management logic.
- Saving a lead that has a website must start the analysis chain (FR-09).
- Users must be able to edit a lead's name, website, industry, location and contact. Changing the website marks earlier results outdated and restarts the analysis chain.
- Users must be able to archive a lead (hidden from lists, excluded from analytics, restorable) and permanently delete it after confirmation.
- Retry-sensitive lead creation, imports, job submissions, and status/history writes must use durable workspace-scoped idempotency keys; replays must not duplicate records, jobs, or quota reservations.

**Initial provider:** OpenStreetMap through the Overpass API, with Nominatim for place names. Results without a website are saved and flagged "No website". The `duckduckgo-search` library is not used in the MVP because it scrapes search results and may breach the source's terms. OpenStreetMap attribution (ODbL) must be shown.

Manual entry and CSV import must work independently of the external discovery provider.

### FR-03: Website Audit

The system must audit a business website for:

- Broken internal links.
- Broken external links.
- Page titles.
- Meta descriptions.
- Heading structure.
- Missing image alt text.
- Sitemap availability.
- robots.txt availability.
- Mobile viewport and responsiveness issues.
- Page performance.
- HTTPS availability.
- Certificate validity where verifiable.

Each audit finding must include:

- Finding title.
- Description.
- Severity.
- Affected URL.
- Detection method or category.
- Timestamp.
- Verification status.

A failed or unavailable check must never be presented as a successful check.

Severity must be one of `high`, `medium`, `low` or `info`. Thresholds are defined in the scoring specification; PRD section 7.2 gives examples.

The system must support:

- Audit job creation, started automatically when a lead with a website is saved.
- Audit progress visibility.
- Audit completion status.
- Failed and partially completed audit states.
- Audit result history.
- A manual Re-run Analysis that keeps earlier results.

### FR-04: AI Business Research

- The system must analyze publicly accessible business website content.
- It must summarize what the business does.
- It must identify available services.
- It must identify target customers when evidence exists.
- Each factual statement must reference its source page.
- The system must distinguish verified information from uncertain information.
- Missing information must be marked as `not_found`.
- The AI must not invent business details.
- Users must be able to view the research results.

### FR-05: AI Lead Scoring

- Every eligible lead must be assigned an opportunity score between 0 and 100. A lead is eligible when it has a website and has been through the analysis chain. If audit or research evidence is missing, the score is marked incomplete.
- The score must be calculated using transparent rules.
- The LLM must explain the score but must not independently determine the numeric score.
- The system must display the score breakdown.
- The system must display the top three scoring reasons.
- Missing evidence must not be treated as positive evidence.
- Incomplete scoring must be clearly identified.
- The fit factor must use the user's onboarding profile (services, industries, locations).
- Scores must be recalculated automatically when the profile changes. Recalculation must not re-run audits or research.
- Contact and activity evidence must come only from public business information on the lead's own website or the approved data source.

**Proposed scoring weights:**

| Factor | Weight |
|---|---:|
| Website problem severity | 40 |
| Service and market fit | 30 |
| Business activity evidence | 20 |
| Public business contact availability | 10 |
| **Total** | **100** |

Exact sub-factor rules and thresholds are defined in `SCORING-SPEC.md` (rule version `v1`).

### FR-06: AI Outreach Generator

- Users must be able to generate personalized email drafts.
- Drafts must use business research and actual website audit findings.
- Outreach claims must be traceable to supporting evidence.
- Users must be able to review generated drafts.
- Users must be able to edit a draft in the app. Both the generated and the edited text must be stored.
- Users must be able to copy a draft or export it as plain text.
- Every draft must include a standard opt-out line and placeholders for sender name and business address. Copy and export must warn if any placeholder is unfilled.
- Draft status must be `generated`, `edited` or `copied`.
- Leads marked `Do Not Contact` must not receive generated outreach drafts.
- The system must not send emails automatically.

### FR-07: CRM & Lead Pipeline

The system must support these pipeline stages:

`New → Contacted → Replied → Meeting → Won / Lost`

Movement between stages is unrestricted:

- A lead may skip stages and move backward.
- Won and Lost can be reached from any stage.
- Moving out of Won or Lost reopens the lead.
- Every move is recorded in status history.

Users must be able to:

- View all saved leads.
- Update lead status.
- View lead details.
- Add notes.
- Record manual communication activities.
- View status history.
- Mark a lead as `Do Not Contact`. The flag is stored by normalized domain, survives archive, deletion and re-import, and can be removed only by the user after confirmation.
- Filter leads by status.

### FR-08: Analytics & Reports

The dashboard must display:

- Total leads added.
- Leads contacted.
- Replies received.
- Meetings scheduled.
- Won leads.
- Lost leads.
- Conversion rates, calculated as follows.

| Rate | Formula |
|---|---|
| Overall conversion | Leads currently Won / total leads added × 100 |
| Outreach reply rate | Leads that reached Replied or later / leads that reached Contacted or later × 100 |
| Stage to stage | Leads that reached the next stage / leads that reached the current stage × 100, for Contacted → Replied → Meeting → Won |

Counting rules:

- "Reached" is based on status history, so moving back does not remove it.
- Reaching a later stage counts the earlier ones.
- Lost alone does not count as a reply; Replied followed by Lost does.
- Won and Lost totals use the current status.
- Archived and deleted leads are excluded.
- A zero denominator shows "No data".

Post-MVP reporting may include:

- Industry breakdown.
- Location breakdown.
- PDF audit reports.

### FR-09: Background Jobs

- Website audits must run as background jobs.
- Long-running research tasks must not block normal API requests.
- The system must expose job status.
- Failed jobs must support controlled retries.
- Jobs must support timeout and resource limits.
- Job execution must be observable.
- Users must receive clear status information.
- Saving a lead with a website must queue an analysis chain: audit, then research, then scoring. Each step starts when the previous one finishes.
- If the audit is `failed`, research runs only when readable content was captured, and the score is marked incomplete.
- Outreach drafts must never be generated automatically.
- Re-run Analysis repeats the whole chain, keeps earlier results, and is disabled while a chain is queued or running.
- A job that times out ends as `failed` with reason `timeout`. Cancelling jobs is not supported in the MVP. Archiving or deleting a lead discards results of its running jobs.
- Bulk imports must respect per-user and global concurrency and usage limits. Jobs wait in the queue.
- Job state must be stored in PostgreSQL so jobs survive a server restart or sleep. On startup, jobs left `queued` or `running` beyond a threshold must be requeued.

BullMQ will manage Node.js background jobs.

Node.js workers will communicate with the Python FastAPI research service.

Express.js and Prisma will own application database writes.

LLM calls run in the Node workers (LangChain.js). The Python service only crawls and audits.

### FR-10: Onboarding and Fit Profile

- After registration the user must complete a one-step onboarding screen before using the application.
- The screen collects services offered, target industries and target locations, with at least one value in each.
- Protected pages must redirect to onboarding until it is saved.
- The user must be able to edit these values in Settings at any time. Saving changes triggers score recalculation (FR-05).
- Profile data must be visible only to its owner.

### FR-11: Usage Quotas

- Each user has configurable quotas. Defaults: 30 analyses per month, 10 per day, and 30 draft generations per month.
- One analysis is one pass through audit, research and scoring. A re-run counts. Recalculating scores after a profile change does not.
- Saving or importing more than 10 leads at once must ask for confirmation, showing how many analyses would start and how many remain in the quota.
- Leads beyond the remaining quota, or declined at confirmation, must be saved flagged "Not analyzed". The user can start their analysis later with an Analyze button.
- A global daily budget for LLM tokens and PageSpeed calls must exist. When a provider limit or the budget is hit, jobs wait and retry with backoff, and the user sees "Waiting for AI capacity".
- Quota use and reset times must be visible in the interface.
- Usage must be recorded per user.

### FR-12: Demo Mode

- The landing page must offer "Try the demo", which signs in to a shared demo account without registration.
- The demo account must be seeded with about 12 fictional sample leads covering every pipeline stage, each with a stored audit, research, score and draft, so nothing needs a live API call to look complete.
- Seeding must be a repeatable script, also used for local development.
- Demo data must reset every 24 hours. A reset on the first request after the deadline is acceptable.
- Demo users must not be able to change the email or password. Live analysis in the demo is limited by a small shared daily quota (5 per day).
- A banner must tell demo users that data resets.
- Seeding and reset must never touch other users' data.

---

## 3. Non-Functional Requirements

### 3.1 Performance

- Dashboard and search pages should load within 2 seconds at p95 under the defined MVP test environment.
- A single-site audit should target completion within 3 minutes at p95 under the defined audit limits.
- Long-running tasks must run asynchronously.
- The UI must display audit progress.
- API requests must not wait for complete website audits.

### 3.2 Security

- All protected API endpoints must require authentication.
- Backend authorization must be enforced independently of frontend UI restrictions.
- Users must never access another user's or organization's records.
- All external website URLs must undergo validation.
- Private, loopback, link-local, and internal network addresses must be blocked.
- DNS resolution and redirect destinations must be validated.
- SSRF protection must apply to every outbound request.
- Scraped website content must be treated as untrusted input.
- Prompt injection attempts in scraped content must not override system instructions.
- Secrets and API keys must be stored in environment variables or a secret manager.
- HTTPS must be used in production.
- Request size, rate, and resource limits must be enforced.
- API rate limits must be configurable by route/category and return a stable `429 RATE_LIMITED` error. Numerical thresholds and retry-header policy require owner approval; do not invent them.

### 3.3 Reliability

- Background jobs must expose success, failure, and partial completion states.
- Retry logic must be bounded.
- Failed checks must not be marked as passed.
- Database operations must preserve data integrity.
- Retry-sensitive writes must replay the original response for the same workspace/operation/key and canonical request; reusing a key with a different request must return a conflict. Idempotency does not replace job recovery.
- Audit failures must not corrupt existing lead records.
- Backups rely on the database host's history window (about 6 hours on Neon's free plan). This is not a long-term backup.

### 3.4 Scalability

- The system must keep frontend, API, and research service responsibilities separate.
- Audit concurrency must be configurable.
- Redis and BullMQ must support background job processing.
- Browser automation must use controlled resource limits.
- The architecture must support future multi-tenant SaaS expansion.

### 3.5 Maintainability

- TypeScript must be used for frontend and backend application code.
- Python must be used for the research and browser automation service.
- Code must follow modular architecture.
- Shared TypeScript contracts should be maintained in `packages/shared` where appropriate.
- Python API schemas must use Pydantic.
- API contracts must remain consistent between Node.js and Python.
- Database schema changes must use Prisma migrations.

### 3.6 Usability

- The interface must provide clear navigation.
- Loading, empty, success, and error states must be available.
- Audit findings must be understandable.
- Lead scores must include explanations.
- AI-generated content must be editable or copyable before use.
- Supported browsers: current versions of Chrome, Edge, Firefox and Safari.

### 3.7 Cost Control

- AI usage must be measurable.
- Token usage must be limited.
- Website audit concurrency must be capped.
- Page count, file size, and request duration must be limited.
- External provider usage must respect its plan and quota.
- Usage limits must be configurable.
- Automatic analysis must not run without limit: bulk imports and searches must respect per-user usage limits, and the user must be told when jobs are waiting or blocked.
- No feature may need a paid service or a credit card.
- All provider limits must be configuration values, because free limits change.

### 3.8 Portfolio and Documentation

- A README with an architecture diagram, setup steps, and a short demo walkthrough.
- One-command local setup (Docker Compose), an `.env.example`, and a seed script.
- API documentation (OpenAPI).
- Automated tests for URL and redirect validation, scoring rules, conversion formulas and tenant isolation, run in CI (GitHub Actions).
- No SSO, audit-log exports or formal compliance programs.

---

## 4. Feature List

| ID | Feature | Description |
|---|---|---|
| F-01 | Authentication | Secure user registration and login |
| F-02 | Lead Discovery | Find and import business leads |
| F-03 | Website Audit | Detect website and SEO issues |
| F-04 | AI Business Research | Understand business services and customers |
| F-05 | AI Lead Scoring | Calculate explainable opportunity scores |
| F-06 | AI Outreach | Generate personalized email drafts |
| F-07 | CRM Pipeline | Track lead communication and progress |
| F-08 | Analytics | Monitor lead and conversion metrics |
| F-09 | Background Jobs | Process long-running tasks |
| F-10 | Security & Validation | Protect URLs, data, and external requests |
| F-11 | Onboarding & Fit Profile | Collect services, industries and locations used for scoring |
| F-12 | Usage Quotas | Keep usage inside free API limits |
| F-13 | Demo Mode | Shared demo account with sample data |

---

## 5. Feature Priority

Priority definitions:

- **P0:** Required for MVP launch.
- **P1:** Important improvement after MVP.
- **P2:** Future enhancement.

| Feature | Priority | MVP |
|---|---|---|
| Authentication | P0 | Yes |
| Password reset | P0 | Yes |
| Onboarding and fit profile | P0 | Yes |
| Automatic analysis chain | P0 | Yes |
| Re-run Analysis | P0 | Yes |
| Draft editing, opt-out line and plain-text export | P0 | Yes |
| Usage quotas | P0 | Yes |
| Demo mode and seed data | P0 | Yes |
| README, diagrams, tests and CI | P0 | Yes |
| Lead edit, archive and delete | P0 | Yes |
| Manual lead entry | P0 | Yes |
| CSV import | P0 | Yes |
| External lead discovery | P0 | Yes, after provider approval |
| Duplicate detection | P0 | Yes |
| Website SEO audit | P0 | Yes |
| Broken link detection | P0 | Yes |
| Mobile audit | P0 | Yes |
| Performance audit | P0 | Yes |
| HTTPS check | P0 | Yes |
| AI business summary | P0 | Yes |
| Evidence references | P0 | Yes |
| Lead scoring | P0 | Yes |
| Outreach drafts | P0 | Yes |
| CRM pipeline | P0 | Yes |
| Basic analytics | P0 | Yes |
| Email verification | P1 | No |
| Account deletion | P1 | No |
| Outreach tone and language selection | P1 | No |
| Proposal and follow-up generation | P1 | No |
| Industry and location breakdown | P1 | No |
| Website screenshots | P1 | No |
| Saved searches | P1 | No |
| Follow-up reminders | P1 | No |
| Editable research summary | P1 | No |
| PDF audit report | P1 | No |
| Automated email sending | P2 | No |
| Team collaboration | P2 | No |
| Billing and subscriptions | P2 | No |

---

## 6. Feature Details

### 6.1 Authentication

**Input:**
- Email.
- Password.

**Output:**
- Authenticated session.
- User profile.
- Authentication status.

**Business rules:**
- Protected routes require authentication.
- Session expiration must be handled.
- Unauthorized access must be rejected.

### 6.2 Lead Discovery

**Input:**
- Business name.
- Industry.
- Location.
- Keyword.
- Website URL.
- CSV file.

**Output:**
- Business name.
- Website.
- Domain.
- Location, when available.
- Industry, when available.
- Public business contact, when available.
- Import status.

**Business rules:**
- Normalize domains before duplicate detection.
- Manual entry must remain available.
- External provider failures must not disable manual entry or CSV import.
- Only permitted data sources may be used.
- A website is optional. Leads without one are saved and flagged.

### 6.3 Website Audit

**Input:**
- Public website URL.
- Audit configuration.
- Optional crawl limits.

**Output:**
- Audit status.
- Findings.
- Severity.
- Affected URLs.
- Summary.
- Timestamp.
- Failed or unavailable check information.

**Audit limits:**

The following values must be configurable and approved before production:

| Limit | Initial decision |
|---|---|
| Maximum pages per audit | 10 |
| Maximum crawl depth | 2 |
| Per-page timeout | 15 seconds |
| Total audit timeout | Target under 3 minutes |
| Concurrent audits | 2 locally, 1 on Render (512 MB); configurable |
| Maximum response size | 2 MB per page |
| Redirect limit | 5 |

The crawler must respect robots.txt and domain rate limits.

It must not bypass CAPTCHAs, authentication, or access restrictions.

### 6.4 AI Business Research

**Input:**
- Website content.
- Page URLs.
- Audit results.

**Output:**
- Business summary.
- Services.
- Target customers.
- Evidence references.
- Confidence or verification status.

**Business rules:**
- No unsupported factual claims.
- Every factual statement must have source evidence.
- Missing data must be explicitly identified.
- Scraped content must be isolated from trusted instructions.

### 6.5 AI Lead Scoring

**Input:**
- Website audit findings.
- Business research.
- User fit profile (services, industries, locations).
- Business activity evidence.
- Public contact availability.

**Output:**
- Score from 0–100.
- Factor breakdown.
- Top three reasons.
- Score calculation version.
- Incomplete status where required evidence is unavailable.

**Business rules:**
- Numeric scores must be rule-based.
- LLM explanations must not modify numeric scores.
- Scoring weights must total 100.
- Score rules must be versioned.

### 6.6 AI Outreach

**Input:**
- Business information.
- Audit findings.
- Research summary.
- Selected language and tone, when supported.

**Output:**
- Email subject.
- Email body.
- Evidence references.

**Business rules:**
- Drafts must be user-reviewed.
- Do Not Contact leads must be blocked.
- Unsupported claims must not appear.
- No automatic sending in MVP.

### 6.7 CRM Pipeline

**Input:**
- Lead ID.
- New pipeline status.
- Notes.
- Activity information.
- Do Not Contact setting.

**Output:**
- Updated lead.
- Activity history.
- Status history.

**Business rules:**
- Status changes must be recorded.
- Users must be able to view previous status history.
- Do Not Contact must block outreach generation.

### 6.8 Analytics

**Input:**
- Lead records.
- Pipeline statuses.
- Activity records.

**Output:**
- Lead totals.
- Stage totals.
- Conversion rates.
- Won and lost counts.

**Business rules:**
- Analytics must be based on stored records.
- Empty datasets must show an empty state.
- Conversion calculations must use the formulas and counting rules in FR-08.

---

## 7. User Permissions

### 7.1 MVP User Roles

The MVP supports a single-user workspace experience.
Each MVP user has exactly one workspace membership. Preserve organization-based ownership so future multi-tenancy can be added, but do not implement workspace creation, team collaboration, or membership management.

| Action | Authenticated User | Unauthenticated Visitor |
|---|---|---|
| View public landing page | Yes | Yes |
| Register | No (already signed in) | Yes |
| Sign in | Yes | Yes |
| Try the demo | No (already signed in) | Yes |
| View own dashboard | Yes | No |
| Create leads | Yes | No |
| Import CSV | Yes | No |
| Re-run analysis | Yes | No |
| Edit fit profile | Yes | No |
| View research | Yes | No |
| Generate outreach draft | Yes | No |
| Update CRM | Yes | No |
| View analytics | Yes | No |
| Access another user's data | No | No |

### 7.2 Future Organization Architecture

The database should be designed to support:

- User.
- Organization.
- Organization membership.
- Organization-owned leads.
- Organization-owned audits.
- Organization-owned research and activities.

Each tenant-owned record must contain an appropriate organization reference.

Backend queries must enforce organization-level authorization.

Frontend filtering alone is not sufficient for tenant isolation.

Team roles and collaboration are outside MVP scope.

---

## 8. Input Requirements

| Input | Type | Requirement |
|---|---|---|
| Email | String | Valid email format |
| Password | String | Must satisfy password policy |
| Business name | String | Required for manual lead entry |
| Website URL | URL | Optional; valid public HTTP/HTTPS URL when provided |
| Industry | String | Optional |
| Location | String | Optional |
| Keyword | String | Optional search input |
| Services offered | List of strings | Required at onboarding, at least one |
| Target industries | List of strings | Required at onboarding, at least one |
| Target locations | List of strings | Required at onboarding, at least one |
| CSV file | File | Supported CSV format |
| Lead status | Enum | Valid pipeline stage |
| Notes | String | Length limited |
| Outreach language | Enum/String | Supported language |
| Outreach tone | Enum/String | Supported tone |

### 8.1 Website URL Input

- Only HTTP and HTTPS URLs are allowed.
- Reject unsupported URL schemes.
- Reject localhost and private IP destinations.
- Validate resolved IP addresses.
- Revalidate every redirect destination.
- Prevent DNS rebinding and SSRF.
- Do not expose internal network details in error messages.

### 8.2 CSV Input

- Validate file type and structure.
- Validate required columns.
- Reject malformed rows.
- Identify duplicate domains.
- Report invalid rows to the user.
- Limit upload size and row count.

Columns: `Business Name` (required), `Website` (optional), `Email` (optional). Header matching ignores case and extra spaces. Other columns are ignored. An `Email` value is stored as the lead's public business contact.

Limits (configurable): 1 MB and 100 rows per file. A file with more than 10 valid rows triggers the bulk confirmation in FR-11.

---

## 9. Output Requirements

### 9.1 Lead Output

Each lead should expose:

- ID.
- Business name.
- Website URL.
- Normalized domain.
- Industry.
- Location.
- Contact information, when available.
- Lead status.
- Created date.
- Updated date.

### 9.2 Audit Output

Each audit should expose:

- Audit ID.
- Lead ID.
- Status.
- Start time.
- Completion time.
- Summary.
- Findings.
- Failed checks.
- Partial completion information.

### 9.3 Research Output

Research results should expose:

- Business summary.
- Services.
- Target customers.
- Source URLs.
- Verification status.
- Research timestamp.

### 9.4 Scoring Output

Scoring results should expose:

- Numeric score.
- Factor breakdown.
- Top reasons.
- Scoring rule version.
- Completion status.

### 9.5 Outreach Output

Outreach drafts should expose:

- Subject.
- Body.
- Supporting evidence.
- Creation timestamp.
- Draft status.

### 9.6 Job Output

Background job responses should expose:

- Job ID.
- Job type.
- Current status.
- Progress, when available.
- Created timestamp.
- Error information, when applicable.

---

## 10. Validation Requirements

### 10.1 Authentication Validation

- Validate email format.
- Enforce password policy.
- Reject missing credentials.
- Reject invalid credentials.
- Prevent unauthorized session access.

### 10.2 Lead Validation

- Business name must not be empty.
- Services, target industries and target locations must each have at least one value at onboarding.
- Website URL must be valid when provided.
- Normalize domains consistently.
- Detect duplicate leads.
- Validate pipeline status against allowed values.

### 10.3 Website Audit Validation

- Validate URL scheme.
- Block private and internal network destinations.
- Revalidate redirects.
- Apply crawl depth and page limits.
- Apply request timeout.
- Apply response size limits.
- Handle unsupported content types safely.

### 10.4 AI Validation

- Validate LLM response structure.
- Validate required fields.
- Require source references for factual claims.
- Reject unsupported or malformed output.
- Do not accept arbitrary model-generated numeric scores.
- Handle invalid or incomplete responses.

### 10.5 CSV Validation

- Validate headers.
- Validate row structure.
- Validate URLs and required fields.
- Detect duplicates.
- Report rejected rows.

---

## 11. Error Scenarios

| Scenario | Expected Behavior |
|---|---|
| Invalid login | Display authentication error |
| Expired session | Redirect to sign-in |
| Unauthorized API request | Return 401 |
| Forbidden resource access | Return 403 or safe not-found response |
| Duplicate lead | Show duplicate warning |
| Invalid URL | Reject audit request |
| Private IP URL | Block request |
| Redirect to private IP | Block request |
| Website unavailable | Mark audit as failed or partial |
| Website blocks crawler | Show unable-to-check status |
| Page timeout | Record failed check |
| Broken external link | Record finding |
| LLM API unavailable | Preserve existing data and report failure |
| Invalid LLM output | Reject malformed output |
| Redis unavailable | Report job submission failure |
| Job timeout | Mark job `failed` with reason `timeout` |
| CSV invalid | Show row-level validation errors |
| Empty lead list | Display empty state |
| Database unavailable | Return safe server error |
| Do Not Contact enabled | Block outreach generation |
| Lead has no website | Save lead, flag it, skip analysis |
| Onboarding not completed | Redirect to onboarding |
| Analysis quota used | Save the lead as "Not analyzed", show reset time |
| LLM or PageSpeed rate limit | Keep the job waiting and retry with backoff |
| Demo data reset | Show a notice and reload the data |

### 11.1 Partial Failure Handling

A partial audit must preserve successful findings.

A failed individual check must not cause unrelated successful checks to be discarded.

The system must distinguish:

- `completed`
- `partial`
- `failed`
- `queued`
- `running`

---

## 12. Acceptance Criteria

A feature is accepted only when its required behavior, validation, security, and error handling are verified.

### AC-01: Authentication

- [ ] User can register.
- [ ] User can sign in.
- [ ] User can sign out.
- [ ] Protected routes reject unauthenticated access.
- [ ] Passwords are securely stored.
- [ ] Passwords use Argon2id; reset tokens are single-use, stored only as hashes, and expire after one hour.
- [ ] Opaque PostgreSQL sessions are used, and state-changing cookie-authenticated requests are protected against CSRF.
- [ ] Unauthorized data access is prevented.
- [ ] Registration creates exactly one workspace membership for the user; no workspace-management UI/API is included.

### AC-02: Lead Discovery

- [ ] User can add a lead manually.
- [ ] User can import CSV.
- [ ] User can search through the approved provider.
- [ ] Duplicate domains are detected.
- [ ] Invalid lead inputs are rejected.
- [ ] A lead can be saved without a website and is flagged.
- [ ] A lead can be edited, archived and deleted.
- [ ] Same-key/same-request retries do not duplicate leads, jobs, history, or quota reservations; same-key/different-request attempts conflict.

### AC-03: Website Audit

- [ ] Audit starts automatically when a lead with a website is saved.
- [ ] User can re-run the analysis.
- [ ] Audit runs in the background.
- [ ] User can see job status.
- [ ] SEO checks work.
- [ ] Broken links are detected.
- [ ] Mobile checks work.
- [ ] Performance checks work.
- [ ] HTTPS checks work.
- [ ] Every finding has an affected URL and timestamp.
- [ ] Failed checks are not marked as passed.
- [ ] SSRF protections are tested.

### AC-04: AI Business Research

- [ ] System generates a business summary.
- [ ] Services are identified when evidence exists.
- [ ] Source references are provided.
- [ ] Missing information is marked clearly.
- [ ] Unsupported claims are rejected or identified.

### AC-05: AI Lead Scoring

- [ ] Scores remain within 0–100.
- [ ] Scores follow approved rules.
- [ ] Factor breakdown is visible.
- [ ] Top three reasons are displayed.
- [ ] LLM cannot independently change numeric scores.
- [ ] Incomplete evidence is handled transparently.
- [ ] Changing the fit profile recalculates scores without re-running audits.

### AC-06: Outreach Generator

- [ ] User can generate an email draft.
- [ ] Draft uses business-specific evidence.
- [ ] User can review and copy the draft.
- [ ] User can edit a draft and both versions are stored.
- [ ] Every draft has an opt-out line, and copy warns about unfilled placeholders.
- [ ] Do Not Contact leads are blocked.
- [ ] No email is sent automatically.

### AC-07: CRM

- [ ] User can update pipeline stages.
- [ ] Stages can be skipped and reversed.
- [ ] Status history is recorded for every move.
- [ ] User can add notes.
- [ ] User can record manual communication.
- [ ] Do Not Contact setting works.

### AC-08: Analytics

- [ ] Lead totals are accurate.
- [ ] Pipeline counts are accurate.
- [ ] Overall conversion, reply rate and stage-to-stage rates match the FR-08 formulas, including skipped and reversed stages.
- [ ] Empty states work.
- [ ] Analytics reflect stored data.

### AC-09: Reliability & Security

- [ ] Background jobs support bounded retries.
- [ ] Job timeouts are enforced.
- [ ] API authorization is tested.
- [ ] Tenant isolation is tested.
- [ ] URL and redirect validation is tested.
- [ ] Secrets are not committed.
- [ ] Logs do not expose sensitive credentials.
- [ ] Jobs survive a server restart.
- [ ] A sample audit stays under about 400 MB of peak memory.

### AC-10: Onboarding and Automatic Analysis

- [ ] New users cannot reach the dashboard before completing onboarding.
- [ ] Profile can be edited in Settings.
- [ ] Saving a lead starts audit, research and scoring in order.
- [ ] A failed audit does not stop the chain from finishing with an incomplete score.
- [ ] Re-run Analysis is disabled while a chain is active.
- [ ] Bulk imports respect usage limits.
- [ ] Password reset links are single-use and expire.

### AC-11: Quotas and Demo Mode

- [ ] Analyses stop at the daily and monthly quota, and the user sees the reset time.
- [ ] Saving more than 10 leads asks for confirmation.
- [ ] Leads beyond the quota are saved as "Not analyzed" and can be analyzed later.
- [ ] Provider rate limits make jobs wait, not fail.
- [ ] "Try the demo" opens the demo account without registration.
- [ ] The demo account shows complete sample leads without live API calls.
- [ ] Demo data resets and other users' data is untouched.

---

## 13. Out of Scope

The following features are excluded from MVP:

- Automated email sending.
- Bulk email campaigns.
- Inbox synchronization.
- Automatic reply detection.
- Team roles and collaboration.
- Billing and subscription management.
- Browser extension.
- Native mobile application.
- Login-protected website scraping.
- Social network scraping.
- CAPTCHA bypass.
- General-purpose CRM functionality.
- Advanced predictive scoring.
- Machine-learning scoring based on won/lost history.
- Scheduled website re-audits.
- Automated lead enrichment from unapproved sources.

These features may be reconsidered in future releases.

---

## 14. Technical Constraints & Dependencies

### 14.1 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Backend API | Express.js + TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| Queue | Redis + BullMQ |
| Research Service | Python + FastAPI |
| Browser Automation | Playwright |
| AI | LLM API + LangChain |
| Charts | Recharts |
| Deployment | Vercel (frontend), Render free tier (backend), Neon (database); Docker Compose for local and demos |

### 14.2 Service Responsibilities

**Frontend**
- User interface.
- Authentication experience.
- Lead management.
- Dashboard and analytics.
- Audit and research result presentation.

**Express.js Backend**
- Authentication and authorization.
- Lead and CRM management.
- Database operations.
- Job creation and status APIs.
- AI workflow orchestration.

**Python FastAPI Research Service**
- Website crawling.
- Browser automation.
- Website auditing.
- Content extraction.
- Structured research input.

**Redis + BullMQ**
- Background queues.
- Job retries.
- Job status.
- Worker coordination.

**PostgreSQL + Prisma**
- Persistent application data.
- Database schema.
- Migrations.
- Data relationships.

### 14.3 Database Ownership

Express.js with Prisma owns application database writes.

Python FastAPI returns structured research and audit results to the Node.js worker/API workflow.

Python must not independently modify application tables unless a future architecture decision explicitly approves it.

### 14.4 External Dependencies

The following integrations require separate approval:

- Lead discovery: OpenStreetMap, Overpass and Nominatim (approved).
- LLM: Groq as primary and Google Gemini as fallback (approved).
- Google PageSpeed Insights API with a free API key (approved).
- Resend for password-reset email (approved).
- Outreach email provider, if introduced in a future version.

Provider selection, pricing, rate limits, and terms must be reviewed before integration.

### 14.5 Services (all free tier, no credit card)

Checked on 8 and 9 December 2026. Free limits change, so keep them in configuration.

| Need | Service | Notes |
|---|---|---|
| Frontend | Vercel (Hobby) | Personal, non-commercial use, which fits a portfolio |
| Express API and BullMQ worker | Render free web service | 512 MB RAM, sleeps after 15 idle minutes, about a minute to wake |
| Python analysis service | Render free web service | Same limits |
| Database | Neon Postgres (free) | 1 GB per project. Compute suspends after 5 idle minutes. Instant restore covers about 6 hours only |
| Queue | Redis for BullMQ | Redis container in Docker Compose. Hosted Redis is a check before coding (section 15) |
| LLM | Groq (primary), Google Gemini (fallback) through LangChain.js | Free limits are per model and change often |
| Page speed | Google PageSpeed Insights API | Free API key; about 25,000 queries per day per project (third-party guide) |
| Email | Resend (free) | 100 emails per day, 3,000 per month. Sending to any address without a verified domain is a check before coding |
| Lead data | OpenStreetMap Overpass and Nominatim | Fair-use limits, attribution required |
| CI | GitHub Actions | Free for public repositories |

Render figures come from a September 2026 free-tier comparison by Flavio Copes.

### 14.6 Deployment Topology

```mermaid
flowchart LR
    U["Browser"] --> W["Next.js on Vercel"]
    W -->|"/api rewrite"| A["Express API + BullMQ worker (Render)"]
    A --> DB[("Neon Postgres")]
    A --> R[("Redis")]
    A -->|"HTTPS + shared secret"| F["FastAPI + Playwright (Render)"]
    F --> PSI["PageSpeed Insights API"]
    A --> L["Groq / Gemini"]
    A --> M["Resend"]
    A --> O["OpenStreetMap"]
```

- **One service for API and worker.** Render's free tier has no separate background workers, so the BullMQ worker starts beside the Express API as its own module. It can be split out later.
- **Sleeping services.** Both Render services sleep after 15 idle minutes. Express calls the FastAPI health endpoint and retries for up to about 90 seconds before failing a job. The UI shows "Waking up the server".
- **Job safety.** PostgreSQL is the source of truth for job state. If Redis is lost or a server restarts, queued and running jobs older than a threshold are requeued (FR-09).
- **Service to service.** Express calls FastAPI over HTTPS with a shared secret header. Private networking on the free tier was not checked. FastAPI rejects requests without the secret and still blocks private addresses (SSRF).
- **Cookies.** Vercel and Render are different sites. Next.js rewrites proxy `/api` to Render so the session cookie stays first-party. CORS allows only the Vercel domain.
- **Neon.** Use the pooled connection string and a short connection retry, because compute wakes after idle.
- **Secrets** live in Vercel and Render environment variables, never in the repository.
- **Database writes** stay in Express and Prisma. The Python service writes nothing.

### 14.7 Playwright on 512 MB

The Python service must stay within Render's free memory limit.

- Use Chromium's headless shell. Keep one browser per process and reuse it. Open a new context per audit, and close pages and contexts as soon as they are done.
- Launch arguments: `--disable-dev-shm-usage`, `--disable-gpu`, `--disable-extensions`, `--disable-background-networking`, `--disable-default-apps`, `--disable-sync`, `--no-first-run`, `--mute-audio`, and `--js-flags=--max-old-space-size=256`. `--single-process` is not used because it crashes often.
- `--no-sandbox` is usually needed in containers. Run the service as a non-root user and keep it free of secrets other than the shared secret.
- Fetch pages with an HTTP client and parse the HTML for links and SEO checks. Use Playwright only for the mobile-layout check and for pages that need JavaScript to show content.
- Block images, media and fonts during crawling. Use a small viewport and a device scale factor of 1. Screenshots are P1.
- Open one page at a time. `AUDIT_CONCURRENCY` is 1 on Render and 2 locally.
- Enforce the 15-second page limit and the 3-minute audit limit. On timeout, mark the check "Could not check".
- Restart the browser after every 5 audits, or earlier if memory is high.
- If memory is near the limit, return "busy" so the job retries.
- Speed comes from the PageSpeed Insights API, not from running Lighthouse on the server.
- Before deployment, measure peak memory on sample sites. Target: under about 400 MB.

### 14.8 Local Docker Compose

One `docker compose up` starts the web app, the Express API with its worker, the FastAPI service, Redis and PostgreSQL. It runs the same code as the hosted setup, loads the seed data and uses `.env.example`. Hosted Neon replaces the local PostgreSQL container in production.

---

## 15. Open Decisions

Decided by the owner (8 and 9 December 2026):

| Decision | Outcome |
|---|---|
| Target market | Global, defaulting to US, UK, Canada and Australia local service businesses; English only |
| Lead discovery | OpenStreetMap (Overpass) |
| LLM | Groq primary, Gemini fallback, in Node workers |
| Page speed | Google PageSpeed Insights API plus Playwright |
| CSV | Columns `Business Name`, `Website`, `Email`; 1 MB and 100 rows |
| Drafts | Edit in the UI, copy or export, no sending, opt-out placeholder |
| Scoring | Four factors: website problems 40, fit 30, activity 20, contact 10 (`SCORING-SPEC.md`) |
| Quotas | 30 analyses per month, 10 per day, 30 drafts per month; demo 5 per day; confirmation above 10 leads |
| Audit limits | 10 pages, depth 2, 15 s per page, 3 minutes per audit, 5 redirects, 2 MB per page |
| Concurrency | 1 audit on Render, 2 locally |
| Password policy | At least 10 characters, Argon2id, no composition rules; reset tokens single-use, hash-only, one-hour lifetime |
| Data retention | Kept until the user deletes it; demo data resets daily |
| Hosting | Vercel, Render free tier, Neon; Docker Compose for local and demos |
| Backups and browsers | Neon history window; current Chrome, Edge, Firefox and Safari |

Checks before coding (short tests, not design blockers):

| Check | If it fails |
|---|---|
| Redis for BullMQ in the hosted setup: test Render's free Redis-compatible option or Upstash, and measure idle command use | Run the demo hosted with seeded data and a local queue, or use a command-light polling setting |
| Resend: send a reset email to an address that is not the account owner | Password reset works only with a verified domain; demo account needs none |
| Groq and Gemini: read the current free limits and set them in configuration | Lower the global daily budget |
| Peak memory of one audit on 512 MB | Reduce pages per audit on Render or lower the page limit |
| Render free private networking | Keep HTTPS with the shared secret |

Agents must not invent permanent product decisions for these items.

They must either use an approved configuration or document the unresolved dependency.

---

## 16. Requirement Change Management

- PRD defines product vision and scope.
- REQUIREMENTS.md defines functional and non-functional requirements.
- USER-FLOWS.md defines user journeys and interaction flows.
- DESIGN.md defines visual and interaction rules.
- ARCHITECTURE.md defines technical boundaries and service responsibilities.

If implementation requires changing an approved requirement:

1. Identify the requirement.
2. Explain the reason for the change.
3. Describe the impact.
4. Update the relevant documentation.
5. Obtain approval before implementing a scope-changing decision.

No coding agent should silently change MVP scope, scoring rules, security requirements, or service ownership.

---

**End of Requirements Document**