# LeadPilot — Design System & UI Architecture (`DESIGN.md`)

> Developer-ready design specification for **LeadPilot** (AI Lead Research & Website Intelligence Platform), tailored for a **Next.js (App Router) + Tailwind CSS** codebase.

---

## 1. Design Overview & Product Personality

- **Aesthetic Direction:** **Precision Dark Intelligence** — inspired by Linear, Raycast, and Apple Pro dark interfaces. Deep obsidian-slate surfaces, crisp `1px` hairline borders, high-contrast typography, and disciplined semantic color usage.
- **Target Users:** Freelance web/SEO consultants and small digital agencies discovering local/B2B prospects, auditing websites, reviewing AI-extracted company context, scoring opportunities (`0–100`), drafting evidence-backed outreach, and tracking deals.
- **Core UX Principles:**
  1. **Evidence Over Hype:** Every score (`0–100`) and AI research claim links directly to a verified URL path (e.g., `/services`, `/about`) or explicitly displays `"Not found"`.
  2. **Honest Technical States:** Blocked or failed crawler checks never render as false positives. They surface an explicit `"Could not check"` amber state with `robots.txt` or HTTP failure context.
  3. **Action-First Density:** Surfaces maintain generous breathing room (`20px–24px` card padding and section gaps) while keeping primary actions (`Run Audit`, `Draft Outreach`, `Copy & Mark Contacted`) one click away.
  4. **Monospace Precision:** Domains, lead scores, LCP/speed metrics, timestamps, and tabular counts always render in `JetBrains Mono` with `tabular-nums`.

---

## 2. Color System & Design Tokens

### 2.1 Surface & Border Tokens

| Token | Hex / RGBA | Tailwind Key | Usage |
| :--- | :--- | :--- | :--- |
| **Canvas (Primary)** | `#090D16` | `surface-canvas` | Main application workspace background |
| **Canvas (Sidebar / Auth)** | `#0B0F19` | `surface-sidebar` | Left navigation rail, sticky top bar, auth panel |
| **Mascot Stage** | `#05070B` | `mascot-stage` | Login left 2.5D mascot stage with dot-grid |
| **Elevated Card / Panel** | `#111827` | `surface-card` | KPI cards, tables, Kanban columns, modals |
| **Auth Input Surface** | `#131926` | `auth-input` | Elevated form inputs and Google SSO button |
| **Hover Surface** | `#161F33` | `surface-hover` | Interactive card, nav item, and table row hover |
| **Nested / Pill Surface** | `#1E293B` | `surface-elevated` | Progress tracks, neutral stage pills |
| **Subtle Border** | `rgba(255, 255, 255, 0.08)` / `#1F2937` | `border-subtle` | Card borders, hairlines, split dividers |
| **Strong Border** | `rgba(255, 255, 255, 0.12)` / `#334155` | `border-strong` | Form inputs, secondary buttons, focusable controls |

### 2.2 Brand & Accent Tokens

| Token | Hex | Tailwind Key | Usage |
| :--- | :--- | :--- | :--- |
| **Primary CTA** | `#494BD6` (`#4F46E5` on auth) | `primary` | Primary action buttons (`>= 4.5:1` contrast with `#FFFFFF`) |
| **Electric Indigo** | `#6366F1` | `electric-indigo` | Hover states, focus rings, active borders, rim highlights |
| **Cyber Violet** | `#7C3AED` | `cyber-violet` | AI-powered primary actions (`Draft Outreach from Findings`, `Regenerate Draft`) |
| **Primary Tint** | `#1E1B4B` | `primary-tint` | Active sidebar item, selected batch bar |
| **On Primary Tint** | `#C7D2FE` | `on-primary-tint` | Active nav text, subtle links, workspace badges |

### 2.3 Semantic Status Colors

| State | Base Hex | Tint Fill | Foreground (`on-`) | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **High Score (80–100) / Won / Passed** | `#10B981` | `#064E3B` (`success-tint`) | `#A7F3D0` (`on-success-tint`) | Hot leads, won deals, passed checks |
| **Medium (60–79) / Warning / Could Not Check** | `#F59E0B` | `#451A03` (`warning-tint`) | `#FDE68A` (`on-warning-tint`) | Medium priority, missing meta, blocked crawls |
| **Critical Issue / Do Not Contact** | `#EF4444` | `#450A0A` (`danger-tint`) | `#FECACA` (`on-danger-tint`) | Slow LCP (`4.8s`), broken links, DNC lock |
| **AI Research / Active Queue** | `#06B6D4` | `#083344` (`cyan-tint`) | `#A5F3FC` (`on-cyan-tint`) | Live audit progress, source-verified citations |

### 2.4 Text Hierarchy

| Role | Hex | Tailwind Key | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Text** | `#F8FAFC` | `on-surface` | Headings, primary values, active labels |
| **Form Label Text** | `#CBD5E1` | `auth-label` | Input field labels (`13px` medium) |
| **Secondary / Muted Text** | `#94A3B8` | `on-surface-muted` | Subtitles, descriptions, table headers, domains |
| **Subtle / Metadata Text** | `#78879B` | `on-surface-subtle` | Timestamps, helper captions (WCAG AA compliant on `#111827`) |

