# Database design and persistence

**Status:** Technical design delegated by the owner — 2 January 2027. This is a conceptual relational model for containerized MySQL; schema details, migrations and indexes will be chosen by the implementation team and validated against the product. No SQL or deployment is created.

## Logical entities

| Domain | Proposed records |
| --- | --- |
| Identity and tenants | Accounts, workspaces/organizations, memberships, roles, identity sessions and revocation metadata. Identity password hashes and authentication factors are managed through the reviewed identity system. |
| Target management | Website projects, scopes, target authorization, test-profile metadata and opaque references to separate encrypted secret storage. Never store raw target passwords in ordinary tables. |
| Product catalog | Stable module/check IDs, module versions, package versions, feature/usage rules, entitlements and scoped report grants. |
| Commercial and credit ledger | Purchases, subscriptions, invoices/settlement references, credit ledger entries/reservations, improvement grants, quota and idempotency records. No raw payment card data; pricing rules and payment-provider decisions remain open. |
| Scan orchestration | Scan request, run, module run, task/job state, lease, scheduling, attempt metadata and actual progress, cost/usage and configuration snapshot. |
| Final reports | Immutable finalized report/card, finding, evidence reference/excerpt, coverage, score/rubric and comparison metadata; authorized projections are derived from finalized results, not duplicated mutable findings per tier. |
| Configuration | Versioned approved model/provider/task configuration, policy and rubric versions, activation/rollback records (secret references only). |
| Retention and service operations | Consent/offer metadata, cleanup jobs, security events, support cases and minimal incident/operational records, with independently defined access and retention. Keep only demonstrably anonymous improvement artifacts in separate restricted storage. |

## Constraints and operational approach

- Use tenant/project ownership and foreign-key relationships, enforce server-side resource authorization plus scoped service identities; private evidence never enters public cache or another tenant's report. Guest report access is scoped to verified ownership, not a public website URL.
- Use stable IDs, UTC timestamps, versioned schemas, reviewed EF Core migrations, transactions and uniqueness constraints for idempotent queue transitions, purchases and credit grants. Model ledger balance from transactions; ensure atomic reservation, debit/release/refund rules once agreed. One eligible improvement reward per authorized scan, not per retry.
- Store only necessary finalized evidence; keep raw crawl/browser/API working material in short-lived separate execution stores with access control, bounded expiry and cleanup recovery. Do not retain raw temporary artifacts as ordinary database rows/backups. Revocation and deletion must respect the defined policy and backup lifecycle. See [scan improvement](scan-improvement.md).
- Secure MySQL with authenticated TLS, persistent volumes, network isolation, scoped DB identities, encryption and tested backups. Key material and customer target credentials remain in separate first-party secure storage. Follow [security architecture](security-architecture.md).
- Keep normalized core transactional records; allow versioned structured payloads for module-specific result details where justified. Avoid premature sharding, extra data stores or schema-per-module duplication. Validate indexes, access paths, migration/recovery and volume needs from real controlled workloads.
- Exact entity columns, relationship cardinalities, MySQL version/provider, retention timing, credit semantics, migration tooling, backup schedule and recovery objectives are implementation/release decisions; no customer-facing commitment is added.
