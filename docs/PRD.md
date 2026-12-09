# LeadPilot: Product Requirements Document

**AI Lead Research & Website Intelligence Platform**
Version 1.0 (Locked for final review) · 9 December 2026

---

## 1. Product Overview

LeadPilot is an AI-powered B2B lead research platform for people who sell web services. It finds businesses, audits their websites, researches what they do, ranks them by opportunity, drafts personalized outreach, and tracks each lead until it is won or lost.

**Workflow**

```
Search / Import → Website Scrape & Audit → AI Research → Lead Score
               → Outreach Draft → CRM Pipeline → Analytics
```

**Project context:** LeadPilot is a portfolio project built to show full-stack and AI engineering skills (Next.js, Express, BullMQ, Python/FastAPI with Playwright, and LLM integration). It must run on free tiers with no credit card, stay clean and well documented, and be easy for a reviewer to try. It does not aim for enterprise compliance.

## 2. Problem Statement

Freelancers and small agencies find clients through slow, manual work:

- Searching directories and maps one business at a time
- Opening each website to guess whether it needs help
- Sending generic emails that get ignored
- Tracking follow-ups in spreadsheets, chat and memory
- Not knowing which industries, locations or messages convert

The result is little time for good prospects and an unpredictable pipeline.

## 3. Vision & Goals

**Vision:** Help a one-person business do client research as well as an agency with a dedicated sales team.

**Product goals**

1. Go from a search query to a prioritized lead list in minutes.
2. Back every opportunity with evidence the user can verify.
3. Produce outreach that refers to the business's actual problems.
4. Keep research, communication and results in one place.

**Non-goals for v1:** bulk email sending, a general-purpose CRM, selling contact databases.

## 4. Target Users

| Persona | Description | Main need |
|---|---|---|
| **Freelance web developer** (primary) | Works alone, limited sales time | Find a few good prospects each week |
| **Small web agency, 2–10 people** (primary) | Needs a steady pipeline | Prioritize leads (sharing is future scope) |
| **SEO / digital marketing consultant** (secondary) | Sells audits and retainers | Evidence of website problems |
| **Recruiter or reviewer** (project audience) | Tries the demo for a few minutes | Understand the product and see it work in under 2 minutes |

## 5. Core Value

> **Know whom to contact, why, and what to say.**

LeadPilot's difference is the link between audit evidence, business context and outreach. Each claim in a draft should trace back to an audit finding or a page on the prospect's site.

## 6. Product Scope

### In scope (MVP)

- Email/password sign-in with password reset, single-user workspace
- One-step onboarding that records the user's services, target industries and target locations
- Lead search through one licensed data source, plus manual entry and CSV import
- Website audit: broken links, basic SEO, mobile responsiveness, page speed
- AI business summary
- Lead score with reasons
- Email draft generation (user copies and sends it)
- Automatic analysis: when a lead with a website is saved, the audit, research and scoring run in order in the background; the user can re-run them
- Demo mode: a "Try the demo" button opens a shared demo account with seeded sample leads
- Per-user usage quotas that keep the app inside free API limits
- Pipeline: New → Contacted → Replied → Meeting → Won / Lost, with free movement between stages
- Basic dashboard

### Out of scope (MVP)

- Automated or bulk sending
- Inbox sync and reply detection
- Team roles and collaboration
- Billing and subscriptions
- Browser extension and mobile app
- Scraping of login-protected or social network pages

## 7. Key Modules

Priority: **P0** = required for MVP, **P1** = soon after.

### 7.1 Lead Discovery

| Requirement | Priority |
|---|---|
| Search by business name, industry, location or keyword | P0 |
| Add a lead by URL; import CSV | P0 |
| Detect duplicates by normalized domain | P0 |
| Save leads without a website (flagged, not analyzed until a website is added) | P0 |
| Edit, archive and delete leads | P0 |
| Save searches | P1 |

**Done when:** a user can search, select results and save them without creating duplicates.

**Search source (decided):** OpenStreetMap through the Overpass API, with Nominatim to find places by name. It is free and open, but many businesses have no website listed. Those leads are saved and flagged, and manual entry and CSV import remain the main ways to get leads with websites. The `duckduckgo-search` library is not used: it scrapes search results, which may break the source's terms (section 11). OpenStreetMap data needs attribution (ODbL).

