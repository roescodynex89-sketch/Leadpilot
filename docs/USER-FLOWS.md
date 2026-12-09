# LeadPilot: User Flows and User Journey

**Document:** USER-FLOWS.md
**Version:** 1.0 (Draft)
**Date:** 9 December 2026
**Based on:** PRD.md v1.0, REQUIREMENTS.md v1.0, SCORING-SPEC.md v1.0

**How to read this document**

- Unmarked behavior comes from the PRD, REQUIREMENTS, or the owner decisions of 8 December 2026 (onboarding, automation, pipeline rules).
- **[Proposed]** marks a user-experience detail that neither document defines. These are part of the locked baseline. Flag any you want changed during the final review.
- **GAP-xx** refers to the list in the Appendix.

---

## 1. User Flow Overview

> **Know whom to contact, why, and what to say.**

```mermaid
flowchart LR
    A["Sign in and onboarding"] --> B["Add leads: search, manual, CSV"]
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
| Small web agency (primary) | Imports larger CSV lists, filters, tracks pipeline | Prioritization. Sharing is future scope |
| SEO / marketing consultant (secondary) | Audits a known prospect, uses findings as evidence | Evidence quality |
| Recruiter or reviewer (project audience) | Tries the demo for a few minutes | Seeing the whole product work in under 2 minutes |

---

## 3. Entry Points

| Entry point | Signed out | Signed in |
|---|---|---|
| Landing page `/` | Show landing page | Show landing page with "Open dashboard" **[Proposed]** |
| "Try the demo" button | Signs in as the demo user and opens the dashboard | Not shown |
| `/onboarding` | Redirect to sign in | Shown until completed; afterwards edit in Settings |
| `/register` | Registration form | Redirect to dashboard **[Proposed]** |
| `/login` | Sign-in form | Redirect to dashboard **[Proposed]** |
| Any protected link | Redirect to sign in, then return to the link **[Proposed]** | Open the page, or onboarding if not completed |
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
    H --> I["Onboarding (required, 1 step)"]
    I --> J["Dashboard empty state"]
```

### 4.2 Sign in

```mermaid
flowchart TD
    A["Open sign in"] --> B["Enter credentials"]
    B --> C{"Credentials valid?"}
    C -->|"No"| D["Show one generic error"]
    D --> B
    C -->|"Yes"| E["Start session"]
    E --> O{"Onboarding completed?"}
    O -->|"No"| P["Onboarding"]
    O -->|"Yes"| F["Requested page or dashboard"]
```

### 4.3 Sign out and session expiry

1. User selects **Sign out**. The session ends and the sign-in page opens.
2. On an expired session, the API returns 401 and the app redirects to sign in.
3. Unsaved notes or edits are kept in the browser until sign in. **[Proposed]**

### 4.5 Forgot password

1. User selects **Forgot password** and enters an email.
2. The app always says "If an account exists, we sent a link." It never reveals whether the account exists.
3. User opens the single-use, expiring link, sets a new password and signs in.

Email verification and account deletion are P1.

### 4.4 Onboarding (required)

One screen, shown right after signup. Protected pages redirect here until it is saved.

| Field | Example |
|---|---|
| Services offered | Web Development, SEO |
| Target industries | Dental, Restaurants |
| Target locations | Dhaka, Chittagong |

- At least one value per field. **[Proposed]**
- All three can be edited later in Settings.
- Saving changes recalculates affected lead scores in the background. It does not re-run audits or research. **[Proposed]**

### 4.6 Demo flow

```mermaid
flowchart TD
    A["Landing page"] --> B["Try the demo"]
    B --> C["Demo dashboard with reset banner"]
    C --> D["Open a sample lead: audit, research, score, draft"]
    D --> E{"Try a live analysis?"}
    E -->|"Yes"| F{"Demo quota left?"}
    F -->|"Yes"| G["Add a lead, analysis runs"]
    F -->|"No"| H["Show reset time, keep sample data"]
    E -->|"No"| I["Browse pipeline and analytics"]
    G --> J["Sign up to keep your own data"]
    I --> J
    H --> J
```

- The demo account has about 12 fictional leads in every pipeline stage with stored results, so every screen looks complete without live API calls.
- Demo users cannot change the email or password.
- If the data resets while a visitor is using it, a notice appears and the page reloads.

---

## 5. Main User Journey

### 5.1 First session

Target: signup to first draft in under 15 minutes.

