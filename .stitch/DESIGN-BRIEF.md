# LeadPilot — UI/UX Design Brief
**Product:** AI Lead Research & Website Intelligence Platform  
**Version:** 1.0  
**Target Stack:** Next.js, TypeScript, Tailwind CSS, Framer Motion, Lucide Icons  

---

## 1. Design Overview
LeadPilot is an AI-powered B2B lead intelligence and outreach workspace designed for solo web developers, freelancers, and boutique digital agencies. The interface transforms complex technical scraping data, website audit metrics, and AI business research into an actionable, linear workflow—taking users from **Lead Discovery → Audit Evidence → AI Summary → Personalized Outreach → CRM Pipeline**.

---

## 2. Product Personality
* **Analytical & Evidence-Backed:** Every score, insight, and outreach sentence traces directly to verifiable website findings.
* **Fast & Tactile:** Feels like a high-precision developer/sales instrument (zero bloat, instant keyboard shortcuts, live background job visibility).
* **Action-First:** Never leaves the user staring at static data; every audit issue or research insight pairs directly with a *"Draft Cold Email"* or *"Move to Pipeline"* trigger.
* **Calm Authority:** High-contrast dark surfaces reduce eye fatigue during long research sessions while highlighting critical sales opportunities.

---

## 3. Design Goals
1. **Clarity at Density:** Present multi-dimensional lead data (Audit scores, SEO issues, AI summaries, CRM status) without visual clutter.
2. **Speed to First Outreach:** Minimize clicks between discovering a broken website and generating a tailored cold email draft (< 3 clicks).
3. **Transparent Background Processing:** Keep users informed during 10–60 second Python/Playwright scraping and LLM analysis jobs using non-blocking queue indicators.
4. **Strict Separation of Data & Prose:** Visually distinguish machine-measured metrics (scores, load times, URLs) from AI-generated business narratives.

---

## 4. Target Audience
* **Primary — Freelance Web Developers & Designers:** Time-constrained solo operators who need high-converting prospects weekly without manual site-by-site inspection.
* **Primary — Small Web & Growth Agencies (2–10 people):** Teams needing repeatable lead discovery, clear technical proof for sales calls, and a lightweight pipeline.
* **Secondary — SEO & Conversion Consultants:** Specialists looking for specific technical flaws (slow LCP, missing meta tags, broken links) to pitch retainers.

---

## 5. Visual Direction
**"Precision Dark Intelligence"** — A sleek, obsidian-slate workspace combining subtle translucent borders, crisp modular cards, and high-visibility semantic status pills. 

While the default experience is a deep dark UI engineered for focus, the architecture supports a **Clean Daylight Light Mode** toggle using shared CSS custom properties.

---

## 6. Design Inspiration
* **Linear & Raycast:** Command-driven navigation (`Cmd + K`), keyboard-first workflows, razor-thin `1px` borders, and snappy spring transitions.
* **Google Lighthouse / Vercel Speed Insights:** Circular radial progress rings and color-coded severity badges for technical website audits.
* **SETO Workspace Reference (Attached UI):** Soft rounded outer container framing, pill-shaped active navigation states, clean modular card grids, and a dedicated collapsible right-hand contextual panel (adapted in LeadPilot for **Live Scraping Queue, Lead Quick-Notes & AI Assistant History**).

---

## 7. Color Direction

### Core Surfaces (Dark Mode Default)
| Token | Hex / Value | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#090D16` | Main application background canvas |
| `--bg-sidebar` | `#0B0F19` | Left navigation & right contextual drawer |
| `--bg-surface` | `#111827` | Elevated cards, tables, Kanban columns |
| `--bg-surface-hover` | `#161F33` | Interactive row hover & active card states |
| `--border-subtle` | `rgba(255, 255, 255, 0.08)` | Primary card & divider borders |
| `--glass-overlay` | `rgba(17, 24, 39, 0.75)` + `backdrop-blur-md` | Sticky headers, Command Palette, floating toasts |

