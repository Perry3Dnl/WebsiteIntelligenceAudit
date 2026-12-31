# Report card and shared audit contract

**Status:** Approved visual direction; scoring and per-type rubrics are draft methodology to be calibrated. Planning only.

![User-approved report card design reference](report-card.webp)

The attached screenshot is a visual reference, not a real scored result. Its example counts and scores must not be used as audit data. The same layout is used for individual audit types and a full bundle.

## Free / Pro

Free displays only domain/favicon, scan status and original date, coverage and limitations, overall score where applicable, total verified findings, severity counts, category scores and counts, locked indicators, and transparent purchase offer. No individual finding content (titles, evidence, affected URLs, descriptions, impact or recommendations). A zero-finding category is not locked as if it contains findings. Unknown checks are not reported as issues. Pro unlocks already-generated detailed findings inside expandable categories, evidence, actionable solutions, prioritized action plan and downloadable report. Enforce server-side entitlements. No protected content is transmitted before purchase.

## Shared format

One run record: run ID, target, requested audit types, scope, timestamp, status, cache age, coverage, methodology version, category results and deduplicated finding register. Category result: audit ID, applicability, coverage, score or null, counts by severity, finding references. Finding: stable ID, category IDs, classification (defect / limitation / improvement), title, severity, confidence, evidence with URL/locator/timestamp, observation, affected scope, impact, recommendation, verification method, and lifecycle status. Separate subjective assessments from verified factual defects. Deduplicate across categories for the overall count; a single verified finding can affect more than one category but deduct only once within each category. Category counts can overlap; explain this explicitly.

## Scoring v0.1 (proposed)

Each adequately assessed audit category starts at 100. Deduct 25 critical, 10 high, 5 medium, 1 low, 0 informational, for unique verified scored findings; clamp at zero. Criteria must be specific to the audit type and visitor objective: critical prevents a primary applicable objective; high significantly affects functionality or understanding; medium introduces meaningful confusion or friction; low is minor. Do not deduct for unverified hypotheses or intentional disclosed restrictions alone. Human Experience uses explicit observable rubric criteria and reports subjective assessments separately. Scores are not compliance certifications. A complete selected bundle may show the rounded equal-weight mean of its eligible category scores, with scope shown; do not imply unassessed categories passed. Partial categories are labelled partial, and insufficient evidence yields null / Not assessed. Before production, calibrate against reference sites, repeated runs and different models, including sensitivity to site size and overlapping findings.

## Catalog

A01 Information Consistency; A02 Information Density; A03 Disclosed Limitations; A04 Navigation & Discoverability; A05 User Journey; A06 Content Integrity; A07 Content Freshness; A08 Information Completeness; A09 Human Readability; A10 Human Experience; A11 Accessibility; A12 External Verification.

## Visual rules

Dark neutral card, prominent overall score ring, scan coverage and finding count beside it, severity distribution, individual category rows with score bars and finding counts, locked indicators, one purchase action. Provide accessible light/dark contrast, numerical labels independent of color, and responsive layouts. The screenshot is a cropped design reference; the remaining layout follows this contract. No implementation or payment flow is included in this planning change.
