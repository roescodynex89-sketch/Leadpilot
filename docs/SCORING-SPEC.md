# LeadPilot: Scoring Specification

**Document:** SCORING-SPEC.md
**Version:** 1.0 (Locked for final review, rule version `v1`)
**Date:** 9 December 2026
**Based on:** PRD.md v1.0, REQUIREMENTS.md v1.0

A higher score means a better sales opportunity. Scores come only from the rules below. The LLM never sets or changes a number. It only explains the result in plain language.

The four factor weights are approved. The point values inside each factor are the v1 baseline and live in configuration, so they can be tuned without code changes.

## 1. Structure

| Factor | Max points |
|---|---:|
| A. Website problems | 40 |
| B. Fit with the user's profile | 30 |
| C. Business activity | 20 |
| D. Public contact | 10 |
| **Total** | **100** |

Missing evidence earns 0 points for that rule. A score is marked **Incomplete** when audit or research evidence needed for a rule could not be collected (a check that could not run, an unreachable site, failed research). Missing lead details such as industry or location also earn 0 and are listed in the reasons, but do not make the score Incomplete.

## 2. Factor A: Website problems (40)

Taken from audit findings. Each rule is scored once per lead.

| Rule | Points |
|---|---:|
| HTTPS missing or certificate invalid | 10 |
| Mobile: no viewport tag, or horizontal overflow at mobile width | 10 |
| Speed: PageSpeed mobile performance score below 50 (or LCP over 4 s) | 10 |
| Speed: score 50 to 89 (or LCP 2.5 to 4 s) | 5 |
| Broken links: 5 or more | 6 |
| Broken links: 1 to 4 | 3 |
| Basic SEO: missing title, missing meta description, or no H1 (any of these) | 4 |

The speed rules are alternatives, so the maximum is 10 + 10 + 10 + 6 + 4 = 40. If the site is unreachable, Factor A scores 0 and the score is Incomplete.

## 3. Factor B: Fit (30)

Compared with the onboarding profile.

| Rule | Points |
|---|---:|
| Industry: matches a target industry 10; related 5; none 0 | 10 |
| Location: same city 10; same region 6; same country 3; none 0 | 10 |
| Service match: at least one scored finding in Factor A is fixable by a listed service: 10; a service that cannot be mapped but a finding exists: 5; none: 0 | 10 |

Service mapping: services containing "web", "development" or "design" match HTTPS, mobile, speed and broken-link findings. Services containing "SEO" match SEO, speed and mobile findings.

If the lead has no industry or location, research may supply it. A value taken from research is labelled "from research" in the breakdown.

## 4. Factor C: Business activity (20)

Public signals only.

| Signal | Points |
|---|---:|
| Copyright year or a dated post within the last 12 months | 8 |
| Home page loads successfully | 4 |
| Social profile links present (links only, nothing is scraped) | 4 |
| Address or opening hours listed on the site or in OpenStreetMap | 4 |

## 5. Factor D: Public contact (10)

| Signal | Points |
|---|---:|
| Public business email (on the site, in OpenStreetMap, or in the CSV `Email` column) | 6 |
| Public phone number | 2 |
| Contact form | 2 |

Personal addresses are never guessed or bought.

## 6. Bands and reasons

| Score | Label |
|---|---|
| 60 to 100 | Qualified |
| 40 to 59 | Maybe |
| 0 to 39 | Low |

"Qualified" matches the PRD north-star definition.

The **top three reasons** are the three rules that earned the most points, with ties broken by the order in this document. They are chosen by code. The LLM may reword them but cannot change which three are shown or their points.

## 7. Behavior

- Every score stores its rule version, its point-by-point breakdown and whether it is Incomplete.
- When the user changes their profile, only Factor B is recalculated. Audit, research and other factors are reused. Explanations refresh when the lead is next opened.
- A new audit or research run creates a new score and keeps the old one in history.

## 8. Worked example

A business with no HTTPS (10), mobile overflow (10), PageSpeed 45 (10), 6 broken links (6) and a missing meta description (4) scores 40 on Factor A. It is in the user's target industry (10), in the same city (10), and the user offers web development (10), so Factor B is 30. It shows a current copyright year (8), loads (4) and has social links (4) but no address (0), so Factor C is 16. It has an email (6) and a phone number (2), so Factor D is 8. Total: 40 + 30 + 16 + 8 = **94**, Qualified.

## 9. Tests required

Unit tests for each rule, the example above, the Incomplete cases (unreachable site, failed check), the speed alternatives (no double counting), and a check that the four maximums sum to 100.