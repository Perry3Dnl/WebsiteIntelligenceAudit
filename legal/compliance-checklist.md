# Dutch and EU pre-launch compliance checklist

**Internal planning, not implementation or legal certification.** Sources checked 1 January 2027. Assign responsibility, verify applicable laws again at release and obtain Dutch legal review.

## Legal identity and sales

- [ ] Define B2B-only or B2B/consumer scope and markets; do not try to remove consumer law with a checkbox. Review Dutch Civil Code Books 6/7, cross-border protection and contract language.
- [ ] Populate verified KVK/entity/legal address, contact, VAT ID, complaints route; resolve VAT/OSS, VAT-inclusive consumer prices and invoice obligations with tax professional.
- [ ] Publish clear Dutch terms and pre-contract information, downloadable version, change policy and durable order confirmation. Confirm final package/module limits, prices, terms, delivery, compatibility/scope, and remedies.
- [ ] Distinguish one-time report, service and digital content/ongoing digital service for withdrawal and conformity. Provide 14-day statutory withdrawal where applicable, correct model form, easy online withdrawal function, durable acknowledgment, refund procedure, lawful separate early-performance/digital-delivery consent if relevant, and non-obstructive cancellation for guest and registered buyers. Test overall renewal/notice rules and effective term.
- [ ] No deceptive offers, fake data, hidden costs or preselected paid extras; honor [product integrity principle](../README.md#product-integrity-principle-confirmed-non-negotiable). Verify e-commerce accessibility rules and any microenterprise exception; design accessible sales, account and cancellation flows regardless.
- [ ] Verify first-party policy before deciding payment settlement, infrastructure, email, analytics, identity and integrations; validate the specific approved public-evidence external AI exception and local-only private/API routing before enabling models. Do not launch an incompatible feature. If owner changes policy, update legal documents and secure required safeguards first.

## GDPR / AVG

- [ ] Data-flow and records of processing (Article 30 applicability), controller/processor role per event, lawful basis per purpose (Article 6), legitimate-interest balancing where used, special-category safeguards if relevant, rights workflows and privacy notice Arts. 12–14 including public-source personal data notices/exceptions.
- [ ] Data minimization, purpose limitation, retention and deletion schedule incl. backups, export and account closure; default privacy and data protection by design (Article 25). Validate automatic temporary scan deletion, finalized report access and quarantine expiry under the [scan improvement program](../docs/scan-improvement.md).
- [ ] Review optional improvement consent, one-credit incentive/free choice, controller/processor authorization, separate purpose, withdraw/no-clawback flow, effective irreversible anonymization (not merely pseudonymization), minimal consent/credit record and no external learning processing. Test no-opportunity, No, expiry, Yes, failed anonymization and withdrawal before launch. See [AP consent guidance](https://autoriteitpersoonsgegevens.nl/en/themes/basic-gdpr/gdpr-basics/legal-basis-of-consent) and [EDPB anonymisation/pseudonymisation](https://www.edpb.europa.eu/topics/ai-and-technology/anonymisation-pseudonymisation_en).
- [ ] Document DPA Article 28 for applicable processing; no unapproved subprocessors; confirm actual hosting/international transfers and Chapter V safeguards if policy ever permits transfer.
- [ ] Verify the actual [security architecture](../docs/security-architecture.md) release gates, including cryptographic inventory, negotiation/compatibility evidence, security baseline for all tiers, key lifecycle, tenant and worker isolation, and no unsupported quantum-resistance or certification claims.
- [ ] Test security (Art. 32), access/profile isolation, secure secrets, rights request identity verification and applicable response dates; incident process: assess authority notification within 72 hours where feasible after awareness if required, notify affected people when high risk requires it, processor notifies controller without undue delay (Arts. 33–34).
- [ ] Screen for DPIA (Art. 35) and DPO (Art. 37) requirements; conduct DPIA before high-risk processing where required. Restrict private audit to dedicated approved profiles; avoid special-category data, children and individual profiling unless separately legally assessed. No automated individual decision features without Article 22 review.
- [ ] Publish verified cookie/storage inventory, assess Dutch Telecommunications Act cookie rules, disable optional tracking by default, no advertising or remote analytics; consent/withdrawal mechanics if ever required.
- [ ] Separate service communications from marketing; no data sharing/ads/sales. Verify own marketing permission (Dutch anti-spam, GDPR, cross-border rules) before any outreach. Publicly listed email not automatically permission; consent/qualifying exception must be documented, sender clear, opt-out easy.

## AI, public sources and enterprise

- [ ] Determine actual AI Act roles, risk classification, AI literacy, Article 50 transparency/marking applicability and effective obligations based on actual deployment. Do not claim AI Act compliance. No high-impact personal decisions without separate legal assessment. Clearly disclose AI-assisted assessment/uncertainty; test accuracy and correction.
- [ ] Review copyright, public source terms, access restrictions, authorized scraping, privacy and source citation for website, map listing, social profile and competitive intelligence modules. No collection of private social data, automated platform actions, unauthorized tracking or outside source APIs; approved external AI inference is limited to eligible public evidence. Assess platform-specific permissions before supported sources announced.
- [ ] Verify e-commerce accessibility, consumer digital conformity/security updates, contractual SLAs, scope and service limitations, lawful liability rules and complaint resolution. Screen if other laws apply to actual product (e.g. Data Act, DSA if intermediary features added, sector-specific obligations); this is not a determination.
- [ ] Review Dutch business/security/cyber obligations based on size and actual service; document incident escalation. Test access revocation, entitlements and safe upgrades; do not publish legal/security certifications.
- [ ] Sign off approved final terms, privacy/cookie statement, DPA annexes, cancellation/withdrawal/refund policy and acceptable use policy; test actual behavior against them and version/retain accepted terms. No accepting orders or credentials before the relevant launch gates pass.

## Official sources (checked for this draft)

- [EU GDPR (Regulation 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) — Arts. 5–6, 12–22, 25, 28, 30, 32–37 and Chapter V.
- [Autoriteit Persoonsgegevens — right to information](https://autoriteitpersoonsgegevens.nl/en/themes/basic-gdpr/privacy-rights-under-the-gdpr/right-to-information); [rights](https://autoriteitpersoonsgegevens.nl/en/themes/basic-gdpr/privacy-rights-under-the-gdpr); [accountability](https://autoriteitpersoonsgegevens.nl/en/themes/basic-gdpr/gdpr-basics/duty-of-accountability); [cookies](https://autoriteitpersoonsgegevens.nl/en/themes/internet-and-smart-devices/cookies/what-are-cookies).
- [RVO — online sales rules](https://business.gov.nl/regulations/long-distance-sales-and-purchases/) — pre-contract disclosures, pricing, consumer/B2B distinction, accessibility and complaints.
- [RVO — online withdrawal function](https://business.gov.nl/amendments/online-shops-must-have-cancellation-button/) — change effective 25 June 2026.
- [ACM — withdrawal and exceptions](https://www.acm.nl/nl/verkoop-aan-consumenten/klantenservice/bedenktijd); [digital service conformity](https://consument.acm.nl/garantie-reparatie-geld-terug/garantie-op-digitaal-bestand-of-digitale-dienst).
- [RVO — automatic renewal](https://business.gov.nl/regulations/automatic-renewal-subscription/); [cookies](https://business.gov.nl/regulations/cookies/).
- [ACM — commercial electronic messages](https://www.acm.nl/nl/verkoop-aan-consumenten/reclame-en-verleiden/spam-voorkomen-uw-reclame).
- [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689) — role/risk and applicability review, Arts. 4 and 50.

Open decisions: brand/legal entity, KVK/VAT/contact, customers and markets, price/renewal, exact processing architecture and dependencies, report/data retention, data rights, liability and support terms, applicable regulator/complaints process and Dutch-language drafts. No release without legal and technical verification.
