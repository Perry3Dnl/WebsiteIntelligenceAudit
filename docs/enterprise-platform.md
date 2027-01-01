# Enterprise digital intelligence platform

**Status:** Proposed product and platform roadmap only. No implementation, final package entitlements, validated expansion scores, dates or enterprise price commitments.

## Product families and module catalog

The [module catalog](../modules/README.md) contains seventeen specifications across Website Intelligence, Product Intelligence, Market Intelligence and Digital Assurance. M01–M06 are the original public-audit foundation; M07–M17 are separately gated proposed expansion modules. Release modules individually. Offer bundles and contracted scopes without requiring all modules or implying all are included. Pricing and quota validation remain open.

## First-party constraint

The confirmed [first-party policy](../legal/first-party-policy.md) permits external AI solely for eligible public website evidence; see [AI routing](ai-processing.md). Authenticated and API testing, including mixed or private-derived analysis, require our own local AI. Other external integrations (including Jira/GitHub, outsourced SSO and outside source APIs) remain blocked until explicit owner approval or a compliant first-party alternative is verified. Customer-directed manual export is distinct from automated disclosure; no private data sent externally. No marketing/advertising-data sharing or data sales. See [legal planning](../legal/README.md).

## Cross-module enterprise capabilities

| Capability | Proposed requirements |
| --- | --- |
| Multi-website portfolios | Workspaces with project inventories, owner/scope, verified authorization, per-site module entitlement, filters and comparison views; do not expose one tenant's portfolio to another. |
| Multiple authenticated user profiles | Secure, labeled approved test roles, editions and regions per target, independent session scopes, profile-specific results, revocation/replacement and access audit history. |
| Custom testing scenarios | Versioned templates defining objectives, prerequisites, approved interaction boundaries, expected outcome, test data, coverage/measurement criteria and approval for any state changes. |
| Industry-specific benchmarks | Versioned peer cohort, comparable scopes/editions/markets and methods, sampling sizes and limitations. Use authorized aggregated or public evidence only; suppress identifiable private peer data and avoid invented percentile rankings. |
| White-label reports | Approved tenant branding, logo and report templates, preserved evidence, limitations, methodology and provenance; do not disguise the actual source or omit material disclosures. |
| API access and webhooks | Proposed first-party API with scoped revocable credentials, tenant enforcement, versioned schemas and quota controls. Outbound webhooks that transfer data to external systems remain blocked until explicit policy approval; if approved, require authentication, idempotent retries, restricted destinations and minimal payloads. |
| Team permissions and SSO (external identity provider blocked) | Workspace roles (e.g. owner, admin, auditor, viewer, billing), project-level authorization, secure sign-in/SSO, MFA for sensitive roles, invitation and offboarding, session revocation, audit logs and account recovery policy. |
| Custom reporting schedules | Configurable cadence/timezone, approved scope/profile and budget, duplicate-job prevention, revocation/cancellation handling, real execution status, scoped notifications and safe failure recovery. Preserve the existing accountless monitoring schedule. |
| Historical trends and management reports | Immutable dated reports, lifecycle changes, evidence-backed trend views and portfolio roll-ups; compare compatible scope/methodology only, expose unassessed data and changes in coverage. |
| Issue-tracker integrations (Jira and GitHub; blocked pending explicit approval) | Explicit customer connection and project authorization; preview issue creation/mapping, minimal authorized evidence, stable finding IDs, deduplication and sync status. No mutation without configured user approval; protect private findings and never include credentials. |
| Configurable audit criteria and severity thresholds | Versioned organization-specific policies, explicit applicability and severity mappings approved by customer. Label custom assessment separately; do not silently change standardized baseline scores, rewrite historical reports or imply regulatory certification. |

## Enterprise reporting and entitlements

- Use the four confirmed [package report-card views](packages.md), with Enterprise as the highest card. Distinguish visible report sections from actual entitlement, enabled modules, authorized scope and usage. Business and Enterprise may support authorized private scopes when their security gates pass; module access may be separately purchased or contracted.
- Portfolio and dashboard expose only entitled, authorized projects and report history. Configure per-module, per-project and per-profile quotas, scheduling, retained history, export and integration limits; show cost and require explicit approval for overages. Do not promise unlimited execution or all seventeen in any existing price.
- Report family/module selection, actual capture date, audience, check version, scope, profile, coverage, uncertainty and evidence-linked findings. Use standardized public baseline rules for foundation results only; expansion and custom scores remain not assessed until calibrated. Do not average across incomparable modules or hide missing coverage.
- Monitoring/changes are a shared platform capability already envisioned for paid public monitoring. M16 is an advanced proposed module; differentiate added deliverables and avoid double charging for included comparisons.
- Preserve guest public scans and existing guest report purchases. Do not require an enterprise account to use those offers. No change to public EUR 49.95/EUR 29.95 pricing hypotheses.

## Security, privacy and approval gates

- Inherit [customer platform authorization and secrets requirements](customer-platform.md), including test-profile scopes, allowed origins/interactions, isolated browser sessions, tenant-specific data, minimal retention, no secret exposure to AI and revocation enforcement.
- Separate tenant authorization, per-project access, target-site credentials and third-party integrations; enforce server-side checks for every endpoint, job, report, export and secret operation. Use encrypted secrets storage, scoped revocable tokens and audit events without secret values.
- Require explicit approvals for separately authorized state-changing tests, external publishing or issue-tracker writes, and charged work beyond entitlement; use a controlled test environment and reversible fixtures where applicable. Default read-only. Never perform intrusive security tests through M15 or claim legal/security certification from M12/M15.
- Verify identity/SSO and team lifecycle, tenant isolation, report/export access, integration credential safety, webhook delivery/retry and callback destination safety, prompt injection defenses, data handling permissions and retention/deletion before enabling features.

## Rollout and validation

1. Validate original public foundation and report contract; deliver one module at a time.
2. Add optional customer accounts, portfolio project scope, reports, rescans, monitoring and entitlements with isolation tests.
3. Secure authenticated execution using dedicated approved test profiles and controlled targets, then prioritize M07 Product Functionality Assurance. Validate representative scenarios, evidence reproducibility, scope and cost.
4. Introduce each expansion module independently; establish check-specific methodology, coverage, positive/negative/ambiguous fixtures, measurable correctness and human review. Keep unvalidated scores absent. Validate external data comparability and lawful/authorized usage where relevant.
5. Pilot enterprise collaboration, first-party APIs, benchmarks, white-label and custom reporting/configuration in scoped deployments. External SSO, webhooks and integrations remain blocked unless separately approved and verified. Validate operational reliability, security, cost, customer's willingness to pay, support and contract limits.
6. Reassess bundle boundaries and overlap between modules or shared capabilities before commercial release. No launch dates committed.

Open decisions: brand, initial enterprise customer segment, packages, limits/costs/prices, benchmark cohorts, test and identity/integration providers, approved criteria and severity mappings, data retention/export and service levels. No production changes are included.
