# M11 — Localization & Market Readiness

**Product family:** Market Intelligence
**Status:** Proposed expansion module; specification only. No validated scoring method, implementation or commercial availability yet.

## Business objective

Assess whether a website communicates and behaves consistently and appropriately across explicitly tested languages, countries and regional offers.

## Scope and evidence inputs

Declared languages/markets, equivalent pages, language selectors and metadata, currencies/offer terms, local product scope, native-language review when needed. Apply the [common module contract](README.md#common-module-contract), evidence and access principles in the [public rubric](../docs/audit-calibration.md) where applicable, and [customer platform authorization and secrets requirements](../docs/customer-platform.md). Declare requested and inspected scope, coverage, exclusions, evidence timestamps and test context. Public and private evidence remain segregated; private access requires profile-specific authorization and validated private methodology.

## Testing checklist

- [ ] **M11-C01:** Inventory actual language and regional variants via ordinary permitted navigation and sitemaps; record locale, country, viewport and selection state.
- [ ] **M11-C02:** Compare equivalent claims and instructions across variants, preserving region-specific differences in editions, regulation, support and offers where disclosed.
- [ ] **M11-C03:** Check translations for missing/untranslated strings, terminology consistency, material meaning changes and language-switch persistence.
- [ ] **M11-C04:** Review observed localized dates, currency, units, address formats, price disclosures, contact and regional availability information.
- [ ] **M11-C05:** Verify actual rendered destination, metadata and language coherence after stabilization; record machine-language uncertainty and seek qualified human review for nuanced claims.

## Evidence and reporting

Record each check's Pass / Fail / Not applicable / Not assessed outcome, with rationale and reproducible source or measurement evidence. Record eligible/tested denominator, evidence confidence, affected scope, impact and proposed remediation for supported findings. Deduplicate shared fixes with other modules.

Locale coverage map, translation and regional discrepancy register, source-paired examples and prioritized remediation.

Use the [four-package report-card contract](../docs/packages.md) for the actual entitled scope, with safe next-tier previews. Never expose private findings or secret values publicly; no implication that an unrun higher-tier check produced results.

## Boundaries

Do not infer legal compliance or demand identical offers across regions; do not bypass georestrictions. Language differences need contextual interpretation. Cross-reference M02 readability, M04 consistency and M06 metadata.

## Methodology and release gate

Define check-specific eligibility, evidence, severity and coverage criteria; test positive, negative, ambiguous and partial-coverage cases on approved representative targets. Measure repeatability, evidence accuracy, cost and human-review effort. New check IDs are provisional and not part of A01–A13 rubric v0.8. A score stays not assessed until module-specific methodology, score aggregation and report integrity are validated. No change to existing public baseline scores or pricing.