| Step | User action | System response | User question |
|---|---|---|---|
| 1 | Registers | Opens onboarding | "What happens next?" |
| 2 | Enters services, industries and locations | Saves fit profile, opens dashboard | "What do I sell, and to whom?" |
| 3 | Adds a lead | Checks it, saves it, starts analysis | "Is it saved?" |
| 4 | Waits or leaves the page | Runs audit, research, scoring in order | "How long will it take?" |
| 5 | Reads findings | Shows severity, URL, time | "What is wrong?" |
| 6 | Reads research | Shows summary with sources | "What do they do?" |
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
    D --> E["Analysis runs automatically"]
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
    H --> I["Show counts, queue analysis"]
```

- The search source is OpenStreetMap. Results without a website are shown with a "No website" tag and can still be saved.
- Selecting more than 10 results triggers the bulk confirmation (see E below).
- Attribution to OpenStreetMap is shown on the results page.

#### B. Manual entry

```mermaid
flowchart TD
    A["Select Add lead"] --> B["Enter business name; website optional"]
    B --> W{"Website entered?"}
    W -->|"No"| N["Save flagged No website, no analysis"]
    W -->|"Yes"| C{"URL public and valid?"}
    C -->|"No"| D["Reject with safe message"]
    D --> B
    C -->|"Yes"| E["Normalize domain"]
    E --> F{"Duplicate?"}
    F -->|"Yes"| G["Warn and link to existing lead"]
    F -->|"No"| H["Save as New"]
    H --> I["Analysis queued automatically"]
```

A lead without a website is saved and flagged "No website". Analysis is skipped until a website is added.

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
    H --> I["Import report, queue analysis"]
```

Columns: `Business Name` (required), `Website` and `Email` (optional). Proposed limits: 1 MB and 100 rows. The preview step is **[Proposed]**. More than 10 valid rows triggers the bulk confirmation.

#### D. Edit, archive and delete

- **Edit** name, website, industry, location or contact. A new website marks old results outdated and restarts the analysis chain.
- **Archive** hides the lead and removes it from analytics. It can be restored.
- **Delete** asks for confirmation and is permanent. Running jobs for the lead are discarded. If the lead was marked Do Not Contact, its domain stays blocked.

#### E. Bulk confirmation and quota

```mermaid
flowchart TD
    A["Save or import leads"] --> B{"More than 10 leads?"}
    B -->|"No"| C{"Quota left?"}
    B -->|"Yes"| D["Confirm: N analyses will start, Q left in quota"]
    D --> E{"User confirms?"}
    E -->|"No"| F["Save leads as Not analyzed"]
    E -->|"Yes"| C
    C -->|"Yes"| G["Start analysis"]
    C -->|"No"| H["Save as Not analyzed, show reset time"]
```

- If the quota covers only some leads, those start and the rest are saved as Not analyzed.
- A lead that is Not analyzed shows an **Analyze** button.
- A usage meter in the header shows analyses left today and this month.

### Automatic analysis chain

```mermaid
flowchart LR
    A["Lead saved"] --> B["Audit"]
    B --> C["Research"]
    C --> D["Score"]
    E["Re-run Analysis"] --> B
```

- Starts when a lead is **saved** (manual, CSV, or selected search results). Unsaved search results are not analyzed.
- Each step starts when the one before it finishes. Outreach drafts stay manual.
- After a `partial` audit, the chain continues. After a `failed` audit, research runs only if readable content exists, and the score is marked Incomplete. **[Proposed]**
- Each chain uses one analysis from the quota. Large imports wait in the queue under the concurrency limit. **[Proposed]**
- **Re-run Analysis** on lead details repeats the whole chain and keeps history. It is disabled while a run is active. For a lead that was never analyzed, the button reads **Analyze**. **[Proposed]**

### 6.2 Website Audit (UF-03)

```mermaid
flowchart TD
    A["Lead saved or Re-run Analysis"] --> B{"URL safe?"}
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
2. Findings show title, description, severity (High, Medium, Low or Info), URL, method, time and verification status.
3. Checks that could not run appear separately as **Could not check**.
4. A manual re-run creates a new entry in audit history. Old results stay.
5. Page speed comes from the Google PageSpeed Insights API. If it is unavailable or its quota is used, the check shows **Could not check**.
6. If an AI or PageSpeed limit is hit, the job waits and retries, and the user sees "Waiting for AI capacity".

### 6.3 AI Business Research (UF-04)

```mermaid
flowchart TD
    A["Audit finished"] --> B{"Readable website content?"}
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

### 6.4 AI Lead Scoring (UF-05)

