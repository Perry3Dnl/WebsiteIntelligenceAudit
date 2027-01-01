# Optional scan improvement and credit program

**Status:** Confirmed product direction, planning only. Reward eligibility, consent/legal review, deletion timing, credit value/scope and technical controls must be validated before launch.

## Retention rule (all scans)

At completion, produce and validate an immutable finalized report record: public report card, all finalized report content (including evidence excerpts needed to substantiate findings, scores, scope, coverage, timestamps and associated report/export metadata). Preserve the full report behind existing package and report entitlements, including locked details needed for an eventual same-run upgrade. This is the final report content, not a retained raw crawl. Customer history, scheduled comparisons and valid report-cache reuse can use this retained output, subject to agreed retention and authorization. Private reports remain tenant/profile-scoped and inaccessible publicly.

Delete temporary scan data as soon as the finalized report and any permitted improvement contribution are processed: raw fetched HTML/PDFs, full screenshots and browser captures not necessary in the final report, unneeded page/API payloads, temporary text/extraction artifacts, intermediate AI prompts/responses, embeddings, browser state, ephemeral evidence indexes and working logs containing scan content. Do not retain these just in case they become useful. Limit in-flight shared evidence to actual authorized jobs; no persistent raw evidence cache after finalization. Final report excerpts must be minimized, redacted and sufficient for source traceability, not a disguised archive of the raw crawl.

Account records, saved target credentials explicitly configured for future authorized scans, documented consent/credit ledger, minimal security/accounting records and legally required records are separate service data; retain only for specified necessary purposes and periods. Delete per-run session secrets and transient credentials. Document any necessary legal holds and backup expiry; restrict access and do not claim immediate backup deletion unless verified.

## Decide whether learning is useful

- During ordinary scoped report validation, a first-party process may flag a concrete opportunity to improve scan quality (e.g. a novel recurring false-positive pattern, useful new check or edge case, evidence extraction problem, repeatability issue, or coverage/diagnostic improvement). Use minimal transient signals; do not adopt or retain a learning example before opt-in. The report must finish normally regardless of eligibility.
- Only show the offer when a completed scan has a genuine actionable learning opportunity, the verified customer/account can authorize the contribution, and a privacy-safe anonymization route is feasible. No fabricated eligibility, no routine blanket consent, no automatic learning and no offer for a duplicate/cached result with no new learning.
- If no learning opportunity, unsuitable privacy/authorization, or no eligible account, skip the offer and automatically delete temporary scan data after finalization; retain only the finalized report as scan output. Do not retain raw data awaiting possible signup or future research.

## Post-scan customer choice

Present the finalized report first, then a short neutral optional request; give equal visibility to Yes and No; no default selection, countdown, repeated prompts or delayed report access. Explain purpose, example data categories to remove, local-only anonymization, deletion, withdrawal, what credit buys and applicable limits. Consent to service terms is not consent to improvement. Customer opt-in does not automatically establish authority to consent for other people whose information appears in a scan.

| Outcome | Improvement data | Scan data kept | Reward |
| --- | --- | --- | --- |
| No useful opportunity / ineligible | None; do not show request | Finalized report card and its final content only | None |
| No / dismiss / offer expires with no response | None; no improvement processing | Finalized report card and content only; delete temporary data immediately after refusal/dismissal or bounded response window expiry | None |
| Yes, valid permission | Prepare only anonymous, de-identified learning material locally; if not safely anonymizable, discard | Finalized report card/content plus approved anonymous learning artifact, never raw scan data | One free additional scan credit added to the account |
| Withdraw before anonymization/use | Stop improvement processing, delete candidate/identifiable artifacts; no loss of existing entitlement or earned credit | Finalized report card/content only | Keep earned credit |

Offer duration and exact deletion deadlines must be defined before launch. While an eligible offer is pending, retain only the minimum required temporary material in a scoped short-lived quarantine, inaccessible to improvement workers until opt-in. Delete automatically on refusal, dismissal, expiry or ineligibility; show report immediately. No retention based on silence.

