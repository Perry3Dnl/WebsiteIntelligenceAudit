# Audit calibration — rubric v0.8 / scoring formula v0.2

**Status:** Public-evidence rubric v0.8, planning only. The [large-site protocol](large-site-audits.md) adds mandatory evidence and coverage rules to all 13 types and a separate experimental v0.3 scoring candidate. Formula behavior tested on synthetic fixtures and the provisional Exonoms count distribution; not yet empirically calibrated across a representative corpus of websites or reviewers.

**Scope:** This rubric remains the anonymous public-audit baseline, including when a registered customer requests a public scan. The planned [authenticated audit extension](customer-platform.md#authorized-authenticated-audits) requires separate calibration, profile-specific evidence and coverage rules. Do not count authenticated pages as anonymously inspected or combine their findings into the public score.

**Module terminology:** The [customer-facing module catalog](../modules/README.md) groups the 13 historic audit types into the six foundation modules M01–M06. Eleven additional proposed expansion modules M07–M17 require their own validated evidence, severity, coverage and scoring methodologies; do not apply the existing public rubric as a validated scoring system for those modules. A01–A13 are stable internal check-group IDs; keep all current rubric rules, fixtures, scores and anchors unchanged. Proposed module-level aggregation requires separate validation.

## 1. Common unit of scoring

Score unique actionable findings, not raw failed checks, pages or AI objections. A shared faulty template on 100 URLs is one finding with 100 affected occurrences; separate problems requiring separate fixes remain separate. Use a stable fingerprint consisting of the check family, underlying issue, affected entity/scope and evidence relationship; avoid merging unrelated problems merely because their wording matches. Record occurrence count and material reach separately. A finding may belong to multiple audit types. For a category count it once in that category; for the overall score use one canonical severity per finding, resolving conflicts by the highest substantiated severity, not the loudest model. Exclude unknown checks, unverifiable hypotheses, positive observations and neutral disclosed limitations from actionable counts and deductions. A validated improvement can be scored if the evidence supports an explicit rubric criterion. Preserve known limitations in a separate informational register.

## 2. Formula and presentation

Let C, H, M, L be unique scored critical, high, medium and low findings in the selected assessed scope.

- Base score = max(0, 100 − 25C − 10H − min(50, 5M) − min(20, L)).
- If any critical finding exists, cap the score at 49. Otherwise, if any high finding exists, cap it at 79.
- Informational findings deduct zero.
- For each audit type, apply the formula to that type’s eligible findings. For the overall score apply exactly the same formula to the **union** of eligible actionable findings across selected audit types, not the arithmetic mean of the category scores. A13's intentional policy-only access restrictions can lower its distinct AI-readiness score but do not enter the overall actionable finding union. See [A13 AI Friendliness](ai-friendliness.md).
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
| A03 Disclosed Limitations | A public disclosure failure demonstrably prevents a primary decision or task; use A05 for observed task failure | Relevant public sources omit or contradict a material disclosed limitation in decision-critical content | Limitation disclosed without necessary affected scope, impact or workaround when reasonably available | Minor unclear limitation status or terminology |
| A04 Navigation & Discoverability | No reachable path to a primary applicable destination | Required destination reachable only through misleading or unexpectedly indirect routes | Extra hops, weak link labels or buried secondary information cause avoidable search | Minor redundant navigation option or inconsistent label |
| A05 User Journey | Primary task cannot be completed through any available intended route | Material barrier, required unexpected channel switch or task-blocking step with a viable alternative | Avoidable extra steps or unclear prerequisites in a usable journey | Minor unnecessary interaction or unclear optional step |
| A06 Content Integrity | Primary service destination or required resource is unavailable, no substitute | Confirmed broken key download, form endpoint or decision-critical link | Confirmed broken secondary documentation link, asset or anchor with usable alternative | Nonessential broken asset or public-facing metadata defect with demonstrated relevance |
| A07 Content Freshness | Stale instructions demonstrably preclude primary task completion | Superseded material product terms, price or instructions still presented as current | Outdated noncritical version, availability or status statement | Minor outdated or materially undated time-sensitive reference, not a claim that the underlying fact is stale |
| A08 Information Completeness | Essential requirement absent and prevents the primary task | Missing material decision information such as obligatory cost or prerequisite | Missing useful setup, availability or support detail needed to understand next steps | Missing nonessential clarification or example |
| A09 Human Readability | Primary task instructions cannot reasonably be understood by stated audience and no alternative exists | Ambiguous key instructions or terminology materially jeopardizes task completion | Dense or unclear explanation of meaningful functionality, with a usable alternative | Localized grammar, sentence complexity or unexplained minor term |
| A10 Human Experience | Only where an observable experience defect actually prevents the primary objective; generally use A04/A05 as the canonical finding too | Objective-changing presentation problem, e.g. critical action visually indistinguishable from non-actions | Observable weak hierarchy, conflicting CTA or first-impression ambiguity about product status | Local visual inconsistency or minor tone/presentation issue |
| A11 Accessibility | Tested primary task impossible via a necessary access mode, no accessible alternative | Essential control has no usable accessible name or keyboard operation; alternate path exists | Confirmed localized contrast, focus or structural barrier affecting secondary content | Minor semantic/heading issue with limited demonstrated impact |
| A12 External Verification | Verified contradiction with authoritative external record makes primary task impossible | Authoritative source contradicts a material in-scope claim affecting a decision | Official inventory, version or availability mismatch creating meaningful confusion | Low-impact name, date or minor detail mismatch |
| A13 AI Friendliness | Essential public information unavailable to the selected permitted/declared retrieval profile, including a confirmed policy restriction | Material primary information inaccessible or unreadable with an alternative | Material extraction, interpretation or citation friction | Minor machine navigation or metadata ambiguity affecting extraction |

### A01: consistency is not truth verification

The audit scores what the public website communicates, not the unknown underlying product state. Classify A01 findings as either (a) verified contradiction: comparable claims cannot both be true, or (b) verified public-message discrepancy: different figures or descriptions are actually published, but lack enough stated scope/date/definition to reconcile them for the visitor. The latter is a valid scored finding even where the claims are logically compatible. Do not imply that either figure is false, infer a true count, or label it an actual capability failure. Verify the wording and relevance, not the vendor's internal records. A01 needs no external source to establish a public-message discrepancy. A12 independently evaluates factual verification if suitable authoritative evidence exists.

Example: pages advertise 180+ and 200+ integrations without a clear explanation of scope or update date. They can both be valid lower bounds, but the inconsistent precision leaves the public inventory unclear; score as a medium information-consistency finding when this matters to a customer's compatibility decision (−5), or low when the discrepancy has minor impact (−1). If clearly labelled different categories, versions or dates explain the difference, do not deduct. Group the comparison into one finding rather than penalizing each page or claim pair.

Never score an intentional documented product boundary as a defect merely because it exists; A03 primarily evaluates disclosure quality. A12 requires a real comparison with a relevant authoritative source and compatible scope/date. A01 applies to conflicting claims within a page, between listings and detail pages, and across internal pages; an external-only comparison is A12, with overlapping category tags only when justified.

## 4. Public-evidence decision rules for all 13 types (rubric v0.7)

**Subject of the audit:** a visitor's publicly observable information and interface, not the underlying business, implementation, current product capability, or private account state. A finding can be fully verified as a public communication or interface problem without proving the cause, actual company practice, or real user outcome. A claim about expected visitor impact is an assessment grounded in the stated audience/objective; distinguish it from measured behavior.

For every candidate, record: (1) public observation and source/locator, (2) criterion that is not met, (3) scope/audience/objective, (4) impact assessment and severity, (5) what is unknown, and (6) corrective recommendation. Use one canonical finding and category tags for the same underlying fix. Never convert “unknown internal reality” into either a pass or defect. An explicitly tested public behavior can be reported as observed; do not infer why it happened. The baseline formula remains v0.2; rubric decision rules are revised to v0.6, so previous report scores remain historical.

| Type | Score this public deficiency | Do not penalize / overclaim | Example calibration |
| --- | --- | --- | --- |
| A01 Information Consistency | Unreconciled public wording, figures, promises or classifications about apparently comparable things; direct contradiction is a stronger subtype | Clearly explained edition/date/scope differences; unknown actual count is not evidence that either claim is false | 180+ vs 200+ integrations with unclear comparable scope: medium if material, −5. Distinct explicitly labelled product scopes: no deduction. |
| A02 Information Density | Observable semantic repetition, irrelevant copy, empty claims or passages that consume reading effort without answering the page's implied objective | A long useful manual, purposeful summaries, necessary instructions, legal or functional labels; unverifiable promotional wording is not automatically false | A key product explanation repeats “easy, simple, effortless” without saying how it works: low or medium according to impact; useful long instructions: no deduction. |
| A03 Disclosed Limitations | Public disclosure fails to explain affected scope, status, practical consequences or known workaround where relevant; limitations presented as available features without clarification | A transparent limitation or development roadmap by itself, historical bug reported fixed, or unknown actual present product behavior | FAQ says a feature fails in some cases without explaining which cases or workaround: medium −5 if materially unclear. Clear intentional limitation: zero deduction, retain in disclosed-limitations register. If it creates observed journey friction, score A05 separately only for the same canonical finding and supported impact. |
| A04 Navigation & Discoverability | An important applicable destination is buried, ambiguously labelled, routes through avoidable intermediates, or cannot be reached through assessed public navigation | Unknown site-wide orphan status from incomplete crawl; deliberate shallow/long navigation that serves the task; number of links alone | Cancellation information exists but no obvious link from pricing/account-help navigation: medium −5 if measured path and labels support it. Say “not reachable in assessed navigation,” not “does not exist.” |
| A05 User Journey | Publicly observed or explicitly documented steps, required inputs, manual channels, detours and barriers; compare entry and exit when both are applicable | Unseen login-gated steps as failures, assumed response times, illegality assertions, or justified essential steps as unnecessary | Online upgrade but cancellation by email: documented channel friction can be medium −5 where meaningful even if intentional and correctly disclosed. It does not prove cancellation is blocked. Record “documented,” not “tested” unless actually tested without side effects. |
| A06 Technical Content Integrity | Publicly observed 404, invalid anchor, inaccessible promised document, empty page, broken image or other reproducible content failure | Tool retrieval denial, transient errors, expected login, empty decorative alt, or SEO metadata omissions without a user-facing content consequence | Linked secondary PDF returns confirmed 404: medium −5; the cause and server's internal state remain unknown. A normally private URL displaying login is not a broken link. |
| A07 Information Freshness | A dated claim, published instruction, current-offer label or version claim is superseded or expired within the documented scope; material undated time-sensitive claims can be freshness-clarity findings | Old but correctly archived or still valid content; lack of date alone unrelated to visitor decision; inferring internal release history | An expired offer is presented as current: medium −5. An old article clearly dated and archived: no deduction. An undated “current price” that cannot be placed in context may be a low/medium clarity issue, not verified stale pricing. |
| A08 Information Completeness | An objectively applicable visitor question remains unanswered or inadequately answered after a defined public search; score the information gap, even if an answer may exist privately | Inapplicable questions, gated information expected to be private, or concluding globally that a feature/policy does not exist from an incomplete crawl | A subscription price is advertised with no discoverable commitment duration in the assessed public decision pages: medium/high depending on impact and coverage; do not infer the contract terms. |
| A09 Human Readability | Wording, an unexplained term, confusing structure, ambiguous instruction or parsing difficulty relative to the intended human audience | Expected specialist vocabulary in specialist docs, arbitrary sentence length, or a language the auditor cannot competently assess; no claim that real humans failed without tests | A signup instruction says “complete the prior operation” without specifying which action: medium −5 if material. An explained technical term appropriate to its audience: no deduction. |
| A10 Human Experience | Observable rubric-based first impression and feel: unclear purpose, weak visual/information hierarchy, confusing calls to action, conflicting presentation, unclear trust signals or inconsistent tone | Pure taste, aesthetic trends, inferred visitor emotions, fake conversion forecasts, or conclusions about the character/trustworthiness of the business | Homepage gives multiple equal-emphasis conflicting primary actions, making the intended next step unclear: medium −5 with screenshot and criterion. A clean minimal design that is not the auditor's preferred aesthetic: no deduction. |
| A11 Accessibility | Tested public interface barrier with reproducible evidence, access mode and task, e.g. keyboard-unreachable control, missing accessible name, contrast failure | Automated test coverage as full compliance, decorative empty alt, hidden elements excluded from the accessibility tree, untested assistive technology behavior | Unnamed secondary carousel control with an alternate route: medium −5. A decorative image with empty alt: no deduction. |
| A12 External Verification | Actual mismatch between the site and a relevant, dated, authoritative public source for apparently comparable scope; score the conflicting published information, not unknown real-world truth | Unsupported authority, stale or different-edition source, absence of external evidence, private registry, or unverifiable general marketing claim as false | Site lists 11 published packages and authoritative public registry lists 12 under the same owner/scope: medium −5 if inventory expected complete. If source unavailable: Not assessed rather than a failure. |
| A13 AI Friendliness | Observable discovery, retrieval, extractability, answerability and citation barriers for a stated AI-retrieval profile | Generic denial as proof of anti-AI intent; optional files as mandatory; training-only restrictions as retrieval restrictions; claims about actual model rankings | Selected retrieval agent explicitly disallowed: intentional access restriction affects readiness only. Conflicting structured prices: scored public information discrepancy. |

### A10 standard human-experience dimensions

A10 is a separate subjective-but-structured assessment rather than a duplicate readability score. Judge only the rendered view and public copy for the stated audience and purpose. Evaluate first impression (purpose and audience clear); hierarchy (important content and action emphasis); coherence (visual system and tone consistency); predictability (labels, interaction expectations); trust signals (visible identity, contact, evidence and status clarity, not actual honesty); cognitive load (competing actions or clutter); and human tone (appropriateness, clarity and warmth where relevant). Capture screenshots, viewport, state and precise elements. Each dimension can be strong, needs improvement, or not assessed with evidence. Scored findings use the common severity scale; no fabricated human sentiment or arbitrary subscores. If the interface is visually unavailable, A10 is not assessed; textual A09 can still be assessed.

### Cross-type distinctions used during deduplication

- A01 consistency vs A12 external source discrepancy: where is the conflicting evidence drawn from? A01 internal/public site pages; A12 source outside the site. Neither must infer unknown ground truth.
- A02 density vs A09 readability vs A10 experience: quantity of useful information per reading effort; linguistic comprehension; perceived presentation/interaction quality. A single badly written paragraph should not create multiple independent charges without distinct evidence and corrective action.
- A03 limitations vs A05 journey: transparency of what is said vs observable/documented effort to complete a task. A reported limitation is an informational item until a specific disclosure or public experience criterion justifies a deduction. Count the same fix only once overall.
- A04 vs A05: A04 find the destination, A05 complete the task. Record both only when distinct evidence/steps justify both; shared navigation defect gets one canonical ID.
- A06 vs A11: A06 content/resource validity, A11 access modes and barriers. A resource failing to load is not automatically an accessibility violation.
- A07 vs A08: stale or temporally ambiguous information vs missing decision information. Use the same ID when adding one clarification would fix both.
- Neutral facts (known issues disclosed, page counts, click counts, documented restrictions) are measured separately from actionable finding count. Do not inflate locked Pro issue counts with them.

Detailed A13 scope, access-state classification, score treatment and proposed controls: [AI Friendliness](ai-friendliness.md). The human-facing audits (A02, A06, A09, A10, A11) are core product priorities, not secondary technical checks: they assess the public presentation from which visitors form an impression. No commercial value rankings or score weights are assumed from unvalidated demand.

## 5. Measurement and evidence plan

Apply the [large-site protocol and type-specific checks](large-site-audits.md) to all scopes, including small sites. The protocol is normative for evidence; its scoring experiment is not yet a replacement for v0.2.

| Audit | Required measures / evidence | Guardrail |
| --- | --- | --- |
| A01 | Claim/value/unit/entity/date extraction; conflicting source pairs, scope, exact qualifiers; tested comparison count | Different explicitly labelled editions, scopes or dates may coexist; compatible lower bounds can still be an unreconciled public-message inconsistency |
| A02 | Eligible content words classified as useful information, new insight, redundant, filler or functional; information-gain percentage = (useful information words + insight words) / total eligible words × 100; representative passages | Exclude shared navigation/template boilerplate from body denominator; show both page-purpose and site-level counts; no fixed word-density penalty until calibrated; intentional cross-page summaries can help |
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
| A13 | Profile/path-specific access policy and normal permitted retrieval/rendering observations, extracted text, semantic structure and answer/citation reference checks | Respect controls; no bypass or impersonation; distinguish intentional restrictions, failure and unknown; optional files not requirements |

## 6. Formula calibration fixtures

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

## 7. Next empirical calibration gate

1. Build a dated reference corpus: at least five different site types (portfolio, SaaS, ecommerce, documentation, service provider) with deliberately selected scope and visitor objectives. Add controlled synthetic fixtures with exact defects and clean controls.
2. Independently label atomic findings and severity using a human-reviewed evidence register. Include intentionally disclosed limitations, audience-appropriate jargon, false contradiction pairs, repeated templates, multilingual pages and unavailable evidence.
3. Run each type independently at least three times against frozen evidence; compare models where available. Record finding precision, recall against reference labels, duplicate rate, severity agreement, score spread, coverage and false positives.
4. Proposed initial acceptance targets (not demonstrated): at least 90% precision on actionable findings, at least 80% recall on labelled defects, no fabricated evidence, at least 85% exact severity agreement, no missed labelled critical cases, and repeated score range <= 5 points per fixed scope. Revisit targets after a measured baseline.
5. Test score bands with site owners: do the measured findings justify the displayed condition? Adjust weights/caps from evidence, never from desired purchase conversion. Freeze version and fixtures before release.
6. Retain historical scoring versions; compare only matched scope and rules or label recalculation explicitly.

No production crawl, model selection or payment implementation is included.


## 8. v0.6 operational rules

The bounded Speedbooks scan reinforced the need for context-aware evidence, decision-point disclosure and deterministic reporting. These rules refine the existing 13 types; formula v0.2 is unchanged. Earlier reports retain their original rubric and scores.

### 8.1 Shared claim and customer-question register (A01, A02, A08, A09, A13)

Before analysis, declare site archetype, audiences, primary objectives and applicable questions. Select questions by business model rather than forcing every question on every site:

| Archetype | Representative questions (adapt to scope) |
| --- | --- |
| Subscription software | Can I use my own data during a trial? What is the minimum total commitment? Which features/editions and prerequisites apply? How do I cancel? What happens to my data? |
| Ecommerce | What is the total cost? Is the item available? What are shipping, return and refund instructions? |
| Rental | What are availability, total price, deposit, required qualifications, collection and return conditions? |
| Service business | What is offered, who is eligible, how is a quote requested, what is included and how do I contact support? |
| Portfolio/documentation | Where are the relevant works, supported versions, requirements, examples, downloads, licences or contact routes? |

For each question, store ID, audience, objective, applicability, searched sources and capture time, answer status (clearly answered / partially answered / unreconciled answers / not found in inspected scope / not applicable / not assessed), cited passages, entity/edition/offer qualifiers, unknowns and canonical finding IDs. For A13 additionally record retrieval profile, whether the supporting text was extractable, whether an answer retains required qualifiers and whether the citation resolves. Distinguish website-level ambiguity from an AI's own unsupported inference. Do not count every unanswered question as a defect: apply the existing eligibility, severity and scope rules. Missing legal/contract document access is a coverage limitation, not evidence that terms do not exist. 

Compare same-page and cross-page claims with a normalized tuple: entity, feature/offer, value, unit, edition, audience/channel, time/version, qualifiers, source and surrounding context. Confirm that section-level qualifiers apply to the particular claim before scoring. A beta feature currently available and a separately labelled future automation feature are not contradictory. Live rendered and indexed snapshots may differ in age; do not treat them as simultaneous without evidence. A02 classifies eligible body passages relative to page purpose; A09 evaluates audience-specific comprehension. Preserve useful summaries and specialist vocabulary in specialist documentation. No new fixed density deduction.

### 8.2 Decision-point disclosure (A03, A04, A05, A08)

For each material requirement or limitation, identify the decision point (e.g. package selection, checkout entry, onboarding). Record the decision page, whether the requirement is visible there or reachable through an obvious contextual link, the actual route to the disclosure, audience, materiality, and scope. A requirement clearly disclosed elsewhere is not itself a defect; score the actionable placement/clarity gap only if relevant and supported. A material mandatory dependency hidden from assessed decision pages may meet the high anchor; a useful but nonessential clarification is medium/low. Do not assert customer harm or actual conversion losses. One fix may carry multiple justified tags but counts once overall.

### 8.3 Journey events and link purpose (A04, A05, A06)

Record start, target, route, evidence and status for each event: page transition, menu/accordion action, scroll if necessary (record separately), required/optional input field, form stage, manual action, authentication, channel switch, staff dependency. Mark documented, directly observed, blocked/unverified or not applicable. Count known events by unit; do not sum clicks, fields and staff actions into one comparable step total. Compare entry and exit only for equivalent stated objectives and verified route boundaries. A link can resolve successfully yet be semantically incorrect; verify intended label/entity and actual destination before scoring, and do not call it a broken HTTP link. Do not submit forms or change accounts without authorization.

### 8.4 Rendered-state evidence and coverage (A06, A07, A10, A11)

Record initial and stabilized rendered state when testing dynamic content, bounded timeout, page/viewport, consent state where relevant, and visible or accessible result. A third-party form's initial skeleton or absence from the host DOM is not a failure if it subsequently loads. If verification is unavailable or inconclusive, label unknown; only classify a persistent reproducible problem within the tested conditions. Never bypass access controls. First-impression A10 observations occur before deep-document research: record initial usable view, task and screenshot/locator, then separately record informed journey impressions. Do not infer actual visitor feelings. A11 requires tested accessible names, contrast, keyboard, semantics or another reproducible barrier; absence of a particular HTML attribute alone may be insufficient. If coverage is inadequate, no category score. A07 records dated resolution/supersession evidence; unresolved status alone does not establish a current bug.

### 8.5 External and AI claim coverage (A12, A13)

Report distinct selected claims/questions and counts checked, corroborated/clearly supported, discrepancies/partial answers, unverified and not assessed, with explicit denominator and date. One corroborated integration does not validate the inventory. Keep policy-only A13 restrictions separate per the existing rule. A count of 100 or a score of 100 in a narrowly assessed category is not broad verification. Question-level scoring is not a new independent score formula; supported canonical findings feed v0.2.

### 8.6 Deterministic report validation

AI proposes evidence-linked candidate findings; an evidence-validation and deduplication stage produces canonical records with stable IDs, verified status, severity, justified category memberships and count eligibility. The scoring implementation consumes only those records and the assessed-category coverage flags, not model-authored numeric scores. It must:

1. Derive counts from unique eligible finding IDs for every category and the overall union; retain intentional A13 policy-only readiness findings only in A13's separate category calculation.
2. Apply formula v0.2 exactly, including low/medium deduction caps, critical/high score ceilings, and null for insufficient coverage. Record assessed coverage and exact contributing IDs; no supported numeric category score may have unexplained deductions.
3. Reject category membership without evidence and criterion, inconsistent severities, duplicate IDs with incompatible records, missing evidence, unsupported scores/counts, or mismatching Free/Pro aggregates. Missing assessment alone must not produce either a deduction or a perfect score.
4. Calculate reproducibly from an immutable run snapshot. Retain the finding register, scope, rubric/formula versions, evidence timestamps and score validation result; on mismatch, withhold publication until corrected, never adjust issue counts to fit a desired score.

### 8.7 Regression protocol

Preserve permitted dated evidence, hashes/locators, capture conditions, scope, expected labels and negative controls separately from blind inputs. Compare candidate rubric revisions against frozen scope, not changing live sites. Test finding precision/recall, false positive and duplicate rates, severity/category agreement, score spread and coverage; review legitimate new findings rather than forcing an answer key. In addition to existing synthetic fixtures, use the [Speedbooks-inspired candidate cases](calibration/README.md#v06-speedbooks-inspired-regression-extension) to test claim context, placement, dynamic loading, external coverage, and score reconciliation. The original conversation contained manual bounded observations and no retained full page snapshots; the derived fixture is a frozen paraphrased test input, not a verified historical archive or independent empirical validation. No scoring weights or commercial terms change in v0.6.


## 9. v0.7 practical checks

These refinements follow the MetElkaarOnline scan. They add no audit types, weights, required subsystems, or mandatory exhaustive journeys. Use a simple evidence-driven pass with the existing finding format.

| Check | What to do | When to score |
| --- | --- | --- |
| Offer/feature status (A01/A08) | Compare visible marketing, pricing, availability labels and public terms for the same product/offer. | Score unresolved material ambiguity, e.g. advertised paid plans where terms say no payments are sold or collected in this environment. A clearly noted upcoming offer is not an issue. |
| Human discovery (A04) | Compare important sitemap entries with normal navigation; follow relevant visible links. | Score important pages inaccessible through an obvious assessed route, not every sitemap-only URL. If coverage is incomplete, qualify the finding. |
| Interactive content (A05/A06) | Try a representative safe example in visible public demos, calculators, selectors or filters; observe state/output. Check whether an explicitly unavailable control is still presented as active. | Score a demonstrated material problem or misleading control. Distinguish an observed UI inconsistency from untested endpoint failure; stop before sending data, downloading/executing software, authenticating, purchasing or submitting a form. |
| Localization (A06/A09) | Compare selected language, primary text, navigation, footer and titles after the page settles; revisit once if needed. | Score persistent mismatches; do not score a brief transition or intentional localized brand name. |
| Contrast (A11) | Measure a representative primary button or important text using reliable rendered foreground/background colors. | Apply WCAG 2.2 criterion 1.4.3: 4.5:1 normal text, 3:1 qualifying large text, subject to criterion exceptions. Record colors, ratio and text size/weight; uncertain complex backgrounds are unassessed. Do not infer whole-site compliance. |
| Discovery modes (A04/A13) | Record human navigation, permitted machine access/extraction, and external search visibility separately. | Score evidenced material barriers only. A working browser with no matching search results is an unverified search/discovery result, not proof of AI blocking, non-indexing or site failure. Respect access policies. |

### Minimal AI workflow

1. **Discover:** read the homepage, visible links, and available sitemap; prioritize public task and decision pages. State what was actually inspected.
2. **Inspect:** apply the 13 types to the evidence, including the six practical checks when applicable. Read surrounding context; use rendered views for interactions and contrast only if supported.
3. **Validate:** keep only actionable observations supported by a public source, with one canonical ID per fix, severity, applicable type tags and recommendation. Put disclosed limitations and unverified candidates in separate informational lists. Do not invent missing observations, counts, or scores.
4. **Report:** calculate the unchanged v0.2 score from canonical findings, using null for insufficient coverage. Present the same compact Free card and detailed Pro report. If possible use deterministic calculation; no additional scoring model or agent orchestration is required.

Regression examples from the bounded MetElkaarOnline scan (candidate observations, not an independent benchmark): sitemap-visible terms absent from inspected navigation; priced Premium offer qualified by terms stating no payment collection in that environment; Dutch recovery page with English navigation; white 14–16 px primary button text on #C4787A measured about 3.33:1. Negative controls: the two advertised domains resolve to the same site; the 20-module catalogue matches its stated count; the public meal demo updates when selections change; private route restrictions are intentional; search retrieval failure is not proof of a website defect. Keep these tests small and do not require a separate validation pipeline for every check.

## 10. v0.8 — Anonymous access and evidence verification

A discovered URL is not a verified public page. Search snippets, indexed extracts, cached copies, metadata, structured data and raw HTML may provide information that an anonymous visitor cannot see. Use them for discovery or explicitly scoped machine-evidence checks, never as a substitute for verifying the human-visible page.

### Mandatory execution rule (all 13 types)

1. Start at the supplied website URL in an anonymous browser, without an authenticated account or personal data. Discover relevant page families through actual navigation and available sitemaps; search may supplement discovery. Test important customer objectives on desktop and mobile, recording viewport, locale, consent state and timestamp. Use a representative sample across page families for large sites; record untested devices and families.
2. Open each page counted as inspected for human-facing content through permitted normal browser navigation. Record requested and final URLs, stabilized visible content or actual access boundary, and evidence locator. An HTTP 200, indexed title, or login page shell is not proof the intended content is visible. Verify safe interactions when relevant, without signing in, purchasing, submitting personal data or circumventing restrictions.
3. For each tested page and context, distinguish **content visible**, **limited preview**, **authentication required**, **other restriction/error**, and **not verified**. Separately record machine retrieval and search/index extract availability (including whether the extract is cached/dated or unknown). A preview is not full content; the availability of a film description does not prove availability of full video playback. Human navigation reachability is separate from direct-URL reachability.
4. Count discovered URLs, browser-inspected page entities with content visible/partially visible, access-boundary-only observations, search/metadata-only entities, and unresolved/deferred entities separately. Count each entity once in each declared applicable coverage measure; explain overlap across contexts. Never inflate inspected content counts with search extracts or inaccessible pages. If device or access outcomes differ, show both rather than silently merging them.
5. Score material observed barriers to applicable public visitor objectives under A04/A05/A08/A10 and evidence-supported mismatches under A01/A06/A13 as appropriate, using one canonical record per fix. Expected login/paywall restrictions for private or paid content are informational, not defects. Do not infer the cause of differing results (device, geography, personalization, crawler identity or bot policy) without evidence. If access or scope is insufficient, report not assessed or a provisional, explicitly bounded score; withhold an overall score when major page families or objectives cannot be meaningfully assessed.

### Regression cases (candidate fixtures, not a validated benchmark)

| Input/observation | Expected result |
| --- | --- |
| Search extractor returns film synopsis; mobile browser reaches login | Machine/search evidence available; anonymous mobile title content not verified as visible. Do not count as mobile content inspected. Test whether a material pre-purchase information task is obstructed; do not score lack of paid playback. |
| Desktop browser opens promotional catalogue and title details; mobile reaches login for the same requested URL | Record both contexts, final URL and observed content. Potential device-dependent discoverability/access friction if substantiated; no claim of cause or deliberate AI preference. |
| Public catalogue links to hundreds of titles; only one title opened | Count links/discovered entities separately from inspected pages. No extrapolation to all titles. |
| Search extract exists; browser observation unavailable | Search/metadata-only; human accessibility unknown, not automatically blocked or publicly accessible. |
| Description and trailers visible; full video requires membership | Public preview and protected playback are different content scopes; ordinary subscription requirement is informational. |

Motivating observation: the Netflix test produced search-extracted title descriptions, a rendered desktop catalogue/detail page, and user-reported mobile login redirects. The screenshots and observations were not retained as a controlled paired-device regression dataset. The original 87/100 was not a representative, access-verified full-site score and must not be used as a validated benchmark. The rule changes evidence eligibility and coverage, not scoring formula v0.2.
