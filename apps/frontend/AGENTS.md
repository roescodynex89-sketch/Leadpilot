# LeadPilot Frontend — Agent Instructions

Read [AGENTS.md](../../AGENTS.md) first. Then read this file. For any screen, also read the matching flow in [docs/USER-FLOWS.md](../../docs/USER-FLOWS.md), the visual rules in [docs/DESIGN.md](../../docs/DESIGN.md), and the route you will call in [docs/API.md](../../docs/API.md).

The Stitch brief is [.stitch/DESIGN-BRIEF.md](../../.stitch/DESIGN-BRIEF.md). It is a visual reference. It is not permission to add features.

---

## 1. Frontend Service Overview

The frontend is the Next.js application in `apps/frontend`. It is the only UI. It lets a user sign in, finish onboarding, find and manage leads, watch audit and research jobs, read a rule-based score, edit an outreach draft, move a pipeline, and view the approved analytics.

The browser talks to Express at `/api/v1`. In production, the Next.js app on Vercel rewrites that prefix to the Render API so cookies stay first-party.

The frontend does not audit sites, score leads, or call models. It renders what Express returns and sends user actions back.

## 2. Approved Frontend Stack

- Next.js with the App Router
- TypeScript
- Tailwind CSS
- shadcn/ui, restyled to the DESIGN.md tokens
- Recharts, only for MVP counts and conversion display
- Lucide icons, as named by the Stitch brief

Do not add a second component library, a CSS framework other than Tailwind, a data-fetching backend inside the browser, or a state library unless the existing code already uses one. There is no frontend source yet. Start with React state and server data from Express. Do not introduce Redux or a new query library as an unapproved platform choice. If a later task needs a cache library, stop and ask.

**OPEN DECISION — motion.** DESIGN.md section 7 specifies CSS transitions of 120 ms and 200 ms on `transform`, `opacity`, `background-color`, and `border-color`. The Stitch brief specifies Framer Motion. Do not add Framer Motion until that decision is closed. Implement the DESIGN.md durations.

**OPEN DECISION — light mode.** The Stitch brief describes a light theme. PRD and REQUIREMENTS do not require it. Ship the dark theme. Do not block MVP on a light palette.

## 3. Folder and Component Structure

Use a structure that keeps routes, feature UI, and the API client apart. A suitable layout, once the app exists:

```text
apps/frontend/
  app/                  App Router routes
  components/           Shared UI (shell, buttons, badges, data table)
  features/             Feature modules (auth, leads, audit, outreach, crm)
  lib/api/              Express client and response types
  lib/fixtures/         Labeled mock data, not imported by production screens
```

Keep the approved frontend role within the pnpm workspace; these internal folder names are examples, not a second package-boundary decision. Do not create a second tree that duplicates these roles.

Rules:

- One component for scores, one for severity, one for job status, one for empty states. Reuse them.
- Feature screens compose shared components. They do not copy Tailwind class strings into a new badge.
- The API client is the only module that knows URL paths.

## 4. Routing Conventions

USER-FLOWS section 7 marks route names as **proposed**. DESIGN.md section 4 lists a larger sidebar: Overview, Discover Leads, Website Audit, CRM Pipeline, AI Outreach, Reports, Settings. That conflict is **OPEN DECISION** (DEVELOPMENT-PLAN OD-26).

Until the owner picks a map, use the USER-FLOWS routes for behavior, because they match the MVP screens that have API support, and use DESIGN.md for how a screen looks:

| Screen | Proposed route | Notes |
|---|---|---|
| Landing | `/` | Try the demo for signed-out visitors |
| Register | `/register` | |
| Sign in | `/login` | |
| Forgot / reset password | follow the reset flow | Exact path is not specified. Keep it next to auth. |
| Onboarding | `/onboarding` | Required before app pages |
| Dashboard and MVP analytics | `/dashboard` | `GET /analytics/summary` |
| Lead list | `/leads` | |
| Find leads | `/leads/find` | OpenStreetMap search |
| Add lead | `/leads/new` | |
| CSV import | `/leads/import` | |
| Lead details | `/leads/:id` | Audit, research, score, outreach, activity |
| Settings | `/settings` | Fit profile and usage |

