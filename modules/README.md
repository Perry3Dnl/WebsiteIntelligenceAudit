# Digital intelligence modules

**Status:** Planning; six proposed business-facing modules. Each module is individually selectable, runnable and sellable; a full audit combines selected modules. Every former audit type (A01–A13) is retained as a check group, mapped exactly once below. These IDs remain stable for existing rubric, fixtures, deduplication and reports.

| ID | Module | Business purpose | Existing check groups |
| --- | --- | --- | --- |
| M01 | [AI Readiness & Discoverability](./ai-readiness.md) | Assess how effectively an authorized AI search or retrieval system can discover, access, interpret and cite a website's public information, without assuming that AI access is always desirable. | A13 |
| M02 | [Human Experience & Accessibility](./human-experience.md) | Assess whether people can understand the offering, find information, navigate the website and complete key tasks with minimal avoidable friction, including users with accessibility needs. | A04, A05, A09, A10, A11 |
| M03 | [Information Quality & Completeness](./information-quality.md) | Assess whether the information customers need is useful, substantial, appropriately structured, and sufficiently complete to make informed decisions. | A02, A08 |
| M04 | [Information Consistency & Verification](./information-integrity.md) | Assess whether public claims are mutually consistent, current and supported by appropriate authoritative evidence, without assuming a discrepant claim is necessarily false. | A01, A07, A12 |
| M05 | [Product Transparency & Disclosure](./product-transparency.md) | Evaluate how clearly organizations disclose product limitations, known issues, compatibility requirements, dependencies and workarounds at customer decision points. | A03 |
| M06 | [Technical Content Reliability](./technical-reliability.md) | Assess whether public website content, links, documents and permitted interactive components function reliably and resolve to their intended resources. | A06 |

## Common module contract

- Every module file describes its business objective, evidence inputs, full-depth test checklist, boundaries and deliverables. Apply the relevant check-group requirements in [audit calibration (rubric v0.8)](../docs/audit-calibration.md) and [large-site protocol](../docs/large-site-audits.md); these remain normative. All modules are planned, not implemented.
- Module IDs M01–M06 identify customer-facing products and executions. Stable A01–A13 IDs identify internal check groups and preserve calibrated rule anchors, category scores, finding IDs and historical fixture compatibility.
- One module may run without purchasing or running other modules. It may collect necessary shared inputs (e.g. link graph/question register) independently; reuse shared evidence only where scope, authorization and freshness match. Record module ID, check groups, requested/completed scope, evidence, coverage, run status, methodology, cost and results.
- Free and Pro are report visibility levels, not different execution standards; no individual finding details in Free. Packages govern entitlements, scan limits and scope separately. See [report card](../docs/report-card.md) and [customer platform](../docs/customer-platform.md).
- Existing score formula v0.2 and check-group scoring rules remain unchanged. Candidate module score: apply that same formula to the deduplicated union of eligible findings in the module, not an average of check-group scores; return not assessed where material constituent coverage is missing. M01 retains A13 readiness-only policy treatment; exclude readiness-only policy restrictions from combined actionable scores. Validate module aggregation and presentation before making customer-facing scoring claims. Existing per-check-group and overall baseline scores remain reproducible.
- Use evidence, observation, impact, severity, confidence, recommendation, affected scope and source URLs/locators/timestamps for each finding. Deduplicate underlying fixes across modules; do not score unverified hypotheses or claim exhaustive coverage of a bounded sample.
- Public anonymous audits are the current baseline. Authorized private audits need separately validated profiles, evidence/coverage and methodology; see [authenticated audit boundaries](../docs/customer-platform.md#authorized-authenticated-audits). Never mix private evidence into public results.
- Complete the [report quality checklist](../docs/ai-report-checklist.md) before publishing. The historic rubric refers to “audit types”; in the new product vocabulary these are internal check groups, not separate customer-facing modules.

## Quick public-scan checks (v0.7)

Apply these six checks during the existing audit, without creating additional check groups or scoring systems:

- **A01/A08:** Is an advertised feature or paid offer described as available, unavailable or planned consistently across the product page, pricing and terms?
- **A04:** Can a visitor find important public pages through the normal navigation? Compare the discovered navigation with the sitemap when available.
- **A05/A06:** Does a visible control marked unavailable still behave like an active control? Test safe public demos, calculators and selectors; do not submit forms or change accounts.
- **A06/A09:** Do the header, footer, page content and language metadata agree after choosing a language and allowing rendering to settle?
- **A11:** For important text/buttons, measure contrast if the rendered foreground/background colors can be established. If not, leave the check unassessed.
- **A13:** Separately record human navigation, permitted machine retrieval and external search discovery. Missing search results alone are not proof of AI blocking or missing indexing.

Details, examples and the minimal AI execution checklist are in [v0.7 practical checks](../docs/audit-calibration.md#9-v07-practical-checks).

## Release planning

Release one module at a time after its evidence quality, scope, cost, checklist completion and scoring presentation are validated. Package names, limits, prices, module release order and score calibration remain open. No implementation is included.