### Brand & AI Accents
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--accent-primary` | `#6366F1` (Electric Indigo) | Primary CTAs (*"Run Audit"*, *"Discover Leads"*) |
| `--accent-ai` | `#7C3AED` (Cyber Violet) | AI generation triggers (*"Generate Outreach"*, AI badges) |
| `--accent-info` | `#06B6D4` (Cyan Blue) | AI-extracted tags, source citations, live scraping pulse |

### Semantic Status Colors (Lead Score & Audit Severity)
| Status | Hex | Usage |
| :--- | :--- | :--- |
| **Hot Lead / Passed (`80–100`)** | `#10B981` (Emerald Green) | High-opportunity leads, valid SSL, fast LCP |
| **Warm Lead / Warning (`50–79`)** | `#F59E0B` (Amber Gold) | Medium priority, minor SEO/speed warnings |
| **Critical Issue / Low Score (`<50`)** | `#EF4444` (Rose Red) | Broken links, missing viewport, severe speed flaws (best sales hooks) |

---

## 8. Typography Direction
* **Primary UI & Headings:** `Plus Jakarta Sans` or `Inter` — Geometric, highly legible at small sizes (`12px–14px`), with crisp hierarchy for section titles (`20px–28px`, SemiBold `600`).
* **Data, Metrics, Scores & URLs:** `JetBrains Mono` or `Geist Mono` — Mandatory for Lead Scores (`92/100`), Page Speed (`4.8s`), HTTP status codes (`404`), and target domains (`acme-dental.com`). Ensures tabular numeric alignment across tables and KPI cards.

---

## 9. Layout Direction
Inspired by modern 3-pane AI workspaces, LeadPilot uses a **Responsive Shell Architecture**:

1. **Collapsible Left Navigation Rail (`240px` expanded / `68px` collapsed):**
   * **Top:** LeadPilot brand mark + Workspace switcher.
   * **Core Workflow:** `Overview`, `Discover Leads`, `Website Audit`, `CRM Pipeline`.
   * **AI & Growth:** `AI Outreach`, `Reports`.
   * **Bottom Utility:** `Settings` + **Live Scraping Queue Pill** (e.g., *"2 Audits Running..."* with animated progress bar).
2. **Top Command Bar (`56px` height):**
   * Breadcrumb context title + Global Search trigger (`Cmd + K` Command Palette) + Quick Action button (`+ Add Lead URL`) + Dark/Light theme toggle.
3. **Main Workspace Canvas (Fluid Grid):**
   * **Overview:** 4 KPI stat cards → Conversion Funnel & Industry Breakdown → *"Top Hot Leads Ready for Outreach"* table.
   * **Discover Leads:** Left filter sidebar (Industry, Location, Tech Stack, Audit Flaws) + Right bulk-selectable lead table.
   * **Website Audit:** 4 Lighthouse-style circular rings (Performance, SEO, Mobile, Security) + Severity-grouped issue cards with *"Use in Pitch"* checkboxes.
   * **Lead Details (Split-Screen):** Left pane = Desktop/Mobile website screenshots & technical audit; Right pane = AI Business Summary (with source links) & Lead Score breakdown.
   * **CRM Pipeline:** 6-column horizontal Drag-and-Drop Kanban (`New` → `Contacted` → `Replied` → `Meeting` → `Won` / `Lost`).
   * **AI Outreach (Two-Column Editor):** Left = Tone selector (`Direct`, `Consultative`, `Friendly`), language, and toggleable audit findings; Right = Live editable email/proposal canvas with *"Copy"*, *"Regenerate"*, and *"Mark as Contacted"*.
4. **Contextual Right Drawer (`300px`, collapsible):**
   * Modeled after the right-side history/activity rail in your reference screenshot—displays active background scraping jobs, recent AI outrea# LeadPilot — UI/UX Design Brief
**Product:** AI Lead Research & Website Intelligence Platform  
**Version:** 1.0  
**Target Stack:** Next.js, TypeScript, Tailwind CSS, Framer Motion, Lucide Icons  

