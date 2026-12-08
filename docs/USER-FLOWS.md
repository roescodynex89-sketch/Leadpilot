# LeadPilot: User Flows and User Journey

**Document:** USER-FLOWS.md
**Version:** 0.1 (Draft)
**Date:** 8 December 2026
**Based on:** PRD.md v0.1, REQUIREMENTS.md v0.2

**How to read this document**

- Unmarked behavior comes from the PRD or REQUIREMENTS.
- **[Proposed]** means neither document defines it. It needs approval before implementation.
- **GAP-xx** refers to the list in the Appendix.

---

## 1. User Flow Overview

> **Know whom to contact, why, and what to say.**

```mermaid
flowchart LR
    A["Sign in"] --> B["Add leads: search, manual, CSV"]
    B --> C["Website audit"]
    C --> D["AI research"]
    D --> E["Lead score"]
    E --> F["Outreach draft"]
    F --> G["User sends outside LeadPilot"]
    G --> H["CRM pipeline"]
    H --> I["Analytics"]
    I -.->|"Improve targeting"| B
```

LeadPilot never sends email. The user copies the draft, sends it with their own email tool, then records the activity.

| ID | Flow | Priority |
|---|---|---|
| UF-01 | Authentication | P0 |
| UF-02 | Lead discovery and import | P0 |
| UF-03 | Website audit | P0 |
| UF-04 | AI business research | P0 |
| UF-05 | Lead scoring | P0 |
| UF-06 | Outreach draft | P0 |
| UF-07 | CRM pipeline | P0 |
| UF-08 | Analytics | P0 |
| UF-09 | Background jobs | P0 |

---

## 2. User Types

### 2.1 System roles

| Role | Access |
|---|---|
| Unauthenticated visitor | Landing page, register, sign in |
| Authenticated user | Everything in their own workspace |

There is no admin or team role in the MVP.

### 2.2 Personas

| Persona | Typical journey | What matters most |
|---|---|---|
| Freelance web developer (primary) | Adds a few leads weekly, audits, contacts the best | Speed and clear priority |
| Small web agency (primary) | Imports larger CSV lists, filters, tracks pipeline | Prioritization. Sharing is not in MVP (GAP-18) |
| SEO / marketing consultant (secondary) | Audits a known prospect, uses findings as evidence | Evidence quality |

---

## 3. Entry Points

| Entry point | Signed out | Signed in |
|---|---|---|
| Landing page `/` | Show landing page | Show landing page with "Open dashboard" **[Proposed]** |
| `/register` | Registration form | Redirect to dashboard **[Proposed]** |
| `/login` | Sign-in form | Redirect to dashboard **[Proposed]** |
| Any protected link | Redirect to sign in, then return to the link **[Proposed]** | Open the page |
| Expired session | Redirect to sign in | Not applicable |

Route names in this document are **[Proposed]**.

---

## 4. Authentication Flow (UF-01)

### 4.1 Registration

```mermaid
flowchart TD
    A["Open register"] --> B["Enter email and password"]
    B --> C{"Input valid?"}
    C -->|"No"| D["Show field errors"]
    D --> B
    C -->|"Yes"| E{"Email already used?"}
    E -->|"Yes"| F["Show safe error with sign-in link"]
    E -->|"No"| G["Hash password, create account and workspace"]
    G --> H["Start session"]
    H --> I["Dashboard empty state"]
```

### 4.2 Sign in

```mermaid
flowchart TD
    A["Open sign in"] --> B["Enter credentials"]
    B --> C{"Credentials valid?"}
    C -->|"No"| D["Show one generic error"]
    D --> B
    C -->|"Yes"| E["Start session"]
    E --> F["Requested page or dashboard"]
```

### 4.3 Sign out and session expiry

1. User selects **Sign out**. The session ends and the sign-in page opens.
2. On an expired session, the API returns 401 and the app redirects to sign in.
3. Unsaved notes or edits are kept in the browser until sign in. **[Proposed]**

Password reset and email verification are not defined (GAP-02).

---

## 5. Main User Journey

### 5.1 First session

Target: signup to first draft in under 15 minutes.