### 7.2 Website Audit

| Check | Method | Priority |
|---|---|---|
| Broken internal and external links | Crawler, HTTP status | P0 |
| Title, meta description, headings, alt text, sitemap, robots.txt | HTML parsing | P0 |
| Mobile responsiveness | Playwright mobile viewport, overflow and viewport tag | P0 |
| Page speed and Core Web Vitals | Google PageSpeed Insights API (free API key), with Playwright timings as a fallback | P0 |
| HTTPS and certificate validity | Request inspection | P0 |
| Screenshots (desktop and mobile) | Playwright | P1 |

**Done when:** each finding shows severity, affected URL and time checked. A failed check shows "could not check", never "passed".

Audits start automatically when a lead with a website is saved. The user can re-run them.

**Severity levels** (final thresholds are set in the scoring specification; thresholds for speed follow Google's Core Web Vitals):

| Level | Meaning | Examples |
|---|---|---|
| High | Visible harm to visitors or trust | Site unreachable, no HTTPS or invalid certificate, no mobile viewport, mobile LCP over 4 s |
| Medium | Clear SEO or experience problem | Missing title or meta description, LCP between 2.5 and 4 s, broken internal links |
| Low | Minor best-practice gap | Missing image alt text, no sitemap, broken external links, heading order |
| Info | Neutral observation | robots.txt present, number of pages checked |

### 7.3 AI Business Research

| Requirement | Priority |
|---|---|
| Summarize what the business does, its services and target customers | P0 |
| Link each statement to a source page | P0 |
| Say "not found" instead of guessing | P0 |
| Let the user edit the summary | P1 |
| Let the user mark a summary accurate or not accurate | P1 |

### 7.4 AI Lead Scoring

Score from 0 to 100, calculated by transparent rules. The LLM explains the score but does not set it.

| Factor | Proposed weight |
|---|---|
| Severity of website problems | 40 |
| Fit with the user's services, industry and location | 30 |
| Signs the business is active | 20 |
| Public business contact available | 10 |

Scoring rules (version v1) are in **SCORING-SPEC.md**. In short: higher scores mean a better sales opportunity, and the biggest share (40 points) comes from website problems such as slow speed, missing HTTPS, poor mobile layout and broken links. How each factor is judged:

- **Fit:** the lead's industry and location are compared with the target industries and locations from onboarding. The services the user offers are matched to the findings they could fix (for example, an SEO service matches SEO findings).
- **Activity:** only public, rule-based signals, such as a current copyright year, a recently dated post, a site that responds over HTTPS, or a data source that lists the business as operating.
- **Contact:** a public business email, phone number or contact form found on the business's own website, or supplied by the data source. Personal addresses are never guessed or bought.
- Missing evidence scores zero for that factor and marks the score Incomplete.
- When the user edits their onboarding profile, numeric scores are recalculated in the background. Audits and research are not re-run. Explanations are regenerated when the user next opens the lead.

**Done when:** every score shows its breakdown and top three reasons.

### 7.5 AI Outreach Generator

| Requirement | Priority |
|---|---|
| Draft an email using specific audit findings and business context | P0 |
| User must review before use | P0 |
| Edit the draft in the app; the original and edited versions are both saved | P0 |
| Every draft has a standard opt-out line and placeholders for sender name and business address; copy warns if any are unfilled | P0 |
| Copy or export a draft as plain text (no sending from the app) | P0 |
| Choose tone and language | P1 |
| Generate a short proposal and follow-ups | P1 |

### 7.6 Lead CRM & Pipeline

| Requirement | Priority |
|---|---|
| Pipeline stages with status history | P0 |
| Notes and manual communication log | P0 |
| "Do not contact" flag that blocks draft generation. It is stored by domain and survives archive, delete and re-import | P0 |
| Move a lead to any stage in any order; Won and Lost can be reached from any stage | P0 |
| Follow-up reminders | P1 |

### 7.7 Analytics & Reports

| Requirement | Priority |
|---|---|
| Leads added, contacted, replied, meetings, won, lost | P0 |
| Conversion rate between stages | P0 |
| Breakdown by industry and location | P1 |
| Export audit report (PDF) | P1 |

**Formulas**

| Rate | Formula |
|---|---|
| Overall conversion | Leads currently Won / total leads added × 100 |
| Outreach reply rate | Leads that reached Replied or later / leads that reached Contacted or later × 100 |
| Stage to stage | Leads that reached the next stage / leads that reached the current stage × 100, for Contacted → Replied → Meeting → Won |

Because stages can be skipped and reversed:

- "Reached" is based on status history, so moving back does not remove it.
- Reaching a later stage counts the earlier ones. A lead moved from New straight to Meeting counts as Contacted, Replied and Meeting.
- Lost alone does not count as a reply. A lead that was Replied and then Lost does.
- Won and Lost totals use the current status. A reopened lead is no longer counted as Won or Lost.
- Archived and deleted leads are excluded. Show "No data" when a denominator is zero.

### 7.8 Technical Architecture

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, TypeScript, Tailwind | Dashboard and UI |
| API | Express.js | Auth, leads, CRM, job creation |
| Data | PostgreSQL, Prisma | Users, leads, audits, activity |
| Queue | Redis, BullMQ | Background jobs and retries |
| Analysis service | Python, FastAPI, Playwright | Scraping and audits |
| AI | Groq (Llama) as primary, Google Gemini as fallback, through LangChain.js | Research, explanations, outreach |

BullMQ workers run in Node and call the FastAPI service over a private network. Prisma and the Express API own all database writes. LLM calls run in the Node workers, so the Python service only crawls and audits. 

**Deployment (decided):** frontend on Vercel, database on Neon, backend services on Render's free tier, and Docker Compose for local development and demos. The Express API and the BullMQ worker run in one Render service; the Python service is a second one. Free Render services have 512 MB of RAM and sleep after 15 idle minutes, so Playwright runs one audit at a time with low-memory settings, and the app shows a "waking up" state. Details are in REQUIREMENTS sections 14.5 to 14.8.

**Core entities:** User, UserProfile (services, industries, locations), Lead, StatusHistory, Audit, Finding, ResearchSummary, LeadScore, OutreachDraft, Activity (notes and communication log), Job, SuppressedDomain (Do Not Contact by domain). Tenant-owned records also carry an organization reference to allow future teams (REQUIREMENTS section 7.2).

### 7.9 Onboarding and Automatic Analysis

| Requirement | Priority |
|---|---|
| One-step onboarding after sign-up: services offered, target industries, target locations (at least one each) | P0 |
| Edit the same profile later in Settings | P0 |
| Saving a lead with a website queues audit, then research, then scoring, without user action | P0 |
| "Re-run Analysis" button on the lead page | P0 |
| Limits so a large import cannot run up unlimited audit and AI cost | P0 |

Outreach drafts are never generated automatically.

### 7.10 Demo Mode and Usage Quotas

| Requirement | Priority |
|---|---|
| "Try the demo" on the landing page signs in to a shared demo account with no registration | P0 |
| Demo account is seeded with about 12 fictional sample leads across every pipeline stage, each with a saved audit, research, score and draft | P0 |
| Demo data resets every 24 hours (a reset on the first request after the deadline is enough) | P0 |
| Demo users cannot change the email or password; live analysis is limited to a small shared daily quota | P0 |
| Per-user quotas: 30 analyses per month, 10 per day, 30 draft generations per month | P0 |
| Saving more than 10 leads at once asks for confirmation | P0 |
| Leads beyond the quota or declined at confirmation are saved as "Not analyzed" and can be analyzed later | P0 |
| A global daily budget for LLM and PageSpeed calls; when a provider limit is hit, jobs wait and retry | P0 |
| Repeatable seed script, README with architecture diagram, one-command local setup, CI | P0 |

One analysis means one pass through audit, research and scoring. A re-run counts. Recalculating scores after a profile change does not.

## 8. User Needs

| As a user, I want to... | So that... |
|---|---|
| search for businesses by industry and location | I find relevant prospects quickly |
| see what is wrong with a website | I have a real reason to get in touch |
| understand a business at a glance | I don't have to read the whole site |
| see which leads to contact first | I spend time where it pays off |
| get a personalized draft | I write faster without sounding generic |
| track each conversation | I don't miss follow-ups |
| see what converts | I can improve my targeting |

**Quality needs**

- Search and dashboard pages load in under 2 seconds (p95).
- A single-site audit finishes in under 3 minutes (p95), with visible progress.
- One user can never access another user's data.

## 9. Project Goals

1. **Showcase:** demonstrate full-stack and AI engineering: Next.js, Express, BullMQ, Python/FastAPI with Playwright, and LLM output that is checked against evidence.
2. **Demo-ready:** a reviewer can try the product in under 2 minutes without signing up.
3. **Zero cost:** everything runs on free tiers with no credit card. Quotas protect the limits.
4. **Well documented:** README, architecture diagram, one-command local setup, tests for the risky parts (SSRF, scoring, conversion formulas), and CI.
5. **Honest AI:** every statement links to evidence, scores come from rules, and prompt-injection and SSRF defenses are visible in the code.

## 10. Success Metrics

These are engineering and demo targets measured on test and demo users, not business KPIs.

**North star:** qualified leads contacted per active user per week. "Qualified" means a score of 60 or higher.

| Area | Metric | Initial target |
|---|---|---|
| Activation | New users with 5+ leads fully analyzed in the first week | ≥ 50% |
| Speed | Time from signup to first draft | < 15 minutes |
| Reliability | Audit jobs completed successfully | ≥ 90% |
| AI quality | Summaries rated accurate by users | ≥ 85% |
| Draft usefulness | Drafts used with light or no editing | ≥ 60% |
| Outcome | Reply rate on contacted leads (self-reported) | Measure baseline first |
| Cost | Average AI and compute cost per researched lead | Set after prototype |

## 11. Constraints

**Data and legal**

- Lead sources must be used within their terms. For example, Google Maps Platform restricts scraping and storing Places data. Check the current terms before choosing a source.
- Collect public business information only; avoid personal data that is not needed.
- OpenStreetMap data requires attribution under the ODbL.
- As a portfolio project, LeadPilot follows basic good practice (public data, robots.txt, opt-out line in drafts) without formal compliance programs.
- Outreach must respect the laws of the recipient's country, such as GDPR/PECR and CAN-SPAM.
- Respect robots.txt and rate-limit requests per domain.

**Technical**

- Some sites block automated browsers; the product will not bypass CAPTCHAs.
- Speed results vary between runs.
- Playwright uses significant memory, so concurrency must be capped. On Render's 512 MB free tier only one audit runs at a time.

**Security**

- Block requests to private and internal network addresses (SSRF), including after redirects.
- Treat scraped content as untrusted input to the LLM (prompt injection).
- Cap pages, file size and time per audit.

**Cost and team**

- Limit AI tokens and audits per user (section 7.10).
- One developer and zero budget: every service needs a free tier that needs no credit card.
- Free limits change; all limits live in configuration.

## 12. Assumptions

To be tested while building and demoing:

1. Free-tier APIs are enough for a demo-scale workload.
2. Website problems are a useful signal that a business may buy.
3. OpenStreetMap covers enough US, UK, Canada and Australia businesses; many lack a website, so CSV, manual entry and seeded leads carry the demo.
4. Most target websites can be audited automatically.
5. English is enough for the MVP interface and drafts.
6. Users are willing to update lead status by hand.
7. A 512 MB free server can run one headless-browser audit at a time within the time limits.

**Decided:** global market, defaulting to local service businesses in the US, UK, Canada and Australia; English only; freelancers first.

**Checks before coding** (short tests, not design blockers): the Redis source for BullMQ in the hosted setup, whether Resend can send reset emails to any address without a verified domain, the current Groq and Gemini free limits, and peak memory of one audit on 512 MB. See REQUIREMENTS section 15.

## 13. Future Scope

- Gmail/Outlook sync, reply detection and compliant sending
- Team workspaces and lead assignment
- Scheduled re-audits and change alerts
- Bangla interface and multilingual outreach
- White-label audit reports
- Integrations with HubSpot, Slack and Zapier
- Browser extension
- Scoring that learns from won and lost leads

## 14. Suggested Delivery Plan

| Phase | Deliverable | Estimate (one developer) |
|---|---|---|
| 1 | Auth, onboarding, database, lead entry, CSV import, pipeline | 3 weeks |
| 2 | Queue, scraper, website audit | 3 weeks |
| 3 | AI research, scoring, automatic analysis chain, outreach drafts | 3 weeks |
| 4 | Lead search (OpenStreetMap), dashboard, quotas, demo mode and seed data, README, CI, deployment to Vercel, Render and Neon | 3 weeks |

Estimates assume full-time work and are rough.