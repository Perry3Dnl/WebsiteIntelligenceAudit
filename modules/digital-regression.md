# M16 — Digital Regression Intelligence

**Product family:** Digital Assurance
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Track evidence-backed changes after updates or over time and determine whether previously observed problems are new, persistent, resolved or no longer verifiable.

## Scope and evidence inputs

Authorized retained baseline/current reports or a newly captured baseline, scope and version metadata, check-group IDs, canonical finding fingerprints, timestamps and comparable evidence. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M16-C01:** Select comparable baseline/current runs and identify module versions, target scope, profile, locale, timing and coverage differences.
- [ ] **M16-C02:** Map prior and current findings by canonical underlying issue/fix, using stable IDs and avoiding duplicate counts.
- [ ] **M16-C03:** Verify lifecycle classifications: new, persistent, resolved, changed severity, or unverifiable; absence in a partial/inaccessible scan is not resolution.
- [ ] **M16-C04:** Compare performance, coverage and applicable scores only when measurement and methodology are compatible; otherwise report non-comparability.
- [ ] **M16-C05:** Record discovered scope/content changes and evidence, prioritize regressions and propose safe rechecks; if no baseline exists, capture one without inventing change history.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Change register, baseline/current evidence pairs, compatible trends, newly observed/persistent/resolved/unverifiable findings and management summary.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

Depends on authorized comparable data, not purchase of another module; a standalone baseline can be collected within agreed budget. Never claim product update causation from timing alone. Lifecycle is a shared platform capability as well as a proposed advanced module; validate packaging to avoid charging twice for existing monitoring.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