---

## 3. Typography Scale

### 3.1 Font Families
- **Display & Headings:** `Plus Jakarta Sans` (`font-display`, `font-headline`)
- **UI Body & Labels:** `Inter` (`font-body`, `font-label`)
- **Metrics, Domains & Code:** `JetBrains Mono` (`font-mono`) — always paired with `tabular-nums` for numbers.

### 3.2 Type Tokens

| Token | Font | Size / Line Height | Weight | Letter Spacing | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `display-lg` | Plus Jakarta Sans | `36px / 44px` | `700` | `-0.75px` | Desktop hero/auth titles |
| `display-lg-mobile` | Plus Jakarta Sans | `28px / 36px` | `700` | `-0.5px` | Mobile/auth `"Welcome back"` heading |
| `headline-lg` | Plus Jakarta Sans | `24px / 32px` | `600` | `-0.4px` | Page H1 titles (`Overview`, `CRM Pipeline`) |
| `headline-md` | Plus Jakarta Sans | `18px / 26px` | `600` | `-0.2px` | Section card headings |
| `headline-sm` | Plus Jakarta Sans | `15px / 22px` | `600` | `-0.1px` | Brand wordmark, Kanban column titles, finding titles |
| `body-lg` | Inter | `15px / 24px` | `400` | `0px` | Lead descriptions, long-form copy |
| `body-md` | Inter | `13px / 20px` | `400` | `0px` | Standard UI copy, table cells, draft body |
| `body-sm` | Inter | `12px / 18px` | `400` | `0px` | Helper captions, card subtext |
| `label-lg` | Inter | `13px / 18px` | `500` | `0px` | Nav items, form labels, primary buttons |
| `label-md` | Inter | `12px / 16px` | `500` | `0.1px` | Table headers, secondary buttons, KPI titles |
| `label-sm` | Inter | `11px / 14px` | `600` | `0.4px` | Badges, status pills, section eyebrows |
| `mono-metric` | JetBrains Mono | `24px / 30px` | `700` | `-0.5px` | KPI numbers, funnel counts, total lead score |
| `mono-md` | JetBrains Mono | `13px / 18px` | `500` | `0px` | Header domain, percentages |
| `mono-sm` | JetBrains Mono | `11px / 16px` | `500` | `0px` | Table domains, timestamps, evidence tags, `⌘K` |

---

## 4. Layout & Grid Architecture

### 4.1 Application Shell (Authenticated Views)
- **Left Sidebar (`240px` fixed on `lg:` / `1024px+`):**
  - Top: LeadPilot radar badge + wordmark + active workspace card (`Rivera Studio · Solo Workspace`).
  - Middle: Primary navigation (`Overview`, `Discover Leads`, `Website Audit`, `CRM Pipeline`, `AI Outreach`, `Reports`, `Settings`).
  - Bottom: Live **Active Scraping / Audit Queue** widget (`2 Audits Running...`, domain, percentage, `6px` progress bar).
  - Mobile/Tablet (`< 1024px`): Collapses off-canvas (`hidden lg:flex`) and opens as a `fixed inset-y-0 left-0 z-40` slide-over drawer via top-bar menu button.
- **Sticky Top Command Bar (`56px` height):**
  - Left: Hamburger drawer trigger (`lg:hidden`, `44px × 44px`) + Global `⌘K` search button.
  - Right: `Add Lead / CSV` (secondary), `Run Audit` (primary), and `32px` user avatar (`AR`).
- **Right Contextual Rail (`280px` on `xl:` Overview Dashboard):**
  - Stacks cleanly below `<main>` on `< 1280px` viewports.

### 4.2 Spacing Scale & Breakpoints
- **Grid System:** `4px` base unit (`xs: 4px`, `sm: 8px`, `md: 12px`, `lg: 16px`, `xl: 24px`, `2xl: 32px`).
- **Card Padding & Section Gaps:** `p-xl` (`24px`) for primary cards/sections (`p-lg` `16px` for compact KPI/funnel tiles); `gap-xl` (`24px`) between major page sections.
- **Responsive Breakpoints:**
  - **Mobile (`390px`):** Single-column layout, `p-lg` (`16px`) / `px-5` (`20px`) outer padding, `overflow-x-auto` for tables/Kanban, `44px+` touch targets.
  - **Tablet (`768px` / `md:`):** 2-column KPI/card grids (`md:grid-cols-2`), 3-column funnel (`md:grid-cols-3`), slide-over navigation drawer.
  - **Desktop (`1440px` / `lg:` & `xl:`):** Persistent `240px` sidebar, 4-column KPI/audit score rows (`xl:grid-cols-4`), 12-column split workspaces (`lg:grid-cols-12`).

---

## 5. Core UI Components & States

