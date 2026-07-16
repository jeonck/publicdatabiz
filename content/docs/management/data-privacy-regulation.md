---
title: "Data Privacy & Regulation"
weight: 4
description: "The 2025-2026 data privacy landscape for data and AI companies, covering Korea's PIPA and PIPC, GDPR, and how the EU AI Act intersects with privacy compliance."
---

Any company building products on public data, personal data, or AI models trained on either is operating inside one of the fastest-moving areas of regulation anywhere in the world right now. Korea rewrote core parts of its privacy law in 2026 with direct implications for how AI systems can use personal data; the EU is simultaneously tightening AI Act obligations and loosening parts of GDPR through a major simplification package. This page maps the current landscape as of mid-2026 and gives a practical compliance approach for teams that don't have an in-house privacy counsel yet.

{{< callout type="warning" >}}
Privacy and AI regulation are changing quarter to quarter in both Korea and the EU as of 2026. This page reflects the state of play as of mid-2026 but is not legal advice and will age. Verify current obligations with PIPC guidance, EU official sources, and qualified local counsel before making compliance decisions, especially around deadlines and penalty exposure.
{{< /callout >}}

## Why It Matters

Privacy and AI regulation is no longer a "check the box once" exercise — Korea's 2026 PIPA amendment ties personal liability to the CEO and raised maximum fines to 10% of total revenue in the most severe cases, while the EU AI Act carries penalties up to 7% of global turnover for prohibited practices. For a data/AI startup, the two regimes interact directly: if you process personal data to train or operate an AI system and you have any EU users or Korean users (or both), you are potentially subject to overlapping obligations from PIPA, GDPR, and the AI Act simultaneously, each with different definitions of what counts as "high risk" and different documentation requirements.

## Core Concepts

### Korea: PIPA and the PIPC

Korea's Personal Information Protection Act, 개인정보보호법 (PIPA), is enforced by the Personal Information Protection Commission, 개인정보보호위원회 (PIPC). PIPA is Korea's single comprehensive privacy law covering both public and private sector processing — unlike the US's sectoral patchwork, it functions much like GDPR as an omnibus regime: data subjects have rights to access, correct, delete, and port their data; processors need a lawful basis (consent, contract necessity, or a statutorily defined legitimate interest) to process personal information; cross-border transfer is separately regulated.

### GDPR and the EU privacy regime

The General Data Protection Regulation remains the global reference point for privacy law — most non-EU privacy regimes, including PIPA, have converged toward GDPR-like structures (lawful basis requirements, data subject rights, breach notification, extraterritorial reach for companies serving EU residents). The EU granted Korea an adequacy decision in December 2021, meaning personal data can flow from the EU to Korea without additional contractual safeguards like Standard Contractual Clauses — a material advantage for Korean companies serving European customers, since non-adequate countries require SCCs or Binding Corporate Rules for every transfer.

### The AI Act and how AI regulation intersects with privacy

