# Website Intelligence Audit

**Status:** Planning / research. No implementation yet.

An evidence-based website auditing tool that evaluates the consistency, clarity, completeness, discoverability, and usefulness of the information an organization publishes. The tool should accept a public website URL, inspect its accessible pages and documents, and produce an actionable report of findings with direct source evidence.

**Long-term product direction:** A digital intelligence and assurance platform, beginning with public website audits and expanding into explicitly authorized authenticated web applications, SaaS products and customer portals. Keep accountless public scans and guest purchases, and add an optional customer account with report history, rescans, scheduled monitoring, secure access profiles and higher-capability packages. See [Customer platform and authenticated audits](docs/customer-platform.md). The project name remains a working title.

Unlike conventional SEO or security scanners, the primary focus is the quality of the information and the effort required for a real visitor to accomplish an objective.

## Product integrity principle (confirmed, non-negotiable)

**Never mislead customers to improve marketing or conversion.** Every displayed audit result, finding count, score, timestamp, coverage figure, progress indicator and claim of completed work must be supported by actual recorded evidence or execution state. Never invent results, fake progress, present cached data as freshly scanned, hide material limitations, or imply unopened/unauthorized/unreleased modules contain findings. An unrun check is not assessed; zero verified findings means zero, not hidden problems and not proof of perfection. Clearly label illustrative/demo data as such and isolate it from live customer results. Honest upgrade previews describe explicitly what is locked, available, or still requires an authorized scan; do not manufacture urgency, a problem count or promotional claims. Apply the same rule across the website, marketing, outreach, reports, exports, dashboard and API. If commercial goals conflict with evidence integrity, evidence integrity wins. See [package integrity rules](docs/packages.md#product-integrity-release-gate).

## Legal and first-party service planning

See [legal planning and draft policies](legal/README.md) for Netherlands/EU terms, privacy, cookies, acceptable use, withdrawal/refunds, DPA and compliance checklist. These are drafts only, not implemented or effective. **Confirmed:** external AI for eligible public page evidence, and own local AI exclusively for authenticated pages, private/mixed evidence and API testing. No outside sharing of customer account or private/API data, no customer information sharing for advertising or marketing, and no data sales. Other outside-service proposals (payment, hosting, email, authentication and integrations) remain blocked pending feasibility or explicit owner-approved exceptions; see [first-party policy](legal/first-party-policy.md) and [AI processing and model routing](docs/ai-processing.md). Legally required disclosures remain limited to lawful necessity; never publish an unverified claim about actual data flows.

See [confirmed decisions and open gates](docs/project-decisions.md) for cross-document authority and remaining decisions.

## Optional scan improvement and automatic deletion

After finalizing a scan, retain the finalized report card and all finalized report content behind the correct entitlements, not the raw crawl. Automatically delete temporary scan data when no genuine learning opportunity exists. Only when a useful, privacy-safe improvement opportunity exists, offer an eligible registered customer a voluntary choice: Yes permits locally anonymized internal learning and adds one free scan credit; No/dismissal/expiry deletes temporary data and does not affect the final report or entitlements. Delete raw data even after Yes; retain only demonstrably anonymous learning artifacts. No external learning processing, no customer-data model training, marketing or sale. See [scan improvement policy](docs/scan-improvement.md); reward/consent and retention implementation are legal/technical release gates.

**Development and production model selection:** Any suitable available model may be tested with synthetic/sanitized or independently verified eligible public test data. Keep models configurable by environment, module and task. In production authorized operators may switch approved models and providers with existing adapters through a validated configuration-only change, without rewriting module logic or deploying a new build. New runs use the selected configuration; in-flight and historical reports preserve their original configuration and results. Real private/authenticated/API or mixed customer data stays local-only in every environment. See [model configuration and routing](docs/ai-processing.md#configurable-models-and-development-freedom-confirmed).

## Product objectives

- Discover issues and contradictions that organizations may not know exist.
- Extract known problems, limitations, and workarounds disclosed in their own documentation.
- Quantify how difficult it is to find information and complete common customer journeys.
- Provide actionable, source-linked findings rather than generic AI advice.
- Make the audit repeatable, testable, and suitable for automated delivery.

## Independent audit modules

Each module is an independently selectable, runnable and sellable product with four confirmed customer packages: **Free, Pro, Business, Enterprise**. Each has a progressive report card and the next package's locked preview. Package module availability, capabilities, scan usage, private-scope access and workspace entitlements are separately governed; see [package and report-card specification](docs/packages.md). A customer supplies the required target(s), scope, authorization and other applicable inputs, chooses an entitled module and receives a scoped report once the module is released. They do not have to purchase other modules.

### Package and report visibility rules

- **Free:** A summary-only report card showing the target, scan date and coverage, audit scores, verified finding counts, and severity distribution. No individual finding content is disclosed. For an offered public Free-to-Pro run, the engine executes at the same full agreed public scope; Free controls report visibility, not evidence depth. This is not authorization to pre-run private or unreleased advanced modules.
- **Pro:** Unlock the comprehensive evidence-backed register already generated for the selected audit within its actual completed scope, with prioritized remediation and detailed report/export. Additional or fresh scans may be offered separately; Pro does not guarantee a complete crawl or a minimum number of findings.
- **Business:** adds entitled authorized product/private-page reporting, profile comparisons and advanced business capability sections when released and authorized.
- **Enterprise:** adds contracted advanced analysis, portfolio and management reporting and enterprise capabilities; no next-tier preview above Enterprise.
- All packages use the same evidence, confidence and quality standards for a comparable run. Higher package views are cumulative for the same entitled scope; the Free summary must accurately represent the underlying completed audit. New scope can require a new scan, rather than an unlock.
- Set actual execution and report visibility limits per module (pages, URLs, documents, journeys, findings, AI budget or report detail as appropriate). Numeric limits remain open until cost and quality testing. A bounded crawl must not be presented as exhaustive; disclose analyzed and excluded scope.
- A website may run one audit, several selected audits, or eventually a bundled full Website Intelligence Audit. A shared website crawl/evidence index may be reused by separate audits, subject to freshness, permissions, scope and cost; each audit can also obtain the inputs it needs independently.
- Maintain immutable module run records with findings, scores, actual scope, status and costs. Generate distinct package-specific report projections and track entitlement separately. Same-run scores and data do not change by tier; new scope requires a new run. Avoid forcing an overall website score when only individual audits were selected.
- Future upgrade flow: Free → Pro → Business → Enterprise. Each report card shows only the immediately next tier's protected section descriptions and appropriate upgrade CTA (Enterprise has no higher tier). Reuse valid prior evidence where permitted; distinguish locked completed findings from unrun or unauthorized analyses. No automatic charge or unsolicited follow-up.
- Initial release can introduce modules individually; do not require all seventeen proposed modules to be implemented before testing one paid audit.

## Audit modules

The customer-facing audit catalog is organized into seventeen proposed professional modules across four product families. The first six remain the planned public-audit foundation; the other eleven expand product, market and assurance capabilities and require separate validation. The former 13 audit types (A01–A13) are retained as internal check groups within M01–M06, not separate products; M07–M17 define additional provisional checks. Each linked file contains its objective, evidence requirements, test checklists and deliverables. See the [complete module index and shared execution contract](modules/README.md).

| Product family | Modules |
| --- | --- |
| **Website Intelligence** | [AI Readiness & Discoverability](modules/ai-readiness.md); [Human Experience & Accessibility](modules/human-experience.md); [Information Quality & Completeness](modules/information-quality.md); [Information Consistency & Verification](modules/information-integrity.md); [Product Transparency & Disclosure](modules/product-transparency.md); [Technical Content Reliability](modules/technical-reliability.md); [Digital Performance Intelligence](modules/digital-performance.md) |
| **Product Intelligence** | [Product Functionality Assurance](modules/product-functionality.md); [Subscription & Entitlement Intelligence](modules/subscription-entitlements.md); [Commercial Experience Intelligence](modules/commercial-experience.md) |
| **Market Intelligence** | [Competitive Intelligence](modules/competitive-intelligence.md); [Localization & Market Readiness](modules/localization-market-readiness.md); [Brand & Communication Intelligence](modules/brand-communication.md); [Digital Presence & Local Visibility](modules/digital-presence.md) |
| **Digital Assurance** | [Privacy & Compliance Readiness](modules/privacy-compliance-readiness.md); [Security Posture Assessment](modules/security-posture.md); [Digital Regression Intelligence](modules/digital-regression.md) |

Enterprise cross-module capabilities include portfolio management, authorized login profiles, custom scenarios, benchmarks, reporting and integrations. See [enterprise platform](docs/enterprise-platform.md).

The current baseline applies to anonymous public communication and observed public behavior; authenticated scope is a future separately calibrated extension. Free and Pro retain the same analysis depth. Module grouping and aggregation are proposals to validate; existing A-group evidence and scoring rules remain unchanged.

## Product emphasis

Human Experience & Accessibility and AI Readiness & Discoverability are complementary visitor-perspective modules. Information Quality & Completeness, Information Consistency & Verification, Product Transparency & Disclosure, and Technical Content Reliability address the content, communication and technical evidence behind those experiences. Commercial prioritization still requires customer validation; no audit weights are changed merely because a type is considered important.

## Architecture concept

**Mandatory shared UI design system:** One style across every page. Reuse shared CSS classes, design tokens and Blazor components; no page-specific styling classes/stylesheets or ad hoc inline styling. See [shared design system](docs/design-system.md) and [repository instructions](AGENTS.md). Plan a [first-party administration portal](docs/admin-portal.md) for efficient operations, model/config management, quality, billing and exception-based support.

**AI-led execution and self-service:** AI is the central scan analysis/planning engine, with first-party .NET tools enforcing scope, evidence validation and deterministic scoring. See [scanning engine](docs/scanning-engine.md). The technical [database design](docs/database-design.md) is delegated for implementation planning. The [customer platform](docs/customer-platform.md#self-service-by-default-confirmed) prioritizes routine self-service and automated guidance, with clear human exception/escalation paths.

**Confirmed security design direction:** security and privacy by design, zero-trust authorization, first-party security operation, cryptographic agility and post-quantum readiness. Prefer supported hybrid TLS key exchange where verified compatible; adopt additional PQ primitives only after validation. Fundamental security applies across all four packages. See [security architecture and release gates](docs/security-architecture.md); no deployed or quantum-proof protection is claimed.

**Confirmed technical foundation:** C# and .NET, deployed using Docker containers, with a self-operated MySQL database in its own Docker container and persistent storage. The planned initial architecture is a modular ASP.NET Core application with independently scalable scan workers; .NET 10 LTS, Blazor and Docker Compose are the starting design. See [technology stack and deployment plan](docs/technology-stack.md) for selections, container boundaries and validation gates. No implementation or third-party hosting approval is implied.

Each module exposes an execution contract: module and constituent check-group IDs, requested/authorized scope, evidence inputs and provenance, applicable checks, execution budget, findings, coverage, score when supported, and immutable run outputs. Separately record package and authorized report projection. Model routing follows [AI processing](docs/ai-processing.md), independent of price or package. Isolate audit logic so an individual audit can run and be tested without running unrelated analyses. Tier configuration controls report visibility and deliverables; shared crawling and evidence processing are reusable infrastructure, not a requirement to execute every audit.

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
6. Classify and minimize evidence; enforce [AI model routing](docs/ai-processing.md) before extracting atomic, scoped claims and issue candidates. Eligible public page evidence may use approved external AI; authenticated/private/mixed evidence and actual API testing use own local AI only. Secrets stay outside all prompts.
7. Compare related claims across different sources; verify evidence and account for differing dates, product variants, definitions and conditional wording.
8. Consolidate duplicate findings and record uncertainty.
9. Generate a report and retain sufficient evidence to reproduce its findings.

### Crawl boundaries and reliability

- **Mandatory anonymous access verification (v0.8):** use search results and metadata for discovery, not proof of human-visible content. Open each page counted as human-content inspected, verify the final rendered state, and test key objectives on desktop and mobile. Report search-only, access-gated, preview and untested states separately; see [anonymous access and evidence verification](docs/audit-calibration.md#10-v08--anonymous-access-and-evidence-verification).
- Follow the [large-site audit protocol](docs/large-site-audits.md): inventory separately from inspection, stratify templates and critical journeys, retain both raw link targets and normalized page entities, compare displayed content with actionable link destinations, and report verified occurrences without extrapolating.
- Respect robots.txt, applicable access restrictions, rate limits and public access boundaries. Do not circumvent authentication or access controls. Future private-page audits use only expressly authorized test credentials and approved scope, with isolated execution and secret handling; see [authenticated audit boundaries](docs/customer-platform.md#authorized-authenticated-audits).
- Default to read-only behavior. Scope crawl to explicitly declared targets; verify external link destinations conservatively without recursively crawling unrelated domains. Modules such as M10/M17 may declare permitted public comparison sources, but do not grant unrestricted crawling or outside-source API use. An explicitly authorized API target is a separate local-only test scope, not an external processing provider.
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

Before publishing a public foundation audit, complete the [AI report quality checklist](docs/ai-report-checklist.md) against the immutable run and applicable package report projections. Expansion/private scopes require validated module-specific QA in addition to shared integrity, routing and access gates.

Provide internal check-group scores (A01–A13, 0–100) where supported, preserving existing evidence rules and calibration fixtures. The proposed customer-facing foundation module scores aggregate the eligible deduplicated findings for each M01–M06 module using the existing formula, not averages. M07–M17 are separately gated; their numerical scores remain not assessed until new measurement, severity, evidence and coverage criteria are validated. A validated scoped evidence report may be offered without a numeric score after applicable release gates. Do not mix expansion modules into baseline overall scores. Validate module-score coverage and aggregation before release; do not disguise missing constituent coverage. M01 preserves A13 policy-only readiness rules. Free and Pro display identical scores for the same completed scope. See [module scoring contract](modules/README.md#common-module-contract).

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

**Planning gate:** Finish the product specification and agree the module/package scopes before implementing audit execution. The C#/.NET, Docker and MySQL foundation is now agreed; do not build infrastructure or application code until implementation is authorized. After the plan is agreed, establish a method for performing and evaluating individual audits, then implement the execution pipeline incrementally. The phases below are future work.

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
- [ ] Pilot M07 Product Functionality Assurance on explicitly authorized controlled test apps after the secure private-audit gate; incrementally validate remaining expansion modules and enterprise capabilities (see [enterprise platform](docs/enterprise-platform.md)).

## Commercial workflow and automation (future)

The intended commercial model is an automated audit-to-sale pipeline. Build the auditing capability and validate the reports first; automate acquisition, delivery, payments and scheduling later.

### Proposed public customer acquisition and delivery

This workflow applies only to offered public anonymous audits with a permitted public Free-to-Pro path; it does not run or deliver unauthorized private/advanced reports. Payment, email and other external dependencies must satisfy the [first-party policy](legal/first-party-policy.md) before implementation.

1. Discover candidate public websites that fit a selected target market or accept customer-submitted URLs.
2. Check eligibility, scope, duplicate/recent scans, crawl restrictions and cost budget.
3. Run selected modules at Pro depth against the accessible website and generate one full report. Track the actual completed scope, coverage, cost and evidence. Free output and Pro unlock are views of this same report by default.
4. Generate a genuine Free report card containing aggregate scores, actual scope, number of verified findings and severity/category distributions, without individual finding content.
5. Where outreach is permitted, send the business a concise email with the Free report and a link to its audit landing page. If outreach is not permitted, do not send; offer self-service URL submission, opt-in marketing or other compliant acquisition channels instead.
6. On the landing page, show the Free results, available modules, exact Pro deliverables, transparent one-time price and optional recurring plan. Do not claim a finding exists unless supported by evidence.
7. Customer explicitly chooses and pays for a one-time Pro report or subscribes to recurring audits.
8. After successful payment, email the stored Pro report to the verified purchaser address. Guest purchase remains available; registered customers may also save entitled reports in their private dashboard. Run additional checks only if the purchased offer explicitly includes them.
9. For recurring subscribers, re-audit the authorized website on the first of each calendar month during the annual term, compare with previous results and automatically email a dated full Pro report on the first of each month listing newly observed, persistent, resolved and unverifiable findings. Explain scope changes rather than treating an inaccessible page as a resolved issue.

### Self-service scanning and result caching

The website should offer a prominent self-service scan entry point. A visitor enters a public website URL, selects a module and initiates a Free scan without needing to wait for outreach. Proposed Free results cache lifetime: up to 24 hours, subject to later cost/freshness testing.

- Normalize and validate the target URL, then look for an eligible cached report with matching domain/URL, module, actual execution scope, locale, crawler/check/model-routing configuration and audit methodology version. Do not key an immutable public run solely by report-visibility tier; enforce per-report entitlements independently when projecting Free/Pro.
- On a fresh cache hit, return the previously completed report without starting a new crawl or AI analysis. Reuse shared crawl evidence where safe and sufficiently recent, but do not mix materially different scopes or grant Pro-only results through a Free request.
- Present cached results promptly with their actual capture date and cache notice; do not extend the wait merely to imitate a fresh scan. Any real report preparation has its own accurate status; stage/metrics from the cached audit are historical, not running progress.
- On a cache miss, expired result, incompatible configuration, or unusable prior scan, queue a new full-depth audit and display progress based on actual execution stages. Show the validated result when ready; if execution exceeds an estimated target, indicate that work is still in progress rather than claiming completion.
- Store the original data capture timestamp and audit completion timestamp. Returning cached data must not change either timestamp or extend the cache window. Clearly label cached results and their age on the result page and exported report; distinguish report generation from actual source capture.
- Suggested Free scan notice: "Free scans may use cached website data collected within the past 24 hours. Results may not reflect more recent changes. Last scanned: [timestamp]."
- Coalesce concurrent equivalent requests into a single in-flight job to avoid duplicate scans. Do not cache failures as successful reports. Track partial coverage and errors, and invalidate results when relevant rules change.
- A one-time Pro purchase unlocks the existing report by default. Annual monitoring subscribers receive an immediate full report and fresh audits on the first of each calendar month during the subscription term. Registered customers may request a fresh rescan subject to package entitlements, authorization, scope and budget; never silently charge for an additional scan. Never label reused old evidence as freshly collected.
- Store finalized public report results and private/customer-specific reports separately; enforce report access and tier permissions. Reuse eligible final reports, not a persistent raw crawl. Delete temporary evidence after finalization except the strictly bounded pending improvement offer or authorized in-flight job under [scan improvement policy](docs/scan-improvement.md). Never expose another customer's private results or personal data via cache reuse.
- Measure cache hit rate, avoided crawling/AI costs, report age, presentation duration, completion/abandonment rates and stale-result complaints. Estimate fresh run duration from measurements; do not artificially delay ready reports or fabricate timing.


### Progressive package report cards

Each of the four confirmed packages has its own [report-card specification](docs/packages.md).

- Free → summary-only public report, with locked Pro details.
- Pro → full entitled public findings and action plan, with locked Business capability preview.
- Business → entitled public and authorized private/product findings and comparisons, with locked Enterprise capability preview.
- Enterprise → contracted advanced and portfolio reporting, no higher-tier lock.
- Existing Free-to-Pro public reports are two visibility projections of the same completed run. The same principles apply to any shared authorized evidence across package views: preserve scores, counts, coverage and original timestamps. New modules/profiles/scope may require new authorized scans. Never imply that unrun or inaccessible content contains findings.
- Enforce package and per-report scope authorization server-side; never transmit locked content in client payloads or exports, and never expose private report data in public cards. No misleading locks for zero-finding sections.

**Commercial implication:** Existing offered Free public scans incur full-depth analysis before purchase. Measure pre-purchase audit cost and conversion economics. Do not pre-execute private or advanced analyses solely to populate upgrade previews; confirm authorization, scope and entitlement first.

### Proposed pricing model

The following are existing public-audit offer hypotheses, not prices for the new authenticated or multi-website account packages. See [package proposal](docs/customer-platform.md#packages-and-entitlements).

| Offer | Price | Entitlement |
| --- | ---: | --- |
| Free | EUR 0 | Existing summary-only report card showing aggregate findings and scores |
| Full Pro report | EUR 49.95 one-time | Unlock the complete already-generated full website audit across applicable selected modules, evidence, recommendations and export; no subscription |
| Monthly monitoring (12-month commitment) | EUR 29.95 per month | Full report unlocked immediately after payment, followed by a fresh full report on the first day of each calendar month during the annual term; changes since the prior report included |

- Monthly billing with a fixed 12-month initial commitment: 12 payments of EUR 29.95, total EUR 359.40 for the initial term (tax display/treatment to be decided before launch). This is not a monthly-cancellable subscription offer.
- Show the monthly price, full annual commitment and total prominently next to the selection/purchase action. Do not frame the subscription as a EUR 29.95 one-off alternative. One-time Pro never enrolls the buyer into recurring billing.
- Each existing single-website monitoring subscription covers exactly one registered website (existing offer rule) and agreed full-audit scope. Multiple websites under this historical single-site offer require separate subscriptions; future Business/Enterprise multi-site entitlements are separate and unpriced. Scope limits, applicable/unassessed audit categories and report delivery commitments still apply. The offer is not an unlimited crawl of arbitrary targets.
- On successful subscription activation, immediately unlock a valid available full report; if none exists, start the first scan and disclose its real completion status. Do not imply previous data is fresh. On the first day of every calendar month within the active term, automatically deliver a fresh full report and change comparison by email to the customer's verified report recipient. Schedule the fresh audit to meet that delivery date and show its real capture/completion timestamps. If activation is on the first, the initial report also satisfies that day's delivery; do not generate or count a duplicate. This yields 12–13 distinct reports over a full annual term depending on activation date. Proposed delivery format: complete PDF report attached to the email, with a concise change summary. Guest customers retain email-only delivery; use a time-limited, recipient-scoped download link if attachment delivery is impractical, without requiring an account. Registered customers may also access entitled historical reports in the private dashboard. Send once per website/subscription/billing-period using an idempotency key. For incomplete or failed runs, email an accurate status and deliver the completed report when available without claiming old data is fresh. Scheduling timezone, final delivery format, renewal/termination rules and taxes remain open for validation before selling.
- Annual monitoring price is EUR 240 less than buying 12 one-time reports at the proposed price (EUR 599.40). This is a comparison of proposed prices, not a proven commercial result.
- Validate final billing, cancellation, renewal and refund rules for the chosen customer market before launch; no payments or subscriptions are implemented in this planning change.

### Customer experience: guest and registered (expanded direction)

- **Guest:** no account required for public URL submission, Free summaries, guest checkout or email delivery of purchased reports. Full public-audit reports retain the PDF evidence and recommendations, not just a portal link.
- **Registered:** optional secure login and private customer dashboard with saved websites, entitled report history, rescans, change comparisons, schedule controls, billing/package management and authorized target access profiles. Do not require registration for the existing guest offers. Detailed product and security planning: [Customer platform](docs/customer-platform.md).
- The service still needs a minimal internal subscription record: website/scope, verified delivery email, payment settlement/transaction reference (external provider use remains unapproved), transaction/entitlement status, next scheduled delivery, cancellation request and confirmed effective date, and report delivery history. Minimize retention and access, secure admin-only operations and never store raw card credentials. Accountless checkout eliminates customer passwords and login sessions but does not eliminate risks to stored email, payment metadata, report delivery or internal administration.
- Cancellation requests are accepted by email. Verify the requesting address or otherwise verify ownership through a safe, minimal process if it differs; acknowledge receipt, explain the effective end date under the disclosed commitment and applicable terms, prevent unintended renewal/charges, record the request and disable scheduling when entitlement ends. Do not silently drop requests or demand a customer account. Review applicable cancellation requirements for the intended market before launch; email-only cancellation is not sufficient for applicable online consumer contracts; plan an accessible online withdrawal function, durable acknowledgment, statutory form and online subscription cancellation route for guest and registered users before launch, in addition to email. See [draft withdrawal and refund policy](legal/subscription-withdrawal-refunds.md). Registered customers should also be able to manage cancellation through their account; retain an accountless cancellation route for guest purchasers. Any additional required cancellation channels must be supported.
- Separate payment handling from website submission; the settlement method is unresolved. Do not select or transmit data to an external payment provider without an explicitly approved policy exception. Admin/operator access is separate from the public product.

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
- Test one module and pricing offer first; keep sales and subscription infrastructure independent from the audit engine.


## Open decisions
- Validate remaining [technology stack choices](docs/technology-stack.md), including supported MySQL/ORM versions, container resource budgets and production operations; approved public external AI providers and local model selection, first-party infrastructure, payment settlement/email feasibility, crawl/rendering, storage and report format.
- Crawl size/cost limits and target response time.
- Calibrate the initial common scoring rubric and per-audit severity criteria; validate repeatability across sites and models.
- Initial target customer, price validation for the proposed full-report and annual monitoring offers, per-website scope, taxes, renewal rules and optional independently priced modules.
- Execution scope limits, upgrade/reuse rules and additional export formats per module.
- Which independent module to validate and release first; how to perform prototype audits before committing to a production architecture.
- Privacy and evidence retention policy.
- Registered package prices, quotas, rescan/retention limits, account and team permissions, report import, and subscription downgrade behavior.
- Authenticated audit methodology, approved login flows, secret storage approach, authorization and data-handling controls, and private report delivery.

The first version should optimize for evidence quality and reproducibility, not breadth, polished appearance, or the number of issues reported. A shorter report with substantiated findings is preferable to a long report containing unverified claims.
