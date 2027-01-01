# M12 — Privacy & Compliance Readiness

**Product family:** Digital Assurance
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Assess observable privacy communications and user-facing consent/data-control experiences against a declared, reviewable checklist.

## Scope and evidence inputs

Public privacy notices and cookie disclosures, visible consent/settings states, public data request instructions, applicable customer-declared scope and reviewed criteria, authorized test profiles where needed. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M12-C01:** Inventory relevant publicly accessible notices, contact routes, visible consent choices and data-control instructions; record scope and dates.
- [ ] **M12-C02:** Compare descriptions of data handling, purposes and sharing with visible notices across relevant pages; report unclear or internally inconsistent statements.
- [ ] **M12-C03:** Observe consent UI and settings behavior in permitted contexts; record visible choices and actual observed outcomes without implying all tracking is known.
- [ ] **M12-C04:** Assess discoverability and instructions for access/export, correction, deletion and consent withdrawal; follow only authorized non-destructive steps.
- [ ] **M12-C05:** Flag missing, ambiguous or contradictory evidence and route jurisdiction-specific interpretation to appropriately qualified reviewers; record limitations.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Disclosure and data-control journey inventory, observed UI findings, evidence and review questions for qualified privacy/compliance staff.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

No legal certification, regulatory conclusion or unsupported characterization of hidden processing. Do not submit real requests, delete data, expose personal information or alter consent for a real user without specific authorization. Use synthetic profiles for approved tests.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
