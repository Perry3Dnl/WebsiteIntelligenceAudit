# Report card and shared audit contract

**Status:** Approved visual direction; scoring and per-type rubrics are draft methodology to be calibrated. Planning only.

![User-approved report card design reference](report-card.webp)

The attached screenshot is a visual reference, not a real scored result. Its example counts and scores must not be used as audit data. The visual reference is retained for the shared layout language for individual modules and full bundles. Four distinct package views use that common design; Business and Enterprise layouts are future design work.

## Free / Pro public baseline

Free displays only domain/favicon, scan status and original date, coverage and limitations, overall score where applicable, total verified findings, severity counts, category scores and counts, locked indicators, and transparent purchase offer. No individual finding content (titles, evidence, affected URLs, descriptions, impact or recommendations). A zero-finding category is not locked as if it contains findings. A13 may also show an aggregate intentional restriction count, separate from actionable findings; paid access details remain locked. Unknown checks are not reported as issues. Pro delivers the complete already-generated findings, evidence, actionable solutions and prioritized action plan by email as a PDF, using the same category/report layout. Guest delivery remains accountless; registered customers can additionally view and download entitled reports in their private dashboard. Private/authenticated reports require separate scope and tenant access and must never appear in a public Free card. Enforce server-side entitlements. No protected content is transmitted before purchase.

## Four progressive report cards (confirmed)

See the [package specification](packages.md) for all four cards' visible sections and next-tier locked previews. Free shows Pro details as locked; Pro previews Business; Business previews Enterprise; Enterprise has no higher tier. Each higher card retains entitled lower-tier sections for the same scope and adds its own presentation. A locked completed report is distinct from an unrun, unavailable or authorization-gated analysis; no fabricated findings or scores. Always enforce the appropriate server-side package projection, report-specific entitlement and tenant isolation, including PDF/export and API responses. The screenshot above is not a finalized design for all four.

## Pricing and unlock (proposed)

- Free: EUR 0, summary-only card.
- One-time full Pro report: EUR 49.95, no recurring charge.
- Annual monitoring: EUR 29.95/month, 12-month initial commitment, EUR 359.40 total for the initial term (tax presentation to be confirmed). Immediate full report unlock or initial scan if no valid report exists; one registered website per subscription; automatic email delivery of a fresh full report and change tracking on the first of each month during the active term. No duplicate report on same-day activation and scheduled delivery.
- Clearly show annual commitment and total next to the subscription price. Do not hide terms or preselect a paid/recurring offer. Cancellation requests are accepted by email and applicable easy online withdrawal/cancellation routes, with durable acknowledgement and effective date confirmation; plan these for guest and registered purchasers under [draft withdrawal policy](../legal/subscription-withdrawal-refunds.md). Offer guest checkout and verified email delivery for both existing paid offers; registered customers may also purchase and manage entitled reports via their account. New package pricing is separate and remains open. Scope, renewal, tax, timezone and operational details remain open. See [commercial model](../README.md#proposed-pricing-model).

## Registered and authenticated reporting (future)

The [customer platform specification](customer-platform.md) extends delivery and history, but this public report-card contract and rubric remain the baseline for anonymous public audits only. Authenticated reports must identify the authorized scope, test profile (non-secret label), access outcome, limitations and separate coverage. Do not expose credentials, session tokens or unnecessary private data. Do not merge private findings into public cached summaries or imply public-score comparability until an authenticated rubric is validated.

## Shared format

Before delivery, complete the [AI report quality checklist](ai-report-checklist.md) for all requested types and both report views.

One run record: run ID, target, requested modules and constituent check groups, scope, timestamp, status, cache age, coverage, methodology version, category results and deduplicated finding register. Category result: audit ID, applicability, coverage, score or null, counts by severity, finding references. Finding: stable ID, category IDs, classification (defect / limitation / improvement), title, severity, confidence, evidence with URL/locator/timestamp, observation, affected scope, impact, recommendation, verification method, and lifecycle status. Separate subjective assessments from verified factual defects. Deduplicate across categories for the overall count; a single verified finding can affect more than one category but deduct only once within each category. Category counts can overlap; explain this explicitly.

## Scoring formula v0.2 / public-evidence rubric v0.8 (draft)

The shared formula, per-type severity anchors, evidence requirements and calibration fixtures are defined in [Audit calibration](audit-calibration.md). Apply the same severity-weighted, capped formula to each category and the deduplicated overall union; do not average category scores. Free and Pro show exactly the same scores for the same run. Scope, missing evidence and methodology version must be visible. A13 policy-only access restrictions may affect the category readiness score, but are separately counted and excluded from overall actionable deductions; display a concise aggregate policy note and do not imply a website defect. Verified qualitative rubric assessments are identified as assessments, not objective defects. Score substantiated public-information discrepancies, bounded gaps, observed public behavior and structured qualitative assessments, even when underlying truth/causes are unknown. Intentional disclosed restrictions alone are informational; documented journey friction can be independently scored without alleging product failure. Separate observed evidence, assessed impact and unknown underlying facts. Do not score unverified hypotheses. The rubric passes mathematical fixture tests but is not yet validated across websites, models and reviewers.

Coverage must show distinct discovered page entities, browser-inspected content entities (visible or preview), access-boundary-only observations, search/metadata-only entities, unresolved/blocked/failed/deferred entities, and tested versus eligible units by critical page type. Disclose desktop/mobile scope and differing access outcomes. Search-only evidence is not human-visible content coverage. Withhold the overall score where major public objectives or page families lack meaningful assessment. See [v0.8 access rules](audit-calibration.md#10-v08--anonymous-access-and-evidence-verification). Link-target counts (including pagination and non-page actions) are separate. A bounded sample cannot be called a completed full crawl. Scores on partial reports are clearly provisional. Pro adds observed occurrence counts, checked denominators, and scope limitations; never extrapolate a template defect to untested pages. See [large-site protocol](large-site-audits.md).

Before either Free or Pro presentation, enforce [deterministic report validation](audit-calibration.md#86-deterministic-report-validation): derive every severity count and score from contributing canonical IDs plus assessed coverage flags, reject discrepancies, and persist the validated immutable run. Display partial/unknown categories as such; distinguish a scan job completing from complete crawl coverage. Pro adds question answerability, decision-point disclosure, journey event counts by unit and external claim verification denominators. No individual evidence is revealed in Free.

## Module catalog and check-group mapping

Customer-facing reports use the [seventeen-module catalog](../modules/README.md). A01–A13 remain constituent check groups for M01–M06; M07–M17 have provisional module-specific check IDs and must remain unscored until their own methodology is validated. Do not combine expansion results into an existing public-baseline overall score. Preserve each group's individual result, evidence and counts. Module scores and presentation are proposed until validated; use the deduplicated union of applicable findings (not an average), with A13 readiness-only restrictions excluded from overall actionable deductions. The existing approved screenshot and baseline category scores are not changed by this planning reorganization.

## Visual rules

Dark neutral card, prominent overall score ring, scan coverage and finding count beside it, severity distribution, individual category rows with score bars and finding counts, locked indicators, one purchase action. Provide accessible light/dark contrast, numerical labels independent of color, and responsive layouts. The screenshot is a cropped design reference; the remaining layout follows this contract. No implementation or payment flow is included in this planning change.
