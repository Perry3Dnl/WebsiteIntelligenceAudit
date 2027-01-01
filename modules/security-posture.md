# M15 — Security Posture Assessment

**Product family:** Digital Assurance
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Provide a conservative, non-invasive review of observable security configuration and exposure indicators in explicitly permitted scope.

## Scope and evidence inputs

Approved target origins and observation permissions, ordinary browser/HTTP evidence, public security documentation, documented scope and operational limits. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M15-C01:** Confirm written authorization, approved targets and passive/non-invasive observation scope; exclude unrelated systems and private networks.
- [ ] **M15-C02:** Review ordinarily visible HTTPS and certificate status, redirects, public response headers and browser security warnings using supported read-only observations.
- [ ] **M15-C03:** Record observable cookie attributes without collecting secret values; note scope, browser context and uncertainty of controls visible from ordinary navigation.
- [ ] **M15-C04:** Review visible security contact or disclosure information and publicly documented security-related claims; distinguish missing optional indicators from confirmed weaknesses.
- [ ] **M15-C05:** Report reproducible configuration observations and limitations to the authorized recipient; recommend qualified follow-up when deeper testing is required.

- [ ] **M15-C06 (provisional):** For explicitly authorized endpoints, record TLS version, visible certificate/signature algorithms and hybrid post-quantum key exchange actually negotiated in bounded ordinary TLS connections using supported tooling. Report observable readiness and migration suggestions separately from general security. A classical handshake does not prove no hybrid support; distinguish untested clients/endpoints and incompatible tooling. No intrusive enumeration, exploitation or certificate/quantum-security certification.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Confidential scoped security-observation register, evidence and context, verified configuration issues where supported, limitations and prioritized defensive remediation.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

No penetration testing, vulnerability exploitation, aggressive scanning, credential attacks, access-control probing, bypassing controls or accessing sensitive exposed content. No security certification or assurance of absence of vulnerabilities. Do not publish sensitive findings or credentials. Deeper work is out of this module's scope.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
