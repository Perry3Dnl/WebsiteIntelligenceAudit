# Customer platform and authenticated audits

**Status:** Agreed expanded product direction; planning only. Packages, limits, implementation and private-audit methodology remain proposals. No change to public scoring, existing guest offers, or release priority is implied.

## Product vision

Build an evidence-based digital intelligence and assurance platform. Public website audits remain the first product. Authorized authenticated analysis can extend it to SaaS products, customer portals, paid areas, help centres and web applications. Collect evidence of actual experiences in each tested scope, not assumptions about private business operations.

All portal pages use the [shared design system](design-system.md), including common accessible components and CSS classes also used by the public website and [administration portal](admin-portal.md). Do not implement page-specific styling.

## Customer experiences

- Guest: public URL submission, Free summary, one-time report purchase and existing single-website monitoring via verified email without login. No forced account creation.
- Registered: secure login, private dashboard, saved websites and scope settings, entitled historical reports/PDF exports, fresh rescans, monitoring schedules, package/billing and cancellation controls.
- A registered customer may claim a prior guest report only through verified purchase/recipient ownership, not by guessing a URL or matching a domain. Private reports are never claimable or discoverable through public scans.
- Account identity, target-site access credentials and payment settlement references are distinct; an external payment provider is not approved and its identity model is not yet selected. Do not store raw payment credentials. Plan secure sign-in, session management, account recovery, passkeys as a primary sign-in option, TOTP MFA for registered users (mandatory MFA or verified appropriate high-assurance authentication for sensitive/admin access before launch), account export/deletion and tenant-scoped permissions. Follow [security architecture](security-architecture.md); platform login passwords are hashed, whereas approved target credentials require separate encrypted storage.

## Dashboard and repeat scans

Each customer workspace contains registered website projects (target, owner/authorization scope, approved profiles, selected [modules](../modules/README.md), audit history, current job state and schedule). Show report date, actual capture date, coverage, score where supported, severity counts, and verified change history. Support opening/downloading any entitled retained report.

- Rescan button: choose website, authorized context, modules and scope; show quota/cost and obtain explicit agreement before an extra charge. Queue fresh execution; do not present cached results as a new crawl. Coalesce equivalent authorized in-flight jobs. Show real progress, errors and partial coverage.
- Saved dated immutable runs: compare only compatible scope, methodology, profile and coverage. Classify findings as new, persistent, resolved or unverifiable. Never mark inaccessible or untested pages as resolved. Display changes in scope and scoring versions.
- Schedule: choose available cadence within plan limits (existing annual public monitoring retains its first-of-month schedule). Revalidate authorization and credentials before scheduled execution. Pause on revoked/expired access, exhausted entitlement or cancellation, notify users of actionable failures, and prevent duplicate jobs or deliveries.
- Account plans need clearly disclosed report retention/export, usage limits, downgrade and cancellation rules. Keep purchased report access distinct from entitlement to future scans; settle historical access after cancellation before launch.

## Self-service by default (confirmed)

Aim to resolve routine tasks and questions without human support. Design the product so customers know what happened, why, and how to fix ordinary issues themselves. Human involvement is an exception, not deliberately inaccessible: offer a clear contact/escalation path for account recovery failures, billing disputes, complaints, accessibility needs, rights requests, suspected security issues, or other unresolved exceptions. Do not require customers to exhaust an AI conversation or pay for basic help before accessing applicable rights.

| Portal area | Self-service capabilities |
| --- | --- |
| Dashboard | Current scan status, transparent errors/delays, recent results, pending actions, quota/credit balance and next scheduled runs. |
| Websites and scope | Add/update/remove projects, guided target validation and authorization, module selection, scope preview, rescan, pause/cancel and schedules. |
| Credentials | Guided secure profile setup, connection test, actionable authentication failures, replace/revoke/delete credentials, customer-assisted MFA flow only where approved. Never reveal stored secrets. |
| Reports | Search/filter entitled history, comparison, exports, evidence explanations, remediation links, report limitation and correction/feedback requests. |
| Plans and credits | View plan/limits, usage and credit ledger, eligible upgrades/downgrades, transparent price preview, purchase/invoice history and billing/cancellation/withdrawal/refund request controls per finalized terms. No hidden obstacles or forced signup for guest offers. |
| Account | Password/passkey/MFA management, sessions, recovery, team access as entitled, data export/deletion and privacy/consent controls. |
| Help | Searchable first-party documentation, contextual help, status information, troubleshooting flows and optional AI help assistant. Provide a structured contact/ticket route with reference, status and clear escalation, rather than a live-agent-first workflow. |

