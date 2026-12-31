# Website Intelligence Audit

**Status:** Planning / research. No implementation yet.

An evidence-based website auditing tool that evaluates the consistency, clarity, completeness, discoverability, and usefulness of the information an organization publishes. The tool should accept a public website URL, inspect its accessible pages and documents, and produce an actionable report of findings with direct source evidence.

Unlike conventional SEO or security scanners, the primary focus is the quality of the information and the effort required for a real visitor to accomplish an objective.

## Product objectives

- Discover issues and contradictions that organizations may not know exist.
- Extract known problems, limitations, and workarounds disclosed in their own documentation.
- Quantify how difficult it is to find information and complete common customer journeys.
- Provide actionable, source-linked findings rather than generic AI advice.
- Make the audit repeatable, testable, and suitable for automated delivery.

## Audit checklist

### 1. Information consistency
- [ ] Conflicting prices, subscription terms, billing periods, and conditions.
- [ ] Conflicting product features, capabilities, supported platforms and integrations.
- [ ] Inconsistent customer counts, company statistics, contact details, and opening hours.
- [ ] Conflicting delivery times, service commitments, refund and cancellation policies.
- [ ] Marketing claims contradicted or qualified by technical documentation.
- [ ] Conflicting explanations of the same procedure.
- [ ] Inconsistent translations and language versions.
- [ ] Validate whether differences actually contradict each other or reflect product editions, geography, dates, distinct definitions, or compatible lower bounds.

### 2. Information quality
- [ ] Information density and useful information per passage.
- [ ] Unnecessary repetition, vague statements, and unsupported promotional claims.
- [ ] Unexplained jargon and ambiguous terminology.
- [ ] Incomplete explanations, missing prerequisites, and missing examples.
- [ ] Content promising an answer without actually providing it.
- [ ] Separate factual information from promotional language.
- [ ] Identify redundant content that adds no materially useful information for the intended audience.

### 3. Self-disclosed known issues and limitations
- [ ] Documented bugs, errors, failure conditions, and troubleshooting instructions.
- [ ] Missing features and unsupported configurations.
- [ ] Compatibility limitations and third-party dependencies.
- [ ] Required workarounds, manual interventions, and support dependencies.
- [ ] Announced or unreleased features.
- [ ] Documented data-integrity risks.
- [ ] Extract source, affected product/edition/version, trigger, impact, workaround, and documented resolution status when available.
- [ ] Distinguish documented issues from confirmed current bugs, intentional product restrictions, normal configuration requirements, and historical/resolved problems.

### 4. Navigation and discoverability
- [ ] Build an internal link graph from the homepage and sitemap.
- [ ] Calculate shortest click paths to important information.
- [ ] Detect orphaned pages, navigation dead ends, redundant intermediate pages, and duplicate-purpose pages.
- [ ] Find misleading or unclear link labels and inconsistent menus.
- [ ] Identify important information buried in unrelated sections or only readily accessible through search.
- [ ] Evaluate semantic discoverability: whether a visitor can infer which link to follow, not merely whether a short path exists.
- [ ] Distinguish link distance from actual interaction count, including expanding menus and scrolling.

### 5. Customer journey friction
Evaluate journeys from a stated starting point, such as the homepage, for:
- [ ] Account creation, purchase, and demo requests.
- [ ] Finding pricing and comparing plans.
- [ ] Upgrading, downgrading, and cancelling a subscription.
- [ ] Requesting support, refunds, and reporting problems.
- [ ] Exporting data and deleting an account.

Record navigation steps, clicks, required fields, manual actions, channel switches, authentication requirements, staff dependencies, and whether self-service completion is available. Compare corresponding journeys (e.g. subscribe vs. cancel). Separate verified steps from untested or account-gated steps. Never create accounts, submit forms, make purchases, or cancel subscriptions without authorization.

### 6. Technical content integrity
- [ ] Broken internal and external links, missing images, inaccessible documents, and broken anchors.
- [ ] HTTP errors, redirect chains/loops, and empty pages.
- [ ] Duplicate content and sitemap discrepancies.
- [ ] Missing page titles and incorrect or absent language declarations.
- [ ] Distinguish confirmed failures from rate limiting, authentication walls, bot defenses, transient errors, and unsupported content formats.

### 7. Information freshness
- [ ] Expired offers, outdated screenshots, obsolete software versions.
- [ ] Past events presented as upcoming.
- [ ] Superseded documentation, outdated pricing, and discontinued products.
- [ ] Old known issues without resolution status.
- [ ] Documentation inconsistent with newer product announcements.
- [ ] Treat missing timestamps as unknown, not proof of stale content.

### 8. Information completeness
- [ ] Missing pricing details, additional costs, and subscription commitments.
- [ ] Missing requirements and incomplete feature comparisons.
- [ ] Unclear service boundaries and missing cancellation or support instructions.
- [ ] Unanswered questions implied by other content.
- [ ] Distinguish information not found within the crawl from information confirmed absent.

### 9. Readability and clarity
- [ ] Spelling and grammatical mistakes.
- [ ] Unnecessarily complex sentences or inconsistent terminology.
- [ ] Ambiguous calls to action and unclear headings.
- [ ] Poorly structured procedures and excessively long paragraphs.
- [ ] Inconsistent translations.
- [ ] Reading difficulty relative to the intended audience.

### 10. Accessibility
- [ ] Missing alternative text and form labels.
- [ ] Insufficient contrast and incorrect heading structure.
- [ ] Keyboard navigation and unclear accessible names.
- [ ] Mobile usability problems.
- [ ] Report automated accessibility checks separately from general navigation usability; do not claim comprehensive accessibility compliance from automated tests alone.

## Architecture concept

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
- Respect robots.txt, applicable access restrictions, rate limits and public access boundaries. Do not circumvent authentication or access controls.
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

Example: a homepage claims 180+ integrations while a pricing page claims 200+. Report the difference as a potential scope or documentation inconsistency, not a proven false statement; both lower bounds could be true. Recommend explaining the scope or using an authoritative count.

## Scoring and report design

Provide separate category scores (0–100) only where there is sufficient evidence:
1. Information consistency
2. Information quality / density
3. Product transparency
4. Navigation and discoverability
5. Customer journey friction
6. Technical content integrity
7. Information freshness
8. Information completeness
9. Readability and clarity
10. Accessibility (automated checks only)

An overall score may eventually be derived from documented category weights. Scores must be traceable to measurable criteria, finding severity, applicable checks and crawl coverage; do not present arbitrary AI-generated ratings as objective measurements. Show not assessed / insufficient evidence instead of a forced score. Establish weighting and thresholds through reference audits and repeatability testing.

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

## Open decisions
- Technical stack, model provider, crawl/rendering strategy, storage and report format.
- Crawl size/cost limits and target response time.
- Category scoring rubric and severity definitions.
- Initial target customer and pricing.
- Privacy and evidence retention policy.

The first version should optimize for evidence quality and reproducibility, not breadth, polished appearance, or the number of issues reported. A shorter report with substantiated findings is preferable to a long report containing unverified claims.