Do not add a working Reports page for industry breakdowns or PDF export. Those are P1 and are not in the analytics API. A sidebar item that navigates to an unfinished P1 page is a defect.

Protected pages:

- No session: redirect to sign in.
- Session without a completed profile: redirect to onboarding.
- Demo session: show the reset banner. Hide or disable controls that would change the demo email or password.

The API still enforces all of this. A hidden button is not authorization.

## 5. UI Design System

Follow DESIGN.md. Precision Dark Intelligence.

Surfaces:

| Token | Hex | Use |
|---|---|---|
| `surface-canvas` | `#090D16` | Workspace background |
| `surface-sidebar` | `#0B0F19` | Sidebar and top bar |
| `surface-card` | `#111827` | Cards, tables, Kanban |
| `surface-hover` | `#161F33` | Hover |
| `surface-elevated` | `#1E293B` | Pills and tracks |

**OPEN DECISION — primary CTA color.** DESIGN.md sets the primary button to `#494BD6` (`#4F46E5` on auth) and uses `#6366F1` for hover and focus. The Stitch brief uses `#6366F1` as the primary CTA. Do not invent a third brand color. Use the DESIGN.md values until the owner resolves OD-24. Cyber violet `#7C3AED` stays the AI-action color (draft generation). Cyan `#06B6D4` stays the research and live-job color.

Semantic colors in DESIGN.md section 2.3 are for audit severity, success, and Do Not Contact. **OPEN DECISION — score badge colors (OD-25).** The numeric bands are locked by SCORING-SPEC.md, not by the mockup legends:

| Score | Label |
|---|---|
| 60–100 | Qualified |
| 40–59 | Maybe |
| 0–39 | Low |

Show those labels. Do not color a score of 55 as a "hot" lead. Do not use the Stitch 50 or DESIGN.md 80 cutoffs as the product meaning of a score.

Typography:

- Plus Jakarta Sans for headings
- Inter for UI text
- JetBrains Mono with tabular numbers for domains, scores, timings, and counts

Spacing is a 4 px scale. Cards use 24 px padding, or 16 px for compact KPI tiles. Sidebar is 240 px from the `lg` breakpoint. Top bar is 56 px. Touch targets are at least 44 px.

Shell:

- Desktop: fixed sidebar, sticky top bar.
- Under 1024 px: sidebar becomes an off-canvas drawer.
- The right rail in DESIGN.md is 280 px on the overview at `xl`. The Stitch brief says 300 px. Prefer 280 px from DESIGN.md. Do not build a second product feature into that rail. It may show the live job queue, which is in both documents.

Kanban: six statuses exist in the API. DESIGN.md draws Won and Lost in one column. The Stitch brief draws six columns. Layout is **OPEN DECISION** (OD-27). Either layout must still move a lead to `won` or `lost` as distinct statuses.

## 6. Stitch Design Reference Rules

Use the Stitch brief for density, evidence citations, and the dark workspace mood.

Do not implement these mockup behaviors as working MVP features:

- Continue with Google, or Remember me as an auth requirement
- Editable scoring weights (the weights are fixed at 40 / 30 / 20 / 10)
- Tone, language, short proposal, and follow-up generators (P1)
- Desktop and mobile screenshots as real captures (P1)
- PDF export (P1)
- Industry and location breakdown charts (P1)
- Sample limits such as 250 audits or 200 drafts (the real limits are 30 / 10 / 30)
- A light-mode toggle as a required control
- Mass email or "send" actions

If a Stitch control and a DESIGN.md token disagree, follow DESIGN.md for measurable tokens and leave the disagreement in the task notes. If either disagrees with PRD or REQUIREMENTS on behavior, follow PRD and REQUIREMENTS.

Citation chips such as `[Source: /services]` and `[Audit: …]` are required wherever a claim is shown. They must use URLs returned by the API, not URLs typed into the component.

## 7. Component Architecture

Build small, reusable pieces:

- App shell, nav item, command bar
- Button variants: primary, AI (violet), secondary, ghost
- Text field, file input, inline error
- Status pill, severity pill, score badge, DNC lock badge
- Data table with horizontal scroll on small screens
- Kanban card
- Job progress, including waking and waiting-for-capacity
- Empty state with one primary action
- Evidence link

Screens own data loading and user actions. Presentational components receive props and do not call the API.

Do Not Contact uses the danger treatment and disables draft generation. Whether copy and export of an older draft stay available is **OPEN DECISION** (OD-19). Disable generation. Do not also disable copy unless the owner closes OD-19.

## 8. State Management

- Server data comes from Express. Do not keep a second source of truth for leads or scores in the browser beyond a request cache.
- Forms may hold unsaved edits locally. USER-FLOWS marks keeping unsaved notes across sign-in as proposed. Do not block sign-out on it.
- List endpoints use opaque cursor pagination as specified in API.md. Treat cursors as opaque, pass them back unchanged, and reset pagination when effective filters or sorting change.
- Job progress polls `GET /jobs/{jobId}` or the lead detail. There is no approved websocket.
- After a mutation, refetch the affected lead or update the screen from the mutation response.
- Demo reset notices come from the API. If a reset happens during a session, show the notice and reload data.
- Optimistic pipeline moves are optional. If used, roll back when the API returns an error. The status history on the server is authoritative.

## 9. API Integration

- All application data goes through the Express client under `/api/v1`.
- Send cookies on same-origin requests. Do not store the session token in `localStorage`. State-changing requests must use the CSRF mechanism specified by the API; do not skip CSRF protection.
- Map the stable API.md error codes and envelope to field errors and banners. Use the message catalog in USER-FLOWS section 9 when it does not conflict with a safer API message. Never display internal network details or depend on error message text for logic.
- Handle the documented codes you will meet: `401` (redirect to sign in), `403` onboarding or demo restriction, `404` safe not-found, `409` duplicate, bulk confirmation, active job or idempotency conflict, `422` unsafe URL, DNC or quota, `429 RATE_LIMITED`, `502` discovery down, `503` job submission or email unavailable.
- Discovery search results are not leads until the user imports them.
- Bulk save shows how many analyses will start and how many remain, then sends `analysisDecision` of `confirm` or `skip`.
- OpenStreetMap attribution text from the API must be visible on search results.
- Do not call Python FastAPI from the browser. Do not call Groq, Gemini, PageSpeed, Resend, or Overpass from the browser.
- Do not put fake rows on a production page. Development fixtures live in `lib/fixtures`, export a `MOCK` marker, and are not imported by route modules that talk to the API.

Contract types should match API.md. If the backend is not ready, use a fixture at the edge of the screen and say so in the task hand-off. Remove the fixture before calling the feature integrated.

## 10. Form Validation

Mirror API rules so users get immediate feedback. The server still validates.

- Email format on auth forms.
- Password at least 10 characters. Do not add composition rules.
- Business name required for manual entry. Website optional. If present, it must be an `http` or `https` URL. Private addresses are rejected by the server; the client can reject obvious `localhost` values but must not replace the server check.
- Onboarding: at least one service, one target industry, and one target location.
- CSV: accept `.csv`, show the server's row errors, do not claim a file imported when the response lists invalid rows.
- Notes are length-limited. Use the server error if the client limit is unknown. Do not invent a character cap that REQUIREMENTS does not state.
- Pipeline status must be one of the six stages.
- Disabling Do Not Contact requires an explicit confirmation control before the request with `confirmed: true`.

## 11. Loading, Empty, Error, and Success States

Every data screen implements all four, using USER-FLOWS sections 9–11.

Required special states:

| State | UI |
|---|---|
| Could not check | Amber. Explain the safe reason. Never show this as passed. |
| Not found (research) | Neutral pill. Do not fill the gap with a guess. |
| No website | Flag on the lead. No audit progress. |
| Not analyzed | Explain quota or skipped analysis. Offer Analyze when the API allows it. |
| Partial audit | Show findings that exist and the checks that failed. |
| Job queued / running | Progress text. User may leave the page. |
| Waking up the server | Shown when the API says the host is waking. |
| Waiting for AI capacity | Shown when the provider budget defers the job. |
| Failed job | Safe message and a retry path that calls Re-run or Analyze. |
| Do Not Contact | Lock badge. Draft generation disabled. |
| Empty analytics denominator | The words "No data", matching `state: "no_data"`. |
| Demo | Banner that data resets. |