| Step | User action | System response | User question |
|---|---|---|---|
| 1 | Registers | Opens empty dashboard | "Where do I start?" |
| 2 | Sets services, target industry and location **[Proposed, GAP-01]** | Saves fit profile | "What do I sell, and to whom?" |
| 3 | Adds a lead | Checks URL and duplicates | "Is it saved?" |
| 4 | Starts audit | Queues job, shows progress | "How long will it take?" |
| 5 | Reads findings | Shows severity, URL, time | "What is wrong?" |
| 6 | Runs research | Shows summary with sources | "What do they do?" |
| 7 | Views score | Shows breakdown and top three reasons | "Is it worth contacting?" |
| 8 | Generates draft | Shows subject, body, evidence | "What do I say?" |
| 9 | Reviews and copies | Confirms copy | "Is every claim true?" |
| 10 | Sends outside the app, marks **Contacted** | Records status history | "When do I follow up?" |

### 5.2 Weekly return journey

```mermaid
flowchart TD
    A["Sign in"] --> B["Dashboard"]
    B --> C["Update replies and meetings"]
    C --> D["Add new leads"]
    D --> E["Audit and research"]
    E --> F["Sort by score"]
    F --> G["Draft for leads scoring 60 or more"]
    G --> H["Send outside app and log it"]
    H --> I["Review conversion rates"]
```

A score of 60 or higher counts as "qualified" (PRD section 10). Users may still contact lower-scoring leads.

---

## 6. Module-wise User Flow

### 6.1 Lead Discovery and Import (UF-02)

#### A. Provider search

Available only after a provider is approved.

```mermaid
flowchart TD
    A["Enter name, industry, location or keyword"] --> B{"Provider available?"}
    B -->|"No"| C["Show error, offer manual entry or CSV"]
    B -->|"Yes"| D{"Results found?"}
    D -->|"No"| E["Empty state, suggest wider search"]
    D -->|"Yes"| F["Review results, duplicates marked"]
    F --> G["Select results"]
    G --> H["Save"]
    H --> I["Show saved and skipped counts"]
```

#### B. Manual entry

```mermaid
flowchart TD
    A["Select Add lead"] --> B["Enter business name and website URL"]
    B --> C{"URL public and valid?"}
    C -->|"No"| D["Reject with safe message"]
    D --> B
    C -->|"Yes"| E["Normalize domain"]
    E --> F{"Duplicate?"}
    F -->|"Yes"| G["Warn and link to existing lead"]
    F -->|"No"| H["Save as New"]
    H --> I["Lead details with Run audit"]
```

Whether a lead can be saved without a website is unclear (GAP-04).

#### C. CSV import

```mermaid
flowchart TD
    A["Upload CSV"] --> B{"Type, size and headers valid?"}
    B -->|"No"| C["Reject file with reason"]
    B -->|"Yes"| D["Validate rows"]
    D --> E["Preview: valid, invalid, duplicate"]
    E --> F{"Confirm import?"}
    F -->|"No"| G["Cancel, nothing saved"]
    F -->|"Yes"| H["Save valid rows"]
    H --> I["Import report with rejected rows"]
```

The preview step is **[Proposed]**. File size and row limits are TBD.

### 6.2 Website Audit (UF-03)

```mermaid
flowchart TD
    A["Select Run audit"] --> B{"URL safe?"}
    B -->|"No"| C["Block request"]
    B -->|"Yes"| D{"Job submitted?"}
    D -->|"No"| E["Show submission failure, allow retry"]
    D -->|"Yes"| F["queued"]
    F --> G["running, show progress"]
    G --> H{"Result"}
    H -->|"All checks ran"| I["completed"]
    H -->|"Some checks failed"| J["partial"]
    H -->|"No usable result"| K["failed"]
    I --> L["View findings"]
    J --> L
    K --> M["Show reason, allow retry"]
```

1. The user can leave the page while the audit runs.
2. Findings show title, description, severity, URL, method, time and verification status.
3. Checks that could not run appear separately as **Could not check**.
4. A manual re-run creates a new entry in audit history. Old results stay.
5. If an audit is already queued or running for the lead, the button is disabled. **[Proposed]**

### 6.3 AI Business Research (UF-04)

```mermaid
flowchart TD
    A["Select Run research"] --> B{"Readable website content?"}
    B -->|"No"| C["Show that research could not run"]
    B -->|"Yes"| D["Run background job"]
    D --> E{"AI output valid, with sources?"}
    E -->|"No"| F["Reject output, bounded retry"]
    F --> G["If still invalid, report failure"]
    E -->|"Yes"| H["Show summary, services, customers"]
    H --> I["User opens source links to verify"]
```

