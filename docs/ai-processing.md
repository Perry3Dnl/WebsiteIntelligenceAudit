# AI processing and model routing (confirmed)

**Status:** Product architecture requirement, not implementation. External and internally operated AI models will be used. The evidence classification, not the package price, controls routing. This supersedes the earlier prohibition on all outside AI inference; all other outside-service restrictions remain in place.

The [AI-led scanning engine](scanning-engine.md) defines orchestration, bounded tool execution, validation and finalization. Customer-specific automated support, if implemented, is own local AI only; see [self-service portal](customer-platform.md#self-service-by-default-confirmed).

## Configurable models and development freedom (confirmed)

During development we may experiment with any suitable available AI model/provider, internal or external, and change models without rewriting scan modules. In production the same configuration mechanism is available to authorized operators: switch between approved models/providers or assignments without editing module code or deploying a new build, provided the required adapter already exists and all data-routing and approval rules remain satisfied. Use synthetic, fictional, sanitized or independently verified eligible public test evidence. Mock authenticated pages and API scenarios with synthetic test fixtures to compare external models in development if no actual private/API data, credentials, customer identifiers, or sensitive content is involved. Real authenticated pages, actual API testing, mixed/private-derived customer evidence and improvement artifacts remain local-only even in development. A development setting must never weaken the production privacy guard.

### Model configuration requirements

- Use a provider-neutral model adapter/registry and a versioned configuration, not hardcoded model choice inside a module. Support configuration in every environment, including production; provide authorized operator/admin selection by module, task and environment (e.g. extraction, analysis, evidence verification or report wording); no customer control that bypasses routing.
- Registry records provider, model identifier and version, local/external execution classification, capability/task suitability, supported context/response constraints, approved data classes, enabled environments, budget/time limits and adapter version. Endpoint/credential references are managed securely outside prompts, reports and source control. Model identity is verified by configuration/actual route, not a user-entered label.
- Make the assignment for public evidence and the assignment for local-only evidence independently configurable. In production, validate proposed configuration against registry, scope and routing before activation; version and audit each change, show current model assignments and allow rollback. Activate atomically for new runs; in-flight runs retain their approved configuration snapshot. Changes to a provider/endpoint still require applicable privacy and security approval; configuration cannot authorize a forbidden route. In production, external models may receive only eligible public evidence from approved providers. Private/authenticated/API/mixed learning paths require verified local models. No external fallback; unavailable compatible model means retry allowed local model or mark not assessed.
- Use isolated development/test/staging/production settings and stores, least-privilege model administration, validation before activation, explicit approved promotion and rollback. No unapproved production endpoint or provider activation. Do not copy real customer information to test data or treat a synthetic test as a live result.
- Snapshot selected provider/model/version, configuration, prompt/check versions and actual routing for each immutable run (redact secrets). Changing settings affects future runs only; never silently rescore or rewrite historical reports. An authorized operator can initiate a separately recorded fresh rescan under the new configuration if needed. Cache/reuse requires compatible method, model/configuration and scope, and must preserve actual capture time.
- Compare candidate models on the same permitted fixtures for source accuracy, false positives/missed findings, repeatability, structured-output validity, latency and cost; choose defaults through evaluation. Record provisional results accurately and retain only permitted test material. Keep model-specific differences and rubric calibration versions explicit.

The target application foundation is C#/.NET, Docker and a containerized MySQL database (see [technology stack](technology-stack.md)). No specific AI provider, local inference runtime or adapter interface has been selected. Model selection and routing remain configurable planning requirements.

## Routing matrix

| Evidence/task | External AI | Own local AI |
| --- | --- | --- |
| Anonymous, independently verified public website pages and permitted public documents | Yes, for eligible minimized public evidence only; external AI is the planned default | Yes, where needed or safer |
| Publicly observable business listing/social profile evidence (M17) | Yes, for eligible minimized public evidence only; no external source API or search outsourcing implied | Yes |
| Authenticated pages, paid areas, account dashboards, role-specific content and private documents | Never | Required |
| API testing, requests, responses, payloads, logs and API analysis — even if an endpoint is publicly documented or accessible | Never | Required |
| Credentials, tokens, cookies, session secrets | Never | Never passed to any AI model; authentication/test worker uses secrets separately |
| Mixed public/private analysis, cross-role or public-promise-versus-private-product comparison | Never for combined material or private-derived output | Required |
| Unknown provenance, sensitive data or uncertain classification | Never | Local only if authorized and necessary; otherwise exclude/not assessed |

Public documentation about APIs may be analyzed as an ordinary public page for public information audits; actual API testing or API traffic analysis stays local. An authorized API being tested is a target, not a third-party data processing or enrichment service; external source APIs remain unapproved. A page accessible while logged in is not automatically public. Only a separate verified anonymous capture can enter the external-eligible stream.

## Enforced evidence and prompt boundaries

- First-party crawler and testing workers collect evidence within approved scope. Attach provenance (capture context, access mode, source locator, date, profile/tenant and classification) to artifacts. Use separate public and private/API execution stores and scoped permissions.
- External AI receives only necessary approved excerpts/metadata independently captured from public pages, with public source references where required. Remove account/customer identifiers, raw personal data, secrets, sensitive content, private instructions, report history, query tokens, nonpublic URLs and private-derived facts from payloads; do not send full raw browser sessions, screenshots or API traffic. If minimization or independent public status cannot be established, route local or withhold the check.
- Treat derived evidence (summaries, embeddings, retrieval results, model context, caches, tool outputs) as at least as restricted as its most restrictive source. Never send a local private summary or mixed report to external AI for polishing, translation, scoring, embeddings, or debugging.
- Enforce routing server-side with an explicit allowlist at the external model boundary. No external fallback on local model timeout/unavailability. Record not assessed or retry locally; never compromise privacy to finish a report. A customer's permission to scan a private target does not authorize external processing under this policy.
- Credentials/session material are used only by the approved authentication/test worker, not by any model. Redact even local model inputs and retained evidence where unnecessary. No model training on customer data; no advertising, marketing-data sharing or data sales.
- Local AI means inference operated within our controlled environment, without sending model inputs/outputs to external inference, embeddings, telemetry or monitoring endpoints. Audit software/data paths and egress; do not equate a model's open-source license with private deployment.

## Approved external use and transparency

Select and verify external AI providers before enabling public processing; provider identities, data locations, retention, no-training terms, lawful basis and contractual/transfer safeguards where relevant remain open. No vendor may receive customer account data, private audit evidence or API test material. Review public-source personal-data processing and intellectual-property/source permissions before use. Do not promise 'no third parties' or absolute locality for public analyses; accurately disclose the restricted external AI use and actual data flows. Other external services (payments, hosting, email, integrations, analytics) are not authorized by this decision and remain governed by [first-party policy](../legal/first-party-policy.md).

## Optional improvement processing

Follow [scan improvement](scan-improvement.md): evaluate genuine learning eligibility locally during ordinary validation, require valid opt-in before using a candidate for improvement, then anonymize locally only and delete temporary raw data. Never forward improvement inputs/outputs to external models, even from a public scan. No customer-data model training or fine-tuning; use anonymous aggregate findings or synthetic test patterns to improve scan rules and quality. Ineligible, declined or expired offers automatically delete temporary data. Final report card/content remains under existing authorization.

## Release tests

- [ ] Development model can be changed through configuration without module code changes; synthetic fixtures permit model comparison, while real private/API/customer data cannot reach external models even in development.
- [ ] Model assignment is versioned, operator-authorized, routing-validated before activation and rollback-safe; historical reports remain immutable. Verify a production config-only switch without new code/build, in-flight runs pinned, and incompatible routing change rejected.
- [ ] Verified public page with safe excerpts routes to approved external model.
- [ ] Authenticated/paywalled/mixed/private-derived artifact, API response or unknown provenance cannot cross external boundary, including retries, exports, embeddings, prompts, tool calls, diagnostics and error logs.
- [ ] Public document accidentally containing secrets or unnecessary personal data is redacted or excluded; test query tokens and source metadata.
- [ ] Cross-scope comparison runs locally; external public findings can enter local comparison without private outputs flowing back.
- [ ] Local model unavailable: explicit partial/unassessed outcome, no external fallback.
- [ ] Tenant/profile isolation, minimal data retention, model/tool egress and provider contractual/privacy conditions verified.
- [ ] User-facing privacy notice, terms/DPA and report labels match the actual routing; record public external vs local execution accurately without exposing secrets.

No implementation, model/provider selection or actual data transmission is part of this planning change.