Empty states have one primary action: add a lead, clear a filter, generate a draft, or add a note, as listed in USER-FLOWS section 10.

Do not show "No issues found" when any check could not run.

Success copy should match the action: lead saved, draft copied, status updated. Copying a draft does not change pipeline status unless the user confirms.

## 12. Responsive Design

- Mobile width target in DESIGN.md: 390 px. Single column, 16–20 px outer padding, horizontal scroll for tables and Kanban, 44 px targets.
- Tablet: 768 px, two-column KPI grids, drawer navigation.
- Desktop: persistent sidebar, multi-column audit and lead layouts.

Check the shell, lead table, lead detail, and Kanban at a narrow and a wide viewport when you change layout.

## 13. Accessibility

- Current Chrome, Edge, Firefox, and Safari.
- Contrast: primary button text at least 4.5:1 on the primary fill. Muted metadata must remain readable on `#111827` as DESIGN.md states for `#78879B`.
- Every input has a label. Errors are tied to the field.
- Icon-only buttons have an accessible name.
- Status is not color alone. Include the text Qualified, Maybe, Low, High, Medium, Low, Info, or Could not check.
- Dialogs for delete and Do Not Contact removal trap focus and can be dismissed.
- Respect `prefers-reduced-motion` by cutting the decorative transitions. The mascot animation on the login screen is specified in DESIGN.md section 7. If it is built, it must not be required to sign in, and it must stop or simplify under reduced motion.

## 14. Animation Guidelines

Until OD-28 is closed:

- 120 ms for hover, focus, and buttons.
- 200 ms for drawers and modals, easing `cubic-bezier(0.22, 1, 0.36, 1)`.
- Animate `transform`, `opacity`, `background-color`, and `border-color` only.
- Do not use `transition-all` on layout containers.
- Do not add token-by-token streaming, laser scanlines, or spring physics from the Stitch brief unless the owner approves Framer Motion. A simple progress bar for a running job is enough and is required.

## 15. Testing

- Component tests for badges that must not render a failed check as a pass.
- Tests that Do Not Contact hides or disables draft generation.
- Tests that quota and duplicate errors from a fixture envelope render the safe message.
- Route tests for the onboarding redirect and the signed-out redirect, when the test harness exists.
- No test should call a live API provider.

Browser verification of layout is part of finishing a UI task when a browser is available. Exercise the flow: type, submit, and the error state. A single screenshot is not enough.

## 16. Forbidden Actions

- Do not call Python, PostgreSQL, Redis, Groq, Gemini, PageSpeed, Resend, or Overpass from client code.
- Do not add Google sign-in.
- Do not add a Send email button, a bulk mail composer, or a fake "sent" state.
- Do not invent pages that are outside the MVP list in section 4.
- Do not hard-code sample leads in a production route.
- Do not change score numbers in the client. Display the API score.
- Do not offer editable scoring weights.
- Do not implement P1 screenshot, PDF, tone, language, or industry-report features as if they worked.
- Do not copy a design-system from another product. Use DESIGN.md tokens.
- Do not expose secrets in `NEXT_PUBLIC_` variables. Only public configuration belongs there. The API base path is same-origin `/api/v1`.
- Do not bypass an API error by retrying forever or by hiding a 403.

## 17. Definition of Done

- The screen matches the feature's P0 flow and DESIGN.md tokens.
- Documented conflicts that affect the screen are left as OPEN DECISION, not redesigned away.
- Data loads from Express, with loading, empty, error, and success states.
- Forms validate the approved rules and still show server errors.
- Partial, failed, Could not check, Not found, Not analyzed, DNC, quota, and demo states that apply to the screen are handled.
- The component is reused if an equivalent one already exists.
- Narrow and wide layouts still reach the primary action.
- No new dependency outside the approved stack.
- Tests or a recorded browser pass cover the interaction that was added.