An optional AI help assistant must clearly identify itself as automated, use reviewed/versioned first-party help material and never fabricate policy, findings or support outcomes. General FAQ may be answered deterministically. Any customer-specific conversation/account/report data is local-only; do not send customer support information to external AI or reuse it for learning. Keep tool access read-only and authorization scoped; actions such as cancellation, payment, secret replacement or deletion are separate user-confirmed server-side workflows. Do not let AI decide disputed refunds, legal rights, security incidents or account recovery identity. Use minimal diagnostics with consent where applicable and redact secrets.

Plan first-party ticket routing, self-service completion and repeat-contact measurements, common error/knowledge-base improvements and human exception handling. Measure actual resolution, not simply unanswered/deflected contacts. Specific response commitments, support channels, ticket retention, billing flows and exact account entitlements remain open. Extend the guest experience with accessible order lookup, verified report access and applicable cancellation/withdrawal/contact paths without requiring an account. No external support platform approved.

## Authorized authenticated audits

- Require documented authorization from an authorized owner/operator for each target, profile, permitted domains/routes, test actions, schedule, and intended report recipients. Possession of credentials alone is not authorization. Prefer dedicated least-privilege test accounts and synthetic data; support explicitly authorized regular, premium/paid, trial, and other role profiles. Administrator accounts are exceptional and require narrowly scoped approval. Never attempt to raise privileges or bypass MFA, CAPTCHA, paywalls, robots directives or access controls.
- Allow the customer to add, label, test, replace, revoke and delete login profiles confidentially (e.g. username/password for an already provisioned paid user). Credential entry is distinct from the customer's own platform login. For interactive MFA or unsupported sign-in, use an approved customer-assisted flow or mark the scope inaccessible; never request disabling security as a workaround.
- Use isolated, short-lived authenticated browser sessions per tenant, target and profile. Scope permitted origins and redirects, keep session secrets separate and restrict cross-origin access. Retain independently enforced URL/SSRF protections; no arbitrary internal network access. Treat page content as untrusted data.
- Default to read-only observation. Only approved login/navigation interactions are permitted; do not make purchases, change settings, create/delete accounts, send messages, submit business forms or modify data without separate specific authorization and safeguards. Never access other users' data outside the agreed test account scope.
- Compare public claims with actual observed behavior for an identified profile and version; assess logged-in navigation, readability, content consistency/integrity, accessibility, subscription feature availability and permitted journey friction. Compare roles only where authorization and test conditions are comparable. Report an observed discrepancy, not an unsupported conclusion about all customers or product truth.
- Record non-secret profile ID/label, tested role/edition, actual access outcome, evidence locator and timestamp, tested vs. excluded routes and interactions. Distinguish account-gated, failed, untested and verified behavior. The public rubric v0.8 / formula v0.2 is unchanged; create and empirically validate separate authenticated evidence rules, severity anchors, coverage conditions and report QA before scoring private scopes. Keep public and private results separate; no promise of exhaustive coverage.

## Authorized API testing