The EU AI Act is a risk-tiered regulation: it bans certain "unacceptable risk" practices outright (e.g., social scoring, certain biometric categorization), imposes heavy obligations on "high-risk" systems (conformity assessment, risk management, human oversight, data governance), lighter transparency obligations on limited-risk systems (like chatbots disclosing they're AI), and minimal obligations on general-purpose AI use. Where it intersects with privacy: high-risk AI systems have explicit data governance obligations that overlap with, but are not identical to, GDPR/PIPA requirements — training data quality, bias testing, and documentation requirements exist independently of whether the underlying data is "personal data" under privacy law. A company can be fully GDPR-compliant and still fail AI Act data governance for a high-risk system, since the AI Act also cares about representativeness and bias.

## Current Landscape (2025-2026)

**Korea's 2026 PIPA amendment** cleared the National Assembly on February 12, 2026 and was promulgated March 10, 2026, with most provisions effective September 11, 2026. The headline changes: maximum administrative fines rise from 3% to 10% of total revenue for the most severe violations (repeated willful/grossly negligent violations, breaches affecting 10 million+ data subjects, or failure to comply with a PIPC corrective order); breach notification now triggers on mere "possibility" of a breach, not just confirmed loss/theft, and the definition of breach expands to cover forgery, alteration, and damage, not just leakage; and the law now explicitly designates the company's CEO/representative as the person ultimately responsible for personal data protection, tightening executive accountability. ISMS-P certification, previously voluntary, becomes mandatory for qualifying private entities, though enforcement starts July 1, 2027. On the AI side, the amendment introduces a pseudonymization exemption specifically for AI training data and a tiered risk framework for generative AI (service-based, off-the-shelf, self-developed), signaling that PIPC's regulatory posture is "use AI lawfully within these tiers" rather than blanket restriction — a notably more permissive stance than some read into earlier PIPA drafts.

**The EU AI Act timeline** has both tightened and loosened since original passage. GPAI (general-purpose AI model) obligations — technical documentation, downstream documentation, training-data summaries, copyright compliance — became applicable August 2, 2025, and already bind any GPAI model provider placed on the EU market, including non-EU companies serving EU users. High-risk system obligations were originally set for August 2, 2026, but a May 2026 provisional agreement under the EU's broader "Digital Omnibus" push extended key deadlines: Annex III high-risk obligations now anchor to December 2, 2027, and Annex I high-risk obligations to August 2, 2028, while two new Article 5 prohibited-practice bans land December 2, 2026. Penalties remain steep: up to €35 million or 7% of global turnover for prohibited practices, up to €15 million or 3% for high-risk non-compliance.

**GDPR itself is being simplified.** The European Commission's Digital Omnibus package (published November 2025, still moving through the EU legislature as of mid-2026) proposes single-click consent mechanics, a unified EU-wide list replacing 27 different national DPIA-trigger lists, one incident-reporting portal shared across GDPR/NIS2/DORA/AI Act, and an estimated 25% reduction in SME compliance burden. The EDPB and EDPS have publicly pushed back on parts of the package, particularly a provision that would narrow the legal definition of "personal data" — meaning the final text is not settled, and companies should not architect compliance around proposed-but-unenacted changes yet.

```mermaid
flowchart TD
    A[Does your product process personal data?] -->|No| Z[Privacy law mostly N/A; still check AI Act if using AI]
    A -->|Yes| B{Any EU users or data subjects?}
    B -->|Yes| C[GDPR applies extraterritorially]
    B -->|No| D[PIPA applies if Korean entity/users]
    C --> E{Uses AI to process the data?}
    D --> E
    E -->|High-risk use case| F[AI Act high-risk obligations + privacy law both apply]
    E -->|GPAI model provider| G[AI Act GPAI obligations since Aug 2025]
    E -->|Limited/no AI risk| H[Standard privacy compliance: lawful basis, DPIA, breach plan]
```

## Playbook

{{% steps %}}

### Step 1: Map your data flows and legal bases
Document what personal data you collect, from whom (EU residents, Korean residents, both), the lawful basis for each processing activity, and where it's stored/transferred. This map is the foundation for every subsequent compliance decision and is the first thing any regulator or enterprise customer's security questionnaire will ask for.

### Step 2: Classify your AI systems by risk tier
For each AI feature, determine whether it falls under an AI Act prohibited practice, high-risk category (Annex III), GPAI model provider obligations, or lower-risk transparency obligations. Do the same under Korea's tiered generative-AI framework (service-based / off-the-shelf / self-developed) if you have Korean users.

### Step 3: Build breach detection and notification workflows now
Given Korea's 2026 expansion of breach notification triggers to include mere "possibility" of a breach, and GDPR's 72-hour notification window, you need a workflow that can detect and internally escalate an incident within hours, not days. Retrofit this before you have real user data volume, not after an incident.

### Step 4: Assign explicit executive accountability
With PIPA now naming the CEO as ultimately responsible, formalize who inside the company owns privacy compliance day-to-day (even if it's a part-time responsibility for a small team) and make sure the CEO is briefed regularly, not just at incident time.

### Step 5: Plan for ISMS-P certification if you'll qualify
If you process personal data at scale, budget time and cost for ISMS-P certification ahead of the July 2027 enforcement date rather than waiting — the certification process itself takes months and has a queue.

### Step 6: Track both regimes' moving deadlines
Set calendar reminders tied to the AI Act's staggered 2026-2028 deadlines and Korea's September 2026 PIPA effective date, and revisit your compliance posture each time either regulator issues implementing guidance — both frameworks are still being actively shaped by delegated acts and enforcement guidelines.

{{% /steps %}}

## Common Pitfalls

- **Assuming GDPR compliance covers AI Act obligations.** They regulate different things (data protection vs. AI system risk/governance) and overlap only partially.
- **Treating Korea's EU adequacy status as permanent.** Adequacy decisions are periodically reviewed and can be narrowed; keep a fallback (like SCCs) if EU data volume is material.
- **Treating the CEO-accountability provision as mere optics.** It changes who bears personal exposure in an enforcement action, which should change how seriously privacy compliance is resourced internally.
- **Waiting for the Digital Omnibus to finalize.** Current GDPR obligations remain in force; proposed simplifications aren't law yet and may change before enactment.
- **Not documenting AI training data provenance.** Both the AI Act's data governance requirements and Korea's pseudonymization-for-AI exemption require the company to actually know and document where training data came from and how it was processed.

## Key Resources

| Resource | What it provides |
|---|---|
| PIPC (개인정보보호위원회) | Official PIPA text, guidance, and enforcement actions, English section available |
| European Data Protection Board (EDPB) | GDPR guidance and Digital Omnibus commentary |
| EU AI Office | AI Act implementation timeline and GPAI Code of Practice |
| European Commission adequacy decisions page | Current list of countries with EU data-transfer adequacy, including Korea |

## References

- [Personal Information Protection Act (PIPA), PIPC official site](https://pipc.go.kr/eng/user/ltn/new/noticeDetail.do?bbsId=BBSMSTR_000000000001&nttId=2331)
- [South Korea Amends Privacy Law to Authorize Fines of Up to 10% of Total Revenue, Hunton Andrews Kurth](https://www.hunton.com/privacy-and-cybersecurity-law-blog/south-korea-amends-privacy-law-to-authorize-fines-of-up-to-10-of-total-revenue)
- [South Korea overhauls PIPA and ties fines to CEO accountability, IAPP](https://iapp.org/news/a/south-korea-overhauls-pipa-and-ties-fines-to-ceo-accountability)
- [Korea's New Privacy Law Rewrites AI Data Rules, Pebblous](https://blog.pebblous.ai/report/korea-pipa-amendment-2026-ai-data/en/)
- [Implementation Timeline, EU Artificial Intelligence Act](https://artificialintelligenceact.eu/implementation-timeline/)
- [EU AI Act Omnibus Agreement — Postponed High-Risk Deadlines and Other Key Changes, Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/)
- [Digital Omnibus: EDPB and EDPS support simplification and competitiveness while raising key concerns, EDPB](https://www.edpb.europa.eu/news/news/2026/digital-omnibus-edpb-and-edps-support-simplification-and-competitiveness-while_en)
- [Data protection adequacy for non-EU countries, European Commission](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)
- [AI Act, Shaping Europe's digital future, European Commission](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
