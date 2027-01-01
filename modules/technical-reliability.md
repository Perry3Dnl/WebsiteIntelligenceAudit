# M06 — Technical Content Reliability

**Status:** Proposed customer-facing module; planning only. **Focus:** Website content integrity.

## Business objective

Assess whether public website content, links, documents and permitted interactive components function reliably and resolve to their intended resources.

## Scope and evidence inputs

Eligible link inventory, crawl records, HTTP observations, redirect chains, rendered content and permitted interaction/readiness checks across representative states. Apply the [common module contract](README.md#common-module-contract), [public-evidence rubric](../docs/audit-calibration.md) and [report quality checklist](../docs/ai-report-checklist.md). Test the eligible, declared scope; report partial coverage and unknowns. No requirement to run unrelated modules.

## Module-level execution checklist

- [ ] Validate actual link destinations and resource status, distinguishing technical failure from incorrect semantic destination.
- [ ] Check bounded rendered readiness for forms, consent-dependent embeds and dynamic content.
- [ ] Record affected source URLs, observed occurrences, checked denominators and confirmation method.

## A06 — Technical content integrity

**Full audit:** Check the full eligible crawl and conservatively validate external targets; report all confirmed failures, affected source pages, redirect chains, duplicates, sitemap discrepancies and grouped remediation.

- [ ] Broken internal and external links, missing images, inaccessible documents, and broken anchors.
- [ ] HTTP errors, redirect chains/loops, and empty pages.
- [ ] Duplicate content and sitemap discrepancies.
- [ ] Missing page titles and incorrect or absent language declarations.
- [ ] Distinguish confirmed failures from rate limiting, authentication walls, bot defenses, transient errors, and unsupported content formats.

- [ ] Inspect dynamic content, consent-dependent embeds and forms in permitted rendered states after a bounded readiness check; distinguish initial loading, eventual success, persistent failure and unsupported verification. Do not mark an asynchronously loaded form broken from its skeleton or top-level DOM absence.

## Report deliverables

Confirmed technical failure register, affected URL and link-target inventories, redirect/duplicate observations, reproduction evidence and grouped remediation. Use the [four-package report-card contract](../docs/packages.md), including the offered public Free-to-Pro same-run projection where applicable; record actual coverage, source evidence, prioritized actions and limitations.

## Boundaries and scoring

No security penetration testing, access-control bypass, destructive actions, or classification of rate limits/authentication restrictions as confirmed defects. Keep constituent A-group results traceable; apply the existing check-group scoring rules and proposed module aggregation only after validation as described in the [module index](README.md#common-module-contract). Authorized private-scope extension is separately gated and not part of the current public baseline.
