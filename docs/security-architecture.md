# Security architecture and post-quantum readiness

**Status:** Approved design direction only — 1 January 2027. Implement practical, maintainable security controls using supported platform components; advanced post-quantum features are conditional on compatibility and verification. No implementation, deployed protection, certification or launch is implied.

## Principles

Security and privacy by design, defense in depth, least privilege and zero-trust authorization, cryptographic agility and first-party operation. Fundamental security is included in every package (Free, Pro, Business, Enterprise); it is never a paid upgrade. Optional enterprise governance capabilities may differ, but safety, isolation and evidence integrity may not. Apply [first-party policy](../legal/first-party-policy.md), [AI routing](ai-processing.md), [retention](scan-improvement.md) and [technology stack](technology-stack.md) without exception. Use OWASP ASVS 5.0 as a verification baseline (target Level 2 for the application; evaluate additional high-assurance controls for secret-bearing/admin services). No certification claim.

## Post-quantum strategy

Use standardized, maintained cryptography through the runtime, operating system and proxy. Do not invent crypto algorithms, implement KEMs/signatures ourselves, or introduce a custom cryptographic network protocol. Start with the controls below; avoid forcing a complete PQ migration before interoperable components exist.

| Control | Design priority |
| --- | --- |
| TLS 1.3 | Prefer modern TLS 1.3, validate certificates and hostnames on every hop. Keep only reviewed compatibility options for public clients; disable obsolete TLS and insecure cipher suites. |
| Hybrid post-quantum key exchange | Prefer X25519MLKEM768 where a supported proxy/client pair negotiates it; Caddy documents this group. Verify the actual container build and handshake. Evaluate other standardized hybrid groups as libraries and policy evolve. Classical-only connections may remain for compatible public clients under a documented policy; never label them PQ-protected. Restrict sensitive internal routes to verified policy; do not silently downgrade a PQ-required route. |
| ML-KEM (FIPS 203) | Use via supported standard protocol/library for key establishment; not as a substitute for bulk symmetric encryption. .NET 10 platform APIs depend on the underlying OS crypto library (e.g. OpenSSL 3.5+ on Linux); test actual runtime capabilities. |
| ML-DSA (FIPS 204) | Plan for supported PQ signatures where appropriate, starting with verifiable finalized-report manifests after interoperability and key lifecycle validation; do not claim PQ web certificate authentication until verified end to end. |
| SLH-DSA (FIPS 205) | Alternative future signature option; assess size, performance, ecosystem support and need before adopting. |
| AES-256-GCM | Preferred authenticated application encryption for necessary sensitive stored fields and secrets using reviewed APIs and nonce uniqueness; use authenticated, encrypted backups and host/volume encryption as defense in depth. |
| Crypto agility | Version algorithm, key ID, parameters and ciphertext/signature formats. Inventory certificates, keys, dependencies, data lifetimes and network hops. Establish rotation, revocation, key recovery, controlled migration and verification of legacy artifacts; require authorized configuration validation and audited changes. Never allow configuration to weaken mandatory minimums. |

Hybrid TLS protects the negotiated key exchange, not every signature, endpoint, at-rest system or user credential. No claims of being "quantum-proof", fully quantum-safe, compliant or certified without evidence. Recognize long-lived confidential data and harvest-now/decrypt-later risk; minimize retention and prioritize channels accordingly. Keep browser compatibility, certificate issuance, internal MySQL and service transport, and external target capabilities distinct. For each, record what actually negotiated and whether PQ is supported, not assessed or unavailable; do not infer support from a runtime version. Public certificate issuance/renewal and any external service use must be reviewed under existing policy. No changes to approved external AI scope.

## Practical platform baseline

| Area | Design control |
| --- | --- |
| Platform accounts | ASP.NET Core Identity; hashed passwords (prefer vetted Argon2id with independent salts and benchmarked OWASP-aligned parameters; if not suitable, reviewed adaptive PBKDF2 with current guidance). Version hash parameters and upgrade on login. Never reversibly encrypt platform passwords. |
| Authentication | Offer passkeys/WebAuthn as a phishing-resistant primary login and TOTP MFA for registered users; mandatory MFA or verified appropriate high-assurance authentication for administrators and sensitive access, including secret management. ASP.NET Core Identity passkeys are primary authentication, not built-in second-factor support; validate any step-up implementation separately. Secure recovery, rate limiting, revocation and session expiry; no weakened recovery bypass. |
| Web/API | Secure HttpOnly/SameSite cookies, anti-CSRF and appropriate CSP/security headers, server-side input validation, parameterized DB queries, output encoding, least-privilege endpoints, explicit CORS, token rotation/revocation where applicable, rate limits and abuse prevention. Authenticate/authorize every report, export, job, profile, secret and administrative operation; never rely only on UI locks. |
| Tenant isolation | Enforce ownership and scope server-side at every resource access and worker execution. Separate tenant/profile credentials, evidence, queues, caches and authorization. Test cross-tenant access, unentitled report projections, revoked profiles, and race conditions. |
| Customer target credentials | Unlike platform passwords, authorized target-site passwords/API tokens may need retrieval. Encrypt in a dedicated first-party vault or equivalent separate encrypted store; per-record envelope encryption, keys separate from MySQL/its backups, just-in-time worker access, rotation/revocation, no readback in UI, no secrets in docs/logs/reports/screenshots/prompts. Prefer scoped test accounts and revocable tokens. |
| Database and keys | Dedicated MySQL container; no public database port, least-privilege service identities, authenticated TLS on internal data paths, restricted migrations. Encrypted volumes/backup storage, protected key store, tested restore/rotation, persistent protected ASP.NET Data Protection keyring for session continuity. Keys must not be stored unprotected alongside ciphertext. |
| Containers and host | Supported patched images pinned to reviewed versions/digests, non-root where supported, drop unnecessary capabilities, no privileged mode or exposed Docker socket, read-only filesystem where practical, scoped writable temp volumes, seccomp/AppArmor or equivalent, host firewall, CPU/memory/time limits. Isolation must be verified; containers are not a complete sandbox. |
| Gateway | Self-hosted Caddy (candidate), HTTPS, firewall, request limits; evaluate maintainable self-hosted WAF/rules as defense in depth, not a substitute for application checks. No external WAF/CDN or traffic-processing service without explicit approval. |
| Dependencies/build | Maintain SBOM, audit NuGet dependencies and scan container images using first-party runs (Trivy candidate); review licenses and vulnerability remediation before releases. Verify image provenance, pin dependencies, protect CI/deployment credentials, no customer evidence in external build tooling. |
| Operations and backups | First-party security logs/alerts, least-privilege operator access, sanitized event records, incident response, patching, encrypted backups and restore drills. Never log secrets/private evidence. Retention and deletion apply to temporary captures, backup lifecycle and recovery. |
| Report integrity | Preserve immutable, versioned reports and authorization-specific projections. Start with deterministic manifests and integrity checks; evaluate signing with maintained verified standard signature APIs (ML-DSA candidate) when practical. Signature proves artifact integrity/origin, not the truth of every finding. |

