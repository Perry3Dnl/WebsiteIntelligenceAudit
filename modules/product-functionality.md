# M07 — Product Functionality Assurance

**Product family:** Product Intelligence
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Determine whether advertised product capabilities are available and behave as documented for explicitly authorized test profiles.

## Scope and evidence inputs

Public promises, product documentation, approved test accounts, version/edition, test environment, permissioned test scenarios, expected outcomes and safe synthetic fixtures. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M07-C01:** Create a claim-to-capability matrix with source, promised behavior, prerequisites, edition and version; select representative high-value workflows.
- [ ] **M07-C02:** Verify feature discoverability and availability in each approved profile; record actual UI state and applicable prerequisites.
- [ ] **M07-C03:** Use read-only observation and separately approved safe scenario steps to compare expected and observed behavior, including documented error states. Any state-changing test needs explicit authorization, defined sandbox/fixtures, and rollback plan.
- [ ] **M07-C04:** Compare actual behavior with public claims and documentation; distinguish configuration, licensing, availability, known limitations, and confirmed mismatches.
- [ ] **M07-C05:** Record observable completion or failure, evidence, steps, version, tested role and excluded/untested scenarios; distinguish blocked or unknown tests from product defects.

- [ ] **M07-C06:** For explicitly authorized API targets, test the agreed supported requests and expected responses within safe scope (default read-only), using synthetic fixtures where needed. Analyze API requests, responses, errors and logs exclusively with our own local AI; secrets stay in the testing worker and unapproved actions are prohibited. No external model fallback.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Claim-to-capability traceability matrix, verified discrepancies, scenario pass/fail/blocked/not assessed counts, annotated evidence and prioritized improvements.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

No unapproved changes, data exposure, real transactions or inferred behavior outside tested profiles. A feature absent from a trial must not be called a general product defect. Coordinate marketed-claim discrepancies with M04 and disclosures with M05.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
