![Awesome Merchant Onboarding & KYC Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Merchant-Onboarding-KYC/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Merchant-Onboarding-KYC?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Merchant-Onboarding-KYC

## 🚀 Top Merchant Onboarding & KYC Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Identity Verification, KYB Orchestration & Self-Hosted KYC Stacks*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Merchant Onboarding & KYC**. These tools verify that a business and its beneficial owners are who they claim to be—checking government IDs, matching faces, screening sanctions lists, and assessing risk—before granting access to payments, lending, or marketplace features.



**Examples** include Stripe Account Onboarding, Persona, Alloy, Middesk, Trulioo, Onfido, Sumsub, Socure, Sardine, Passbase, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the building-block layer**, though **no fully open-source drop-in replacement for Persona or Sumsub exists**. The open-source ecosystem provides robust components for **face recognition, OCR, liveness detection, and identity workflow orchestration**—but assembling them into a production KYC stack is an ecosystem of components, not a single repository . **Ballerine** is the standout for **KYC/KYB workflow orchestration**—an open-source risk management infrastructure with a workflow engine, rule engine, plugin system, and manual review back office . **Business Insights (bi2)** handles **KYB data enrichment** from a website URL—company name, MCC, address, and social links with confidence scores and evidence . The gap versus SaaS is **global government-ID coverage, liveness/anti-spoofing depth, and compliance infrastructure**—commercial vendors invest heavily in document authenticity and presentation-attack detection that open-source tools approximate but do not fully replicate .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📚 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#%EF%B8%8F-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#%EF%B8%8F-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global identity verification (KYC/KYB) market is valued at **$15.5B–$19.8B in 2026** (up from $13.4B–$17.5B in 2025), driven by stricter AML/UBO regulations and AI-driven fraud. The sector is **moderately concentrated**: a handful of legacy data giants (e.g., LexisNexis, Experian, Equifax, TransUnion) hold ~20–25% of global share, while the edge is **highly fragmented** across specialized, API-first KYC/KYB orchestration and biometric vendors.

## 🏢 SaaS/Hosted Platforms

| Platform | Description & Best For | Starting Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Account Onboarding](https://stripe.com/)** | **Merchant onboarding integrated with Stripe's payments platform**—collects business details, verifies identity, and enables payments. *India caveat*: many businesses cannot self-onboard and face manual payout reviews. **Best for**: businesses in supported countries wanting onboarding bundled with payment processing. | **$1.50/verification** (ID + selfie); **$0.50/ID lookup** | **First 50 verifications free** (for new integrations) | **$159B valuation** (Feb 2026) / **$6.8B ARR** (2025) |
| **[Socure](https://www.socure.com/)** | **Identity verification using dynamic ML and social data**—online fraud detection and prevention. **Best for**: organizations wanting ML-driven identity verification with social data signals. | **$0.80–$1.30/evaluation** (Socure Launch self-serve); custom enterprise | **$1,000/month in free credits** (self-serve developer tier) | **$5.2B valuation** / **$364M ARR** |
| **[Persona](https://withpersona.com/)** | **Identity verification platform** with double-blind claims-based verification, velocity/cross-linking checks, and strong data policy controls. **Best for**: organizations wanting configurable identity verification with privacy-preserving claims. | **Starts at $250/month** (Essential plan, billed annually) | **1-year Startup Program** (limited monthly allotment; or 500/mo via partner promo) | **$2.0B valuation** / **~$32M ARR** |
| **[Trulioo](https://www.trulioo.com/)** | **Global identity verification**—verifies identities online across countries. **Best for**: organizations needing broad global coverage. | **Starts at $99/user/month** + per-check usage fees | **Free trial / sandbox** via sales-led pilot (no permanent free tier) | **$1.75B–$1.8B valuation** / **~$150.6M ARR** |
| **[Alloy](https://www.alloy.com/)** | **Identity-decisioning and fraud-prevention platform**—automates onboarding, AML/KYC, and credit underwriting for banks and fintechs. **Best for**: financial institutions wanting a unified decisioning layer across identity and fraud. | **$120,000–$500,000+/year** (platform fee + per-transaction fees) | **No free tier**; sales-led demo & sandbox environment | **$1.55B valuation** / **$100M+ ARR** |
| **[Middesk](https://www.middesk.com/)** | **Business identity verification (KYB)**—verifies companies against registries, sanctions, and watchlists. **Best for**: platforms needing KYB alongside individual KYC. | **$2–$5/verification** (median ~$14,375/yr; contracts $10k–$200k+/yr) | **No free tier or public trial** (sales-led demo only) | **$760M valuation** / **~$11M–$17M ARR** |
| **[Sardine](https://www.sardine.ai/)** | **Agentic Risk Platform**—brings fraud, AML, and payments risk together with real-time decisions across instant payments, cards, and local methods. **Best for**: banks and fintechs wanting fraud and AML on one signal context. | **Monthly/annual minimum commitment** + per-API/check consumption fees | **No self-serve free trial** (sales-led demo only) | **$660M valuation** / **$10M–$50M ARR** |
| **[Onfido](https://onfido.com/)** *(Entrust IDV)* | **AI-powered identity verification and KYC**—document verification, facial biometrics, and liveness detection. **Best for**: organizations wanting document + biometric verification in one platform. | **~$1–$3/verification** (enterprise pay-per-verification / volume tiers) | **Developer sandbox only** (no public free trial for production) | **$650M acquisition** (2024) / **$130M–$140M+ ARR** |
| **[Sumsub](https://sumsub.com/)** | **Identity verification and KYC platform**—strong iOS/Android compatibility, document validation, selfie/anti-spoofing, and NFC-based verification. **Best for**: organizations wanting a balance between security requirements and user experience. | **Starts at $149/month** minimum (**$1.35/check** Basic; **$299/mo** + **$1.85/check** Compliance) | **14-day free trial** with **first 50 real verifications free** | **$120M valuation** (2022) / **~$85M–$100M ARR** |
| **[Passbase](https://passbase.com/)** *(Acquired)* | **Identity verification for iOS, Web, and Android**—positioned for conversion rate optimization (acquired by Parallel Markets in 2023). **Best for**: teams wanting developer-friendly identity verification. | **Custom enterprise** via Parallel Markets (formerly pay-as-you-go per check) | **Deprecated** (formerly developer sandbox/trial; now Parallel Markets enterprise) | **$40M valuation** (2021 Series A; acquired 2023) |
| **[secuveri](https://secuveri.com/)** | **Swiss identity and age verification API**—ID documents with NFC chip reading, selfie liveness and face match, morph and deepfake detection, sanctions/PEP screening and proof of address, plus swiyu (Swiss E-ID wallet) credentials in beta. EU hosting (Vienna). **Best for**: European platforms and fintechs wanting self-serve KYC with transparent per-check pricing. | **CHF 0.89/verification** (ID check; KYC + AML CHF 1.19, age check CHF 0.29) | **50 verifications free every month**, free sandbox, CHF 50 live credit on approval | **Early stage** (Swiss GmbH, founded 2026) |



## 🛠️ Open-Source GitHub Projects

- **[Ballerine](https://github.com/ballerine-io/ballerine)** [![GitHub_Stars](https://img.shields.io/github/stars/ballerine-io/ballerine?style=social&color=white)](https://github.com/ballerine-io/ballerine/stargazers)  
  **Open-source Risk Management Infrastructure** for global payment companies, marketplaces, and fintechs—automates decisions for merchants, sellers, and users across the customer lifecycle . **Modules**: **Back Office** (case management dashboard for manual decision-making), **Workflow Engine** (orchestrates and automates system parts), **KYB Collection Flow** (real-time modification of KYC/KYB frontend journeys), **Rule Engine** (leverage rule types for compliance), **Plugin System** (integrates third-party vendors, APIs, databases), and **No-Code Builder** (WIP) . **Why open source**: dynamic adaptive user journeys based on risk, self-host on-premise for data ownership, global orchestration across vendors and countries, cost reduction through vendor relationship control . **Try it**: `pnpm kyb-manual-review-example` or `pnpm kyc-manual-review-example`—runs document collection flow and back office side by side . **Critical caveat**: **Rule Engine is still under construction**—some components are in beta . **Best for**: teams wanting an open-source orchestration layer for KYC/KYB workflows with manual review and vendor plugin flexibility.

- **[Linux Face Recognition & Liveness Detection](https://github.com/recognito-vision/Linux-FaceRecognition-FaceLivenessDetection)** [![GitHub_Stars](https://img.shields.io/github/stars/recognito-vision/Linux-FaceRecognition-FaceLivenessDetection?style=social&color=white)](https://github.com/recognito-vision/Linux-FaceRecognition-FaceLivenessDetection/stargazers)  
  **NIST FRVT-ranked Linux server SDK** for face recognition, passive liveness detection (face anti-spoofing), and 1:N face identification in eKYC workflows. **Best for**: teams building self-hosted biometric verification and anti-spoofing pipelines.

- **[ID Card & Passport Recognition (Android)](https://github.com/MiniAiLive/ID-Card-Passport-Recognition-Android)** [![GitHub_Stars](https://img.shields.io/github/stars/MiniAiLive/ID-Card-Passport-Recognition-Android?style=social&color=white)](https://github.com/MiniAiLive/ID-Card-Passport-Recognition-Android/stargazers)  
  **On-device mobile SDK** for ID card OCR, passport MRZ scanning, hologram detection, and NFC reading tailored for mobile onboarding apps. **Best for**: Android teams needing offline/on-device document capture.

- **[Business Insights (bi2)](https://github.com/haneeshraj/business-insights-v2)** [![GitHub_Stars](https://img.shields.io/github/stars/haneeshraj/business-insights-v2?style=social&color=white)](https://github.com/haneeshraj/business-insights-v2/stargazers)  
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



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **No fully open-source drop-in replacement for Persona/Sumsub exists**: The open-source ecosystem provides **building blocks**—face recognition, OCR, liveness detection, and workflow orchestration—but a production KYC stack is an **ecosystem of components rather than one GitHub repository** . Global government-ID coverage, document authenticity checks, and presentation-attack detection remain commercial strengths .

- **Ballerine's Rule Engine is under construction**: Some components are in beta—evaluate maturity before relying on it for production compliance decisions .

- **Business Insights (bi2) is evidence-first, not a KYC platform**: It enriches KYB data from websites with confidence scores and sources—but does **not** perform identity verification, sanctions screening, or risk decisions .

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Merchant-Onboarding-KYC&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Merchant-Onboarding-KYC&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Merchant-Onboarding-KYC&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Merchant-Onboarding-KYC&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Merchant-Onboarding-KYC**! 🙏 If you found this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 the repository with your team.

[![Buy Me a Coffee / Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ff69b4?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

- **Open-source face/liveness tools are not compliance-certified**: CompreFace, InsightFace, and FaceOnLive provide face matching and liveness detection—but **document authenticity and presentation-attack detection** require additional layers and tuning .

- **SaaS vendors have deep compliance infrastructure**: Persona's claims-based verification, Sumsub's NFC-based checks, and Socure's ML + social data signals represent investment in global coverage and fraud detection that open-source tools do not replicate .



---



**Made for compliance officers, merchant onboarding teams, and developers evaluating KYC/KYB infrastructure.**  

Let's be honest about the gap between open-source building blocks and commercial KYC platforms.