---

## 1. Design Overview
LeadPilot is an AI-powered B2B lead intelligence and outreach workspace designed for solo web developers, freelancers, and boutique digital agencies. The interface transforms complex technical scraping data, website audit metrics, and AI business research into an actionable, linear workflow—taking users from **Lead Discovery → Audit Evidence → AI Summary → Personalized Outreach → CRM Pipeline**.

---

## 2. Product Personality
* **Analytical & Evidence-Backed:** Every score, insight, and outreach sentence traces directly to verifiable website findings.
* **Fast & Tactile:** Feels like a high-precision developer/sales instrument (zero bloat, instant keyboard shortcuts, live background job visibility).
* **Action-First:** Never leaves the user staring at static data; every audit issue or research insight pairs directly with a *"Draft Cold Email"* or *"Move to Pipeline"* trigger.
* **Calm Authority:** High-contrast dark surfaces reduce eye fatigue during long research sessions while highlighting critical sales opportunities.

---

## 3. Design Goals
1. **Clarity at Density:** Present multi-dimensional lead data (Audit scores, SEO issues, AI summaries, CRM status) without visual clutter.
2. **Speed to First Outreach:** Minimize clicks between discovering a broken website and generating a tailored cold email draft (< 3 clicks).
3. **Transparent Background Processing:** Keep users informed during 10–60 second Python/Playwright scraping and LLM analysis jobs using non-blocking queue indicators.
4. **Strict Separation of Data & Prose:** Visually distinguish machine-measured metrics (scores, load times, URLs) from AI-generated business narratives.

---

## 4. Target Audience
* **Primary — Freelance Web Developers & Designers:** Time-constrained solo operators who need high-converting prospects weekly without manual site-by-site inspection.
* **Primary — Small Web & Growth Agencies (2–10 people):** Teams needing repeatable lead discovery, clear technical proof for sales calls, and a lightweight pipeline.
* **Secondary — SEO & Conversion Consultants:** Specialists looking for specific technical flaws (slow LCP, missing meta tags, broken links) to pitch retainers.

---

## 5. Visual Direction
**"Precision Dark Intelligence"** — A sleek, obsidian-slate workspace combining subtle translucent borders, crisp modular cards, and high-visibility semantic status pills. 

While the default experience is a deep dark UI engineered for focus, the architecture supports a **Clean Daylight Light Mode** toggle using shared CSS custom properties.

---

## 6. Design Inspiration
* **Linear & Raycast:** Command-driven navigation (`Cmd + K`), keyboard-first workflows, razor-thin `1px` borders, and snappy spring transitions.
* **Google Lighthouse / Vercel Speed Insights:** Circular radial progress rings and color-coded severity badges for technical website audits.
* **SETO Workspace Reference (Attached UI):** Soft rounded outer container framing, pill-shaped active navigation states, clean modular card grids, and a dedicated collapsible right-hand contextual panel (adapted in LeadPilot for **Live Scraping Queue, Lead Quick-Notes & AI Assistant History**).

---

## 7. Color Direction

### Core Surfaces (Dark Mode Default)
| Token | Hex / Value | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#090D16` | Main application background canvas |
| `--bg-sidebar` | `#0B0F19` | Left navigation & right contextual drawer |
| `--bg-surface` | `#111827` | Elevated cards, tables, Kanban columns |
| `--bg-surface-hover` | `#161F33` | Interactive row hover & active card states |
| `--border-subtle` | `rgba(255, 255, 255, 0.08)` | Primary card & divider borders |
| `--glass-overlay` | `rgba(17, 24, 39, 0.75)` + `backdrop-blur-md` | Sticky headers, Command Palette, floating toasts |

### Brand & AI Accents
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--accent-primary` | `#6366F1` (Electric Indigo) | Primary CTAs (*"Run Audit"*, *"Discover Leads"*) |
| `--accent-ai` | `#7C3AED` (Cyber Violet) | AI generation triggers (*"Generate Outreach"*, AI badges) |
| `--accent-info` | `#06B6D4` (Cyan Blue) | AI-extracted tags, source citations, live scraping pulse |

