---
title: "Legal Advisory, Contracts & IP"
weight: 3
description: "When and how data and AI startups should engage legal advisory, the key contract types they need, and an intellectual property strategy for data-driven products."
---

Legal work at a startup is triaged, not comprehensive — you cannot afford to have every contract reviewed by outside counsel at every stage, so the skill is knowing which documents are load-bearing (get a lawyer) and which are routine (use a solid template and move fast). This page covers when to bring in legal advisory, the contract types that come up constantly for data/AI companies, and an IP strategy — patents, trademarks, copyright, and trade secrets — suited to products built on data and models rather than physical goods.

{{< callout type="warning" >}}
This page is informational and reflects general practice as of mid-2026. It is not legal advice. Contract terms, IP filing strategy, and regulatory response all depend on your specific facts and jurisdiction — engage qualified local counsel (변호사) before signing material agreements or responding to a regulatory inquiry.
{{< /callout >}}

## Why It Matters

A data-driven product's core asset is often intangible — a model, a dataset, a pipeline, an API — which makes contracts and IP the primary legal mechanisms protecting the business, more so than for a company selling physical goods. A single badly drafted data-licensing clause can mean you don't actually own the right to use training data you paid for, or that a customer's data flows into your product in a way that breaches your own privacy commitments. Conversely, over-lawyering routine SaaS agreements burns cash and slows sales cycles for no proportional benefit. Getting the triage right — knowing what needs a lawyer and what needs a good template — is itself a core operating skill.

## Core Concepts

### When to engage legal advisory

Bring in outside counsel for: fundraising documents (SAFEs, convertible notes, Series A/B stock purchase agreements — these set precedent for every future round), any contract where the counterparty is materially larger and pushes non-standard terms, employment disputes or terminations with any complexity, regulatory inquiries or investigations of any kind, and IP filing strategy for your core technology. Handle in-house with strong templates: standard SaaS order forms, NDAs, standard vendor agreements below a material dollar threshold, and routine employment offer letters. Many Korean startups underuse the free/subsidized legal clinics run through K-Startup, local Techno Parks, and bar association startup programs — these are a good first stop for a sanity check before paying full commercial rates.

### Key contract types

**SaaS terms of service and order forms** define what you're actually selling, service levels, data ownership and processing terms, liability caps, and termination rights. The data-processing section deserves particular care for AI products: specify whether customer data is used to train or fine-tune models (and get explicit opt-in/opt-out rights, especially post-GDPR and post-PIPA amendments — see the [Data Privacy & Regulation](../data-privacy-regulation/) page), and cap liability at a defensible multiple of fees paid, not left uncapped.

**Data licensing agreements** govern the terms under which you acquire third-party data (including public/open data with attribution or field-of-use restrictions) or license your own data or model outputs to others. Key clauses: scope of permitted use (research vs. commercial vs. redistribution), exclusivity, warranties about the data's provenance and legal right to license it, and — increasingly critical given the wave of AI training-data litigation in 2025-2026 — indemnification for third-party IP claims arising from the licensed data itself.

**Vendor and customer contracts** for infrastructure (cloud, model API providers) need attention to data residency, sub-processor disclosure, and service credits/SLAs; for enterprise and public-sector customers, expect longer procurement cycles, security questionnaires, and often mandatory use of the counterparty's own contract paper rather than yours.

### Regulatory response basics

If you receive an inquiry from PIPC, a sectoral regulator, or a foreign regulator with jurisdiction over your users (e.g., an EU data protection authority), the first move is always to loop in counsel before responding substantively — informal or incomplete responses can worsen exposure. Preserve relevant records rather than deleting anything, even records that seem unfavorable; spoliation is treated far more harshly than the underlying issue in most regulatory and litigation contexts.

### Intellectual property strategy for data/AI products

Four IP tools apply differently to data/AI companies than to traditional product companies:

**Patents** protect novel technical methods — a genuinely new model architecture, training technique, or data-processing pipeline can be patentable, but a lot of applied-ML work (fine-tuning an existing model on proprietary data, standard RAG architectures) is not novel enough to patent and is better protected as a trade secret. Both the USPTO and EPO issued updated guidance on AI-assisted inventorship in 2025, generally holding that a human must have made a significant inventive contribution — pure AI-generated inventions without meaningful human contribution are not currently patentable in most major jurisdictions.

**Trademarks** protect your brand — product name, logo — and are comparatively cheap and fast to register relative to patents. For any company planning to sell beyond Korea, file in each target market early; trademark squatting on Korean brand names in adjacent markets (particularly China and Southeast Asia) is common enough to justify pre-emptive filing before a real launch.

**Copyright** covers your original code, documentation, and creative outputs automatically upon creation (no registration required in most jurisdictions, though Korean registration with the Korea Copyright Commission strengthens enforcement position). The unsettled frontier is AI training data copyright: 2025-2026 saw a wave of litigation (publishers against Meta, rights-holders against multiple foundation model companies) testing the boundaries of fair use for training. Practical implication for startups: know where every training dataset came from, what license or terms governed it, and keep that provenance record — "we don't remember where the data came from" is now a real diligence and litigation risk, not a hypothetical one.