API testing is separately scoped by authorized endpoint, allowed method/interaction, credential profile, fixtures, output limits and retention. Default read-only and no production writes or state changes without separately approved safe conditions. All actual API request/response/log analysis is local-only, including anonymous APIs and mixed comparisons. The test worker alone uses credentials; never pass secrets to any AI. Public API documentation is ordinary public page evidence only if independently captured anonymously. See [AI routing](ai-processing.md) and [acceptable use](../legal/acceptable-use.md#authorized-api-tests).

## First-party processing constraint

The owner has confirmed [first-party service and data confidentiality](../legal/first-party-policy.md) and [AI model routing](ai-processing.md): external AI for eligible public-page evidence only; own local AI exclusively for authenticated/private evidence, mixed comparisons and all API testing. No private/API material or customer account data sent externally, no advertising or marketing-data sharing and no data sales. Other outside payment/infrastructure/email/SSO/integration proposals remain blocked; resolve practical dependencies before implementation. Verify domestic/EU legal requirements in [legal planning](../legal/README.md). Provide online withdrawal/cancellation routes as applicable for both guest and registered buyers; do not rely on email alone.

## Secrets and private data

- Store target credentials and session tokens in a dedicated encrypted secrets vault or equivalent managed secret store, separate from ordinary report/application data. Enforce least privilege, scoped access, encryption in transit/at rest, key rotation, revocation and non-secret audit logs. Only the authorized authentication worker retrieves secrets just in time. Never include secret values in URLs, AI prompts, logs, screenshots, telemetry, reports, analytics or browser/client payloads after submission. Mask values in the dashboard and allow replacement rather than revealing them.
- Filter/redact sensitive inputs, tokens, personal data and confidential content before evidence retention or AI processing. Use only necessary, authorized private excerpts. Validate local processing/storage permissions, retention, model egress and isolation before enabling private audits. Never send private content or API test material to external AI, even with customer scan authorization; no external fallback.
- Enforce server-side tenant, project, report, profile and entitlement checks on every API, job, download and secret operation; isolate evidence, queues, caches and storage access. Never share private data or a private result cache across tenants, profiles or public requests. Permit reuse only inside an identical authorized context with matching scope and freshness. Private reports default to authenticated dashboard access with notification emails, not private evidence in email attachments; secure expiring scoped downloads only as authorized.
- Plan retention/deletion for credentials, evidence, sessions and backups. Revocation prevents new execution and cancels pending access; define how authorized historical evidence is retained or deleted. Test for cross-tenant/report leakage, credential exposure, prompt injection, destructive interactions and access revocation before release.

## Optional scan learning and scan credits

Only when a completed scan provides a genuine useful improvement opportunity and the authorized registered customer is eligible, display an optional post-scan Yes/No offer. Yes grants one additional scan credit once and permits local anonymization for internal quality improvement; No/dismissal/expiry or no opportunity deletes temporary scan data, keeping the finalized report card and locked/entitled report content. Yes also deletes raw scan data after safe anonymization, retaining only an anonymous learning artifact. Keep credit balance and minimal grant history separately; no loss of report access or entitlement on refusal/withdrawal. See [scan improvement and credit program](scan-improvement.md) for rules, deletion and legal release gates.

## Packages and entitlements

The four customer packages (Free, Pro, Business, Enterprise) and their progressive report-card views are confirmed; each previews the immediately next tier with its protected content locked. See [package specification](packages.md). Package names are fixed; detailed module entitlements, feature limits, usage, retention and scope below remain proposals, not final sold entitlements.

| Capability | Free | Pro | Business | Enterprise |
| --- | --- | --- | --- | --- |
| Public scan and summary | Yes | Yes | Yes | Yes |
| Detailed entitled report/export | No | Yes | Yes | Yes |
| Registered dashboard/report history | Optional limited summary | Yes | Yes | Yes |
| Fresh manual rescans | Limited | Included quota | Higher quota | Contracted scope |
| Scheduled monitoring | No | Optional | Yes | Yes |
| Authorized authenticated audits | No | No | Yes | Yes |
| Website projects | Limited | Limited | Multiple | Contracted |
| Target login profiles | No | No | Multiple | Contracted |
| Custom audit scope/configuration | Basic | Standard | Advanced | Advanced |
| Team accounts | No | No | Limited/proposed | Yes |
| API access | No | No | No | Proposed |

Existing accountless EUR 49.95 one-time public full report and EUR 29.95/month single-website annual public monitoring are pricing hypotheses preserved separately. Do not assume those prices buy authenticated access, unlimited rescans or multiple sites. Validate scan/model/storage costs, support, secure access overhead, willingness to pay, retention, quotas, overage approvals, billing and renewal before publishing new package prices. Do not automatically start a paid plan after a Free run.

## Enterprise capabilities

The [enterprise platform specification](enterprise-platform.md) describes the proposed seventeen-module/four-family catalog and cross-module features for portfolio views, team/SSO access, custom scenarios, industry benchmarks, white-label reports, API/webhooks, scheduling, trend reporting, Jira/GitHub integrations and configurable assessment criteria. External SSO, webhooks that disclose data, and Jira/GitHub integrations remain blocked under the first-party policy pending explicit approval. These are planning proposals, separately entitled and release-gated. Existing accountless prices do not include automatic access to expansion modules, and advanced change-analysis packaging must not remove existing monitoring history/comparisons.

## Proposed rollout

1. Validate public audit engine and report quality using existing methodology; preserve guest flow.
2. Add optional secure customer accounts, saved projects, server-side entitlements, report history and on-demand rescans; confirm report ownership and isolation tests.
3. Add monitoring controls, scheduled execution, change comparisons and metered package limits.
4. Prototype authenticated audits on controlled test apps with dedicated accounts; threat model, vault/session isolation, QA, privacy review and separate calibration. Pilot only after release gates pass.
5. Pilot Product Functionality Assurance (M07) for controlled authorized apps; expand to the other product, market and digital assurance modules, multiple roles/websites, team permissions and enterprise integrations as validated.

Open decisions: brand name, target customers, package module assignments/prices/limits, account and authorization verification mechanisms, credential and identity providers, data retention and processing policy, report import/export and downgrade rules, scope and calibration for authenticated analysis. No implementation or production access is included in this specification.
