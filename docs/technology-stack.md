# Technology stack and deployment plan

**Status:** Planning only — 1 January 2027. The owner has confirmed C#/.NET, Docker containers and a dedicated MySQL database container. The additional selections below are proposed defaults to validate before implementation. This is neither a running environment nor permission to start infrastructure or code.

## Technology choices

| Layer | Planned technology | Status / constraint |
| --- | --- | --- |
| Language and framework | C# / .NET 10 LTS | C#/.NET confirmed; use supported LTS and current patches at implementation |
| Web application and first-party APIs | ASP.NET Core | Proposed |
| Public site, customer portal and admin | Blazor Web App, server rendering where appropriate, selective interactivity | Proposed |
| Styling | One shared CSS design system, reusable semantic classes, CSS tokens and Blazor components | Confirmed rule; Tailwind optionally as local build tool, no page-specific styling or ad hoc utility patterns; see [design system](design-system.md) |
| Relational database | MySQL, dedicated Docker container | Confirmed; select supported MySQL LTS release and pin reviewed image version |
| Data access and migrations | Entity Framework Core with compatible MySQL provider | Proposed; validate support for selected .NET/EF Core/MySQL combination and license before choosing provider |
| Account authentication | ASP.NET Core Identity | Proposed; own account system, no outsourced identity provider |
| Web scanning | Microsoft Playwright for browser rendering, AngleSharp for HTML parsing, .NET HttpClient for bounded HTTP/API operations | Proposed |
| Background and scheduled tasks | .NET Worker Services, durable MySQL-backed queue/job state, evaluate Quartz.NET for scheduling | Proposed; persist work, enforce leases, concurrency, retries and idempotency |
| AI | Provider-neutral .NET adapters, self-operated local inference (Ollama is a candidate) and separately approved external public-evidence providers | Configurable routing confirmed; runtimes/providers remain open |
| Automated testing | xUnit and controlled integration/browser fixtures | Proposed |
| Packaging and run topology | Docker; Docker Compose on Linux as initial deployment design | Containers confirmed; Compose/Linux proposed |
| Reverse proxy / HTTPS | Caddy (or equivalent self-operated proxy) | Proposed; no external hosted proxy/service approval |

MySQL replaces PostgreSQL in the proposed stack. Do not select or provision PostgreSQL as the default relational store. Avoid introducing a second application language or managed dependency unless a real requirement justifies it. Open-source packages and locally operated containers are not outsourced data-processing services, but still require dependency, license, telemetry and network review.

Use the [security architecture](security-architecture.md) as the mandatory design baseline, including supported hybrid TLS where verified, secure first-party identity, secrets storage, hardened containers, network isolation and crypto agility. Exact crypto/runtime/proxy compatibility, key management and WAF tooling remain gated.

The public, customer and [admin portal](admin-portal.md) must use the same [shared design system](design-system.md). Build shared components before individual pages; no separate admin stylesheet/theme.

## Initial deployment topology

Start with a modular monolith and dedicated workers, not an unnecessarily distributed microservice platform. Plan a Docker Compose deployment with separately built/versioned images and persistent volumes where needed. These are logical service roles; final names, counts and resource sizing are provisional.

| Container/service | Responsibility | Network and data boundary |
| --- | --- | --- |
| Reverse proxy | HTTPS termination and routing to web application | Only intended public ingress; HTTPS configuration subject to first-party policy |
| Web application | Public site, customer/admin portal, first-party API, identity, entitlements, report projections and job submission | Internal database access with least privilege; no raw credential disclosure |
| Public scan worker(s) | Crawl/render public pages, run authorized public modules, validate and finalize evidence | Restricted target egress; approved external inference only via classification/allowlist gate; no access to private credentials or findings |
| Private/API scan worker(s) | Authorized authenticated browser/API tests with separate execution context | Restricted approved target egress; own local AI only, no external inference route; just-in-time approved credentials |
| MySQL | Durable account, project, authorization/entitlement, credit, job/schedule, finalized report and configuration/audit metadata | Dedicated container; persistent volume, internal-only network, no public DB port |
| Local AI inference | Internally operated model execution, separately configurable models | Isolated internal service; no external inference or telemetry. Containerize when supported; independently dimension GPU/CPU resources |
| Migration/maintenance jobs | Controlled schema migrations, retention cleanup, backup/restore operations | Restricted operator/service identity; not public |

