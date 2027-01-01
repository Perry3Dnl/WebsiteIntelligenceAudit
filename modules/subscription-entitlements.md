# M08 — Subscription & Entitlement Intelligence

**Product family:** Product Intelligence
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Assess whether customers receive the features, limits and permissions promised by their subscription or role, and whether differences are understandable.

## Scope and evidence inputs

Current plan comparison, pricing/terms, permission matrix, approved credentials per plan or role, documented limits, existing subscriptions and controlled fixtures. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M08-C01:** Build a promised plan/role entitlement matrix including relevant usage limits and qualifying conditions.
- [ ] **M08-C02:** Observe feature visibility, access outcomes, quotas and upgrade prompts with distinct pre-provisioned profiles; record account edition, region, version and timestamps.
- [ ] **M08-C03:** Compare equivalent task availability across profiles without guessing hidden entitlements or attempting to exceed role permissions.
- [ ] **M08-C04:** Review clarity of plan boundaries, feature gating and disclosed upgrade needs; verify apparent mismatches against source context.
- [ ] **M08-C05:** For a separately authorized test environment, assess agreed upgrade/downgrade transitions and expected entitlement changes; otherwise mark downstream behavior untested.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Plan-by-feature matrix, verified availability/limit discrepancies, disclosed constraints, unverified states and remediation priorities.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

No purchase, cancellation, plan change, privilege escalation or billing test without separate approval and controlled test context. Intentional tier differentiation is not a defect; billing/pricing claims are cross-referenced to M09 or M04.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
