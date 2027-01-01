# M02 — Human Experience & Accessibility

**Status:** Proposed customer-facing module; planning only. **Focus:** Human friendliness.

## Business objective

Assess whether people can understand the offering, find information, navigate the website and complete key tasks with minimal avoidable friction, including users with accessibility needs.

## Scope and evidence inputs

Anonymous rendered desktop/mobile states, representative page families and visitor personas, navigation graph, key customer objectives, accessible-name/contrast evidence and permitted interactions. Apply the [common module contract](README.md#common-module-contract), [public-evidence rubric](../docs/audit-calibration.md) and [report quality checklist](../docs/ai-report-checklist.md). Test the eligible, declared scope; report partial coverage and unknowns. No requirement to run unrelated modules.

## Module-level execution checklist

- [ ] Capture first-visit and informed journey observations separately.
- [ ] Compare key journeys across devices and equivalent entry/exit goals (e.g. subscribe vs. cancel).
- [ ] Record click distance, actual interactions, required inputs, manual actions and channel switches separately.
- [ ] Test accessibility across meaningful rendered states; distinguish rubric-based assessments from reproducible barriers.

## A04 — Navigation and discoverability

**Full audit:** Build the full eligible link graph; analyze click depth and semantic discoverability by destination and audience, orphaned pages, redundant paths, and actionable navigation redesign recommendations.

- [ ] Build an internal link graph from the homepage and sitemap.
- [ ] Calculate shortest click paths to important information.
- [ ] Detect orphaned pages, navigation dead ends, redundant intermediate pages, and duplicate-purpose pages.
- [ ] Find misleading or unclear link labels and inconsistent menus.
- [ ] Identify important information buried in unrelated sections or only readily accessible through search.
- [ ] Evaluate semantic discoverability: whether a visitor can infer which link to follow, not merely whether a short path exists.
- [ ] Distinguish link distance from actual interaction count, including expanding menus and scrolling.

- [ ] Test semantic destination correctness separately from HTTP success (e.g. an integration logo linking to the homepage). Record link identity, actual destination and intended visitor objective.

## A05 — Customer journey friction

**Full audit:** Analyze all selected in-scope journeys with multiple entry points and alternative routes, compare entry/exit friction, record visible interaction requirements and identify high-priority improvements. Account-gated steps remain unknown unless separately authorized.

Evaluate journeys from a stated starting point, such as the homepage, for:
- [ ] Account creation, purchase, and demo requests.
- [ ] Finding pricing and comparing plans.
- [ ] Upgrading, downgrading, and cancelling a subscription.
- [ ] Requesting support, refunds, and reporting problems.
- [ ] Exporting data and deleting an account.

Record navigation steps, clicks, required fields, manual actions, channel switches, authentication requirements, staff dependencies, and whether self-service completion is available. Compare corresponding journeys (e.g. subscribe vs. cancel). Separate verified steps from untested or account-gated steps. Never create accounts, submit forms, make purchases, or cancel subscriptions without authorization.

Record each step using the common journey-event taxonomy (page transition, menu/accordion action, input/required field, manual action, channel switch, authentication or staff dependency). Do not combine click depth with untested downstream completion; record totals by unit and compare equivalent start/end objectives.

## A09 — Readability and clarity

**Full audit:** Analyze all eligible pages by audience and language; detect inconsistent terminology, ambiguous calls to action and unclear procedures, with page-level metrics and prioritized, context-sensitive revisions.

- [ ] Spelling and grammatical mistakes.
- [ ] Unnecessarily complex sentences or inconsistent terminology.
- [ ] Ambiguous calls to action and unclear headings.
- [ ] Poorly structured procedures and excessively long paragraphs.
- [ ] Inconsistent translations.
- [ ] Reading difficulty relative to the intended audience.

- [ ] Evaluate jargon in context of the intended audience (e.g. specialist accountant documentation versus general-business sales pages); score material comprehension barriers rather than technical terminology alone.

## A10 — Human experience

**Full audit:** Evaluate the rendered site and its content from the intended visitor’s perspective, recording desktop/mobile scope and evidence. Assess first impression, trust signals, professionalism, authenticity, visual coherence, cognitive load, tone, predictability and clarity of the value proposition. Treat subjective judgments as rubric-based assessments, not objective defects. Do not infer actual user emotions or behavior without user research.

Capture a first-visit assessment of the initial rendered viewport and navigation before reading deep technical documentation, then record informed journey observations separately. Note viewport and loading state; assess observable hierarchy, clarity, predictability and trust cues rather than inferred feelings.

## A11 — Accessibility

**Full audit:** Run a broader set of automated checks across eligible page templates, mobile/desktop states and selected interaction paths; group recurring violations, include reproduction evidence and limitations. Manual accessibility verification remains separate.

- [ ] Missing alternative text and form labels.
- [ ] Insufficient contrast and incorrect heading structure.
- [ ] Keyboard navigation and unclear accessible names.
- [ ] Mobile usability problems.
- [ ] Report automated accessibility checks separately from general navigation usability; do not claim comprehensive accessibility compliance from automated tests alone.

- [ ] Require reproducible automated or manual evidence for each scored barrier; if coverage cannot support a category score, return null. Do not equate markup inspection or missing top-level DOM labels with inaccessible controls without checking accessible names and applicable rendered state.

## Report deliverables

Human experience assessment, navigation map and journey friction table, readability and accessibility check results, concrete UX recommendations and evidence-linked findings. Use the [four-package report-card contract](../docs/packages.md), including the offered public Free-to-Pro same-run projection where applicable; record actual coverage, source evidence, prioritized actions and limitations.

## Boundaries and scoring

Automated accessibility checks do not establish comprehensive compliance. No inferred user emotions, conversions, or account-gated task completion; no state-changing tasks without separate authorization. Keep constituent A-group results traceable; apply the existing check-group scoring rules and proposed module aggregation only after validation as described in the [module index](README.md#common-module-contract). Authorized private-scope extension is separately gated and not part of the current public baseline.