```mermaid
flowchart TD
    A["Research finished or preferences changed"] --> B["Apply versioned rules"]
    B --> C{"All evidence available?"}
    C -->|"Yes"| D["Complete score 0-100"]
    C -->|"No"| E["Mark score Incomplete, list what is missing"]
    D --> F["LLM explains the score"]
    E --> F
    F --> G["Show breakdown and top three reasons"]
```

- Scoring runs automatically.
- Fit compares the lead with the onboarding profile. Contact and activity use only public signals on the lead's own website or the data source.
- When the user edits their profile in Settings, scores are recalculated in the background. Audits and research are not re-run, and explanations refresh when the lead is next opened.
- If the explanation fails, the numeric score and rule-based reasons still show. **[Proposed]**
- Sub-factor rules need a separate scoring specification before this flow can be built.

### 6.5 AI Outreach (UF-06)

```mermaid
flowchart TD
    A["Select Generate draft"] --> B{"Do Not Contact?"}
    B -->|"Yes"| C["Block and explain"]
    B -->|"No"| D{"Enough evidence?"}
    D -->|"No"| E["Show analysis status or offer Re-run Analysis"]
    D -->|"Yes"| F["Generate draft"]
    F --> G{"Output valid and traceable?"}
    G -->|"No"| H["Reject, allow retry"]
    G -->|"Yes"| I["Review subject, body, evidence"]
    I --> J{"Satisfied?"}
    J -->|"No"| K["Regenerate"]
    K --> B
    J -->|"Yes"| ED["Edit if needed"]
    ED --> PH{"Placeholders filled?"}
    PH -->|"No"| WN["Warn: fill sender name, address and opt-out"]
    WN --> ED
    PH -->|"Yes"| L["Copy or export draft"]
    L --> M["Ask: mark as Contacted?"]
```

- The minimum evidence rule and the "mark as Contacted" prompt are **[Proposed]**.
- Copying does not change status unless the user confirms.
- The user can edit the draft in the app. The generated and edited versions are both saved. Status: generated, edited, copied.
- Every draft includes an opt-out line and placeholders for sender name and business address. Copy and export warn if any are unfilled.
- Export is plain text. LeadPilot never sends email.
- Tone and language selection is P1.

### 6.6 CRM Pipeline (UF-07)

```mermaid
flowchart LR
    N["New"] <--> C["Contacted"] <--> R["Replied"] <--> M["Meeting"]
    M <--> W["Won"]
    M <--> L["Lost"]
```

Movement is fully flexible, Kanban style. The diagram shows only the usual order.

- A lead can move from any stage to any other, including skipping and moving back.
- **Won** and **Lost** can be reached from any stage.
- Moving out of Won or Lost reopens the lead. **[Proposed]**
- Every move is saved in status history.
- Users can drag cards on a board or choose the stage on lead details. **[Proposed]**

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
3. System shows the rates below.
4. Selecting a count opens the filtered lead list. **[Proposed]**

| Rate | Formula |
|---|---|
| Overall conversion | Won leads / total leads added × 100 |
| Outreach reply rate | Leads that reached Replied or further / leads that reached Contacted × 100 |
| Stage to stage | Leads that reached the next stage / leads that reached the current stage × 100, for Contacted → Replied → Meeting → Won |

Counting rules **[Proposed]**, needed because stages can be skipped or reversed:

- "Reached" is based on status history, so moving back does not remove it.
- Reaching a later stage counts the earlier ones. New → Meeting counts as Contacted, Replied and Meeting.
- "Further" means Meeting or Won. Lost alone does not count as a reply.
- Won and Lost totals use the current status. A reopened lead is no longer counted as Won.
- Each lead counts once. Show "No data" when the denominator is zero.

### 6.8 Background Jobs (UF-09)

| State | User sees | Available action |
|---|---|---|
| `queued` | Waiting to start | Leave page |
| `running` | Progress | Leave page |
| `completed` | Result | View, run again |
| `partial` | Result plus failed checks | View, run again |
| `failed` | Safe error reason | Retry |

A timeout shows as `failed` with a timeout reason. **[Proposed]** Cancelling jobs is not supported in the MVP. Deleting a lead discards its running jobs.

If a server is asleep, the job stays `queued` and the interface shows "Waking up the server". Jobs that were queued or running when a server restarted are requeued.

---

## 7. Navigation Flow

