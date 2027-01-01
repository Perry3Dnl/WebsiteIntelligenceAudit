# M09 — Commercial Experience Intelligence

**Product family:** Product Intelligence
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Assess transparency and avoidable friction in commercial decision journeys from offer discovery to checkout and account exit.

## Scope and evidence inputs

Public offer pages and terms, approved regions and customer types, rendered funnel states, eligible test profiles, and permissioned sandbox checkout if available. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M09-C01:** Map key commercial journeys: price discovery, comparison, trial/demo, checkout, renewals, upgrade/downgrade, refunds and cancellation.
- [ ] **M09-C02:** Compare disclosed base price, billing cadence, required fees, total where observable, offer eligibility and commitments across steps.
- [ ] **M09-C03:** Check visibility and clarity of material purchase/renewal conditions, optional extras, consent choices, upgrade prompts and sales/support dependencies.
- [ ] **M09-C04:** Record form requirements, errors, number of interactions and channel switches; compare equivalent start/end journeys and note gated steps.
- [ ] **M09-C05:** Observe checkout and cancellation up to permitted boundaries; test completion only in explicitly approved sandbox scenarios.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Offer and fee disclosure matrix, annotated journey/funnel map, friction measures, verified discrepancies and actionable commercial improvements.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

No real payment, cancellation or form submission without separate specific authorization; no conversion-rate claims without measured data, no legal compliance finding. Cross-reference M02 journey and M04 pricing findings.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
