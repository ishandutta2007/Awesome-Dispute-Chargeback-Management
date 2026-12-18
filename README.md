# Awesome-Dispute-Chargeback-Management

## Top Dispute & Chargeback Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Automated Chargeback Representment, Pre-Dispute Alerting, Payment Fraud Scoring, Evidence Collection & Transaction Telemetry*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dispute & Chargeback Management**. These tools help merchants, payment facilitators, and fintech teams prevent friendly fraud, intercept pre-dispute issuer alerts (Ethoca/RDR), assemble compelling representment evidence packets (AVS/CVV match, IP/device logs, shipping proof, refund policies), automate dispute submission via gateway webhooks, and detect high-risk transactions before chargebacks occur.



**Examples** include Stripe Disputes, Chargeflow, Chargebacks911, Midigator, Ethoca, Verifi, Riskified, Justt, Chargehound, and Kount (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, unified payment switches with dispute webhooks, real-time fraud and device-fingerprinting engines, automated PDF evidence packet generators, and customer dispute ticketing portals — ideal for fintech engineers, payment operations teams, e-commerce developers, and risk analysts.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Verifi (by Visa - CDRN & RDR)](https://verifi.com)** | Visa-owned dispute resolution network offering Rapid Dispute Resolution (RDR) automated pre-dispute rules and Cardholder Dispute Resolution Network (CDRN) alerts. | $15–$16/alert (RDR); $15–$25/alert (CDRN) | No direct free tier; third-party aggregators may offer 5–10 free trial alerts or demo environments | ~$40.0B annual revenue (Visa, FY2025) |
| **[Chargehound (by PayPal)](https://chargehound.com)** | Automated chargeback representment API and workflow platform enabling high-volume digital merchants to generate and submit custom dispute evidence programmatically. | Performance-based % of won disputes; $1,000/month minimum commitment | No free trial; free account creation/template mapping only (active use requires $1,000/mo minimum) | ~$33.2B annual revenue (PayPal, FY2025) |
| **[Ethoca (by Mastercard)](https://ethoca.com)** | Collaborative merchant-issuer network delivering real-time Ethoca Alerts and Consumer Clarity transaction details so merchants can refund disputed orders before formal chargebacks are filed. | $25–$40 per alert (pay-per-alert) | No public free trial or free tier; reseller/partner demos & custom pilots only | ~$32.8B annual revenue (Mastercard, FY2025) |
| **[Stripe Disputes & Stripe Radar](https://stripe.com)** | Integrated chargeback management and machine-learning fraud prevention suite offering automated representment workflows, API/webhook dispute handling, and Smart Dispute evidence submission. | Radar Lite: $0; Pay-as-you-go: $0.05/screened tx; Monthly plans from $10/mo (Radar Standard, includes 200 screened tx) | Radar Lite is free forever on standard Stripe accounts (basic AI fraud protection, card-testing prevention, fraud alerts); no standalone free trial for paid tiers | ~$6.8B annual revenue (2025 est.) / $159B valuation (Feb 2026) |
| **[Kount (an Equifax Company)](https://kount.com)** | AI-powered identity trust, fraud prevention, and chargeback protection suite utilizing behavioral biometrics, device fingerprinting, and pre-authorization risk scoring. | $0.07–$0.12/tx (+ ~$25/mo base for e-commerce plugins); Enterprise plans start around $1,000/month | No free tier or free trial; custom demo & proof-of-concept consultation only | ~$6.08B annual revenue (Equifax, FY2025) |
| **[Midigator (by Equifax)](https://midigator.com)** | Real-time chargeback prevention, analytics, and automated representment platform connecting merchants directly to card network alerts and acquiring bank reporting. | Custom enterprise quote (volume-based; no published flat-rate starting tier) | No free tier or free trial; custom sales demo only | ~$6.08B annual revenue (Equifax, FY2025) |
| **[Riskified (Dispute Resolve & Chargeback Guarantee)](https://riskified.com)** | AI-driven e-commerce fraud and chargeback protection platform offering automated representment alongside liability-shift chargeback guarantees on approved orders. | Custom % of GMV / fee-per-transaction tied to chargeback guarantee (no published flat-rate tier) | No free tier or free trial; custom demo & historical ROI analysis only | ~$401M TTM revenue (~$1.3B–$1.4B market cap) |
| **[Chargebacks911](https://chargebacks911.com)** | Enterprise chargeback remediation and prevention platform combining tactical representment, root-cause source-code analytics, and issuer alert integrations to reduce dispute ratios. | Modular features from ~$200/mo; full enterprise contracts typically start at $1,000+/month (2-year minimum) | No free tier or free trial; free demo & customized ROI/risk analysis only | ~$24M–$59M est. annual revenue (privately held) |
| **[Justt](https://justt.ai)** | Tailored, machine-learning-powered chargeback mitigation platform that enriches merchant transaction data with external intelligence to build dynamic, processor-specific dispute responses. | Performance-based ~20%–25% of recovered dispute revenue ($0 upfront software fee) | No traditional free trial; risk-free performance model ($0 upfront, pay only on won disputes) | ~$32M annual revenue (~$170M valuation) |
| **[Chargeflow](https://chargeflow.io)** | Automated chargeback management and dispute recovery SaaS leveraging AI to pull order, shipping, and customer metadata and submit high-win-rate representment packets on autopilot. | Automation: 25% success fee on recovered chargebacks ($0 upfront); Alerts: $29/alert; Prevent: $0.10/tx | Insights dashboard is free forever ($0); Prevent includes first 1,000 scanned tx free for new accounts | ~$10M–$21.6M est. ARR (~$100M valuation) |



## Open-Source GitHub Projects



- **[Hyperswitch (Juspay)](https://github.com)**  

  Fast, modular open-source payments switch written in Rust providing unified payment routing, standardized dispute/chargeback webhooks, and multi-processor reconciliation across Stripe, Adyen, Braintree, and Checkout.com.



- **[Kill Bill](https://github.com)**  

  Enterprise-grade open-source subscription billing and payments platform supporting payment state machines, chargeback event tracking, automated account suspension/refunds, and plugin-based gateway connectors.



- **[FingerprintJS (`fingerprintjs/fingerprintjs`)](https://github.com)**  

  Leading open-source browser fingerprinting library generating persistent visitor identifiers from browser attributes—critical evidence for proving user device continuity in friendly-fraud disputes.



- **[CrowdSec](https://github.com)**  

  Modern open-source behavioral security and threat-intelligence engine used to block card-testing bots, credential stuffing, and fraudulent checkout bursts before chargebacks occur.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF declarative policy-as-code engine widely used in payment gateways to evaluate real-time velocity limits, geolocation mismatches, AVS/CVV thresholds, and high-risk order holds.



- **[Temporal](https://github.com)**  

  Durable execution workflow engine ideal for orchestrating multi-step dispute lifecycles, strict evidence submission deadlines (7–21 day windows), and automated pre-dispute refund checks.



- **[n8n](https://github.com)**  

  Self-hostable workflow automation platform used by payment ops teams to listen for Stripe/Adyen `charge.dispute.created` webhooks, gather carrier tracking/IP logs, and compile evidence packets automatically.



- **[Activepieces](https://github.com)**  

  Open-source no-code automation engine connecting e-commerce stores, shipping carriers, CRM tickets, and payment processors to streamline pre-dispute alerts and refund workflows.



- **[Chatwoot](https://github.com)**  

  Open-source customer engagement and support platform centralizing email, live chat, and order conversations—making it easy to export timestamped customer communication transcripts for representment evidence.



- **[Zammad](https://github.com)**  

  Open-source web-based helpdesk and customer support ticketing system providing auditable customer interaction logs, refund confirmations, and SLA tracking for dispute defense.



- **[FreeScout](https://github.com)**  

  Lightweight, self-hosted open-source helpdesk and shared inbox built on PHP/Laravel for archiving customer support histories and cancellation acknowledgments used in chargeback rebuttals.



- **[Documenso](https://github.com)**  

  Open-source electronic signature platform providing cryptographically signed terms of service, custom-order authorizations, and delivery confirmations with IP/timestamp audit trails.



- **[WeasyPrint](https://github.com)**  

  Open-source HTML/CSS-to-PDF rendering engine used programmatically to compile clean, structured chargeback representment PDF dossiers combining invoices, IP logs, and delivery receipts.



- **[Gotenberg](https://github.com)**  

  Docker-powered stateless API microservice converting HTML, Markdown, and screenshots into unified PDF evidence bundles ready for card network upload limits.



- **[MedusaJS](https://github.com)**  

  Modular open-source commerce engine providing extensible order, fulfillment, refund, and payment-capture lifecycles for tracking proof-of-delivery and return policies.



- **[Saleor](https://github.com)**  

  High-performance open-source GraphQL e-commerce platform offering granular transaction histories, fulfillment tracking metadata, and webhook-driven dispute integrations.



- **[Formance Ledger](https://github.com)**  

  Programmable open-source double-entry financial ledger for accurately accounting for disputed funds holds, chargeback network fees, won reversals, and rolling reserves.



- **[TigerBeetle](https://github.com)**  

  Mission-critical distributed financial accounting database engineered for high-throughput, strictly serializable ledger transfers, dispute escrow holds, and settlement reconciliation.



- **[OpenTelemetry (`open-telemetry/opentelemetry-collector`)](https://github.com)**  

  Vendor-neutral open-source telemetry pipeline used to capture and retain immutable checkout authentication, 3DS verification, and session audit logs for forensic dispute defense.



- **[Apache Superset](https://github.com)**  

  Modern open-source Business Intelligence platform used by risk and payments teams to monitor chargeback-to-transaction ratios (Visa VDMP / Mastercard ECM thresholds) by BIN, country, and reason code.



### Additional Strong Open-Source Options



- **[BTCPay Server](https://github.com)** — Self-hosted, open-source cryptocurrency payment processor eliminating traditional card chargeback risk through irreversible Bitcoin and Lightning settlements.

- **[Frappe Helpdesk](https://github.com)** — Modern open-source customer service ticketing system integrating directly with ERPNext orders to resolve buyer complaints before they escalate to bank disputes.

- **[MaxMind GeoIP2 / `geoipupdate` + Open IP Datasets](https://github.com)** — Open-source tooling for enriching checkout IP addresses with ASN, geolocation, and proxy/VPN indicators to validate customer identity in representments.