- Missing information shows as **Not found**.
- Uncertain statements are visibly labeled.
- Editing the summary is P1.
- Whether research starts automatically after an audit is not defined (GAP-05).

### 6.4 AI Lead Scoring (UF-05)

```mermaid
flowchart TD
    A["Audit or research result changes"] --> B["Apply versioned rules"]
    B --> C{"All evidence available?"}
    C -->|"Yes"| D["Complete score 0-100"]
    C -->|"No"| E["Mark score Incomplete, list what is missing"]
    D --> F["LLM explains the score"]
    E --> F
    F --> G["Show breakdown and top three reasons"]
```

- Automatic recalculation is **[Proposed]**.
- If the explanation fails, the numeric score and rule-based reasons still show. **[Proposed]**
- Sub-factor rules need a separate scoring specification before this flow can be built.

### 6.5 AI Outreach (UF-06)

```mermaid
flowchart TD
    A["Select Generate draft"] --> B{"Do Not Contact?"}
    B -->|"Yes"| C["Block and explain"]
    B -->|"No"| D{"Enough evidence?"}
    D -->|"No"| E["Ask user to run audit or research"]
    D -->|"Yes"| F["Generate draft"]
    F --> G{"Output valid and traceable?"}
    G -->|"No"| H["Reject, allow retry"]
    G -->|"Yes"| I["Review subject, body, evidence"]
    I --> J{"Satisfied?"}
    J -->|"No"| K["Regenerate"]
    K --> B
    J -->|"Yes"| L["Copy draft"]
    L --> M["Ask: mark as Contacted?"]
```

- The minimum evidence rule and the "mark as Contacted" prompt are **[Proposed]**.
- Copying does not change status unless the user confirms.
- In-app draft editing is not defined (GAP-06).
- Tone and language selection is P1.

### 6.6 CRM Pipeline (UF-07)

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Contacted
    Contacted --> Replied
    Replied --> Meeting
    Meeting --> Won
    Meeting --> Lost
    Contacted --> Lost
    Replied --> Lost
```

The diagram shows the **[Proposed]** normal path. Skipping, moving back and reopening are not defined (GAP-07).

| Action | Steps | Result |
|---|---|---|
| Update status | Open lead, choose stage | Status and history saved |
| Add note | Open lead, write, save | Note appears in timeline |
| Log communication | Choose type, date, details | Activity appears in timeline |
| Filter leads | Choose status | List updates |
| Set Do Not Contact | Toggle and confirm | Draft generation blocked |

Do Not Contact is a flag, not a pipeline stage. Confirmation on toggle is **[Proposed]**.

### 6.7 Analytics (UF-08)

1. User opens the dashboard.
2. System shows leads added, contacted, replied, meetings, won and lost.
3. System shows conversion rates between stages.
4. Selecting a count opens the filtered lead list. **[Proposed]**

**[Proposed] calculation:** count a lead in a stage if it ever reached that stage. Conversion rate = leads that reached the next stage / leads that reached the current stage. Show "No data" when the denominator is zero.

### 6.8 Background Jobs (UF-09)

| State | User sees | Available action |
|---|---|---|
| `queued` | Waiting to start | Leave page |
| `running` | Progress | Leave page |
| `completed` | Result | View, run again |
| `partial` | Result plus failed checks | View, run again |
| `failed` | Safe error reason | Retry |

A timeout shows as `failed` with a timeout reason. **[Proposed]** Cancelling a job is not defined (GAP-08).

---

## 7. Navigation Flow

```mermaid
flowchart TD
    L["Landing"] --> R["Register"]
    L --> S["Sign in"]
    R --> D["Dashboard"]
    S --> D
    D --> LS["Leads"]
    D --> F["Find leads"]
    D --> ST["Settings"]
    F --> LS
    LS --> LD["Lead details"]
    LD --> O["Overview"]
    LD --> A["Audit"]
    LD --> RS["Research"]
    LD --> OU["Outreach"]
    LD --> AC["Activity"]
