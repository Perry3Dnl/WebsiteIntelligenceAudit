# AI report quality checklist

**Applies to:** every anonymous public audit run, before publishing applicable package report cards or delivering entitled public detail (guest delivery or registered dashboard). Future authorized authenticated audits need their own validated evidence and release checklist; see [customer platform](customer-platform.md). Rubric v0.8 / formula v0.2. This is a final self-review, not an additional audit type.

## Instructions to the AI

Use the collected evidence and the draft full report. Check every item below before delivering it. Mark each Pass, Fail, Not applicable or Not assessed (with reason for either exception). Correct failed items and check again. Never invent evidence to complete a checklist. If an applicable check could not be performed, record the limitation and mark coverage partial where appropriate. Do not include this internal checklist in the customer report unless requested.

### 1. Scope and coverage

- [ ] Correct website, scan date, run ID, requested modules, constituent check groups and methodology version are recorded; cached results retain their original scan date.
- [ ] Homepage, visible navigation, available sitemap and relevant public task/decision pages have been checked; discovered but inaccessible, failed or deferred pages are recorded.
- [ ] Every page counted as human-content inspected was opened in an anonymous browser and its final rendered content/preview verified. Search extracts, metadata and access-boundary-only observations are not counted as inspected content; record them separately.
- [ ] Key visitor objectives and relevant page families were tested on desktop and mobile, with requested/final URLs, viewport, locale, consent state and access outcome recorded; document any untested context or inconsistent access. Distinguish preview from full content, and navigation from direct URL access.
- [ ] Counts distinguish discovered, inspected and unresolved page entities, link targets, and tested/eligible units by critical page type. State the actual scope and sampling method; never describe a bounded sample as an exhaustive crawl. Withhold an overall score if major applicable page families/objectives lack meaningful assessment. See [v0.8 access rules](audit-calibration.md#10-v08--anonymous-access-and-evidence-verification).
- [ ] Only publicly accessible evidence and permitted interactions were used for this anonymous baseline; no authenticated access, account changes, form submissions, transactions or access-control bypasses.
- [ ] [AI routing](ai-processing.md) was enforced before inference; eligible anonymous evidence only to approved external models, API testing and private/mixed artifacts local only, no secrets in any model, no external fallback. Check provenance and redaction, including downstream output and logs.

### 2. All requested module check groups

This A01–A13 checklist covers the foundation modules M01–M06. For proposed M07–M17, use the module-specific provisional checklist and validate a separate release/score QA procedure before reporting scores; this checklist alone does not establish release readiness.

For each constituent check group in every selected [module](../modules/README.md), confirm the applicable checks in the linked rubric were performed, not merely that the report contains a heading. Report a score only where evidence is sufficient.

| Type | Final coverage question |
| --- | --- |
| A01 Information Consistency | Have comparable public claims, prices, specifications, offer status and terms been checked in context for contradictions or ambiguity? |
| A02 Information Density | Have important pages been assessed for repetition, unnecessary content and the effort needed to extract useful information? |
| A03 Disclosed Limitations | Have publicly disclosed limitations, exclusions and known issues been recorded, separating neutral disclosures from evidenced communication or journey problems? |
| A04 Navigation & Discoverability | Have important pages, normal navigation, sitemap discovery, link destinations and broken links been checked? |
| A05 User Journey | Have applicable primary tasks (including entry and exit, where relevant) been followed safely to verified boundaries, with clicks, fields and other events counted separately? |
| A06 Content Integrity | Have representative links, placeholders, inconsistent localization, visible errors, and applicable public interactive content been checked after stabilization? |
| A07 Content Freshness | Have visible dates, outdated references and any resolution or supersession evidence been checked without assuming undated content is stale? |
| A08 Information Completeness | Can the visitor answer material decision questions about the offer, conditions, costs, availability and next steps from public information? Are partial or unavailable answers identified? |
| A09 Human Readability | Have understandable language, headings, jargon, structure and language consistency been assessed on representative pages? |
| A10 Human Experience | Has the initial usable view been assessed before deep research, and informed task experience separately, using observable rubric criteria rather than assumed emotions or conversion effects? |
| A11 Accessibility | Have supported checks for keyboard access, accessible names, semantics and measurable contrast been performed and bounded, without claiming full-site compliance? |
| A12 External Verification | Have selected material public claims been compared with relevant independent sources, distinguishing corroborated, discrepant and unverified claims with denominators? |
| A13 AI Friendliness | Have permitted machine access, extraction, structure, question answerability and discovery modes been checked, distinguishing deliberate policies from technical barriers and unknowns? |

### 3. Evidence and findings

- [ ] Every actionable finding has a canonical ID, category tag(s), classification, severity, confidence, public source URL/locator/timestamp, observation, affected scope, impact, recommended fix, verification method and lifecycle status.
- [ ] Each finding matches a rubric criterion; surrounding context and plausible qualifications were checked. Disagreement between public pages is reported as disagreement, not proof of which underlying claim is true.
- [ ] Dynamic failures are verified after a bounded wait or marked unknown. Occurrences and tested denominators are supported, not extrapolated to unchecked pages.
- [ ] One underlying problem requiring one fix has one canonical record, even when it appears across multiple pages or categories; unrelated fixes are not merged.
- [ ] Severity is based on demonstrated impact on a visitor objective, not the number of pages, confidence alone or desired score. Subjective assessments are labeled as such. Known limitations, positive observations, intentional policies and unknowns are separated from actionable defects.

### 4. Scoring and reconciliation

- [ ] Every numeric category score is calculated from its unique eligible canonical findings. Insufficient coverage or no applicable criteria produces null, not 100; meaningful partial scores are explicitly provisional.
- [ ] Overall counts and score use the deduplicated actionable union, not the sum or average of category results. A13 intentional policy-only restrictions may affect its readiness score but are counted separately and excluded from overall actionable deductions.
- [ ] Formula v0.2 is applied exactly: base = max(0, 100 − 25C − 10H − min(50, 5M) − min(20, L)); cap at 49 if any critical, otherwise at 79 if any high. Informational items deduct zero.
- [ ] Severity totals, category counts, overall counts and scores reconcile with the actual contributing IDs; critical status is explicit where applicable. Use deterministic calculation where available; do not adjust findings to fit a score. See [deterministic report validation](audit-calibration.md#86-deterministic-report-validation).

### 5. Report delivery

- [ ] Full Pro report contains the run summary, coverage and limitations, overall and selected category scores/counts, complete finding register with evidence and recommendations, prioritized action plan, and separate disclosed limitations/known issues. Explain overlapping category counts.
- [ ] Applicable Pro detail is present: journey comparisons and event counts by unit, decision-point disclosure and question answerability, human experience assessments, AI-readiness and intentional restrictions, external claim verification denominators, and observed occurrence counts.
- [ ] Free report card contains domain/favicon, status, original scan date, coverage/limitations, methodology, overall score where applicable, severity distribution, category scores/counts, appropriate locks and the purchase offer. It reveals no finding titles, affected URLs, evidence, impact or recommended fixes. Zero-finding categories are not falsely locked.
- [ ] Free and Pro are projections of the same validated run: same scope, scores, actionable counts and original date. No re-scoring on purchase; no protected Pro content sent before entitlement.
- [ ] Package projection matches the four-card [package specification](packages.md): only entitled content is delivered; next-tier preview is safe and accurately labeled, Enterprise has no higher lock, and unrun/unauthorized/unreleased scope is not represented as a result. Verify API, dashboard, exports and email; no private data in public summaries. Comparable authorized views preserve actual run data.
- [ ] Product integrity release gate: every customer-visible finding/count/score, capture date, coverage figure and execution/progress claim derives from the actual run; no fake or sample data in live reports, no unsupported upgrade previews or marketing claims, and no implication of findings for unrun/zero-finding/unauthorized sections. See [confirmed integrity rules](packages.md#product-integrity-release-gate).
- [ ] The output is intelligible to a website owner: clear severity labels, concrete fixes, no unsupported promises or guarantees, no unexplained numbers and no placeholder text.

## Final decision

- **Ready:** checklist passes for the declared scope, with all exceptions explained and the report validated.
- **Ready — partial:** valid report with explicit incomplete coverage, unassessed categories and provisional scores where justified.
- **Not ready:** missing required report content, unsupported claims, invalid counts/scores or same-run package projection mismatches. Correct before publishing; never conceal a failure with a fabricated result.

Persist the validated run and its scope/evidence/scoring metadata. This checklist is for AI self-review and does not replace deterministic score validation or empirical calibration.

See [audit calibration](audit-calibration.md), [report card contract](report-card.md), and [large-site protocol](large-site-audits.md).
