# Internal administration portal

**Status:** Approved planning direction — 2 January 2027. Build a first-party operations console that minimizes manual maintenance and routine support. No implementation, deployed admin interface, actual metrics, provider or payment approval.

## Goals

Use a single secure admin portal to operate scans, modules, configurations, billing, support and infrastructure. Automate routine recovery and surface exceptions requiring human attention. Use the same [shared design system](design-system.md) and Blazor components as public/customer pages. Do not create a separate admin styling system.

## Proposed areas

| Page | Capabilities |
| --- | --- |
| Overview | Real queue counts, success/failure/partial rates, active workers, service/model health, costs, support exceptions, retention/backup alerts. Mark missing or estimated metrics explicitly; no invented metrics or customer data on broad dashboards. |
| Scan operations | View job state, scope, module, actual progress, timestamp, failure codes and sanitized diagnostics. Apply scoped pause/cancel/retry, drain worker and investigate blocked jobs; no hidden rescan, double charge or scope expansion. |
| AI models and routing | View approved local/external provider registry, assignments by module/task/environment, version, latency/cost, availability and evaluations. Authorized config-only switching for existing adapters, policy validation, activation, rollback and per-run pinning. Never route private/API/customer data externally or reveal API keys. |
| Modules and quality | Enable/disable released modules with versioned visibility and eligibility, maintain check/criteria/prompt versions, evaluate synthetic and permitted fixtures, compare evidence correctness/cost/latency, mark provisional/unreleased scoring. Do not rewrite historical reports or silently alter scoring. |
| Customers and workspaces | Search minimal account/tenant metadata by permitted support role, status, plans, quota and authorizations; assist verified recovery and rights requests. No universal report browsing, impersonation, secret readback or direct DB modification. |
| Plans, credits and billing | Manage versioned package limits and prices after owner approval, observe ledger/reservations, invoices/settlement metadata, reconciliation and exceptions. Controlled idempotent credits/refunds/adjustments with reason and approval; no payment-provider approval implied, no retroactive or undisclosed contract changes. |
| Support and knowledge base | Triage first-party cases, route unresolved incidents/disputes/recovery, respond to authorized cases, publish versioned FAQs and contextual help, monitor self-service completion and repeated issues. Customer-specific AI assistance stays local; no automatic disposition of disputes, legal rights or security incidents. |
| Security and privacy | Monitor access/authorization and security events without secrets, key rotation status, deletion/quarantine/improvement workflow status, rights requests and incident queue. Govern retention and consent without extending raw-data retention for convenience. |
| System operations | Health/readiness, queue depth, capacity, image/software versions, disk/volume, backup/restore status, deployment and maintenance alerts; safe runbook actions (pause intake, drain worker, controlled restart) only if authorized and supported. No arbitrary shell, unrestricted Docker socket or raw DB console in web portal. |
| Configuration and audit trail | Role/permission templates, feature flags, module/scheduling/resource limits, model assignments, policy/version history, approval and rollback. Show configuration impact and effective time; separate development, staging and production. |

## Automation and safeguards

- Alert only on meaningful problems with severity, affected service, timing, reference and documented recovery step; deduplicate events and distinguish resolved, acknowledged and ongoing incidents. Show real operational data and measure actual outcomes, not simply suppressed tickets.
- Automatically retry eligible transient work within budgets, deduplicate jobs, pause unsafe/failed schedules, clean expired temporary assets, and flag low capacity/backup failures. No unapproved extra charge, external AI fallback, unauthorized target, or bypass of a privacy/security gate to recover.
- Configurable module visibility, model assignments, limits, alert thresholds and feature flags use versioned validated server-side configuration. Require an effective-time preview, reason, confirmation and audited actor; support staged rollout/rollback where safe. Existing runs and purchased/contracted entitlements remain pinned to their applicable rules. Code changes/new adapters and security-sensitive infrastructure changes still need normal review/deployment.
- Enforce dedicated admin authorization, high-assurance authentication and least privilege; separate customer/workspace roles from internal operator roles. Proposed operator roles: owner/security administrator, operations, billing, support, quality reviewer; permission granularity is implementation design. Sensitive actions require step-up and additional approval where risk warrants; even owner rights cannot override mandatory safety gates. Avoid broad access to private evidence; scoped case-specific necessary access only, audited and time-limited, no stored secret readback.
- Maintain tamper-resistant security/config/action audit events with actor, time, reason, non-secret resource reference and outcome. Minimize data, protect audit access, and apply retention rules. No copying private evidence into support, metrics, logs or external build/monitoring services.
- Keep all operations first-party except expressly approved public-evidence AI. Refer to [security architecture](security-architecture.md), [AI routing](ai-processing.md), [scan improvement](scan-improvement.md), [database design](database-design.md) and [customer self-service](customer-platform.md#self-service-by-default-confirmed).

## Delivery order

1. Build on approval the shared component library and secured shell, overview, job queue/status, actual worker/model health and basic read-only configuration.
2. Add reviewed model configuration and versioned module operations, fixture evaluation, safe retry/cancel and retention/backup alerts.
3. Add scoped accounts, support exception management, credits/billing administration only after commercial/legal decisions.
4. Add higher-risk security/configuration and maintenance actions after permission testing, operational recovery drills, audit trail, approval controls and rollback verification.

Exact privileges, operational thresholds, prices, alert channels, service levels, infrastructure commands, and tooling remain open. No user-facing feature entitlement is committed by this document.