A scheduler may initially run within a dedicated worker rather than require another always-on process. Workers can scale independently from web traffic. Public/private execution and browser contexts must remain isolated even when hosted on the same physical infrastructure; containers alone are not a sufficient security boundary. Do not make a Docker socket, host filesystem or internal infrastructure accessible to untrusted page content. Separate worker permissions and restricted network policies must be validated before enabling private/API scans.

## Persistence, secrets and configuration

The owner delegates detailed MySQL schema decisions. See the [conceptual database design](database-design.md) for logical entities and persistence constraints, and [AI-led scanning engine](scanning-engine.md) for job lifecycle.

- Use MySQL as the initial durable relational system of record with an explicitly versioned schema. Persistent volumes must survive container recreation. Restrict service accounts, use encrypted transport where appropriate and protect data volumes, backups and keys; do not rely on a container's writable layer as durable storage.
- Keep ordinary application/report data distinct from target credentials, temporary captures and session material. Use a dedicated encrypted first-party secrets store or equivalent separate mechanism with scoped just-in-time access and key rotation; never put customer credentials, AI keys or database passwords in source control, images, reports or prompts. Deployment secrets are supplied securely at runtime.
- Keep finalized report card and finalized report content under server-side tenant and entitlement controls; delete temporary scan artifacts per [scan improvement policy](scan-improvement.md). Design bounded cleanup, crash recovery and expiry for staging/quarantine and backup retention, not indefinite raw evidence archives. Store only necessary finalized supporting evidence, and separate private/public context.
- Preserve immutable run configuration and actual execution scope, model/version/check versions, provenance, coverage and statuses. Use transactional, idempotent job completion and credit updates; report real execution state. An upgrade exposes an entitled report projection, not a new fabricated finding or a different score.
- Keep dev/test/staging/production configuration, data, secret references and network boundaries separate. Use synthetic fixtures for testing. Model endpoints and assignments remain versioned, validated and changeable by authorized operators in development and production without code/build changes for existing adapters, with per-run snapshots and rollback. See [AI routing](ai-processing.md). No secret enters any model; actual private/API/mixed content and improvement artifacts never leave local inference.
- Plan restricted target egress, redirect/DNS/IP revalidation and protection against server-side request forgery, access to internal services and metadata endpoints, unsafe downloads and prompt injection. Apply target authorization, rate limits and job resource budgets. No automatic external fallback from local inference.
- Keep first-party operational metrics and non-sensitive logs separate from raw evidence; no unapproved external logging, analytics, backups, email, hosting or other processing integrations. The [first-party policy](../legal/first-party-policy.md) is unchanged.

## Incremental implementation gates

1. Confirm supported dependency versions and licenses, choose MySQL provider, document initial schema, container base images, build/dependency pinning and secure configuration strategy.
2. On implementation approval, establish local Compose environment, health checks, persistent MySQL volume, controlled migrations and a minimal vertical slice using synthetic public fixtures.
3. Validate queue persistence across restart, worker retries/cancellation, bounded concurrency, truthful progress, report projections and deterministic scoring fixtures.
4. Test tenant isolation, authenticated role/profile authorization, network isolation, local-only routing, secret access, and retention/deletion before private/API release.
5. Exercise backup and recovery, restore tests, migration rollback/forward recovery, health/readiness, patching, resource limits and container upgrades before production. Verify no unapproved telemetry or data transfer; retain [legal release gates](../legal/compliance-checklist.md).
6. Measure browser and AI CPU/RAM/GPU, disk, throughput and scan cost. Add capacity or additional services only where measured needs justify them. No Redis, Kubernetes or separate microservice architecture required initially.

Exact package dependencies/versions, server sizing/ownership/location, model providers, local inference runtime, secrets mechanism, database migration strategy and backup/retention periods remain open. No Dockerfile, Compose file, schema, application project, network or deployment has been created by this planning decision.
