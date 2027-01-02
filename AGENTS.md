# WebsiteIntelligenceAudit — project instructions

This repository is planning-only until implementation is explicitly authorized. Follow the [confirmed project decisions](docs/project-decisions.md), [security architecture](docs/security-architecture.md) and [first-party policy](legal/first-party-policy.md).

## Mandatory frontend rule

Every public, customer, administration, authentication, report and other application page must use the single [shared design system](docs/design-system.md). Reuse shared CSS classes, design tokens and reusable Blazor components. Do not add page-specific CSS classes/files, inline styles or separate visual themes to solve individual pages. If a truly new pattern is necessary, create or extend a documented generic shared component/class using the existing tokens and verify affected pages. Tailwind, if retained, is a build tool, not an exemption from sharing style patterns.

Never fabricate audit results, scores, progress, metrics or customer data. Follow the authorized scope, evidence, data-routing, retention and entitlement requirements in the planning documents.
