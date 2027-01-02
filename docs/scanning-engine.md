# AI-led scanning engine

**Status:** Approved direction — 2 January 2027. AI drives the audit process; implementation, model choices and numerical budgets remain unapproved. C#/.NET orchestrates local tools, policies, persistence and verification. AI is not an unrestricted autonomous browser or a source of truth independent of observed evidence.

## Responsibilities

- AI plans an audit within its selected module, identifies relevant pages and journeys from verified inventory, interprets evidence, generates candidate findings, identifies missing evidence, requests permitted follow-up observations and explains results. Each module runs independently with a versioned method, structured task/output contract and actual coverage. A combined run can share compatible evidence while respecting scope, privacy and budgets.
- Deterministic .NET services execute bounded crawling, browser interaction and permitted API requests; validate final URLs, access, HTTP outcomes, evidence provenance, secrets, structured outputs and applicable check rules. The policy layer—not the model—authorizes every action, network destination, authentication scope, data route, budget and report entitlement.
- Apply [AI routing](ai-processing.md) to each task and artifact. Eligible independently verified public evidence may use approved external AI; actual authenticated/private/API, mixed and improvement processing always uses our own local AI. Secrets remain outside every model. AI cannot instruct the system to weaken a restriction or fall back externally.
- Model-generated findings are hypotheses until checked against recorded evidence. Validate or mark uncertain/not assessed; never manufacture a finding, promise exhaustive coverage or let the model invent a score. Compute released scores deterministically using applicable validated rules; M07–M17 remain separately gated. Preserve v0.8/formula v0.2 for the original baseline.

## Lifecycle

| Stage | Activity |
| --- | --- |
| Request and validation | Guest or account submission, authorization, selected module/scope, entitlement and budget; show price/quota and obtain required approval before charged work. Reject disallowed targets. |
| Queue | Persist job and versioned config/method snapshot, reserve eligible credits idempotently if applicable, and assign scoped worker capacity. No duplicate billing or cross-tenant reuse. |
| Discovery and plan | Inventory permitted pages/documents, verify anonymous access independently, prioritize representative templates and objectives, generate bounded AI task plan. |
| Evidence collection and analysis | Execute approved browser/HTTP tools; maintain capture provenance, coverage and classification; AI analyzes evidence, requests bounded additional checks, and iterates within policy. |
| Verification | Validate findings, reconcile contradictions, deduplicate, apply deterministic checks and score only with calibrated rubric. Mark unavailable, partial or uncertain evidence honestly. |
| Finalize | Commit immutable report card and finalized report content, actual model/method configuration and execution state; enforce entitlement projections. Deliver as soon as ready; no simulated waiting or progress. |
| Retention | Delete temporary scan artifacts automatically unless a genuine eligible improvement opportunity allows a bounded opt-in window. Follow [scan improvement](scan-improvement.md). Independently retain necessary job/credit/security metadata without raw evidence. |

## Worker and recovery design

- Use durable MySQL-backed job state and scoped workers; separate public and private/API network and evidence boundaries. Plan queued, running, completed, partial, blocked, failed, cancelled and retry/recovery states. Track stage and actual counts, not arbitrary progress percentages. Distinguish cancellation request from confirmed stop.
- Use bounded leases/heartbeats, idempotent transitions, cancellation, safe limited retries and expired-job recovery. Resume only from still-permitted, unexpired checkpoints; otherwise restart authorized work with explicit fresh capture dates. Revalidate revoked authorization before work/retries. Never use old evidence to simulate a rescan.
- Provide actionable customer status such as target unavailable, authorization missing, budget reached, model unavailable or temporary failure; redact sensitive details. Partial reports disclose actual coverage; do not score unassessed scope as passed. Credit handling for cancellation, partial/failure and retries is a commercial decision to validate; do not charge again for an automatic retry of the same authorized job.
- Track per-run model token/usage, latency, tool and browser resource usage, worker duration and internal estimated/actual costs where measurable, without persisting raw prompts or customer evidence for cost accounting. Define limits and fairness across tenants, prevent runaway AI tool loops and record why work ended.
- Treat target content and model responses as untrusted; schema-validate all requests and outputs, enforce action allowlists, rate limits, timeouts, origin restrictions, SSRF protections and per-run isolation following [security architecture](security-architecture.md). Default read-only. No model can access secrets, arbitrary tools, shell commands or unrelated target data.

## Validation gates

Run the original scoring fixtures plus controlled public/authenticated/API simulations; compare candidate AI models on the same permitted evidence with repeatability, source correctness, supported finding precision/recall, cost and latency measurements. Test unsupported assertions, injection, failed tools, retry/cancel/recovery, inaccessible pages, budget exhaustion, entitlement/credit concurrency and no external private-data routing. No private runs before security gates pass. No code, job queue or infrastructure has been implemented.
