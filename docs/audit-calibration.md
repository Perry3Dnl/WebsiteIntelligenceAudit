# Audit calibration v0.2 — draft

**Status:** First calibration pass, planning only. Formula behavior tested on synthetic fixtures and the provisional Exonoms count distribution; not yet empirically calibrated across a representative corpus of websites or reviewers.

## 1. Common unit of scoring

Score unique actionable findings, not raw failed checks, pages or AI objections. A shared faulty template on 100 URLs is one finding with 100 affected occurrences; separate problems requiring separate fixes remain separate. Use a stable fingerprint consisting of the check family, underlying issue, affected entity/scope and evidence relationship; avoid merging unrelated problems merely because their wording matches. Record occurrence count and material reach separately. A finding may belong to multiple audit types. For a category count it once in that category; for the overall score use one canonical severity per finding, resolving conflicts by the highest substantiated severity, not the loudest model. Exclude unknown checks, unverifiable hypotheses, positive observations and neutral disclosed limitations from actionable counts and deductions. A validated improvement can be scored if the evidence supports an explicit rubric criterion. Preserve known limitations in a separate informational register.

## 2. Formula and presentation

Let C, H, M, L be unique scored critical, high, medium and low findings in the selected assessed scope.

- Base score = max(0, 100 − 25C − 10H − min(50, 5M) − min(20, L)).
- If any critical finding exists, cap the score at 49. Otherwise, if any high finding exists, cap it at 79.
- Informational findings deduct zero.
- For each audit type, apply the formula to that type’s eligible findings. For the overall score apply exactly the same formula to the **union** of eligible findings across selected audit types, not the arithmetic mean of the category scores.
- The low-severity cap ensures many minor cosmetic defects alone cannot drive a score to zero; medium cap limits volume-driven penalties. Caps never hide actual counts or occurrences. High and critical findings retain full cumulative deductions. Thresholds are hypotheses to validate.
- Proposed score bands: 90–100 strong within assessed scope; 80–89 improvements; 50–79 significant issues; 0–49 serious issues. A critical finding must also trigger an explicit critical status; never rely only on a score or color.
- Display a provisional score only when meaningful assessed scope exists. Mark incomplete coverage explicitly (partial), identify the number of assessed/selected types, and do not compare scores across materially different scopes. If insufficient evidence or no applicable criteria, use null / Not assessed / Not applicable, not 100. A score of 100 means no eligible deductions in that assessed scope, not that a website is perfect.
- Select primary visitor objectives and intended audience before assigning severity. Critical requires observed prevention of a primary applicable objective with no reasonable alternate route; high means material obstruction or consequential misleading information; medium meaningful confusion or friction with a usable alternative; low minor localized improvement.
- For subjective A10 judgments, store evidence and rubric outcome, label assessment rather than factual defect, and score only observable criterion violations. Do not assert actual visitor emotions or conversion impact from screenshots. Uncertain assessments require review and no deduction.
- Keep methodology version and original evidence; do not silently replace original report scores when the rubric changes.

## 3. Calibration anchors for each type

These examples are threshold anchors, not automatic universal rules. Explain the visitor objective and actual impact for the assigned severity. “No critical example applicable” is valid. Each category must have a stated sampling plan and evidence coverage; a narrow sample is marked partial. Minimum evidence below is necessary but does not by itself establish complete coverage.