### Semantic Status Colors (Lead Score & Audit Severity)
| Status | Hex | Usage |
| :--- | :--- | :--- |
| **Hot Lead / Passed (`80–100`)** | `#10B981` (Emerald Green) | High-opportunity leads, valid SSL, fast LCP |
| **Warm Lead / Warning (`50–79`)** | `#F59E0B` (Amber Gold) | Medium priority, minor SEO/speed warnings |
| **Critical Issue / Low Score (`<50`)** | `#EF4444` (Rose Red) | Broken links, missing viewport, severe speed flaws (best sales hooks) |

---

## 8. Typography Direction
* **Primary UI & Headings:** `Plus Jakarta Sans` or `Inter` — Geometric, highly legible at small sizes (`12px–14px`), with crisp hierarchy for section titles (`20px–28px`, SemiBold `600`).
* **Data, Metrics, Scores & URLs:** `JetBrains Mono` or `Geist Mono` — Mandatory for Lead Scores (`92/100`), Page Speed (`4.8s`), HTTP status codes (`404`), and target domains (`acme-dental.com`). Ensures tabular numeric alignment across tables and KPI cards.

---

## 9. Layout Direction
Inspired by modern 3-pane AI workspaces, LeadPilot uses a **Responsive Shell Architecture**:

1. **Collapsible Left Navigation Rail (`240px` expanded / `68px` collapsed):**
   * **Top:** LeadPilot brand mark + Workspace switcher.
   * **Core Workflow:** `Overview`, `Discover Leads`, `Website Audit`, `CRM Pipeline`.
   * **AI & Growth:** `AI Outreach`, `Reports`.
   * **Bottom Utility:** `Settings` + **Live Scraping Queue Pill** (e.g., *"2 Audits Running..."* with animated progress bar).
2. **Top Command Bar (`56px` height):**
   * Breadcrumb context title + Global Search trigger (`Cmd + K` Command Palette) + Quick Action button (`+ Add Lead URL`) + Dark/Light theme toggle.
3. **Main Workspace Canvas (Fluid Grid):**
   * **Overview:** 4 KPI stat cards → Conversion Funnel & Industry Breakdown → *"Top Hot Leads Ready for Outreach"* table.
   * **Discover Leads:** Left filter sidebar (Industry, Location, Tech Stack, Audit Flaws) + Right bulk-selectable lead table.
   * **Website Audit:** 4 Lighthouse-style circular rings (Performance, SEO, Mobile, Security) + Severity-grouped issue cards with *"Use in Pitch"* checkboxes.
   * **Lead Details (Split-Screen):** Left pane = Desktop/Mobile website screenshots & technical audit; Right pane = AI Business Summary (with source links) & Lead Score breakdown.
   * **CRM Pipeline:** 6-column horizontal Drag-and-Drop Kanban (`New` → `Contacted` → `Replied` → `Meeting` → `Won` / `Lost`).
   * **AI Outreach (Two-Column Editor):** Left = Tone selector (`Direct`, `Consultative`, `Friendly`), language, and toggleable audit findings; Right = Live editable email/proposal canvas with *"Copy"*, *"Regenerate"*, and *"Mark as Contacted"*.
4. **Contextual Right Drawer (`300px`, collapsible):**
   * Modeled after the right-side history/activity rail in your reference screenshot—displays active background scraping jobs, recent AI outreach drafts, and lead activity logs.

---

## 10. Animation Direction (Framer Motion System)
Animations in LeadPilot must feel **crisp, purposeful, and non-blocking**—reinforcing data feedback without slowing down power users.

* **Global Motion Physics:**
  * **Snappy UI Spring:** `type: "spring", stiffness: 420, damping: 32` (for sidebar collapse, modals, tabs, and Kanban cards).
  * **Smooth Ease:** `cubic-bezier(0.22, 1, 0.36, 1)` over `180ms–240ms` (for page transitions and drawer slides).
