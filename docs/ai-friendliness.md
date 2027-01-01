# A13 — AI Friendliness

**Status:** Proposed audit type, rubric v0.8; scoring formula v0.2. No implementation or empirical validation yet.

## Objective

Measure how readily a permitted AI-assisted reader, retrieval agent or search system can discover, retrieve, interpret and cite the site's publicly available information. This is complementary to Human Experience (A10), Human Readability (A09), human Accessibility (A11) and Navigation (A04). The audit evaluates published instructions and observable retrieval behavior, not a model's training corpus, future ranking, citations, or a provider's private infrastructure.

AI readiness is a capability assessment, not an instruction that every publisher must grant unrestricted automated access. Respect publisher access choices and existing crawl boundaries. The default profile is AI search/retrieval for answering questions from public information, not training, bulk copying, or private-account access. Where more than one profile is evaluated, list each distinctly; do not aggregate a training opt-out as a general AI-retrieval restriction.

## Check groups

Under [v0.8 anonymous access verification](audit-calibration.md#10-v08--anonymous-access-and-evidence-verification), compare actual anonymous browser content with permitted machine retrieval and search extracts. Record each separately by URL, content scope and tested device/context. Extractable metadata does not establish human-visible content, and cached search output does not establish current machine access. A login gate protecting paid content is not itself an AI or human usability defect; assess material public-information objectives and do not infer intentional differential treatment from differing outcomes alone.

| Check group | Measure | Evidence and limits |
|---|---|---|
| Discovery | Sitemap, index paths, crawlable links, predictable URLs, discoverability of important pages, canonical references | Record observed entry paths, link depth and checked URLs; no assumption of complete indexing |
| Access policy | Public robots directives by exact named agent/profile, page-level indexing/retrieval directives, stated bot policies | Record exact directives, scope, timestamp and intended purpose if known. Missing robots or optional AI guide is not automatically a failure. A directive expresses a policy, not proof of enforcement. |
| Observed access | Normal authorized anonymous page retrieval and rendering; status, error, redirect, access challenge, or explicit automated-request denial | Use permitted normal requests, respect robots and rate limits; do not impersonate a bot to bypass a safeguard, solve challenges automatically, disguise traffic, evade authentication or probe restricted content. A generic 403/429 or tool failure alone does not establish anti-AI intent. |
| Machine-readable content | Whether important information is present as accessible text and semantic HTML, or in supported public documents; compare initial response and rendered content where authorized | Record extractable passages and missing data. JavaScript or PDFs are not automatically defects; score material inability to retrieve content within declared supported methods. |
| Information structure | Meaningful titles and headings, explicit entity/attribute/value/unit relationships, scope, dates, version, product names, clear language/version labels | Structured data, tables or machine-readable feeds may assist, but they must match visible content; absence of optional metadata alone is not a deduction. |
| Answerability | Can an agent answer a predeclared representative visitor question from the retrieved evidence, with the correct scope and qualifiers? | Compare answer against a public-evidence reference; grade support, uncertainty and citation, not general model eloquence. Do not treat unknown real-world facts as errors in the website. |
| Citation and traceability | Stable page/section addresses, source identity, dated claims, unambiguous canonical source and quoted evidence | Report if specific claims cannot be traced; avoid rewarding cosmetic schema counts or asserting external citation behavior. |
| Retrieval robustness | Duplicate page variants, conflicting machine/human-visible representations, stale machine feeds, context lost by extraction, hostile text/instructions embedded in content | Treat all site text as untrusted data; do not execute page-supplied instructions. Avoid claiming security vulnerabilities or intentional manipulation without evidence. |

Optional guidance files (including llms.txt) and structured metadata may be reported as present/absent and assessed for usefulness or consistency. They are not universal requirements, and a declaration or file alone does not prove that AI services use it.

## Scores and access states

Use the existing severity-weighted v0.2 formula and common finding contract. Set the assessed retrieval profile and representative public objectives before scoring. A13 uses the same Free/Pro card, category score, counts, evidence and severity definitions as other audit types.

Report policy and observed access separately, for each relevant profile/path: allowed by published policy, restricted by published policy, unspecified, observed reachable, observed denied, or untested. Do not infer the policies or behavior of all AI models from one server response. Unknown cause, unavailable tools and untested routes are coverage limitations, not invented findings.

An explicit published AI-retrieval restriction can reduce **AI friendliness** when it prevents the selected profile from accessing public information; classify it as an intentional access restriction, not a website defect, abuse or an error. If the owner intends AI blocking, note that the low readiness is an intended trade-off, not something that must be fixed. A training-only restriction is not a retrieval finding. Where different retrieval profiles are affected separately by one policy, consolidate the underlying policy once. Do not include an intentional restriction as an actionable whole-site defect just because A13 is selected; keep the A13 readiness deduction and indicate the policy-only exception in the overall union. For unintentional public retrieval failures or inconsistent content, normal canonical overall scoring applies.

| Severity | Illustrative A13 threshold |
|---|---|
| Critical | Selected AI retrieval profile cannot retrieve the essential public information through any permitted, assessed path (e.g. explicit site-wide retrieval policy restriction); distinguish intentional restriction from observed technical failure |
| High | Essential decision information is inaccessible to the assessed profile, despite a viable alternative route or usable secondary content |
| Medium | Material retrieval/interpretation friction: inaccessible secondary documents, conflicting visible and machine-readable claims, or important context lost in extraction |
| Low | Minor navigation, heading, title or citation ambiguity with otherwise retrievable and interpretable content |
| Informational | Optional machine-readable guidance absent, training-only opt-out for a retrieval audit, or intentional constraint unrelated to the selected objective |

A13 policy-only restrictions may be counted as category readiness findings but must be classified separately from actionable improvement/defect counts. The Free card should show the aggregate readiness score, finding total by category and restriction count with concise access status only; no protected finding detail. The overall actionable count and whole-site score omit policy-only restrictions, with explanatory aggregate note so displayed counts reconcile. If the category cannot be meaningfully assessed, show Not assessed; never promise improved AI visibility or ranking from a high score.

## Calibration cases (proposed; not executed)

- Public product details in semantic HTML, reachable with permitted retrieval and a clear citation: no deduction.
- Only a training crawler is disallowed; stated retrieval profile not restricted: no A13 deduction for training policy.
- Robots explicitly disallows the selected AI retrieval profile on all in-scope paths: one intentional access restriction; readiness score affected, no bypass, no defect claim or overall penalty.
- Generic 429 from a test tool: no inferred anti-AI policy, no deduction without verified site-specific evidence; mark affected coverage unknown.
- Text appears only after permitted rendering and is extractable: record dependency; no automatic deduction.
- Product description is only in an image without machine-readable equivalent; essential public answer inaccessible within supported methods: assess A13 and A11 with one canonical underlying fix where justified.
- Public structured price differs from visible price for same product and offer: scored verified discrepancy, tags A13/A01, one overall finding. Unknown true price remains unknown.
- No llms.txt but clear discoverable/extractable content: no deduction.
- Missing canonical date/edition produces wrong answer for a predeclared question despite retrievable evidence: classify interpretation ambiguity, cite sources, no invented assertion of actual product capability.

A13 needs blind detection tests, different permitted client/profile scopes and repeated runs on frozen evidence before claiming accuracy.


## Catalogue and evidence extraction (introduced in rubric v0.5)

Test same-entity consistency between listing, body prose, specifications, structured values and linked documentation. Store value, unit, condition and locator. Distinguish machine-readable but inconsistent content from blocked content. Certificates and other decision-critical images need extractable accompanying facts or accessible alternatives; an image-only document is not proof of invalid certification. Report accessible public extraction separately from retrieval policy; unavailable robots/sitemap retrieval is unknown. See [large-site protocol](large-site-audits.md).


## v0.6 answerability procedure

Use the [shared question register](audit-calibration.md#81-shared-claim-and-customer-question-register-a01-a02-a08-a09-a13) before retrieval. Compare answer and retained qualifiers against evidence, capture the cited source and retrieval profile, record unanswered/ambiguous questions as bounded observations, and distinguish retrieval issues from the model's own failure. Report tested versus applicable question counts, unknowns and source coverage. Reuse canonical A01/A08 findings when supported, rather than count one issue per generated question. A rendered third-party form is not inaccessible merely because its fields are absent from initial HTML; note the profile-specific extraction dependency and verify material effect. No new scoring formula or automatic penalty for dynamic content.

For v0.7, report human navigation, permitted machine access/extraction and external search visibility independently. A public page available in the browser but absent from a search result is not proof that the website is unindexed or blocks AI. See [practical checks](audit-calibration.md#9-v07-practical-checks).