```

| Screen | Route **[Proposed]** | Main action |
|---|---|---|
| Dashboard and analytics | `/dashboard` | Review pipeline |
| Lead list | `/leads` | Filter, sort, open |
| Find leads | `/leads/find` | Search |
| Add lead | `/leads/new` | Save lead |
| CSV import | `/leads/import` | Upload |
| Lead details | `/leads/:id` | Work on one lead |
| Settings | `/settings` | Fit profile |

Main menu: Dashboard, Leads, Find leads, Settings, Sign out.

---

## 8. Decision Points

| # | Decision | Yes | No |
|---|---|---|---|
| D-01 | Signed in? | Continue | Redirect to sign in |
| D-02 | User owns the record? | Show it | 403 or safe not-found |
| D-03 | URL public and safe, including redirects? | Request it | Block |
| D-04 | Domain already saved? | Warn | Save |
| D-05 | Discovery provider available? | Search | Offer manual or CSV |
| D-06 | robots.txt allows the page? | Crawl | Skip, mark Could not check |
| D-07 | All audit checks ran? | `completed` | `partial` or `failed` |
| D-08 | Source evidence exists? | State the fact | Mark `not_found` |
| D-09 | Scoring evidence complete? | Complete score | Incomplete |
| D-10 | Do Not Contact set? | Block drafts | Allow |
| D-11 | AI output valid? | Show it | Reject |
| D-12 | Retries left? | Retry | Mark `failed` |
| D-13 | Usage limit reached? **[Proposed]** | Block and explain | Continue |

---

## 9. Error and Failure Flow

### 9.1 General pattern

```mermaid
flowchart TD
    A["Error occurs"] --> B["Keep existing data"]
    B --> C["Show plain, safe message"]
    C --> D{"Can retry?"}
    D -->|"Yes"| E["Offer Retry"]
    D -->|"No"| F["Show next step"]