* **Component-Specific Animations:**
  1. **Page & Tab Transitions:** Subtle vertical fade-slide (`opacity: 0 → 1`, `y: 6px → 0`, `180ms`) + `layoutId` shared sliding pill background on active Left Sidebar navigation items (matching the clean pill highlight in your screenshot).
  2. **Audit Score Rings & KPI Counters:** SVG `strokeDashoffset` radial fill animation (`800ms` ease-out) paired with animated count-up numbers (`0 → 92`) when an audit report loads.
  3. **Live Scraping & AI Scanning Pulse:**
     * While Playwright crawls a site, a subtle **Indigo/Cyan laser scanline** sweeps across the website preview thumbnail.
     * Active BullMQ jobs in the sidebar/right drawer show a smooth indeterminate shimmer progress bar.
  4. **AI Outreach Streaming Effect:** Newly generated cold emails reveal smoothly token-by-token or paragraph-by-paragraph (`staggerChildren: 0.04`) with a soft violet glow border that fades once complete.
  5. **CRM Kanban Drag-and-Drop:** Picked-up cards scale slightly (`scale: 1.02`, `rotate: 1deg`) with elevated shadow; neighboring cards smoothly reflow using Framer Motion `layout` animations.
  6. **Skeleton Shimmers & Job Toasts:** Custom dark-slate shimmer skeletons (`#111827` → `#1E293B`) during initial fetches, plus bottom-right stacked spring toasts for real-time job completion (*"Audit complete: 4 critical SEO issues found"*).

---

## 11. UX Principles
* **Traceable Intelligence:** Every AI claim in the Business Summary or Outreach Draft shows a subtle clickable source badge (e.g., `[Source: /services]` or `[Audit: LCP 4.8s]`) so users trust what they send.
* **Human-in-the-Loop Safety:** Outreach drafts are never auto-sent; the UI emphasizes review, quick inline editing, and a prominent **"Copy & Log Contacted"** workflow.
* **Graceful Failure States:** Per PRD rules, if a website blocks scraping or times out, display an amber **"Could Not Check"** badge with manual override options—never falsely mark a check as "Passed".
* **Zero Dead Ends:** Every empty state (e.g., empty CRM column or unaudited lead) includes a single clear primary action button.

---

## 12. Design Constraints
* **No Auto-Bulk Spam UI:** Do not design mass-blast email campaign builders; keep outreach focused on 1-to-1 personalized quality.
* **Strict Data Privacy & Compliance:** Include clear `"Do Not Contact"` toggle flags on Lead Details and Kanban cards that visually lock and disable AI outreach generation when active.
* **Performance Budget:** Keep animations GPU-accelerated (`transform` and `opacity` only) so large 100+ row lead tables and Kanban boards maintain `60fps`.
* **Light/Dark Parity:** All colors must be mapped via semantic CSS variables so toggling between Dark Mode (`#090D16`) and Light Mode (`#F8FAFC`) requires zero component overrides.

---

## 13. Design References
* **Workspace Framing & Pill Navigation:** *SETO AI Workspace UI* (provided reference screenshot — soft outer shell, pill-shaped active nav item, right-hand contextual history & search rail).
* **Dark Theme & Keyboard Command UX:** *Linear.app* & *Raycast* (`#090D16`–`#111827` depth hierarchy, `1px` translucent borders, `Cmd+K` modal).
* **Technical Audit Visualization:** *Google Lighthouse* & *Vercel Analytics* (radial score gauges, Core Web Vitals monospace readouts).
* **B2B Prospecting & Enrichment:** *Clay.com* & *Apollo.io* (multi-column enrichment tables, status pills, split-screen lead inspection).ch drafts, and lead activity logs.

---

## 10. Animation Direction (Framer Motion System)
Animations in LeadPilot must feel **crisp, purposeful, and non-blocking**—reinforcing data feedback without slowing down power users.

