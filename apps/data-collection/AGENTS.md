# LeadPilot Data Collection — Agent Instructions

Read [AGENTS.md](../../AGENTS.md) first. Then read this file, [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md) sections 6 and 13, and [docs/REQUIREMENTS.md](../../docs/REQUIREMENTS.md) sections 6.3, 14.6, and 14.7.

This file is the agent guide for the Python research service. The approved code location is `apps/research-service` (ARCHITECTURE section 4). This guide lives at `apps/data-collection/AGENTS.md` because that path was requested for the Python agent. **OPEN DECISION (OD-30):** do not create a second service under `apps/data-collection`, and do not move the service until the owner approves a rename. Implement Python in `apps/research-service`.

`PYTHON-API.md` is not in the repository. Do not invent a permanent public contract in several files. Behaviors below are approved. Paths and extra JSON fields are not.

---

## 1. Service Overview

The Python service crawls public websites, runs the approved audit checks, and returns structured content for the Node worker to research and score.

It is a private FastAPI service. Express and the BullMQ worker call it with a shared secret. The browser never calls it.

It does not decide quotas, pipeline state, lead scores, or email copy. It does not write PostgreSQL.

Approved callers and callees:

- In: Node worker, HTTPS, shared-secret header.
- Out: public websites that pass SSRF checks, robots.txt, and the audit limits.
- Out: Google PageSpeed Insights for the speed check.

## 2. Approved Python Stack

- Python 3
- FastAPI
- Pydantic for every request and response model
- Playwright, using Chromium's headless shell, only for the cases in section 4
- An HTTP client for HTML fetch and PageSpeed

Do not add LangChain, Groq, Gemini, Prisma, an ORM, BullMQ, or a Node runtime to this service. Do not add Scrapy or a second browser engine.

The exact Python version and package installer are not locked (OD-31). Pin whatever you use in the service's dependency file once the owner accepts the bootstrap, and do not change it casually.

## 3. FastAPI Structure

Keep HTTP adapters separate from crawl logic:

```text
apps/research-service/
  app/api/            Routes and auth dependency
  app/schemas/        Pydantic models
  app/crawl/          Fetch, robots, limits
  app/audit/          Check implementations
  app/extract/        Bounded text extraction
  app/browser/        Playwright lifecycle
  app/security/       URL and DNS checks
```

Until OD-12 is closed, expose only what ARCHITECTURE and REQUIREMENTS already require:

- A health response the Node worker can poll while a Render instance wakes. The path string is part of OD-12. Put it in one constant.
- One audit-and-extract operation that accepts a public URL plus the limit configuration and returns checks, findings, and bounded page content.

Do not add endpoints for scoring, summaries, drafts, lead CRUD, or screenshots. Screenshots are P1.

Authenticate every non-health route by comparing the shared secret in constant time. Reject a missing or wrong secret. The health route must not leak configuration. The process should hold no secret other than that shared secret (REQUIREMENTS section 14.7).

Run the service as a non-root user.

## 4. Playwright Browser Automation

Playwright is not the default fetcher.

- Fetch with the HTTP client and parse HTML for links and SEO checks.
- Use Playwright for the mobile viewport and overflow check, and for pages that do not show their content without JavaScript.
- Do not run Lighthouse in this service. Speed comes from PageSpeed Insights (REQUIREMENTS section 14.7).
- **OPEN DECISION (OD-23).** PRD section 7.2 mentions Playwright timings as a PageSpeed fallback. USER-FLOWS and REQUIREMENTS section 14.7 say to report Could not check and not to run Lighthouse. Until the owner chooses, return could-not-check for speed when PageSpeed is unavailable. Do not add a timing-based score.

Memory rules for the 512 MB Render service:

- One browser per process. Reuse it.
- A new browser context per audit. Close pages and contexts when the audit ends.
- One page at a time.
- Block images, media, and fonts while crawling.
- Small viewport and device scale factor 1.
- Launch flags named in REQUIREMENTS section 14.7: `--disable-dev-shm-usage`, `--disable-gpu`, `--disable-extensions`, `--disable-background-networking`, `--disable-default-apps`, `--disable-sync`, `--no-first-run`, `--mute-audio`, `--js-flags=--max-old-space-size=256`.
- `--single-process` is not used. It crashes often.
- `--no-sandbox` is expected in containers, together with the non-root user.
- Restart the browser after every 5 audits, or sooner if memory is high.
- If memory is near the limit, return a busy result so Node retries. Do not start a second audit.
- `AUDIT_CONCURRENCY` is 1 on Render and 2 locally. Enforce it in this process, not only in Node.

Before deployment, measure peak memory on sample sites. The target is under about 400 MB. That measurement is a hosting check, not a reason to raise the page limit on your own.

## 5. Website Crawling

Limits, all configurable:

| Limit | Initial value |
|---|---|
| Pages | 10 |
| Depth | 2 |
| Per-page timeout | 15 seconds |
| Total audit | 3 minutes |
| Response size | 2 MB per page |
| Redirects | 5 |
| Concurrent audits | 1 on Render, 2 locally |

Also:

- Respect robots.txt. If robots disallows a page, skip it and report could not check with that reason. Do not disguise the user agent to evade a disallow.
- Rate-limit requests per domain. The exact delay is configuration. Do not hammer a host to meet the 3-minute budget.
- Stay on the audited site for the page budget. External links are checked as link targets, not crawled as extra site pages, except for the status request needed to mark them broken.
- Stop at the page or time limit and say how many pages were checked. A partial result is valid.
- Do not follow a redirect that fails SSRF checks.
- Do not bypass CAPTCHA, login walls, or paywalls. Report could not check.
- JavaScript-only home pages may use one Playwright render before extraction, still inside the time and memory limits.
- Do not crawl social networks or any host that is not the lead's site, beyond a single status check of an external link.

## 6. Website Auditing

Implement only these P0 checks:

| Check | Method |
|---|---|
| Broken internal links | Crawl and HTTP status |
| Broken external links | HTTP status |
| Title, meta description, headings, image alt text | HTML parse |
| Sitemap and robots.txt | Fetch those URLs if allowed |
| Mobile viewport and horizontal overflow | Playwright mobile viewport |
| Page speed | PageSpeed Insights API |
| HTTPS and certificate validity | Request and certificate inspection |

Severity labels used by the product are `high`, `medium`, `low`, and `info`. Examples are in PRD section 7.2. The numeric score is not computed here. Return the evidence Node's scoring function needs: whether HTTPS failed, whether the viewport or overflow failed, the PageSpeed mobile score and LCP when present, broken-link counts, and whether title, meta description, or H1 is missing. Also return the per-finding fields REQUIREMENTS FR-03 requires:

- Title
- Description
- Severity
- Affected URL
- Detection method or category
- Time checked
- An explicit outcome so a failed check cannot be read as a pass

Outcomes must distinguish passed, findings present, could not check, and failed. The exact enum mapping to the database is OD-13. Use those four meanings and do not collapse could-not-check into passed or into an empty list.

A check that times out is could not check or failed, never passed.

Info-level observations, such as robots.txt present or the number of pages checked, are allowed. Do not add extra audits (accessibility suites, technology fingerprinting, spelling) that the PRD does not list.

## 7. Content Extraction

Return bounded content the Node worker needs for research and for activity and contact signals:

- Final page URL after approved redirects
- Title
- A bounded text excerpt of visible content
- Whether the home page loaded
- Public signals that the spec allows: copyright year or a dated post if present in the captured HTML, social profile links (the link only), address or opening hours text, public business email, public phone, and whether a contact form is present

Do not:

- Summarize the business in prose that pretends to be the research feature
- Classify industry or invent target customers
- Call an LLM
- Download social profiles
- Keep full HTML in the response by default

Excerpt length and how long Node may store page text are **OPEN DECISION** (OD-14). Keep excerpts short enough for the 512 MB process and for prompt limits. Put the maximum in configuration. Do not write captured pages to the application database from this service.

## 8. Python API Contract

There is no approved field list. OD-12 blocks a stable contract.

Until the owner approves one:

- Define Pydantic models in `app/schemas` and use them as the only response.
- Include the audit outcomes and the extraction fields in sections 6 and 7. Do not add unused fields "for later."
- Use explicit nulls or explicit could-not-check objects. An omitted check is not a pass.
- Return a busy signal for memory pressure, distinct from a failed audit.
- Return a machine-readable timeout when the 3-minute budget ends, with any findings collected before the stop.
- Document the models in the service module docstring or schema, not in a new repository markdown file.
- Tell the backend agent the schema is provisional and must stay in one module shared by the client and the tests.

Node validates this payload again before Prisma writes it. A field this service adds is not persisted unless DATABASE.md has a place for it and the backend accepts it.

## 9. Node.js Integration

- The Node worker is the only client.
- Trust nothing in the request except after validation: the URL must pass SSRF checks in this service even if Node claims it already checked.
- Do not call back into Express to save results.
- Do not read `DATABASE_URL` or a Prisma schema. The environment example for this service must not include the application database URL.
- Include a correlation id from the request in logs so Node can match a job. Do not require tenant data beyond what the worker must send to perform the crawl. Prefer not to receive user emails or passwords at all. A job id is enough.
- Shared secret header name is configuration. Compare in constant time.
- Render private networking is unverified (OD-2). Support HTTPS and the shared secret. Do not refuse to run if a private network is absent.

## 10. SSRF and Security

For the initial URL, every redirect, every sitemap or robots fetch, every link status check, and the PageSpeed target:

- Allow only `http` and `https`.
- Reject localhost, `.local`, link-local names, and URLs with embedded credentials.
- Resolve DNS immediately before connecting. Reject private, loopback, link-local, multicast, reserved, and internal addresses, including IPv6 unique-local and IPv4-mapped forms.
- Pin the connection to a validated address when the HTTP client allows it, so a rebinding response cannot switch to a private address.
- Re-check each redirect, up to 5.
- Apply the same rules to URLs discovered in HTML. A page must not make this service call `http://169.254.169.254/` or any other internal address.
- PageSpeed requests go to Google's API host, not to a host taken from page content. The audited URL is a parameter of that API call only after it passes the same SSRF checks.
- Error responses to Node use safe reasons: unsafe URL, timeout, robots, busy, could not check. Do not include resolved private IPs.
- Do not disable certificate checks, except that an invalid certificate on the audited site is a finding, not a reason to retry insecurely against some other host.

## 11. Resource and Concurrency Limits

- One audit at a time on the hosted configuration. Two only when `AUDIT_CONCURRENCY=2`.
- One browser, one page, contexts closed per audit.
- Reject or busy-out work that would start a second hosted audit.
- Cap in-memory HTML at 2 MB per page. Drop the body after parse.
- Do not write crawl output to a public disk path. Temporary browser data is deleted with the context.
- The service must stay inside 512 MB. If that fails the memory check, lower the configured page count only with the owner's approval (REQUIREMENTS section 15).

## 12. Timeout and Retry Rules

- 15 seconds per page. On timeout, record that page or check as could not check and continue if the total budget remains.
- 3 minutes for the audit. Stop, return partial findings, and mark the audit partial or failed as the results justify. If nothing usable was collected, the status is failed.
- Do not retry a failed page forever. A single retry of a transport error is acceptable inside the same budgets. More than that belongs to the Node job retry, not to a loop here.
- PageSpeed quota or provider failure: could not check for the speed check, unless the response is the busy/wait signal Node needs for a global budget. Distinguishing provider rate limit from a dead site must be explicit so Node can wait and retry the job instead of storing a false pass. Do not loop on PageSpeed inside one audit until the budget is exhausted.
- This service does not implement BullMQ retries.

## 13. Error Handling

Return structured errors for:

- Missing or invalid shared secret (HTTP 401 or 403; pick one in the provisional schema and keep it)
- Unsafe URL (do not fetch)
- Robots disallow (could not check)
- Timeout (partial or failed, with reason timeout)
- Memory busy (retryable)
- Target blocked the crawler or showed a CAPTCHA (could not check, no bypass)

Do not raise raw tracebacks as the response body. Log the traceback on the server without the page body or the secret.

A partial audit must include the checks that succeeded. Do not discard them because a later check failed.

## 14. Logging

Log audit correlation id, final status, page count, duration, and a safe error code.

Do not log the shared secret, PageSpeed API key, full HTML, or resolved internal addresses.

## 15. Testing

- Fixture HTML for title, meta, headings, alt text, broken links, and robots.
- SSRF unit tests: localhost, private IPv4, link-local, redirect to a private address, DNS-rebinding style double resolve if the test double can simulate it.
- A failed check fixture must not come back as passed.
- Timeout fixture ends as failed or could not check, not as an empty pass.
- Playwright test, if run in CI, uses one local page and closes its context. Skip live PageSpeed in CI. Use a stub.
- Authentication test: wrong secret is rejected.
- No test opens the application database.

## 16. Forbidden Actions

- Do not read or write the application PostgreSQL database.
- Do not import Prisma or ship database credentials.
- Do not call Groq, Gemini, LangChain, or any other LLM.
- Do not compute the 0–100 lead score or the top three reasons.
- Do not generate outreach text.
- Do not call OpenStreetMap or Resend.
- Do not add endpoints that are not the health check and the audit-and-extract operation, until OD-12 is approved.
- Do not add response fields that no approved check needs.
- Do not raise crawl limits past the configured caps.
- Do not bypass robots.txt, CAPTCHA, or logins.
- Do not run Lighthouse or take MVP screenshots.
- Do not launch more than one browser or one in-audit page.
- Do not use `--single-process`.
- Do not follow redirects onto private networks.
- Do not store secrets other than the shared secret in the service environment.
- Do not create `apps/data-collection` application code beside `apps/research-service`.

## 17. Definition of Done

- The service returns Pydantic-validated audit and extraction results for a fixture site.
- Every P0 check is represented, and a broken check is not a pass.
- Limits, timeouts, robots, and SSRF checks are enforced and tested.
- Playwright runs only for mobile layout and JavaScript-required content, under the memory rules.
- PageSpeed failure is could-not-check or a retryable provider signal, not a pass, and not an unapproved timing score.
- The process has no application database client.
- The provisional schema lives in one module and is described as blocked on OD-12.
- Busy, partial, failed, and timeout results are distinct.
- Contexts and pages are closed, including on exceptions.
- No LLM, scoring, CRM, or email code was added.