```mermaid
flowchart TD
    L["Landing"] --> R["Register"]
    L --> S["Sign in"]
    R --> OB["Onboarding"]
    OB --> D["Dashboard"]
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
| Onboarding | `/onboarding` | Save preferences |
| Dashboard and analytics | `/dashboard` | Review pipeline |
| Lead list | `/leads` | Filter, sort, open |
| Find leads | `/leads/find` | Search |
| Add lead | `/leads/new` | Save lead |
| CSV import | `/leads/import` | Upload |
| Lead details | `/leads/:id` | Work on one lead |
| Settings | `/settings` | Edit services, industries, locations |

Main menu: Dashboard, Leads, Find leads, Settings, Sign out. A usage meter in the header shows analyses left today and this month.

---

## 8. Decision Points

| # | Decision | Yes | No |
|---|---|---|---|
| D-01 | Signed in? | Continue | Redirect to sign in |
| D-01a | Onboarding completed? | Continue | Open onboarding |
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
| D-13 | Usage limit reached? | Save as Not analyzed, explain | Continue |
| D-14 | More than 10 leads being saved? | Ask for confirmation | Continue |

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
| Analysis quota used | "You have used your analyses for today. They reset at {time}." | Wait, or browse sample leads |
| AI provider busy | "AI is busy. Your job is waiting." | Wait |
| Draft quota used | "You have used your drafts for this month." | Wait for reset |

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
| Audit tab | "No audit result yet." | Re-run Analysis |
| Audit with no findings | "No issues found in the checks that ran." | View check list |
| Research tab | "No research yet." | Re-run Analysis |
| Score | "Not scored yet." | Re-run Analysis |
| Lead not analyzed | "Not analyzed yet." | Analyze |
| Outreach tab | "No drafts yet." | Generate draft |
| Activity tab | "No activity yet." | Add note |
| Analytics | "No data to show yet." | Add lead |

"No issues found" must never be shown when checks failed to run.

---

## 11. Success Flow

| Action | Confirmation | Suggested next step |
|---|---|---|
| Registered | Onboarding opens | Save preferences |
| Onboarding saved | Dashboard opens | Add lead |
| Lead saved | "Lead saved. Analysis started." | Watch progress |
| CSV imported | Saved, skipped and rejected counts | View leads |
| Audit completed | Status and finding count | Research starts automatically |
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
| Deleted lead with Do Not Contact is imported again | Save it, keep the Do Not Contact flag |
| CSV row has a name but no website | Save it flagged No website |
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
| Free host or database waking from sleep | Show "Waking up the server" (up to about a minute); jobs wait and run once the services are awake |
| Button clicked twice | Create only one record or job |
| New URL on a lead with results | Mark old results as outdated and restart the analysis chain |
| Lead deleted while a job runs | Discard the job result |

---

## Appendix: Review notes

### A. Decisions recorded

**8 December 2026:** onboarding profile, automatic analysis with manual re-run, flexible pipeline, conversion formulas, and the defaults for account basics, contact and activity signals, leads without a website, severity, lead edit/archive/delete, and no job cancel.

**9 December 2026:** portfolio project on a 100% free stack; global market (US, UK, CA, AU), English only; OpenStreetMap for search; Groq with Gemini fallback, run in Node workers; PageSpeed Insights API; Resend for reset emails; CSV columns; editable drafts with an opt-out placeholder and plain-text export; bulk confirmation above 10 leads; strict quotas; Neon snapshots; evergreen browsers; demo account. Later the same day: four-factor scoring kept; hosting on Vercel, Render and Neon with Docker Compose for local use; all proposed limits approved.

### B. Approved limits

| Topic | Value |
|---|---|
| Quotas | 30 analyses per month, 10 per day, 30 drafts per month; demo 5 analyses per day |
| Audit limits | 10 pages, depth 2, 15 s per page, 3 minutes per audit; 1 audit at a time on Render, 2 locally |
| CSV limits | 1 MB and 100 rows |
| Password policy | At least 10 characters, hashed, no composition rules |
| Data retention | Kept until the user deletes it; demo data resets daily |
| Scoring | Four factors 40/30/20/10; point values in SCORING-SPEC.md |

### C. Checks before coding

| Check | Why |
|---|---|
| Redis for BullMQ in the hosted setup | BullMQ polls constantly; a command-limited free Redis may run out |
| Resend sending to any address | Free sending may need a verified domain |
| Groq and Gemini free limits | Not confirmed; keep in configuration |
| Peak memory of one audit on 512 MB | Decides the page limit on Render |
| OpenStreetMap coverage | Many businesses have no website; seeded data and CSV carry the demo |
| Neon cold start | First request after idle is slow; restore window is about 6 hours |