# Calibration benchmark 01 — controlled website cases

Status: draft reference labels; not yet independently reviewed. All five website fixtures are fictional and use reserved test domains. Inputs and expected outcomes are deliberately separate so a model evaluating the input cannot see the answer key. Treat evidence as a fixed scoped set; never infer findings beyond it. Scores represent the defined historical fixture checks, not full production website ratings. These original five synthetic fixtures predate A13 coverage; missing A13 or any later module is not assessed, not a pass. Keep the fixture files and labels unchanged. Missing evidence is Not assessed rather than an automatic pass.

- [Input evidence](inputs.json): five archetypes, public page evidence, technical observations, intended audience/objectives and scope.
- [Reference labels](expected.json): proposed human-reviewable canonical findings, severity, audit types, evidence IDs, and negative controls.
- [Score-order checks](score-checks.json): v0.2 scoring calculated three times with the same labelled records in different order. This tests deterministic score invariance only; **no independent AI audit runs or model agreement measurements have occurred**.

| Case | Expected actionable findings | Negative controls | Three score calculations |
|---|---:|---:|---|
| portfolio | 3 | 2 | 79 / 79 / 79 |
| saas | 3 | 2 | 75 / 75 / 75 |
| webshop | 3 | 2 | 49 / 49 / 49 |
| documentation | 3 | 3 | 79 / 79 / 79 |
| local-service | 1 | 3 | 95 / 95 / 95 |

Do not treat reference labels as final ground truth until reviewed. The next step is blind model runs on inputs.json with each audit type rubric, comparing returned evidence-linked findings against expected.json, measuring false positives, missed findings, category and severity agreement and score variation. Include negative controls and adjudicate new plausible findings rather than forcing everything to the answer key.

## Real-world candidate — Speedbooks (31 December 2026)

Public [accountant tariff page](https://www.speedbooks.nl/tarieven/accountants) describes over 180 bookkeeping packages through RGS; the [general tariff FAQ](https://www.speedbooks.nl/tarieven) describes over 200 bookkeeping packages. This is a scored A01 messaging/clarity discrepancy if the page comparison does not clearly reconcile RGS-specific versus overall scope, not a verified contradiction or actual package count. Proposed medium severity because compatibility is relevant to purchase. Do not infer missing support or false advertising. A clearly explained RGS subset versus total would remove the finding. Record independent source comparison as a future A12 check; no actual integration test was conducted.

The general tariff page distinguishes annual commitment from monthly direct debit and says that the demo uses sample data. The [public FAQ](https://www.speedbooks.nl/kennisbank/faq) documents upgrades through settings but downgrade/cancellation by email. This is a candidate A05 channel-friction observation; a manual channel is not intrinsically an invalid or unlawful policy, and we did not perform a cancellation. Mark documented product restrictions separately from actual journey measurements. Do not assume the public FAQ establishes the complete current contractual terms.

The homepage also advertises a 30-day free trial; the tariff FAQ describes the demo and paid own-data testing. These may refer to different offers. Do not claim a contradiction without resolving product/offer scope; score only verified public-message ambiguity if the wording leaves a material visitor question unanswered. The real-world candidate is a dated, bounded source comparison, not a full-site audit.


## Large-site calibration extension

See [large-site protocol](../large-site-audits.md) for all 13 added checks, Rixax bounded observations, negative controls and experimental scoring v0.3. The original fixture scores remain v0.2 historical calculations. The new synthetic math fixtures do not establish model accuracy or production crawl coverage.


## v0.6 Speedbooks-inspired regression extension

- [Frozen paraphrased inputs](speedbooks-v06-inputs.json), [candidate reference findings and negative controls](speedbooks-v06-expected.json), [score-order checks](speedbooks-v06-score-checks.json).
- Derived from the 31 December 2026 bounded manual comparison; actual HTML snapshots were not retained. The candidate exercise selects a subset of observations and does not replace the historical 58/100 report or establish a real website score.
- Five selected actionable findings (2 high, 2 medium, 1 low) produce a fixture-only overall v0.2 score of 69 in all three tested orderings. Negative controls cover the live Accountant Starter option, scoped AI feature availability, eventually loaded form, one corroborated integration, inaccessible-to-tool PDF, and documented intentional restriction. Report-rejection examples are specified, not implemented.
- Next: independently review labels and blind-test the inputs against v0.6; compare detection, severity, category membership, coverage and score spread with the earlier rubric. No new weights or production implementation.