- **KPI Cards:** `surface-card` (`#111827`), `border-subtle`, `rounded-lg` (`12px`), `p-lg`–`p-xl`, header label + semantic icon, `mono-metric` value + `mono-sm` delta.
- **Circular Audit Rings / Score Cards:** 4-column row (`Performance / LCP`, `SEO Basics`, `Mobile Viewport`, `HTTPS / Security`) with explicit status pills (`Critical`, `Warning`, `Passed`, `Could not check`).
- **Severity & Score Badges:** Pill (`rounded-full`) for status/stage/DNC (`Do Not Contact` in `danger-tint`); compact tag (`rounded-sm`) for monospace lead scores (`88/100`) and evidence citations (`[Source: /services]`).
- **Data Tables:** `overflow-x-auto` wrapper, `surface-sidebar` header row, `hover:bg-surface-hover` rows, minimum column widths on Business (`min-w-[205px]`) and Action (`min-w-[170px]`) to prevent awkward wrapping.
- **Kanban Cards:** `surface-card` with `hover:border-border-strong`, showing Business Name, monospace domain, score badge, single top audit issue pill, and footer timestamp/note trigger. DNC-flagged cards use `border-danger/30` and a `Do Not Contact` lock badge.
- **Form Inputs & Buttons:** `44px–46px` height, `8px–10px` radius, `border-strong` with `electric-indigo` focus ring. Primary (`bg-primary`), AI (`bg-cyber-violet`), Secondary (`bg-surface-card border-border-strong`), and Ghost (`text-on-surface-muted hover:bg-surface-hover`).
- **Empty, Partial & Blocked States:**
  - `"Could not check"`: Amber badge + explanation (e.g., `robots.txt disallows automated inspection`).
  - `"Not found"`: Neutral elevated pill when AI business research finds no explicit page evidence.
  - `"Do Not Contact"`: Red lock badge disabling outreach generation/copying.

---

## 6. Screen-by-Screen Blueprint

1. **Login (`LoginMascot`):** 50/50 desktop split (`#05070B` 2.5D mascot stage with radial dot-grid, floor reflection, specular octagonal robot head with glowing pill eyes & antenna + `#0B0F19` auth column with `44px` brand mark, `"Welcome back"`, `46px` Email/Password inputs, Remember me, Forgot password?, `"Sign in"` CTA, `"Continue with Google"`, `"Create workspace"`). Stacks to `220px` mobile / `260px` tablet banner above form.
2. **Overview Dashboard:** 3-column desktop workspace (`240px` nav + fluid center + `280px` right rail). Top 4 KPI cards, 6-stage Pipeline Conversion Funnel, Priority Leads table, and interactive Live Audit Feed + Follow-Up Reminders.
3. **Discover Leads:** Top search/URL/CSV import bar with duplicate domain detection indicator, left 3-col filter panel (Industry, Location, Issue triggers, Min score slider), and right 9-col selectable leads table with Batch Audit bar.
4. **Website Audit & Lead Details:** Breadcrumb + Lead header (Stage selector, DNC toggle, `Draft Outreach from Findings` AI CTA), 4 Audit Category Score cards, and 12-col split: Left Desktop/Mobile viewport captures + Technical Findings list; Right AI Business Research (source-linked) + Transparent 0–100 Score Breakdown.
5. **CRM Pipeline:** Horizontal 5-column Kanban board (`New`, `Contacted`, `Replied`, `Meeting`, `Won / Lost`) with stage counts, conversion rates, and interactive lead cards.
6. **AI Outreach Generator:** Header DNC-allowed status pill + 5/7 split: Left lead selector, Outreach Type tabs (`Cold Email`, `Short Proposal`, `Follow-up`), Tone/Language selects, Evidence checklist, and `Regenerate Draft` CTA; Right editable Subject + Message Body with inline `[Source: ...]` & `[Audit: ...]` citations and `Copy & Mark Contacted` CTA.
7. **Analytics & Reports:** Date range filter + PDF export CTA, 6-card stage conversion row, and 2-column breakdown cards (`Conversion by Industry & Location` progress bars + `Top Recurring Website Issues`).
8. **Settings:** Single-column (`max-w-4xl`) grouped cards for Workspace & Account, Target Fit & Scoring Weights (`40 / 30 / 20 / 10 pts`), Monthly Usage Limits, and Data & Compliance Controls (`robots.txt` respect & DNC enforcement).

---

## 7. Motion & Micro-Interactions

- **Duration & Easing:** `120ms` (`state-change`) for hover, focus, and button states; `200ms` (`surface-enter`) for drawers/modals using `cubic-bezier(0.22, 1, 0.36, 1)`.
- **GPU-Only Properties:** Animate `transform`, `opacity`, `background-color`, and `border-color` only. Avoid `transition-all` on geometry-changing containers.
- **Pointer-Tracking Mascot Physics (Login):**
  - `requestAnimationFrame` lerp loop (`0.1` damping for head rig, `0.06` spring lag for antenna).
  - Head tilt: `rotateY(±12deg)`, `rotateX(±8deg)`, `translate3d(±5px, ±3px, 0)`.
  - Visor eyes: `translate3d(±10px, ±6px, 0)` gaze tracking.
  - Ambient cursor spotlight: radial gradient tracking `--spot-x` / `--spot-y` percentages across the `#05070B` stage.