Choose a small number of components with a documented owner, update method, backups and recovery runbook. Do not add a custom security microservice, separate WAF stack or PKI just for marketing; introduce new components only when a validated control cannot be met with simpler supported options. No vendor selection, exact package versions, authentication/recovery details or certification status is finalized here.

## Scan-worker and AI trust boundaries

- Target URLs, HTML, documents, JavaScript and model outputs are untrusted. Enforce both network-level and application-level egress controls on every request/redirect/subresource: permitted schemes and destinations, validated resolved addresses, block loopback/private/link-local/metadata and service-network access, DNS rebinding protection, size/time/rate limits. Explicit authorization for a private target does not permit arbitrary internal network access; private network support requires a separately approved isolated design.
- Keep untrusted browser execution isolated from host, infrastructure, DB, vault and other tenants. Separate public and private/API workers, per-run fresh browser context, minimal scoped broker interfaces, no credentials crossing scope or origin, and revoke access/cancel queued work when authorization expires.
- Own local AI exclusively for authenticated/private, actual API, mixed/private-derived and improvement data. Only independently verified eligible public evidence can pass an approved external AI gateway. Enforce at the network and data-classification boundary; no external fallback. Credentials never enter any model, and scanned content cannot authorize tool calls or change policies.
- Validate scope, message provenance, output schema and evidence against deterministic checks; model generated output cannot execute commands or change authorization. Default read-only and no intrusive security tests; follow [acceptable use](../legal/acceptable-use.md).
- Retain finalized report card/content only as agreed; delete temporary data when not eligible/consented, and after approved anonymization. Do not create persistent debug copies, secret-bearing traces or learning datasets from raw customer material.

## Package and module distinction

All packages get the same mandatory transport policy, data isolation, secure account options when registered, data encryption, incident response and safe execution. Advanced role governance, customer-visible audit logs, custom organizational policies and similar enterprise features remain proposed entitlement decisions, not additional fundamental protection. M15 [Security Posture Assessment](../modules/security-posture.md) may separately report non-invasive observable PQ/TLS readiness of authorized targets. This does not certify target security or alter existing calibration, module prices, or customer authorization.

## Verification and release stages

1. **Foundation:** threat model, supported HTTPS, verified hybrid handshake on compatible clients/proxy, secure defaults, identity and recovery, authorization matrix, secret storage, encrypted MySQL connections/backups, network restrictions, dependency scans and basic monitoring before live customer data. Document actual protocol negotiation; do not claim protections from configuration alone.
2. **Before public scan release:** test SSRF across redirects, browser subresources and DNS changes, resource exhaustion, injection, malicious pages/downloads, prompt injection, report/entitlement authorization and temporary-data deletion. Formalize reviewed ASVS baseline and incident procedures.
3. **Before private/API release:** test credential isolation/rotation, step-up authentication, malicious targets, tenant/profile isolation, target restrictions and external model boundary egress denial; prove secrets never reach any model, and private/API material never reaches external models, logs or unapproved destinations. Verify restoration, retention and authorization revocation. Block the capability if any gate fails.
4. **PQC migration:** inventory all public/internal TLS and cryptographic use; test compatible Linux/.NET/Go/proxy/DB versions, handshake evidence, fallback policy, performance and legacy-client interoperability. Maintain crypto agility from the start. Add ML-DSA report signatures and other migration work only with proven library support, key management and verification. Review current standards and crypto inventory on upgrades and periodically; keep a rollback/migration plan without enabling deprecated algorithms indiscriminately.
5. **Production:** validate hardened images and service permissions, restore drills, monitoring and incident response; verify the applicable legal release checklist and actual privacy statements. Document remaining gaps and do not market unverified security claims.

## Reference guidance

- [NIST PQC standards and transition guidance](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)
- [Microsoft .NET cross-platform cryptography](https://learn.microsoft.com/en-us/dotnet/standard/security/cross-platform-cryptography)
- [OpenSSL 3.5 TLS configuration](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/)
- [Caddy TLS documentation](https://caddyserver.com/docs/caddyfile/directives/tls)
- [ASP.NET Core Identity passkeys](https://learn.microsoft.com/aspnet/core/security/authentication/passkeys/?view=aspnetcore-10.0)
- [OWASP ASVS](https://asvs.owasp.org/), [password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)

No implementation work, live security test, actual encryption or production configuration change is included in this design update.