* **Global Motion Physics:**
  * **Snappy UI Spring:** `type: "spring", stiffness: 420, damping: 32` (for sidebar collapse, modals, tabs, and Kanban cards).
  * **Smooth Ease:** `cubic-bezier(0.22, 1, 0.36, 1)` over `180ms–240ms` (for page transitions and drawer slides).
* **Component-Specific Animations:**
  1. **Page & Tab Transitions:** Subtle vertical fade-slide (`opacity: 0 → 1`, `y: 6px → 0`, `180ms`) + `layoutId` shared sliding pill background on active Left Sidebar navigation items (matching the clean pill highlight in your screenshot).
  2. **Audit Score Rings & KPI Counters:** SVG `strokeDashoffset` radial fill animation (`800ms` ease-out) paired with animated count-up numbers (`0 → 92`) when an audit report loads.
  3. **Live Scraping & AI Scanning Pulse:**
     * While Playwright crawls a site, a subtle **Indigo/Cyan laser scanline** sweeps across the website preview thumbnail.
     * Active BullMQ jobs in the sidebar/right drawer show a smooth indeterminate shimmer progress bar.
  4. **AI Outreach Streaming Effect:** Newly generated cold emails reveal smoothly token-by-token or paragraph-by-paragraph (`staggerChildren: 0.04`) with a soft violet glow border that fades once complete.
  5. **CRM Kanban Drag-and-Drop:** Picked-up cards scale slightly (`scale: 1.02`, `rotate: 1deg`) with elevated shadow; neighboring cards smoothly reflow using Framer Motion `layout` animations.
  6. **Skeleton Shimmers & Job Toasts:** Custom dark-slate shimmer skeletons (`#111827` → `#1E293B`) during initial fetches, plus bottom-right stacked spring toasts for real-time job completion (*"Audit complete: 4 critical SEO issues found"*).

---

## 11. UX Principles
* **Traceable Intelligence:** Every AI claim in the Business Summary or Outreach Draft shows a subtle clickable source badge (e.g., `[Source: /services]` or `[Audit: LCP 4.8s]`) so users trust what they send.
* **Human-in-the-Loop Safety:** Outreach drafts are never auto-sent; the UI emphasizes review, quick inline editing, and a prominent **"Copy & Log Contacted"** workflow.
* **Graceful Failure States:** Per PRD rules, if a website blocks scraping or times out, display an amber **"Could Not Check"** badge with manual override options—never falsely mark a check as "Passed".
* **Zero Dead Ends:** Every empty state (e.g., empty CRM column or unaudited lead) includes a single clear primary action button.

---

## 12. Design Constraints
* **No Auto-Bulk Spam UI:** Do not design mass-blast email campaign builders; keep outreach focused on 1-to-1 personalized quality.
* **Strict Data Privacy & Compliance:** Include clear `"Do Not Contact"` toggle flags on Lead Details and Kanban cards that visually lock and disable AI outreach generation when active.
* **Performance Budget:** Keep animations GPU-accelerated (`transform` and `opacity` only) so large 100+ row lead tables and Kanban boards maintain `60fps`.
* **Light/Dark Parity:** All colors must be mapped via semantic CSS variables so toggling between Dark Mode (`#090D16`) and Light Mode (`#F8FAFC`) requires zero component overrides.

---

## 13. Design References
* **Workspace Framing & Pill Navigation:** *SETO AI Workspace UI* (provided reference screenshot — soft outer shell, pill-shaped active nav item, right-hand contextual history & search rail).
* **Dark Theme & Keyboard Command UX:** *Linear.app* & *Raycast* (`#090D16`–`#111827` depth hierarchy, `1px` translucent borders, `Cmd+K` modal).
* **Technical Audit Visualization:** *Google Lighthouse* & *Vercel Analytics* (radial score gauges, Core Web Vitals monospace readouts).
* **B2B Prospecting & Enrichment:** *Clay.com* & *Apollo.io* (multi-column enrichment tables, status pills, split-screen lead inspection).