# Confirmed product decisions and open gates

**Status:** Planning only. This is a navigation/consistency register; the linked domain specifications retain the detailed rules. Do not treat proposals as implemented or commercially available. Updated 1 January 2027.

## Confirmed decisions

| Subject | Decision | Authoritative detail |
| --- | --- | --- |
| Product integrity | Never fabricate findings, scores, evidence, coverage, progress, timestamps, locked content or marketing claims; explicitly disclose unknowns and limitations. Display ready results promptly. | [README integrity principle](../README.md#product-integrity-principle-confirmed-non-negotiable), [package integrity gate](packages.md#product-integrity-release-gate) |
| Module catalog | 17 proposed modules in 4 product families; M01–M06 map A01–A13 exactly once; M07–M17 have provisional checks. Independent module selection where eligible and authorized. | [Module catalog](../modules/README.md) |
| Packages | Free → Pro → Business → Enterprise. Four cumulative, scoped report-card projections with next-tier lock/preview (none above Enterprise); exact module allocation, quotas and package prices are not yet agreed. | [Packages](packages.md), [report card](report-card.md) |
| Public Free/Pro offer | Free summary and paid detailed report are views of one immutable public run at agreed scope; no fake locks, no score changes on purchase, no implied private results. | [Packages](packages.md), [public commercial plan](../README.md#proposed-pricing-model) |
| Accounts | Preserve accountless public URL submission and guest purchase; optional accounts provide entitled project/report history, rescans and monitoring. Registered authorization and entitlements are distinct from guest access. | [Customer platform](customer-platform.md) |
| Public/private/API processing | Eligible independently verified public website evidence may use approved external AI. Own local AI exclusively for authenticated/private, mixed/private-derived evidence and all actual API testing. No secrets in any model; no external fallback. | [AI routing](ai-processing.md), [first-party policy](../legal/first-party-policy.md) |
| Configurable AI models | Development may evaluate any suitable local/external model using safe test evidence; use provider-neutral versioned model configuration and configurable module/task assignments. Actual private/API/customer-sensitive content remains local-only in every environment; production routing cannot be bypassed. | [Model configuration](ai-processing.md#configurable-models-and-development-freedom-confirmed) |
| Data privacy | No customer information sharing for advertising or marketing, no data sales/rental, no customer-data training; no private/API/customer account data to external AI. Other external services remain unapproved. | [First-party policy](../legal/first-party-policy.md), [draft privacy statement](../legal/privacy-statement.md) |
| Post-scan retention and improvement | Keep finalized report card and content behind existing entitlements; delete temporary data automatically when no learning opportunity or no opt-in. Only genuinely useful eligible scans may offer optional anonymized local improvement with one free additional scan credit; retain no raw learning data or customer-data model training. | [Scan improvement](scan-improvement.md) |
| Legal and authorization | Netherlands/EU legal planning and explicit target authorization for private/API tests; no bypass, unapproved writes or legal/security certification. Terms are drafts, not effective. | [Legal index and checklist](../legal/README.md), [acceptable use](../legal/acceptable-use.md) |
| Scoring | Public baseline rubric v0.8/formula v0.2 preserved. A01–A13 check-group scoring and historical test fixtures are intact. M01–M06 module aggregation is a candidate; M07–M17 and private/API methodology require independent validation before scoring. Experimental v0.3 inactive. | [Calibration](audit-calibration.md), [large-site protocol](large-site-audits.md), [module scoring](../modules/README.md#common-module-contract) |

## Open decisions and blocked capabilities

- Brand, legal entity, KvK/VAT/contact, intended customer segments (B2B vs consumer), final legal review and Dutch text.
- Exact module assignments, quotas, final pricing, terms, support, retention periods, report access after cancellation, learning offer/credit eligibility and legal review, deletion timing and release order. EUR 49.95 one-time and EUR 29.95/month for the existing proposed single-site 12-month public monitoring offer remain historical price hypotheses, not prices for all packages. Do not change them by implication.
- Provider choice for eligible public AI, local model/inference infrastructure, actual data flows and legal safeguards. External payment processors, hosting, email relays, outsourced SSO, analytics and third-party integrations/webhooks remain blocked unless explicitly approved under the first-party policy. Feasible first-party alternatives and legally required disclosures are not yet verified.
- Module release gates, scoring calibration, API and authenticated test details, security/privacy design and implementation, source-specific terms, final four visual report cards. No implementation authorized by this consistency review.

## Repository consistency check (1 January 2027)

- Inspected all 45 text/JSON files and the historical WebP visual reference at the pre-review commit. All 7 JSON files parse and the 5 synthetic v0.2 overall scores, the Speedbooks candidate v0.2 overall/category scores, and 8 experimental v0.3 fixture values recalculate from the stored labelled inputs. This is arithmetic/fixture validation only, not a live audit, model agreement test or production validation.
- Preserved original historical fixture files, stable A-group IDs and formula/rubric anchors. Early synthetic fixtures predate A13 coverage; do not infer missing checks as passes. The legacy report card screenshot is illustrative and not a valid score fixture.
- Corrected old module count, two-tier-only descriptions, run-vs-view handling, misleading artificial cache wait, external-provider and local AI boundaries, and API test scope. New/updated internal links are part of the repository documentation check.