| ID / audit | Critical (25; cap 49) | High (10; cap 79) | Medium (5) | Low (1) |
| --- | --- | --- | --- | --- |
| A01 Information Consistency | Conflicting required instructions demonstrably make a primary task impossible | Two authoritative in-scope pages give incompatible material terms for the same product | Different public figures, feature or support descriptions create material ambiguity for a decision, even if both could be true | Inconsistent names or minor unreconciled public figures for the same feature/metric |
| A02 Information Density | Essential task instructions are inaccessible in practice because required information is obscured by irrelevant content; no alternative | Critical decision information is buried in substantial unrelated content | Repeated passages or vague claims measurably hinder finding useful information | Redundant sentence or repeated generic statement that adds no information |
| A03 Disclosed Limitations | Disclosed limitation is confirmed to prevent the primary stated visitor objective, without an alternate path | Material known limitation is hidden or contradictory in decision-critical content | Limitation disclosed without necessary affected scope, impact or workaround when reasonably available | Minor unclear limitation status or terminology |
| A04 Navigation & Discoverability | No reachable path to a primary applicable destination | Required destination reachable only through misleading or unexpectedly indirect routes | Extra hops, weak link labels or buried secondary information cause avoidable search | Minor redundant navigation option or inconsistent label |
| A05 User Journey | Primary task cannot be completed through any available intended route | Material barrier, required unexpected channel switch or task-blocking step with a viable alternative | Avoidable extra steps or unclear prerequisites in a usable journey | Minor unnecessary interaction or unclear optional step |
| A06 Content Integrity | Primary service destination or required resource is unavailable, no substitute | Confirmed broken key download, form endpoint or decision-critical link | Confirmed broken secondary documentation link, asset or anchor with usable alternative | Localized metadata omission or nonessential broken asset |
| A07 Content Freshness | Stale instructions demonstrably preclude primary task completion | Superseded material product terms, price or instructions still presented as current | Outdated noncritical version, availability or status statement | Minor outdated date reference with meaning otherwise intact |
| A08 Information Completeness | Essential requirement absent and prevents the primary task | Missing material decision information such as obligatory cost or prerequisite | Missing useful setup, availability or support detail needed to understand next steps | Missing nonessential clarification or example |
| A09 Human Readability | Primary task instructions cannot reasonably be understood by stated audience and no alternative exists | Ambiguous key instructions or terminology materially jeopardizes task completion | Dense or unclear explanation of meaningful functionality, with a usable alternative | Localized grammar, sentence complexity or unexplained minor term |
| A10 Human Experience | Only where an observable experience defect actually prevents the primary objective; generally use A04/A05 as the canonical finding too | Objective-changing presentation problem, e.g. critical action visually indistinguishable from non-actions | Observable weak hierarchy, conflicting CTA or first-impression ambiguity about product status | Local visual inconsistency or minor tone/presentation issue |
| A11 Accessibility | Tested primary task impossible via a necessary access mode, no accessible alternative | Essential control has no usable accessible name or keyboard operation; alternate path exists | Confirmed localized contrast, focus or structural barrier affecting secondary content | Minor semantic/heading issue with limited demonstrated impact |
| A12 External Verification | Verified contradiction with authoritative external record makes primary task impossible | Authoritative source contradicts a material in-scope claim affecting a decision | Official inventory, version or availability mismatch creating meaningful confusion | Low-impact name, date or minor detail mismatch |

### A01: consistency is not truth verification

The audit scores what the public website communicates, not the unknown underlying product state. Classify A01 findings as either (a) verified contradiction: comparable claims cannot both be true, or (b) verified public-message discrepancy: different figures or descriptions are actually published, but lack enough stated scope/date/definition to reconcile them for the visitor. The latter is a valid scored finding even where the claims are logically compatible. Do not imply that either figure is false, infer a true count, or label it an actual capability failure. Verify the wording and relevance, not the vendor's internal records. A01 needs no external source to establish a public-message discrepancy. A12 independently evaluates factual verification if suitable authoritative evidence exists.

Example: pages advertise 180+ and 200+ integrations without a clear explanation of scope or update date. They can both be valid lower bounds, but the inconsistent precision leaves the public inventory unclear; score as a medium information-consistency finding when this matters to a customer's compatibility decision (−5), or low when the discrepancy has minor impact (−1). If clearly labelled different categories, versions or dates explain the difference, do not deduct. Group the comparison into one finding rather than penalizing each page or claim pair.

Never score an intentional documented product boundary as a defect merely because it exists; A03 primarily evaluates disclosure quality. A12 requires a real comparison with a relevant authoritative source and compatible scope/date. A01 applies to cross-page internal claims; an external-only comparison is A12, with overlapping category tags only when justified.

## 4. Measurement and evidence plan

