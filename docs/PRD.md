# LeadPilot: Product Requirements Document

**AI Lead Research & Website Intelligence Platform**
Version 0.1 (Draft) · 8 December 2026

---

## 1. Product Overview

LeadPilot is an AI-powered B2B lead research platform for people who sell web services. It finds businesses, audits their websites, researches what they do, ranks them by opportunity, drafts personalized outreach, and tracks each lead until it is won or lost.

**Workflow**

```
Search / Import → Website Scrape & Audit → AI Research → Lead Score
               → Outreach Draft → CRM Pipeline → Analytics
```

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
| **Small web agency, 2–10 people** (primary) | Needs a steady pipeline | Prioritize and share leads |
| **SEO / digital marketing consultant** (secondary) | Sells audits and retainers | Evidence of website problems |

## 5. Core Value

> **Know whom to contact, why, and what to say.**

LeadPilot's difference is the link between audit evidence, business context and outreach. Each claim in a draft should trace back to an audit finding or a page on the prospect's site.

## 6. Product Scope

### In scope (MVP)

- Email/password sign-in, single-user workspace
- Lead search through one licensed data source, plus manual entry and CSV import
- Website audit: broken links, basic SEO, mobile responsiveness, page speed
- AI business summary
- Lead score with reasons
- Email draft generation (user copies and sends it)
- Pipeline: New → Contacted → Replied → Meeting → Won / Lost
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
| Save searches | P1 |

**Done when:** a user can search, select results and save them without creating duplicates.

### 7.2 Website Audit

| Check | Method | Priority |
|---|---|---|
| Broken internal and external links | Crawler, HTTP status | P0 |
| Title, meta description, headings, alt text, sitemap, robots.txt | HTML parsing | P0 |
| Mobile responsiveness | Playwright mobile viewport, overflow and viewport tag | P0 |
| Page speed and Core Web Vitals | Lighthouse or PageSpeed Insights API | P0 |
| HTTPS and certificate validity | Request inspection | P0 |
| Screenshots (desktop and mobile) | Playwright | P1 |

**Done when:** each finding shows severity, affected URL and time checked. A failed check shows "could not check", never "passed".

### 7.3 AI Business Research

| Requirement | Priority |
|---|---|
| Summarize what the business does, its services and target customers | P0 |
| Link each statement to a source page | P0 |
| Say "not found" instead of guessing | P0 |
| Let the user edit the summary | P1 |

### 7.4 AI Lead Scoring

Score from 0 to 100, calculated by transparent rules. The LLM explains the score but does not set it.

| Factor | Proposed weight |
|---|---|
| Severity of website problems | 40 |
| Fit with the user's services, industry and location | 30 |
| Signs the business is active | 20 |
| Public business contact available | 10 |

**Done when:** every score shows its breakdown and top three reasons.

### 7.5 AI Outreach Generator

| Requirement | Priority |
|---|---|
| Draft an email using specific audit findings and business context | P0 |
| User must review before use | P0 |
| Choose tone and language | P1 |
| Generate a short proposal and follow-ups | P1 |

### 7.6 Lead CRM & Pipeline

| Requirement | Priority |
|---|---|
| Pipeline stages with status history | P0 |
| Notes and manual communication log | P0 |
| "Do not contact" flag that blocks draft generation | P0 |
| Follow-up reminders | P1 |

### 7.7 Analytics & Reports

| Requirement | Priority |
|---|---|
| Leads added, contacted, replied, meetings, won, lost | P0 |
| Conversion rate between stages | P0 |
| Breakdown by industry and location | P1 |
| Export audit report (PDF) | P1 |

### 7.8 Technical Architecture

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, TypeScript, Tailwind | Dashboard and UI |
| API | Express.js | Auth, leads, CRM, job creation |
| Data | PostgreSQL, Prisma | Users, leads, audits, activity |
| Queue | Redis, BullMQ | Background jobs and retries |
| Analysis service | Python, FastAPI, Playwright | Scraping and audits |
| AI | LLM, LangChain | Research, explanations, outreach |

BullMQ workers run in Node and call the FastAPI service over a private network. Prisma and the Express API own all database writes.

**Core entities:** User, Lead, Audit, Finding, ResearchSummary, OutreachDraft, Activity, Job.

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

## 9. Business Goals

All figures are proposed targets to confirm after user interviews.

1. **Validate:** 20 active beta users within 3 months of beta launch.
2. **Retain:** 40% of activated users still active in week 4.
3. **Monetize:** test a freemium plan with monthly audit and AI limits; reach 10 paying users within 6 months.
4. **Stay viable:** keep AI and scraping cost below 25% of paid-plan revenue.

## 10. Success Metrics

**North star:** qualified leads contacted per active user per week. "Qualified" means a score of 60 or higher.

| Area | Metric | Initial target |
|---|---|---|
| Activation | New users who audit 5+ leads in the first week | ≥ 50% |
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
- Outreach must respect the laws of the recipient's country, such as GDPR/PECR and CAN-SPAM.
- Respect robots.txt and rate-limit requests per domain.

**Technical**

- Some sites block automated browsers; the product will not bypass CAPTCHAs.
- Speed results vary between runs.
- Playwright uses significant memory, so concurrency must be capped.

**Security**

- Block requests to private and internal network addresses (SSRF), including after redirects.
- Treat scraped content as untrusted input to the LLM (prompt injection).
- Cap pages, file size and time per audit.

**Cost and team**

- Limit AI tokens and audits per user.
- Assumes a very small team and budget.

## 12. Assumptions

To be tested before or during beta:

1. Users will pay to save research time.
2. Website problems are a useful signal that a business may buy.
3. An affordable, permitted lead data source covers the target locations.
4. Most target websites can be audited automatically.
5. English is enough for the MVP interface and drafts.
6. Users are willing to update lead status by hand.

**Open questions**

- Which country and industry come first?
- Which lead data source and LLM provider?
- Freelancers or agencies first?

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
| 1 | Auth, database, lead entry, CSV import, pipeline | 3 weeks |
| 2 | Queue, scraper, website audit | 3 weeks |
| 3 | AI research, scoring, outreach drafts | 3 weeks |
| 4 | Lead search integration, dashboard, hardening, beta | 3 weeks |

Estimates assume full-time work and are rough.