**Trade secrets** protect what you don't want to disclose — model weights, prompts, proprietary data pipelines, evaluation datasets. Trade secret protection requires you to actually treat the information as secret: access controls, NDAs, and marked confidentiality are what make a trade-secret claim credible later. AI itself is eroding traditional trade secret protection because competitors can sometimes infer proprietary methods from model behavior alone — a reason to combine trade secret protection with contractual and technical barriers (rate limiting, output watermarking) rather than relying on secrecy alone.

## Current Landscape (2025-2026)

Patent offices are actively recalibrating for AI: the EPO refined its examination guidelines for AI/ML-based inventions, and the USPTO's revised inventorship guidance for AI-assisted inventions clarified that AI cannot be listed as an inventor but AI-assisted human inventions remain patentable if the human contribution is significant. On the litigation side, 2025 produced the first substantive US federal court rulings sketching the boundaries of fair use for AI training data, with outcomes still mixed and case-specific — not a settled doctrine startups can rely on as a blanket defense. The practical takeaway for any data/AI company is that training-data provenance documentation has shifted from a nice-to-have to a baseline diligence expectation from investors and enterprise customers alike.

## Playbook

{{% steps %}}

### Step 1: Build a template library before you need it under pressure
Get standard, lawyer-reviewed templates for NDA, SaaS order form, vendor agreement, and employment offer letter in place before your first real sales cycle — negotiating from a solid template is far faster than drafting from scratch under deal pressure.

### Step 2: Map your IP into the four buckets
For your core technology, explicitly classify each component as patent-candidate, trade-secret, copyright-covered, or none of the above. This forces a real strategy conversation rather than defaulting to "we'll figure it out later."

### Step 3: Build a training-data provenance log from day one
For every dataset used in model training or fine-tuning, record source, license terms, acquisition date, and any field-of-use restrictions. Treat this as seriously as financial recordkeeping — it increasingly is diligence-critical.

### Step 4: File trademarks in your real target markets early
Don't wait for international expansion to be imminent — file in adjacent high-squatting-risk markets as soon as the brand is stable, since defensive filing after squatting occurs is expensive and slow.

### Step 5: Set a legal-review threshold and stick to it
Define a dollar/risk threshold above which contracts require outside counsel review, and below which a trained internal owner uses the template library. Revisit the threshold as the company and deal sizes grow.

### Step 6: Rehearse the regulatory-inquiry response process before you need it
Identify counsel in advance, agree internally on who is authorized to respond to a regulator, and set a records-preservation policy — so the first real inquiry isn't also the first time anyone thought about the process.

{{% /steps %}}

## Common Pitfalls

- **Signing enterprise customer paper without a liability cap.** Uncapped indemnification or liability clauses in customer-drafted contracts are the single most common way startups take on existential risk from one bad deal.
- **No provenance record for training data.** This is now a real diligence blocker for both fundraising and enterprise sales, not a theoretical concern.
- **Treating trade secrets as protected by silence alone.** Without documented access controls and NDAs, a trade secret claim collapses in a dispute.
- **Filing patents on non-novel applied-ML work.** Wastes money on applications likely to be rejected or easily designed around; a trade secret or fast-follower strategy is often more appropriate.
- **Responding to a regulator informally before involving counsel.** Early, incomplete responses can be used against the company later even when made in good faith.

## Key Resources

| Resource | What it provides |
|---|---|
| Korean Intellectual Property Office (KIPO) | Patent and trademark filing in Korea |
| Korea Copyright Commission | Copyright registration and dispute mediation |
| USPTO / EPO | Filing and current AI-inventorship guidance for global protection |
| K-Startup legal clinics / Techno Park legal advisory | Subsidized initial legal review for early-stage startups |

## References

- [AI Training Data and Copyright: What Startups Should Document Before They Build, Alloy Patent Law](https://alloypatentlaw.com/ai-training-data-and-copyright-what-startups-should-document-before-they-build/)
- [2025 AI Intellectual Property Year in Review: Analysis & Trends, Sterne Kessler](https://www.sternekessler.com/news-insights/insights/2025-ai-intellectual-property-year-in-review-analysis-trends/)
- [Copyright and AI Collide: Three Key Decisions on AI Training and Copyrighted Content from 2025, IPWatchdog](https://ipwatchdog.com/2025/12/23/copyright-ai-collide-three-key-decisions-ai-training-copyrighted-content-2025/)
- [Mark it: 7 big trademark, copyright, and advertising trends we are watching for 2026, DLA Piper](https://www.dlapiper.com/en/insights/publications/2026/01/mark-it-7-big-trademark-copyright-and-advertising-trends-we-are-watching-for-2026)
- [IP Strategy: Patents, Trademarks, Copyright — Ultimate Guide For Startups, 2026 Edition](https://blog.mean.ceo/ip-strategy-patents-trademarks/)
