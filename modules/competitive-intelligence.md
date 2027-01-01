# M10 — Competitive Intelligence

**Product family:** Market Intelligence
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Compare a selected organization with defined competitors using comparable, dated and evidenced product, commercial and experience attributes.

## Scope and evidence inputs

Customer-approved comparison set, business model and segment, public competitor pages/documentation, date, locale, edition, public prices and declared methodology. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M10-C01:** Define competitors and comparison rationale; agree comparable customer segment, product scope, region, currency, edition and observation date.
- [ ] **M10-C02:** Extract source-linked published feature sets, plan prices, disclosed limitations, support paths and commercial terms into a structured comparison matrix.
- [ ] **M10-C03:** Compare public visitor journeys and information quality using the same methodology and comparable scope for every target.
- [ ] **M10-C04:** Normalize units and billing periods only where source terms support conversion; preserve underlying terms and scope.
- [ ] **M10-C05:** Mark unavailable or ambiguous values unknown; distinguish observed differences from claims of superior quality, and record material comparability limitations.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Source-linked competitor benchmark, feature/offer comparison, evidence-backed positioning opportunities, coverage and comparability notes.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

Public permitted access only unless the specific competitor authorization independently permits more. No circumvention, impersonation, private competitor accounts, unsupported market-share claims or inferred internal strategy. Do not rank unlike offers as if equivalent.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