## Anonymization and internal learning

- Internal-only use to improve crawling, extraction, audit checks, false-positive suppression, scoring evaluation, regression tests and quality assurance. No data sales, marketing, advertising, external sharing or training AI models on customer data. Model weight training/fine-tuning is not authorized by this program; use generalized lessons, anonymous aggregate measurements and synthetic regression cases.
- Own local AI or deterministic first-party transformations only, irrespective of how the original public scan was processed. No raw or derived improvement data sent to external AI, embeddings services or other providers. Do not include private/secret material in any AI prompt.
- Remove names, domains, URLs, account/tenant/report IDs, email, phone/address, credentials, API tokens, IPs, unique phrases, screenshots, payloads, business secrets and distinctive combinations that could identify or link back to a customer, organization or person. Prefer generalized categories, coarsened aggregate metrics or newly written synthetic examples. Hashing/pseudonymization alone is not anonymization. Assess singling out, linkage, inference and re-identification risk, including by combining internal records with public sources. If not demonstrably anonymous, discard. Store no reversible map from improvement artifact to customer/run.
- Do not use authenticated/private or API-related results for own-purpose learning by default. Require a separate verified controller instruction/authority, applicable lawful basis and contractual privacy review for any such offer; restrict to genuinely anonymous nonconfidential generalized metrics, never raw private pages or API content. If uncertain, ineligible/delete. An account representative's click cannot waive another person's rights or a confidentiality agreement.
- Record minimal consent and credit events separately from anonymous learning materials. Allow easy withdrawal; stop future identifiable processing and delete un-anonymized candidates when applicable. Explain before choice that truly anonymous data cannot later be reliably linked back to or removed for a particular customer. No credit clawback. Do not retain identifying traces merely to reverse anonymous data.
- Any proposed change to rules or score method from learning requires the same evidence, calibration, review and versioning gates as other changes; never silently rescore historical reports.

## One additional scan credit

After a valid affirmative choice for an eligible completed run, add exactly one free scan credit to the registered account once. Make grant atomic/idempotent with a minimal consent/deletion/credit ledger keyed to the completed run and account; prevent duplicate grants on retries or repeated clicks. Credit is a genuine usable extra scan, not a paid subscription, cash transfer or automatic scan. Scope/value, expiry (if any), allowed modules and anti-abuse limits are open; disclose them before offering. Refusal, dismissal, or withdrawal does not reduce purchased entitlements or ordinary report access. Do not punish a customer if their accepted candidate proves unsuitable for anonymization: delete it and honor the awarded credit. Guests retain their original accountless experience; do not hold raw data to force account creation.

## Release gates

- Validate separate opt-in language, authorization, lawful basis for selecting/anonymizing transient evidence, and freely given, specific, informed choice. The scan credit is an incentive whose effect on genuine freedom must be reviewed by Dutch privacy counsel before launch; if not permissible, redesign the offer or do not activate it. Never condition normal service or contracted entitlement on opt-in.
- Test no-opportunity, refusal, dismissal, timeout, acceptance, failed anonymization, withdrawal, duplicates, concurrent grants, tenant isolation, legal retention exceptions and deletion across caches/logs/queues/backup lifetimes. Confirm external public AI provider retention/deletion terms before promising temporary data deletion; the optional improvement path never goes external.
- Test that same-run locked report content remains authorized and recoverable without raw evidence, that report exports and history are intact, and that no deleted raw content is exposed or reused. If a desired reanalysis requires deleted source data, perform a new authorized scan and use real timestamps.
- Legal references: [GDPR, especially Arts. 5–7, 17, 25 and 28 / Recital 26](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/), [Dutch AP consent guidance](https://autoriteitpersoonsgegevens.nl/en/themes/basic-gdpr/gdpr-basics/legal-basis-of-consent), [EDPB on anonymisation/pseudonymisation](https://www.edpb.europa.eu/topics/ai-and-technology/anonymisation-pseudonymisation_en). These inform planning; obtain legal review before making a compliance claim.
