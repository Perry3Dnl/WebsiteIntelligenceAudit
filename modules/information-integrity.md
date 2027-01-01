# M04 — Information Consistency & Verification

**Status:** Proposed customer-facing module; planning only. **Focus:** Information integrity.

## Business objective

Assess whether public claims are mutually consistent, current and supported by appropriate authoritative evidence, without assuming a discrepant claim is necessarily false.

## Scope and evidence inputs

Scoped claim register (entity, value, units, edition, dates and qualifiers), product/pricing pages, FAQs, documentation, release notes, public documents and relevant authoritative external sources. Apply the [common module contract](README.md#common-module-contract), [public-evidence rubric](../docs/audit-calibration.md) and [report quality checklist](../docs/ai-report-checklist.md). Test the eligible, declared scope; report partial coverage and unknowns. No requirement to run unrelated modules.

## Module-level execution checklist

- [ ] Compare related claims within and across sources after reconciling differences in version, offer scope and date.
- [ ] Check materially outdated or unreconciled claims and record date uncertainty.
- [ ] Validate external claims against scoped authoritative sources and retain corroborated, discrepant and unverified counts.

## A01 — Information consistency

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

## A07 — Information freshness

**Full audit:** Compare dated claims, version references, documentation and announcements across the full eligible corpus; return a prioritized freshness register with evidence and date uncertainty.

- [ ] Expired offers, outdated screenshots, obsolete software versions.
- [ ] Past events presented as upcoming.
- [ ] Superseded documentation, outdated pricing, and discontinued products.
- [ ] Old known issues without resolution status.
- [ ] Documentation inconsistent with newer product announcements.
- [ ] Treat missing timestamps as unknown, not proof of stale content.

- [ ] Record disclosed issue resolution/version status when dated evidence exists; unknown resolution is not an active defect. Score a material status-clarity gap only where a current decision depends on it.

## A12 — External information verification

**Full audit:** Compare scoped claims and inventories against relevant authoritative public sources, such as official package registries, documentation, public product listings and repositories. Record both sources and their timestamps, distinguish mismatched scope from actual contradiction, and mark unavailable or ambiguous external evidence as unverified. Do not infer an error merely because external evidence is missing.

Record counts of authoritative claims checked, corroborated, discrepant and unverified, plus compared sources and scope. A single corroborated integration does not verify the entire integration inventory; report bounded coverage.

## Report deliverables

Source-paired discrepancy and freshness registers, external verification matrix, verified versus unknown status, impact and prioritized corrections. Use the [four-package report-card contract](../docs/packages.md), including the offered public Free-to-Pro same-run projection where applicable; record actual coverage, source evidence, prioritized actions and limitations.

## Boundaries and scoring

No invented truth value for conflicting claims, undated content or unavailable external corroboration. Do not extrapolate verification from one item to a whole inventory. Keep constituent A-group results traceable; apply the existing check-group scoring rules and proposed module aggregation only after validation as described in the [module index](README.md#common-module-contract). Authorized private-scope extension is separately gated and not part of the current public baseline.
