# Awesome-Merchant-Onboarding-KYC

# Top Merchant Onboarding & KYC Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Identity Verification, KYB Orchestration & Self-Hosted KYC Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Merchant Onboarding & KYC**. These tools verify that a business and its beneficial owners are who they claim to be—checking government IDs, matching faces, screening sanctions lists, and assessing risk—before granting access to payments, lending, or marketplace features.

**Examples** include Stripe Account Onboarding, Persona, Alloy, Middesk, Trulioo, Onfido, Sumsub, Socure, Sardine, Passbase, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the building-block layer**, though **no fully open-source drop-in replacement for Persona or Sumsub exists**. The open-source ecosystem provides robust components for **face recognition, OCR, liveness detection, and identity workflow orchestration**—but assembling them into a production KYC stack is an ecosystem of components, not a single repository . **Ballerine** is the standout for **KYC/KYB workflow orchestration**—an open-source risk management infrastructure with a workflow engine, rule engine, plugin system, and manual review back office . **Business Insights (bi2)** handles **KYB data enrichment** from a website URL—company name, MCC, address, and social links with confidence scores and evidence . The gap versus SaaS is **global government-ID coverage, liveness/anti-spoofing depth, and compliance infrastructure**—commercial vendors invest heavily in document authenticity and presentation-attack detection that open-source tools approximate but do not fully replicate .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Account Onboarding](https://stripe.com/)**  
  **Merchant onboarding integrated with Stripe's payments platform**—collects business details, verifies identity, and enables payments. **Critical limitation in India**: many businesses cannot self-onboard and must go through an application process; Stripe reviews first payouts manually and categorizes businesses by risk level—marketing, digital services, and coaching face more checks . **Best for**: businesses in supported countries wanting onboarding bundled with payment processing.

- **[Persona](https://withpersona.com/)**  
  **Identity verification platform** with **double-blind claims-based verification**—confirms claims like minimum age without exposing unnecessary PII for use cases that don't need full IDV . Uses a high number of attributes for velocity and cross-linking checks; strong policy controls for data usage . **Best for**: organizations wanting configurable identity verification with privacy-preserving claims.

- **[Alloy](https://www.alloy.com/)**  
  **Identity-decisioning and fraud-prevention platform**—automates onboarding, AML/KYC, and credit underwriting for banks and fintechs . **Best for**: financial institutions wanting a unified decisioning layer across identity and fraud.

- **[Middesk](https://www.middesk.com/)**  
  **Business identity verification (KYB)**—verifies companies against registries, sanctions, and watchlists. **Best for**: platforms needing KYB alongside individual KYC.

- **[Trulioo](https://www.trulioo.com/)**  
  **Global identity verification**—verifies identities online across countries . **Best for**: organizations needing broad global coverage.

- **[Onfido](https://onfido.com/)**  
  **AI-powered identity verification and KYC**—document verification, facial biometrics, and liveness detection. **Best for**: organizations wanting document + biometric verification in one platform.

- **[Sumsub](https://sumsub.com/)**  
  **Identity verification and KYC platform**—strong device compatibility across iOS and Android; quick identity checks combining document validation, selfie verification, and anti-spoofing; **NFC-based verification** for higher-assurance checks . **Best for**: organizations wanting a balance between security requirements and user experience.

- **[Socure](https://www.socure.com/)**  
  **Identity verification using dynamic machine-learning techniques and social data**—online fraud detection and prevention . **Best for**: organizations wanting ML-driven identity verification with social data signals.

- **[Sardine](https://www.sardine.ai/)**  
  **Agentic Risk Platform**—brings fraud, AML, and payments risk together with real-time decisions across instant payments, cards, and local methods. **Best for**: banks and fintechs wanting fraud and AML on one signal context.

- **[Passbase](https://passbase.com/)**  
  **Identity verification for iOS, Web, and Android**—positioned for conversion rate optimization . **Best for**: teams wanting developer-friendly identity verification.

## Open-Source GitHub Projects

- **[Ballerine](https://github.com/ballerine-io/ballerine)**  
  **Open-source Risk Management Infrastructure** for global payment companies, marketplaces, and fintechs—automates decisions for merchants, sellers, and users across the customer lifecycle . **Modules**: **Back Office** (case management dashboard for manual decision-making), **Workflow Engine** (orchestrates and automates system parts), **KYB Collection Flow** (real-time modification of KYC/KYB frontend journeys), **Rule Engine** (leverage rule types for compliance), **Plugin System** (integrates third-party vendors, APIs, databases), and **No-Code Builder** (WIP) . **Why open source**: dynamic adaptive user journeys based on risk, self-host on-premise for data ownership, global orchestration across vendors and countries, cost reduction through vendor relationship control . **Try it**: `pnpm kyb-manual-review-example` or `pnpm kyc-manual-review-example`—runs document collection flow and back office side by side . **Critical caveat**: **Rule Engine is still under construction**—some components are in beta . **Best for**: teams wanting an open-source orchestration layer for KYC/KYB workflows with manual review and vendor plugin flexibility.

- **[Business Insights (bi2)](https://github.com/haneeshraj/business-insights-v2)**  
  **Open-source Python tool for KYB, merchant onboarding, and business verification**—extracts company name, logo, merchant category code (MCC), head-office address, phone, email, and social media links from a website URL . **Evidence-first design**: every answer comes with a **status** (`ok`, `needs_review`, `not_found`, `error`), **confidence**, **source**, and **evidence**—nothing is guessed . **Pipeline**: reads page once with no model (structured data, meta tags, images, phone numbers, emails, postcodes, links, Wikidata), then seven field specialists climb a ladder—rules → **Jev** (typed-decision model) → **LLM** (Gemini, must quote the page) → **investigator** (web search for missing data) . **Measured results**: on 56 gold sites—company name **56/56**, MCC **55/56**, logo **36/46**, address **31/47**; on 166-site test set—company name **110/116**, MCC **142/148**, email **139/145**, social links **107/115** . **Cost**: under a tenth of a cent per site at list prices; nothing on free tiers . **Best for**: bank teams doing merchant onboarding, KYB, merchant risk, and transaction enrichment—with auditable evidence for every answer.

- **[FaceOnLive ID-Verification-OpenKYC](https://github.com/FaceOnLive/ID-Verification-OpenKYC)**  
  **OpenKYC Community Project**—face recognition, face liveness detection (anti-spoofing), and ID document recognition . **Stars**: **335**, forks **125**, actively maintained (pushed 15 days ago) . **Best for**: teams wanting the closest open-source project to a complete open KYC/identity-verification stack .

- **[CompreFace](https://github.com/exadel-inc/CompreFace)**  
  **Strongest general-purpose open-source face-verification API**—self-hosted facial recognition with REST API, role-based access, and Docker deployment . **Best for**: teams needing face matching and detection as a core KYC component .

- **[InsightFace](https://github.com/deepinsight/insightface)**  
  **State-of-the-art 2D/3D face analysis toolkit**—ArcFace/CosFace models for high-accuracy face verification and anti-spoofing . **Best for**: teams needing production-grade face recognition and liveness building blocks .

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)**  
  **Modern OCR toolkit**—multilingual text detection, recognition, layout analysis, and document parsing across **100+ languages** . **Best for**: ID document OCR as part of a self-hosted verification stack .

- **[docTR](https://github.com/mindee/doctr)**  
  **Deep-learning OCR and document text recognition**—supports PyTorch and TensorFlow backends . **Best for**: modern document OCR with framework flexibility .

- **[Keycloak](https://github.com/keycloak/keycloak)**  
  **Open-source enterprise identity and access management (IAM)**—OpenID Connect, OAuth 2.0, SAML 2.0 . **Best for**: authentication and identity infrastructure alongside KYC workflows .

### Additional Strong Open-Source Options

- **Veramo** — Decentralized identity and verifiable-credential infrastructure . **Best for**: teams exploring W3C DID/VC-based identity .
- **Credo** — TypeScript framework for decentralized identity applications . **Best for**: TypeScript teams building verifiable credential workflows .
- **SpruceID** — Open-source decentralized identity ecosystem . **Best for**: decentralized identity infrastructure .
- **Ununseptium** — Apache 2.0 Python library for KYC automation (identity verification, document processing, sanctions screening, entity resolution) and AML monitoring—**computational primitives and frameworks**, not a database or case management system .
- **KYB Entity Risk Scoring Engine** — Gradient Boosting model scoring 1,000 business entities across 9 risk dimensions including UBO Opacity (28.1% importance); CV-AUC 1.00, 205 high-risk entities, zero false negatives . **Best for**: teams wanting a reference KYB risk-scoring model .

**Frameworks for building custom systems**: For **KYC/KYB workflow orchestration with manual review**, **Ballerine** provides a workflow engine, rule engine, plugin system, and back office—accepting that the rule engine is still under construction . For **KYB data enrichment from websites with auditable evidence**, **Business Insights (bi2)** extracts company name, MCC, address, and social links with confidence scores and sources . For **face matching and liveness building blocks**, **CompreFace** and **InsightFace** provide open-source face verification APIs . For **ID document OCR**, **PaddleOCR** and **docTR** cover multilingual extraction . **No open-source project provides global government-ID coverage, production-grade liveness/anti-spoofing, or compliance infrastructure**—those are commercial vendor strengths .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **No fully open-source drop-in replacement for Persona/Sumsub exists**: The open-source ecosystem provides **building blocks**—face recognition, OCR, liveness detection, and workflow orchestration—but a production KYC stack is an **ecosystem of components rather than one GitHub repository** . Global government-ID coverage, document authenticity checks, and presentation-attack detection remain commercial strengths .
- **Ballerine's Rule Engine is under construction**: Some components are in beta—evaluate maturity before relying on it for production compliance decisions .
- **Business Insights (bi2) is evidence-first, not a KYC platform**: It enriches KYB data from websites with confidence scores and sources—but does **not** perform identity verification, sanctions screening, or risk decisions .
- **Open-source face/liveness tools are not compliance-certified**: CompreFace, InsightFace, and FaceOnLive provide face matching and liveness detection—but **document authenticity and presentation-attack detection** require additional layers and tuning .
- **SaaS vendors have deep compliance infrastructure**: Persona's claims-based verification, Sumsub's NFC-based checks, and Socure's ML + social data signals represent investment in global coverage and fraud detection that open-source tools do not replicate .

---

**Made for compliance officers, merchant onboarding teams, and developers evaluating KYC/KYB infrastructure.**  
Let's be honest about the gap between open-source building blocks and commercial KYC platforms.