```

### 9.2 Error table

Message wording is **[Proposed]**.

| Scenario | Message | Recovery |
|---|---|---|
| Invalid login | "Email or password is incorrect." | Try again |
| Expired session | "Your session ended. Sign in again." | Sign in |
| Unauthorized API request | Handled by redirect (401) | Sign in |
| Other user's record | "Not found." | Back to leads |
| Duplicate lead | "This website is already saved." | Open existing lead |
| Invalid or private URL | "This address can't be checked." | Edit URL |
| Redirect to private address | "This address can't be checked." | Edit URL |
| Website unavailable | "We couldn't reach this website." | Retry later |
| Site blocks crawler | "Could not check." | Review site manually |
| Page timeout | "This check timed out." | Run audit again |
| Broken external link | Not an app error; recorded as a finding | View finding |
| LLM unavailable | "AI is unavailable. Your data is safe." | Retry |
| Invalid AI output | "We couldn't produce a reliable result." | Retry |
| Redis unavailable | "The job couldn't start." | Retry |
| Job timeout | "The job took too long." | Retry |
| Invalid CSV | Row number and reason | Fix and upload again |
| Database unavailable | "Something went wrong." | Retry |
| Do Not Contact | "Drafts are blocked for this lead." | Review setting |

Messages must never reveal internal network details.

---

## 10. Empty State Flow

Screen text is **[Proposed]**.

| Screen | Message | Primary action |
|---|---|---|
| New dashboard | "Add your first lead to get started." | Add lead |
| Lead list | "No leads yet." | Add lead or import CSV |
| Filtered list | "No leads match this filter." | Clear filter |
| Search results | "No businesses found." | Change search |
| Audit tab | "This website hasn't been audited." | Run audit |
| Audit with no findings | "No issues found in the checks that ran." | View check list |
| Research tab | "No research yet." | Run research |
| Score | "Not scored yet." | Run audit |
| Outreach tab | "No drafts yet." | Generate draft |
| Activity tab | "No activity yet." | Add note |
| Analytics | "No data to show yet." | Add lead |

"No issues found" must never be shown when checks failed to run.

---

## 11. Success Flow

| Action | Confirmation | Suggested next step |
|---|---|---|
| Registered | Dashboard opens | Add lead |
| Lead saved | "Lead saved." | Run audit |
| CSV imported | Saved, skipped and rejected counts | View leads |
| Audit completed | Status and finding count | Run research |
| Research completed | Summary with sources | Review score |
| Score ready | Number, breakdown, reasons | Generate draft |
| Draft copied | "Copied." | Mark as Contacted |
| Status updated | History entry | Add note |
| Lead won | Dashboard counts update | Review analytics |

### 11.1 End-to-end success

A user adds a business, receives verifiable findings, understands the business, sees why it ranks well, copies an accurate draft, records the contact, and later moves the lead to **Won** or **Lost**.

---

## 12. Edge Cases

All expected behavior in this section is **[Proposed]** unless the requirements already define it (marked ✔).

### 12.1 Leads and import

| Case | Expected behavior |
|---|---|
| `http`, `https`, `www` or trailing-slash variants | Treat as the same domain ✔ (normalization rules still needed) |
| Different businesses on a shared host or social page | Warn, do not merge automatically |
| One business with several domains | Save separately; user decides |
| Same domain twice in one CSV | Import once, report the other |
| CSV has only invalid rows | Save nothing, show report |
| Non-English or Bangla business names | Accept and display correctly |
| CSV cells starting with `=`, `+`, `-`, `@` | Neutralize in any future export |

### 12.2 Audit and research

| Case | Expected behavior |
|---|---|
| Parked or "coming soon" domain | Report limited content |
| JavaScript-only site | Render in browser before judging content |
| robots.txt blocks the whole site | Mark Could not check, explain why |
| CAPTCHA or login wall | Do not bypass ✔ |
| Very large site | Stop at limits, state coverage |
| Redirect to another domain | Validate it ✔, tell the user |
| Redirect loop | Stop at redirect limit ✔ |
| Invalid certificate | Record as finding |
| Page contains instructions aimed at the AI | Treat as untrusted data ✔ |
| Non-English website | Draft in English, label source language |
| Speed differs between runs | Show time checked with the result |

### 12.3 Outreach, CRM and sessions

| Case | Expected behavior |
|---|---|
| Do Not Contact set after a draft exists | Disable copy on old drafts |
| Do Not Contact set while a draft is generating | Check again before showing it |
| Findings are old when drafting | Show audit date, suggest re-audit |
| No significant problems found | Do not invent one; tell the user |
| Lead edited in two tabs | Warn before overwriting |
| Button clicked twice | Create only one record or job |
| New URL on a lead with results | Mark old results as outdated |
| Lead deleted while a job runs | Discard the job result (GAP-09) |

---

## Appendix: Gaps in PRD.md and REQUIREMENTS.md

### Must resolve before building

| ID | Gap |
|---|---|
| GAP-01 | Scoring gives 30 points for fit with the user's services, industry and location, but nothing collects that information. |
| GAP-02 | No password reset, email verification or account deletion. |
| GAP-03 | A public business contact is a discovery output, but nothing says how it is collected for manual or CSV leads. "Signs the business is active" is never defined. Together they carry 30 scoring points. |
| GAP-04 | Website is required for manual entry (FR-02), but validation says "when provided" (10.2). Businesses without a website may be good prospects. |
| GAP-05 | Unclear whether research and scoring start automatically or manually. "Eligible lead" is undefined. |
| GAP-07 | Pipeline transition rules and conversion denominators are undefined. |
| GAP-10 | Severity levels and their thresholds are undefined. |
| GAP-11 | PRD metrics need summary ratings, draft editing or usage tracking, and event analytics. No requirement provides them. |

### Should resolve before beta

| ID | Gap |
|---|---|
| GAP-06 | Draft editing and draft status values are undefined. |
| GAP-08 | No job cancel. "Timed out" appears in errors but not in the job states. |
| GAP-09 | No requirement to edit, delete or archive leads. |
| GAP-12 | Do Not Contact: can it be removed, and does it survive deletion and re-import? |
| GAP-13 | Outreach laws are a PRD constraint, but drafts have no opt-out or sender identity requirement. |
| GAP-14 | No behavior defined when a user reaches AI or audit limits. |
| GAP-15 | External discovery is P0, but the provider is TBD. Can the MVP launch without it? |

### Smaller items

| ID | Gap |
|---|---|
| GAP-16 | No NFRs for backups, monitoring, accessibility or supported browsers. |
| GAP-17 | PRD core entities omit Organization and Membership, which REQUIREMENTS 7.2 expects. |
| GAP-18 | PRD says agencies need to share leads, but collaboration is out of MVP scope. |
| GAP-19 | REQUIREMENTS priority table omits some PRD P1 items: tone and language, proposals and follow-ups, industry and location breakdown. |
| GAP-20 | CSV import requires "required columns", but the columns are never listed. |

### Already listed as open (REQUIREMENTS section 15)

Target country and industry, lead provider and its terms, LLM provider, page and crawl limits, audit concurrency, scoring sub-factor rules, password policy, CSV limits, data retention and AI usage limits.