# M01 — AI Readiness & Discoverability

**Status:** Proposed customer-facing module; planning only. **Focus:** AI friendliness.

## Business objective

Assess how effectively an authorized AI search or retrieval system can discover, access, interpret and cite a website's public information, without assuming that AI access is always desirable.

## Scope and evidence inputs

Declared AI retrieval profile, anonymous browser evidence, allowed machine retrieval, public directives, sitemap, supported public documents, representative question set. Apply the [common module contract](README.md#common-module-contract), [public-evidence rubric](../docs/audit-calibration.md) and [report quality checklist](../docs/ai-report-checklist.md). Test the eligible, declared scope; report partial coverage and unknowns. No requirement to run unrelated modules.

## Module-level execution checklist

- [ ] Inspect published machine-access directives by agent and purpose, separating search/retrieval from training.
- [ ] Compare actual human-visible browser content, permitted machine retrieval and search discovery by URL.
- [ ] Evaluate meaningful titles, semantic structure, entity/value relationships, language/version labels, canonical references and citation traceability.
- [ ] Assess answerability against an evidence-backed question set with correct scope, qualifiers and uncertainty.
- [ ] Separate policy restrictions, technical failures and unknown access; absence of optional metadata is not a defect.

## A13 — AI friendliness

**Full audit:** Evaluate how a stated AI retrieval/search profile can discover, access, extract, interpret and cite public website information. Review published bot directives by purpose and agent, normal permitted access behavior, machine-readable content, semantic structure, source traceability and representative question answerability. Clearly separate intentional restrictions from technical failures and unknown access. Do not bypass controls; missing optional guidance such as llms.txt is not itself a defect. Training restrictions do not necessarily restrict retrieval. A13 readiness can reflect intentional policy limitations without calling them website defects or penalizing the overall actionable score. See [detailed AI Friendliness specification](../docs/ai-friendliness.md).

Use the shared business-model-specific question set (A08) with a predeclared retrieval profile. Record answerability, evidence-supported qualifiers, citation traceability, unresolved contradictions and extraction failures independently of model answer fluency; use explicit published access policy evidence for any restriction claim.

## Report deliverables

Profile-specific readiness score (where supported), discovery and retrieval coverage, intentional restriction summary, actionable findings, extraction/answerability evidence, cited sources and recommendations. Use the [four-package report-card contract](../docs/packages.md), including the offered public Free-to-Pro same-run projection where applicable; record actual coverage, source evidence, prioritized actions and limitations.

## Boundaries and scoring

A13's existing readiness-only policy deductions remain separate from overall actionable deductions. No promises about future AI rankings, model training, traffic or citations. Detailed normative check procedures: [AI friendliness rubric](../docs/ai-friendliness.md). Keep constituent A-group results traceable; apply the existing check-group scoring rules and proposed module aggregation only after validation as described in the [module index](README.md#common-module-contract). Authorized private-scope extension is separately gated and not part of the current public baseline.