| Audit | Required measures / evidence | Guardrail |
| --- | --- | --- |
| A01 | Claim/value/unit/entity/date extraction; conflicting source pairs, scope, exact qualifiers; tested comparison count | Different explicitly labelled editions, scopes or dates may coexist; compatible lower bounds can still be an unreconciled public-message inconsistency |
| A02 | Eligible content words classified as useful information, new insight, redundant, filler or functional; information-gain percentage = useful information + insight words / total eligible words × 100; representative passages | Exclude shared navigation/template boilerplate from body denominator; show both page-purpose and site-level counts; no fixed word-density penalty until calibrated; intentional cross-page summaries can help |
| A03 | Disclosed limitation count by active/historical/unknown/intentional; affected feature/version, impact, workaround and status | Unknown resolution is not an active bug; informational register is separate from actionable findings |
| A04 | Link graph, shortest path, click/interaction counts, label relevance and destination reachability from defined entries | Orphan detection needs a separate inventory; click depth is not a universal severity threshold |
| A05 | Expected journey map, observed steps, required inputs, manual/channel changes, alternate paths, unknown gated stages | No transaction or account changes without authorization; gated unknown is not a failed journey |
| A06 | URL, response code, observed redirect chain, anchor/asset evidence; checked vs discovered counts; group underlying errors | 403, rate limits, timeouts and inaccessible tooling do not alone prove broken links; confirmed 404 is evidence |
| A07 | As-of date, claimed status, dated source and superseding evidence | Lack of publication date is unknown, not stale |
| A08 | Predefined audience/objective question checklist, observed answers, gaps, pages searched | Say not found in scope, not globally absent; avoid applying e-commerce questions to a noncommercial portfolio |
| A09 | Representative prose, language, audience, ambiguity and comprehension examples; sentence/paragraph length and optional language-specific reading metric | Technical language is appropriate for technical audiences; metrics support but do not determine findings |
| A10 | Desktop/mobile screenshots where available, first-viewport purpose and status clarity, CTA hierarchy, coherent visual/linguistic tone, visible trust cues, cognitive load | No claim about actual feelings, trustworthiness of a company, or conversion loss; no cosmetic preference treated as fact; mark untested viewport partial |
| A11 | Automated accessibility results, semantic tree, accessible names, keyboard/focus/contrast checks where tested; tested templates and modes | Empty decorative alt can be correct; automated pass is not WCAG conformance |
| A12 | Claim, authoritative comparison source, capture date, matched entity/version, comparison result | No external source means Not assessed; unavailable retrieval is not evidence that the site is false |

## 5. Formula calibration fixtures

The following actual formula checks were evaluated on in-memory example records. They test mathematical behavior, not independent site re-audits or model agreement.

| Case | Expected | Observed |
| --- | ---: | ---: |
| Clean bounded scope | 100 | 100 |
| One critical | 49 | 49 |
| One high | 79 | 79 |
| Exonoms provisional distribution | 80 | 80 |
| Same issue across two categories | 95 | 95 |
| 100 occurrences same shared template | 95 | 95 |
| 100 independent low issues | 80 | 80 |
| 100 independent medium issues | 50 | 50 |
| Unverified and disclosed intentional limits | 100 | 100 |
| Clamp at zero | 0 | 0 |
| Conflicting duplicate severity uses highest eligible classification | 79 | 79 |
| Perry3D illustrative distribution is not an audit baseline | 67 | 67 |

Exonoms prior provisional scan: 8 actionable findings, 3 medium and 5 low. v0.1 category averaging gave 98; v0.2 union scoring gives 80 from the same provisional distribution. Coverage was 17 HTML pages plus 2 additional resources; external verification was not assessed. This is a recalculation, not a rescan or a fresh validation of individual findings. A05/A08 overlapping findings must be counted only once globally. Perry3D report mockup contained illustrative scores and counts, not a calibrated baseline; the externally verified package inventory mismatch and unfinished gallery are candidate reference observations to revalidate from dated sources. The mockup distribution (1 high, 3 medium, 8 low) would produce 67 under v0.2, but is not a real Perry3D score.

## 6. Next empirical calibration gate

1. Build a dated reference corpus: at least five different site types (portfolio, SaaS, ecommerce, documentation, service provider) with deliberately selected scope and visitor objectives. Add controlled synthetic fixtures with exact defects and clean controls.
2. Independently label atomic findings and severity using a human-reviewed evidence register. Include intentionally disclosed limitations, audience-appropriate jargon, false contradiction pairs, repeated templates, multilingual pages and unavailable evidence.
3. Run each type independently at least three times against frozen evidence; compare models where available. Record finding precision, recall against reference labels, duplicate rate, severity agreement, score spread, coverage and false positives.
4. Proposed initial acceptance targets (not demonstrated): at least 90% precision on actionable findings, at least 80% recall on labelled defects, no fabricated evidence, at least 85% exact severity agreement, no missed labelled critical cases, and repeated score range <= 5 points per fixed scope. Revisit targets after a measured baseline.
5. Test score bands with site owners: do the measured findings justify the displayed condition? Adjust weights/caps from evidence, never from desired purchase conversion. Freeze version and fixtures before release.
6. Retain historical scoring versions; compare only matched scope and rules or label recalculation explicitly.

No production crawl, model selection or payment implementation is included.
