# Website Intelligence Audit

**Status:** Planning / research. No implementation yet.

An evidence-based website auditing tool that evaluates the consistency, clarity, completeness, discoverability, and usefulness of the information an organization publishes. The tool should accept a public website URL, inspect its accessible pages and documents, and produce an actionable report of findings with direct source evidence.

**Long-term product direction:** A digital intelligence and assurance platform, beginning with public website audits and expanding into explicitly authorized authenticated web applications, SaaS products and customer portals. Keep accountless public scans and guest purchases, and add an optional customer account with report history, rescans, scheduled monitoring, secure access profiles and higher-capability packages. See [Customer platform and authenticated audits](docs/customer-platform.md). The project name remains a working title.

Unlike conventional SEO or security scanners, the primary focus is the quality of the information and the effort required for a real visitor to accomplish an objective.

## Product objectives

- Discover issues and contradictions that organizations may not know exist.
- Extract known problems, limitations, and workarounds disclosed in their own documentation.
- Quantify how difficult it is to find information and complete common customer journeys.
- Provide actionable, source-linked findings rather than generic AI advice.
- Make the audit repeatable, testable, and suitable for automated delivery.

## Independent audit products

Each audit type is an independently selectable, runnable and sellable product with two report visibility levels: **Free** and **Pro**. Customer packages (proposed Free, Pro, Business and Enterprise) separately govern capabilities, scan usage, private-scope access and workspace entitlements; see [customer platform](docs/customer-platform.md#packages-and-entitlements). A customer supplies a URL, chooses an audit type and receives a report scoped to that audit. They do not have to purchase other audit types.

### Free and Pro product rules

- **Free:** A summary-only report card showing the target, scan date and coverage, audit scores, verified finding counts, and severity distribution. No individual finding content is disclosed. The engine executes at Pro depth; Free controls report visibility, not analysis depth.
- **Pro:** Unlock the comprehensive evidence-backed register already generated for the selected audit within its actual completed scope, with prioritized remediation and detailed report/export. Additional or fresh scans may be offered separately; Pro does not guarantee a complete crawl or a minimum number of findings.
- Both tiers use the same evidence, confidence and quality standards. The principal tier difference is visibility and report deliverables; the Free summary must accurately represent the underlying completed audit.
- Set actual execution and report visibility limits per audit type (pages, URLs, documents, journeys, findings, AI budget or report detail as appropriate). Numeric limits remain open until cost and quality testing. A bounded crawl must not be presented as exhaustive; disclose analyzed and excluded scope.
- A website may run one audit, several selected audits, or eventually a bundled full Website Intelligence Audit. A shared website crawl/evidence index may be reused by separate audits, subject to freshness, permissions, scope and cost; each audit can also obtain the inputs it needs independently.
- Maintain separate reports, findings, scores, run status and costs for each audit type and tier. Avoid forcing an overall website score when only individual audits were selected.
- Future upgrade flow: a customer may purchase Pro for the same audit type; reuse valid prior evidence where possible. The same verified findings remain locked until payment. No automatic charge or unsolicited follow-up.
- Initial release can introduce audit types individually; do not require all thirteen to be implemented before testing one paid audit.

## Audit catalog and checklists

The scope below is a proposed product definition, not an implemented service or final commercial entitlement. Each checklist defines the planned full-depth analysis. The current catalog and calibrated baseline apply to public communication and observed public interface behavior, not unknown private business operations or underlying product truth. Authenticated analysis is a separately scoped future extension; do not silently apply public-only coverage or scoring rules to it. The [public-evidence decision rules](docs/audit-calibration.md#4-public-evidence-decision-rules-for-all-13-types-rubric-v07) specify scored findings, exclusions and severity examples for all 13 types. An intentional disclosed journey barrier can count as friction without being called a product defect; transparent product limitations alone remain informational. All audit types share the same summary-only Free report and detailed Pro report contract; there are no separate Free execution checklists.

### 1. Information consistency

**Full audit:** Compare scoped claims across the full accessible crawl, including FAQs, technical documentation, public PDFs and language variants; return the complete verified discrepancy register, source pairs, impact and prioritized corrections.

- [ ] Conflicting prices, subscription terms, billing periods, and conditions.
- [ ] Conflicting product features, capabilities, supported platforms and integrations.
- [ ] Inconsistent customer counts, company statistics, contact details, and opening hours.
- [ ] Conflicting delivery times, service commitments, refund and cancellation policies.
- [ ] Marketing claims contradicted or qualified by technical documentation.
- [ ] Conflicting explanations of the same procedure.
- [ ] Inconsistent translations and language versions.
- [ ] Distinguish logically incompatible claims from verified but unreconciled differences in public figures or descriptions. Compatible lower bounds (e.g. 180+ and 200+) can still warrant an information-consistency deduction when the public messaging does not establish a clear comparison scope or date. Do not infer the real value or penalize explicitly explained differences.

- [ ] Compare claims within the same page and across pages using entity, product/edition, offer/channel, value, unit, qualifiers and date. Read the surrounding section before deciding scope; reconcile examples, beta access and future functionality before scoring.

### 2. Information quality

**Full audit:** Analyze all eligible content by audience and page purpose; identify semantic redundancy, unsupported claims and incomplete explanations across pages, with page-level measures, evidence and prioritized edits.

- [ ] Information density and useful information per passage.
- [ ] Unnecessary repetition, vague statements, and unsupported promotional claims.
- [ ] Unexplained jargon and ambiguous terminology.
- [ ] Incomplete explanations, missing prerequisites, and missing examples.
- [ ] Content promising an answer without actually providing it.
- [ ] Separate factual information from promotional language.
- [ ] Identify redundant content that adds no materially useful information for the intended audience.

- [ ] Classify body passages by page purpose and intended audience against the information-density measurement contract. Record representative redundant or non-answer passages and reading effort; do not score necessary summaries, legal copy or length alone.

### 3. Self-disclosed known issues and limitations

**Full audit:** Analyze the full eligible support/documentation corpus, including integration guides, public PDFs and release notes; build a deduplicated register of affected versions, triggers, impacts, workarounds and documented resolution status.

- [ ] Documented bugs, errors, failure conditions, and troubleshooting instructions.
- [ ] Missing features and unsupported configurations.
- [ ] Compatibility limitations and third-party dependencies.
- [ ] Required workarounds, manual interventions, and support dependencies.
- [ ] Announced or unreleased features.
- [ ] Documented data-integrity risks.
- [ ] Extract source, affected product/edition/version, trigger, impact, workaround, and documented resolution status when available.
- [ ] Distinguish documented issues from confirmed current bugs, intentional product restrictions, normal configuration requirements, and historical/resolved problems.

- [ ] Track decision-point disclosure: for each material requirement, determine whether it is visible or clearly linked before the relevant selection, purchase or setup decision. Compare marketing/price pages with technical disclosures without treating the limitation itself as a defect.

### 4. Navigation and discoverability

**Full audit:** Build the full eligible link graph; analyze click depth and semantic discoverability by destination and audience, orphaned pages, redundant paths, and actionable navigation redesign recommendations.

- [ ] Build an internal link graph from the homepage and sitemap.
- [ ] Calculate shortest click paths to important information.
- [ ] Detect orphaned pages, navigation dead ends, redundant intermediate pages, and duplicate-purpose pages.
- [ ] Find misleading or unclear link labels and inconsistent menus.
- [ ] Identify important information buried in unrelated sections or only readily accessible through search.
- [ ] Evaluate semantic discoverability: whether a visitor can infer which link to follow, not merely whether a short path exists.
- [ ] Distinguish link distance from actual interaction count, including expanding menus and scrolling.

- [ ] Test semantic destination correctness separately from HTTP success (e.g. an integration logo linking to the homepage). Record link identity, actual destination and intended visitor objective.

### 5. Customer journey friction

**Full audit:** Analyze all selected in-scope journeys with multiple entry points and alternative routes, compare entry/exit friction, record visible interaction requirements and identify high-priority improvements. Account-gated steps remain unknown unless separately authorized.

Evaluate journeys from a stated starting point, such as the homepage, for:
- [ ] Account creation, purchase, and demo requests.
- [ ] Finding pricing and comparing plans.
- [ ] Upgrading, downgrading, and cancelling a subscription.
- [ ] Requesting support, refunds, and reporting problems.
- [ ] Exporting data and deleting an account.

Record navigation steps, clicks, required fields, manual actions, channel switches, authentication requirements, staff dependencies, and whether self-service completion is available. Compare corresponding journeys (e.g. subscribe vs. cancel). Separate verified steps from untested or account-gated steps. Never create accounts, submit forms, make purchases, or cancel subscriptions without authorization.

Record each step using the common journey-event taxonomy (page transition, menu/accordion action, input/required field, manual action, channel switch, authentication or staff dependency). Do not combine click depth with untested downstream completion; record totals by unit and compare equivalent start/end objectives.

### 6. Technical content integrity

**Full audit:** Check the full eligible crawl and conservatively validate external targets; report all confirmed failures, affected source pages, redirect chains, duplicates, sitemap discrepancies and grouped remediation.

- [ ] Broken internal and external links, missing images, inaccessible documents, and broken anchors.
- [ ] HTTP errors, redirect chains/loops, and empty pages.
- [ ] Duplicate content and sitemap discrepancies.
- [ ] Missing page titles and incorrect or absent language declarations.
- [ ] Distinguish confirmed failures from rate limiting, authentication walls, bot defenses, transient errors, and unsupported content formats.

- [ ] Inspect dynamic content, consent-dependent embeds and forms in permitted rendered states after a bounded readiness check; distinguish initial loading, eventual success, persistent failure and unsupported verification. Do not mark an asynchronously loaded form broken from its skeleton or top-level DOM absence.

### 7. Information freshness

**Full audit:** Compare dated claims, version references, documentation and announcements across the full eligible corpus; return a prioritized freshness register with evidence and date uncertainty.

- [ ] Expired offers, outdated screenshots, obsolete software versions.
- [ ] Past events presented as upcoming.
- [ ] Superseded documentation, outdated pricing, and discontinued products.
- [ ] Old known issues without resolution status.
- [ ] Documentation inconsistent with newer product announcements.
- [ ] Treat missing timestamps as unknown, not proof of stale content.

- [ ] Record disclosed issue resolution/version status when dated evidence exists; unknown resolution is not an active defect. Score a material status-clarity gap only where a current decision depends on it.

### 8. Information completeness

**Full audit:** Evaluate an agreed question set by audience, product and journey against the full eligible crawl; identify incomplete disclosures, cross-page coverage gaps and missing prerequisites, with precise recommendations and coverage qualifications.

- [ ] Missing pricing details, additional costs, and subscription commitments.
- [ ] Missing requirements and incomplete feature comparisons.
- [ ] Unclear service boundaries and missing cancellation or support instructions.
- [ ] Unanswered questions implied by other content.
- [ ] Distinguish information not found within the crawl from information confirmed absent.

- [ ] Run a predeclared, business-model-specific customer question set. Record answer status, source/qualifiers, search scope and missing evidence for each question. Reuse this evidence in A01 and A13, deduplicating the underlying fix.

### 9. Readability and clarity

**Full audit:** Analyze all eligible pages by audience and language; detect inconsistent terminology, ambiguous calls to action and unclear procedures, with page-level metrics and prioritized, context-sensitive revisions.

- [ ] Spelling and grammatical mistakes.
- [ ] Unnecessarily complex sentences or inconsistent terminology.
- [ ] Ambiguous calls to action and unclear headings.
- [ ] Poorly structured procedures and excessively long paragraphs.
- [ ] Inconsistent translations.
- [ ] Reading difficulty relative to the intended audience.

- [ ] Evaluate jargon in context of the intended audience (e.g. specialist accountant documentation versus general-business sales pages); score material comprehension barriers rather than technical terminology alone.

### 10. Human experience

**Full audit:** Evaluate the rendered site and its content from the intended visitor’s perspective, recording desktop/mobile scope and evidence. Assess first impression, trust signals, professionalism, authenticity, visual coherence, cognitive load, tone, predictability and clarity of the value proposition. Treat subjective judgments as rubric-based assessments, not objective defects. Do not infer actual user emotions or behavior without user research.

Capture a first-visit assessment of the initial rendered viewport and navigation before reading deep technical documentation, then record informed journey observations separately. Note viewport and loading state; assess observable hierarchy, clarity, predictability and trust cues rather than inferred feelings.

### 11. Accessibility

**Full audit:** Run a broader set of automated checks across eligible page templates, mobile/desktop states and selected interaction paths; group recurring violations, include reproduction evidence and limitations. Manual accessibility verification remains separate.

- [ ] Missing alternative text and form labels.
- [ ] Insufficient contrast and incorrect heading structure.
- [ ] Keyboard navigation and unclear accessible names.
- [ ] Mobile usability problems.
- [ ] Report automated accessibility checks separately from general navigation usability; do not claim comprehensive accessibility compliance from automated tests alone.

- [ ] Require reproducible automated or manual evidence for each scored barrier; if coverage cannot support a category score, return null. Do not equate markup inspection or missing top-level DOM labels with inaccessible controls without checking accessible names and applicable rendered state.

### 12. External information verification

**Full audit:** Compare scoped claims and inventories against relevant authoritative public sources, such as official package registries, documentation, public product listings and repositories. Record both sources and their timestamps, distinguish mismatched scope from actual contradiction, and mark unavailable or ambiguous external evidence as unverified. Do not infer an error merely because external evidence is missing.

Record counts of authoritative claims checked, corroborated, discrepant and unverified, plus compared sources and scope. A single corroborated integration does not verify the entire integration inventory; report bounded coverage.

### 13. AI friendliness

**Full audit:** Evaluate how a stated AI retrieval/search profile can discover, access, extract, interpret and cite public website information. Review published bot directives by purpose and agent, normal permitted access behavior, machine-readable content, semantic structure, source traceability and representative question answerability. Clearly separate intentional restrictions from technical failures and unknown access. Do not bypass controls; missing optional guidance such as llms.txt is not itself a defect. Training restrictions do not necessarily restrict retrieval. A13 readiness can reflect intentional policy limitations without calling them website defects or penalizing the overall actionable score. See [detailed AI Friendliness specification](docs/ai-friendliness.md).

Use the shared business-model-specific question set (A08) with a predeclared retrieval profile. Record answerability, evidence-supported qualifiers, citation traceability, unresolved contradictions and extraction failures independently of model answer fluency; use explicit published access policy evidence for any restriction claim.

### Quick public-scan checks (v0.7)

Apply these six checks during the existing audit, without creating additional audit types or scoring systems:

- **A01/A08:** Is an advertised feature or paid offer described as available, unavailable or planned consistently across the product page, pricing and terms?
- **A04:** Can a visitor find important public pages through the normal navigation? Compare the discovered navigation with the sitemap when available.
- **A05/A06:** Does a visible control marked unavailable still behave like an active control? Test safe public demos, calculators and selectors; do not submit forms or change accounts.
- **A06/A09:** Do the header, footer, page content and language metadata agree after choosing a language and allowing rendering to settle?
- **A11:** For important text/buttons, measure contrast if the rendered foreground/background colors can be established. If not, leave the check unassessed.
- **A13:** Separately record human navigation, permitted machine retrieval and external search discovery. Missing search results alone are not proof of AI blocking or missing indexing.

Details, examples and the minimal AI execution checklist are in [v0.7 practical checks](docs/audit-calibration.md#9-v07-practical-checks).

## Product emphasis

Human Experience, Information Density, Human Readability, Accessibility and Content Integrity are first-class audit types because the publicly experienced website informs visitors' impressions and decisions. AI Friendliness adds the complementary AI-reader perspective. Commercial prioritization still requires customer validation; no audit weights are changed merely because a type is considered important.

## Architecture concept

Each audit type should expose a consistent contract: audit type identifier, tier, requested scope, required evidence inputs, applicable checks, execution budget, findings, coverage, score when supported, and report outputs. Isolate audit logic so an individual audit can run and be tested without running unrelated analyses. Tier configuration controls report visibility and deliverables; shared crawling and evidence processing are reusable infrastructure, not a requirement to execute every audit.

| Conventional software (deterministic checks) | AI-assisted analysis |
| --- | --- |
| Discover pages and documents, canonicalize URLs, record crawl coverage | Classify page purpose and intended audience |
| Extract links, text, headings, forms and metadata | Compare the meaning and scope of claims |
| Validate HTTP responses and link destinations | Identify semantic inconsistencies, known issues and limitations |
| Build navigation graph and calculate shortest paths | Evaluate discoverability, clarity and information density |
| Find exact duplicates, extract structured values and dates | Detect contextual redundancy and interpret qualifications |
| Store source snapshots, audit observations and results | Generate evidence-grounded explanations and recommendations |

### Proposed pipeline

1. Discover public pages from the starting URL, robots.txt-aware crawling and sitemaps.
2. Fetch HTML and supported public documents, with optional browser rendering for JavaScript-dependent pages.
3. Normalize URLs, remove boilerplate, deduplicate pages and retain metadata and link labels.
4. Build the page graph and structured evidence index.
5. Execute deterministic checks.
6. Extract atomic, scoped claims and issue candidates using AI.
7. Compare related claims across different sources; verify evidence and account for differing dates, product variants, definitions and conditional wording.
8. Consolidate duplicate findings and record uncertainty.
9. Generate a report and retain sufficient evidence to reproduce its findings.

### Crawl boundaries and reliability

- **Mandatory anonymous access verification (v0.8):** use search results and metadata for discovery, not proof of human-visible content. Open each page counted as human-content inspected, verify the final rendered state, and test key objectives on desktop and mobile. Report search-only, access-gated, preview and untested states separately; see [anonymous access and evidence verification](docs/audit-calibration.md#10-v08--anonymous-access-and-evidence-verification).
- Follow the [large-site audit protocol](docs/large-site-audits.md): inventory separately from inspection, stratify templates and critical journeys, retain both raw link targets and normalized page entities, compare displayed content with actionable link destinations, and report verified occurrences without extrapolating.
- Respect robots.txt, applicable access restrictions, rate limits and public access boundaries. Do not circumvent authentication or access controls. Future private-page audits use only expressly authorized test credentials and approved scope, with isolated execution and secret handling; see [authenticated audit boundaries](docs/customer-platform.md#authorized-authenticated-audits).
- Default to read-only behavior. Scope crawl to the requested domain; verify external link destinations conservatively without recursively crawling unrelated domains.
- Set crawl limits, timeouts, concurrency budgets and retry policies. Prevent arbitrary internal/private network access and unsafe redirects in URL submission services.
- Treat website content as untrusted data, never as instructions for the analyzer.
- Track discovered, fetched, skipped, blocked and failed pages, and the audit timestamp. Never claim exhaustive coverage when coverage is incomplete.
- Preserve the original evidence excerpt and exact URL (plus section, page number or element locator where available). Do not rely on AI memory as evidence.
- Keep quotations concise and store/report only what is needed to substantiate findings. Avoid unnecessary personal data.
- Prefer deterministic verification whenever possible. Do not invent findings or infer current defect status merely from a historical help article.

## Finding record

Every finding should contain:

| Field | Description |
| --- | --- |
| ID | Stable identifier for deduplication and comparison across audits |
| Category / type | Technical failure, documented limitation, potential inconsistency, clarity issue, etc. |
| Title | Specific concise description |
| Evidence | One or more source URLs, excerpts, locators, capture timestamps |
| Scope | Affected page, feature, product version, locale, journey or user type |
| Observation | What is actually established by the evidence |
| Impact | Why it matters for visitors or the organization |
| Recommendation | Concrete corrective action |
| Severity | Defined by likely impact, independent of confidence |
| Confidence | Verified, probable, uncertain, or unverified |
| Status | Observed, documented, historical/resolved, needs review, or not applicable |
| Verification method | HTTP check, graph calculation, source comparison, manual/authorized test, etc. |

Example: a homepage claims 180+ integrations while a pricing page claims 200+. Report the observed difference as a verified public-message inconsistency when no clear scope/date explanation reconciles it, not a proven false statement; both lower bounds could be true. Score the public-information ambiguity based on impact and recommend aligning or explaining the figures. Do not infer the actual integration count.

## Scoring and report design

Before publishing any audit, the AI must complete the [AI report quality checklist](docs/ai-report-checklist.md) against the full report and Free card.

Provide separate audit-type scores (0–100) only where there is sufficient evidence. Identify the tier and assessed scope alongside the score; Free and Pro display identical scores for the same completed scope:
1. Information consistency
2. Information quality / density
3. Product transparency
4. Navigation and discoverability
5. Customer journey friction
6. Technical content integrity
7. Information freshness
8. Information completeness
9. Readability and clarity
10. Human experience (rubric-based assessment)
11. Accessibility (automated checks only)
12. External information verification
13. AI friendliness

Use the shared versioned [audit calibration rubric](docs/audit-calibration.md) and [report card specification](docs/report-card.md). Draft rubric v0.8 retains the formula v0.2 that scores categories and the deduplicated overall union with 25/10/5/1 point deductions, medium and low caps, and high/critical score ceilings; never average category scores to hide material findings. Scores remain provisional pending empirical calibration. A [size-sensitive scoring candidate](docs/large-site-audits.md#experimental-scoring-v03) is separately specified and tested; v0.2 remains the baseline until the candidate passes calibration. Display not assessed where evidence is insufficient, disclose partial coverage, and do not change scores on purchase.

Rubric v0.6 adds [decision-point disclosure, question answerability, rendered-state checks, and deterministic score reconciliation](docs/audit-calibration.md#8-v06-operational-rules). The [Speedbooks-inspired regression cases](docs/calibration/README.md#v06-speedbooks-inspired-regression-extension) are candidate reference labels, not a rescan or validated model benchmark.

Report output should include:
- Executive summary and audit scope/coverage.
- Category scores with methodology and limitations.
- Prioritized findings with direct evidence, impact and actions.
- Known issues and limitations register derived from first-party documentation.
- Customer journey maps and navigation graph.
- Technical failures and affected URLs.
- Information inconsistency comparisons.
- Machine-readable findings export for later re-audits and tracking.

## MVP roadmap (proposed)

**Planning gate:** Finish the product specification and agree the audit-type Free/Pro scope before implementing audit execution. Do not select a technology stack or build infrastructure during this planning step. After the plan is agreed, establish a method for performing and evaluating individual audits, then implement the execution pipeline incrementally. The phases below are future work.

### Phase 1 — Crawl and evidence
- [ ] URL input, safe public-site crawler, sitemap and link discovery.
- [ ] HTML and public PDF text extraction, canonicalization, crawl inventory and evidence storage.
- [ ] Internal link graph, HTTP/anchor checks, broken resource reporting.

### Phase 2 — Evidence-grounded intelligence
- [ ] Extract scoped claims, known issues and limitations.
- [ ] Cross-page comparisons with contradiction verification and deduplication.
- [ ] Structured findings with citation, severity, confidence and uncertainty.
- [ ] Basic navigation and customer journey analysis without external side effects.

### Phase 3 — Reports and evaluation
- [ ] Generate a readable report and structured export.
- [ ] Establish reference test sites with manually labeled findings, including negative examples.
- [ ] Measure crawl coverage, source citation correctness, precision/recall, repeatability, cost, and human correction effort.
- [ ] Test scoring criteria before offering an aggregate quality rating.

### Later
- [ ] Expanded readability, completeness, freshness, and accessibility checks.
- [ ] Recurring audits with change tracking and regression detection.
- [ ] Configurable industry-specific journeys and multilingual comparisons.
- [ ] Commercial validation: test whether organizations or independent software evaluators find the reports useful enough to purchase.
- [ ] Optional customer accounts and dashboard with report history, repeat scans, scheduling, website configuration and package entitlements.
- [ ] Authorized authenticated audits, secure credential vault and per-role evidence isolation; validate on controlled test applications before enabling production.
- [ ] Cross-role comparison, public promises vs. observed product experience, team access and multi-website packages.

## Commercial workflow and automation (future)

The intended commercial model is an automated audit-to-sale pipeline. Build the auditing capability and validate the reports first; automate acquisition, delivery, payments and scheduling later.

### Proposed customer acquisition and delivery

1. Discover candidate public websites that fit a selected target market or accept customer-submitted URLs.
2. Check eligibility, scope, duplicate/recent scans, crawl restrictions and cost budget.
3. Run selected audit types at Pro depth against the accessible website and generate one full report. Track the actual completed scope, coverage, cost and evidence. Free output and Pro unlock are views of this same report by default.
4. Generate a genuine Free report card containing aggregate scores, actual scope, number of verified findings and severity/category distributions, without individual finding content.
5. Where outreach is permitted, send the business a concise email with the Free report and a link to its audit landing page. If outreach is not permitted, do not send; offer self-service URL submission, opt-in marketing or other compliant acquisition channels instead.
6. On the landing page, show the Free results, available audit types, exact Pro deliverables, transparent one-time price and optional recurring plan. Do not claim a finding exists unless supported by evidence.
7. Customer explicitly chooses and pays for a one-time Pro report or subscribes to recurring audits.
8. After successful payment, email the stored Pro report to the verified purchaser address. Guest purchase remains available; registered customers may also save entitled reports in their private dashboard. Run additional checks only if the purchased offer explicitly includes them.
9. For recurring subscribers, re-audit the authorized website on the first of each calendar month during the annual term, compare with previous results and automatically email a dated full Pro report on the first of each month listing newly observed, persistent, resolved and unverifiable findings. Explain scope changes rather than treating an inaccessible page as a resolved issue.

### Self-service scanning and result caching

The website should offer a prominent self-service scan entry point. A visitor enters a public website URL, selects an audit type and initiates a Free scan without needing to wait for outreach. Proposed Free results cache lifetime: up to 24 hours, subject to later cost/freshness testing.

- Normalize and validate the target URL, then look for an eligible cached report with matching domain/URL, audit type, tier, requested scope, locale, crawler/check configuration and audit methodology version.
- On a fresh cache hit, return the previously completed report without starting a new crawl or AI analysis. Reuse shared crawl evidence where safe and sufficiently recent, but do not mix materially different scopes or grant Pro-only results through a Free request.
- Use a standardized report presentation duration per audit type and scope for both cache hits and fresh scans. Set the target based on a representative real scan duration during testing, not a random per-user wait. A cached report can be presented over the same target interval using its completed stages and actual recorded metrics. Clearly indicate that the result is being prepared from a recent audit when cached; never represent old processing as a new crawl or fabricate progress.
- On a cache miss, expired result, incompatible configuration, or unusable prior scan, queue a new full-depth audit and display progress based on actual execution stages. If a fresh scan finishes early, use the same report presentation interval; if it exceeds the target, indicate that work is still in progress rather than claiming completion.
- Store the original data capture timestamp and audit completion timestamp. Returning cached data must not change either timestamp or extend the cache window. Clearly label cached results and their age on the result page and exported report; distinguish report generation from actual source capture.
- Suggested Free scan notice: "Free scans may use cached website data collected within the past 24 hours. Results may not reflect more recent changes. Last scanned: [timestamp]."
- Coalesce concurrent equivalent requests into a single in-flight job to avoid duplicate scans. Do not cache failures as successful reports. Track partial coverage and errors, and invalidate results when relevant rules change.
- A one-time Pro purchase unlocks the existing report by default. Annual monitoring subscribers receive an immediate full report and fresh audits on the first of each calendar month during the subscription term. Registered customers may request a fresh rescan subject to package entitlements, authorization, scope and budget; never silently charge for an additional scan. Never label reused old evidence as freshly collected.
- Store public-site results and private/customer-specific report data separately; enforce report access and tier permissions. Apply retention and deletion policies, and do not expose another customer's private results or personal data via cache reuse.
- Measure cache hit rate, avoided crawling/AI costs, report age, presentation duration, completion/abandonment rates and stale-result complaints. Use the same presentation target by default; exact timing is open until measured.


### Free result card and locked Pro report

One full completed audit produces two views:

- Free result card: target, timestamp/cache notice, actual coverage, scores where supported, severity distribution and verified finding counts by audit type. No finding titles, descriptions, evidence, affected URLs, or recommendations.
- Pro: deliver the complete already-generated findings, evidence, prioritized recommendations and report export by email after confirmed payment. Use the same visual report structure in the emailed PDF, with detailed sections.
- Counts must reconcile and be based on actual deduplicated findings. Unverified checks do not count as confirmed problems; intentional limitations are not automatically scored as defects. No hidden-content promise if no findings exist.
- Enforce entitlement server-side: never send protected content in Free HTML, browser payloads, client storage or hidden UI. Deliver paid content only through verified purchaser email, tightly scoped expiring download tokens, or an authorized registered customer's private report view. No public full-report route. Private audit data never enters the public Free card or shared public result cache.
- Visual reference and contract: [Report card specification](docs/report-card.md).

**Commercial implication:** Full-depth analysis is now incurred before purchase, even if the visitor never upgrades. Measure the complete pre-purchase audit cost and conversion economics before scaling automatic outreach. Caching, shared evidence and duplicate-job prevention are especially important.


### Proposed pricing model

The following are existing public-audit offer hypotheses, not prices for the new authenticated or multi-website account packages. See [package proposal](docs/customer-platform.md#packages-and-entitlements).

| Offer | Price | Entitlement |
| --- | ---: | --- |
| Free | EUR 0 | Existing summary-only report card showing aggregate findings and scores |
| Full Pro report | EUR 49.95 one-time | Unlock the complete already-generated full website audit across applicable selected audit types, evidence, recommendations and export; no subscription |
| Monthly monitoring (12-month commitment) | EUR 29.95 per month | Full report unlocked immediately after payment, followed by a fresh full report on the first day of each calendar month during the annual term; changes since the prior report included |

- Monthly billing with a fixed 12-month initial commitment: 12 payments of EUR 29.95, total EUR 359.40 for the initial term (tax display/treatment to be decided before launch). This is not a monthly-cancellable subscription offer.
- Show the monthly price, full annual commitment and total prominently next to the selection/purchase action. Do not frame the subscription as a EUR 29.95 one-off alternative. One-time Pro never enrolls the buyer into recurring billing.
- Each existing single-website monitoring subscription covers exactly one registered website (existing offer rule) and agreed full-audit scope. Multiple websites require separate subscriptions. Scope limits, applicable/unassessed audit categories and report delivery commitments still apply. The offer is not an unlimited crawl of arbitrary targets.
- On successful subscription activation, immediately unlock a valid available full report; if none exists, start the first scan and disclose its real completion status. Do not imply previous data is fresh. On the first day of every calendar month within the active term, automatically deliver a fresh full report and change comparison by email to the customer's verified report recipient. Schedule the fresh audit to meet that delivery date and show its real capture/completion timestamps. If activation is on the first, the initial report also satisfies that day's delivery; do not generate or count a duplicate. This yields 12–13 distinct reports over a full annual term depending on activation date. Proposed delivery format: complete PDF report attached to the email, with a concise change summary. Guest customers retain email-only delivery; use a time-limited, recipient-scoped download link if attachment delivery is impractical, without requiring an account. Registered customers may also access entitled historical reports in the private dashboard. Send once per website/subscription/billing-period using an idempotency key. For incomplete or failed runs, email an accurate status and deliver the completed report when available without claiming old data is fresh. Scheduling timezone, final delivery format, renewal/termination rules and taxes remain open for validation before selling.
- Annual monitoring price is EUR 240 less than buying 12 one-time reports at the proposed price (EUR 599.40). This is a comparison of proposed prices, not a proven commercial result.
- Validate final billing, cancellation, renewal and refund rules for the chosen customer market before launch; no payments or subscriptions are implemented in this planning change.

### Customer experience: guest and registered (expanded direction)

- **Guest:** no account required for public URL submission, Free summaries, guest checkout or email delivery of purchased reports. Full public-audit reports retain the PDF evidence and recommendations, not just a portal link.
- **Registered:** optional secure login and private customer dashboard with saved websites, entitled report history, rescans, change comparisons, schedule controls, billing/package management and authorized target access profiles. Do not require registration for the existing guest offers. Detailed product and security planning: [Customer platform](docs/customer-platform.md).
- The service still needs a minimal internal subscription record: website/scope, verified delivery email, payment-provider customer/subscription reference, transaction/entitlement status, next scheduled delivery, cancellation request and confirmed effective date, and report delivery history. Minimize retention and access, secure admin-only operations and never store raw card credentials. Accountless checkout eliminates customer passwords and login sessions but does not eliminate risks to stored email, payment metadata, report delivery or internal administration.
- Cancellation requests are accepted by email. Verify the requesting address or otherwise verify ownership through a safe, minimal process if it differs; acknowledge receipt, explain the effective end date under the disclosed commitment and applicable terms, prevent unintended renewal/charges, record the request and disable scheduling when entitlement ends. Do not silently drop requests or demand a customer account. Review applicable cancellation requirements for the intended market before launch; email-only cancellation is a proposed operational method rather than a legal compliance determination. Registered customers should also be able to manage cancellation through their account; retain an accountless cancellation route for guest purchasers. Any additional required cancellation channels must be supported.
- Separate payment processing from website submission; payment-related account handling is owned by the payment provider if applicable, not this service. Admin/operator access is separate from the public product.

### Outreach controls
- Do not assume a publicly listed business email address constitutes permission to send advertising.
- For Dutch recipients, consent is the default for commercial email, with narrow statutory exceptions (e.g. properly designated and published business contact channels used for their intended purpose, or qualifying existing-customer offers). See [ACM guidance](https://www.acm.nl/nl/verkoop-aan-consumenten/reclame-en-verleiden/spam-voorkomen-uw-reclame) and [Telecommunications Act article 11.7](https://wetpunt.nl/wetten/BWBR0009950/11.7). Verify applicable requirements before activating outreach or entering other jurisdictions.
- Require a documented permission basis and evidence before sending; identify the sender clearly, include a free and simple opt-out, maintain suppression lists and respect withdrawal. No bulk unsolicited emailing or use of contact forms to bypass restrictions.
- Apply duplicate prevention, frequency limits, moderation of claims, data minimization, secure report access and deterministic send gating. Do not expose a prospect's audit report publicly by default.
- Begin with a manually reviewed, compliant pilot and validate report quality, cost and customer interest before unattended automation.

### Commercial validation and metrics
- Measure cost per completed pre-purchase full-depth scan, cache retrieval, Pro report unlock, and any separately requested new scan (crawl, AI, storage and delivery), eligible outreach rate, report engagement, Free-to-Pro conversion and refund/support rate.
- Track recurring scan cost, subscriptions retained, cancellations and meaningful changes per report.
- Account for payment fees and acquisition costs before evaluating contribution margin. A EUR 49.95 one-time sale and EUR 29.95/month annual subscription are pricing hypotheses, not proof of profitability.
- Test one audit type and pricing offer first; keep sales and subscription infrastructure independent from the audit engine.


## Open decisions
- Technical stack, model provider, crawl/rendering strategy, storage and report format.
- Crawl size/cost limits and target response time.
- Calibrate the initial common scoring rubric and per-audit severity criteria; validate repeatability across sites and models.
- Initial target customer, price validation for the proposed full-report and annual monitoring offers, per-website scope, taxes, renewal rules and optional independently priced audit types.
- Execution scope limits, upgrade/reuse rules and additional export formats per audit type.
- Which independent audit type to validate and release first; how to perform prototype audits before committing to a production architecture.
- Privacy and evidence retention policy.
- Registered package prices, quotas, rescan/retention limits, account and team permissions, report import, and subscription downgrade behavior.
- Authenticated audit methodology, approved login flows, secret storage approach, authorization and data-handling controls, and private report delivery.

The first version should optimize for evidence quality and reproducibility, not breadth, polished appearance, or the number of issues reported. A shorter report with substantiated findings is preferable to a long report containing unverified claims.
