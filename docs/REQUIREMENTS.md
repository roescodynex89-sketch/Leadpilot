# LeadPilot — Software Requirements Specification (SRS)

**Product:** LeadPilot — AI Lead Research & Website Intelligence Platform  
**Document:** REQUIREMENTS.md  
**Version:** 0.2  
**Status:** Draft  
**Date:** 8 December 2026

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
- Users must only access their own authorized workspace data.

### FR-02: Lead Discovery

- Users must be able to search businesses by name, industry, location, and keyword.
- Users must be able to add a lead manually using a business name and website URL.
- Users must be able to import leads through CSV.
- The system must normalize website domains before duplicate detection.
- Duplicate leads must be identified before saving.
- Users must be able to review search results before importing them.
- Lead discovery must use an approved and permitted data provider.
- Provider integration must be replaceable without changing core lead management logic.

**Initial provider:** TBD.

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

The system must support:

- Audit job creation.
- Audit progress visibility.
- Audit completion status.
- Failed and partially completed audit states.
- Audit result history.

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

- Every eligible lead must be assigned an opportunity score between 0 and 100.
- The score must be calculated using transparent rules.
- The LLM must explain the score but must not independently determine the numeric score.
- The system must display the score breakdown.
- The system must display the top three scoring reasons.
- Missing evidence must not be treated as positive evidence.
- Incomplete scoring must be clearly identified.

**Proposed scoring weights:**

| Factor | Weight |
|---|---:|
| Website problem severity | 40 |
| Service and market fit | 30 |
| Business activity evidence | 20 |
| Public business contact availability | 10 |
| **Total** | **100** |

Exact sub-factor calculations and thresholds must be documented in a separate scoring specification before implementation.

### FR-06: AI Outreach Generator

- Users must be able to generate personalized email drafts.
- Drafts must use business research and actual website audit findings.
- Outreach claims must be traceable to supporting evidence.
- Users must be able to review generated drafts.
- Users must be able to copy generated drafts.
- Leads marked `Do Not Contact` must not receive generated outreach drafts.
- The system must not send emails automatically.

### FR-07: CRM & Lead Pipeline

The system must support these pipeline stages:

`New → Contacted → Replied → Meeting → Won / Lost`

Users must be able to:

- View all saved leads.
- Update lead status.
- View lead details.
- Add notes.
- Record manual communication activities.
- View status history.
- Mark a lead as `Do Not Contact`.
- Filter leads by status.

### FR-08: Analytics & Reports

The dashboard must display:

- Total leads added.
- Leads contacted.
- Replies received.
- Meetings scheduled.
- Won leads.
- Lost leads.
- Conversion rates between pipeline stages.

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

BullMQ will manage Node.js background jobs.

Node.js workers will communicate with the Python FastAPI research service.

Express.js and Prisma will own application database writes.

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

### 3.3 Reliability

- Background jobs must expose success, failure, and partial completion states.
- Retry logic must be bounded.
- Failed checks must not be marked as passed.
- Database operations must preserve data integrity.
- Audit failures must not corrupt existing lead records.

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

### 3.7 Cost Control

- AI usage must be measurable.
- Token usage must be limited.
- Website audit concurrency must be capped.
- Page count, file size, and request duration must be limited.
- External provider usage must respect its plan and quota.
- Usage limits must be configurable.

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

---

## 5. Feature Priority

Priority definitions:

- **P0:** Required for MVP launch.
- **P1:** Important improvement after MVP.
- **P2:** Future enhancement.

| Feature | Priority | MVP |
|---|---|---|
| Authentication | P0 | Yes |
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
| Maximum pages per audit | TBD |
| Maximum crawl depth | TBD |
| Per-page timeout | TBD |
| Total audit timeout | Target under 3 minutes |
| Concurrent audits | Configurable |
| Maximum response size | Configurable |
| Redirect limit | Configurable |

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
- Service fit information.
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
- Conversion calculations must use clearly defined denominators.

---

## 7. User Permissions

### 7.1 MVP User Roles

The MVP supports a single-user workspace experience.

| Action | Authenticated User | Unauthenticated Visitor |
|---|---|---|
| View public landing page | Yes | Yes |
| Register | Yes | Yes |
| Sign in | Yes | Yes |
| View own dashboard | Yes | No |
| Create leads | Yes | No |
| Import CSV | Yes | No |
| Run website audit | Yes | No |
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
| Website URL | URL | Valid public HTTP/HTTPS URL |
| Industry | String | Optional |
| Location | String | Optional |
| Keyword | String | Optional search input |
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

Exact CSV limits must be configurable.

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
| Job timeout | Mark job failed or timed out |
| CSV invalid | Show row-level validation errors |
| Empty lead list | Display empty state |
| Database unavailable | Return safe server error |
| Do Not Contact enabled | Block outreach generation |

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
- [ ] Unauthorized data access is prevented.

### AC-02: Lead Discovery

- [ ] User can add a lead manually.
- [ ] User can import CSV.
- [ ] User can search through the approved provider.
- [ ] Duplicate domains are detected.
- [ ] Invalid lead inputs are rejected.

### AC-03: Website Audit

- [ ] User can start an audit.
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

### AC-06: Outreach Generator

- [ ] User can generate an email draft.
- [ ] Draft uses business-specific evidence.
- [ ] User can review and copy the draft.
- [ ] Do Not Contact leads are blocked.
- [ ] No email is sent automatically.

### AC-07: CRM

- [ ] User can update pipeline stages.
- [ ] Status history is recorded.
- [ ] User can add notes.
- [ ] User can record manual communication.
- [ ] Do Not Contact setting works.

### AC-08: Analytics

- [ ] Lead totals are accurate.
- [ ] Pipeline counts are accurate.
- [ ] Conversion rates use defined calculations.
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
| Deployment | Vercel + Docker/VPS |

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

- Lead discovery data provider.
- LLM provider.
- Lighthouse or PageSpeed Insights API.
- Email provider, if introduced in a future version.

Provider selection, pricing, rate limits, and terms must be reviewed before integration.

---

## 15. Open Decisions

The following decisions must be resolved before implementing their dependent features.

| Decision | Status |
|---|---|
| Initial target country | TBD |
| Initial target industry | TBD |
| Lead discovery provider | TBD |
| Lead provider terms and pricing | Pending verification |
| LLM provider | TBD |
| Maximum pages per audit | TBD |
| Maximum crawl depth | TBD |
| Audit concurrency | Configurable; initial value TBD |
| Exact scoring sub-factor rules | Pending specification |
| Password policy | To be finalized |
| CSV maximum file size and row count | To be finalized |
| Data retention policy | To be finalized |
| AI usage limits | To be finalized |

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