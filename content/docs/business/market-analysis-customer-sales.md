---
title: "Market Analysis, Customer Discovery & Sales"
weight: 3
description: "How to size a market with TAM/SAM/SOM, run structured customer discovery, and design a B2B or B2C sales process for an early-stage data or AI company."
---

A validated business model and a well-designed product still need a market that is large enough to matter and a repeatable way to reach it. This page covers three linked disciplines: sizing the market rigorously enough to be credible to investors, running structured customer discovery so the product is built around a real, validated job rather than a founder's assumption, and designing a sales process that fits your buyer — which, for data and AI products sold into enterprises or government, looks very different from a self-serve consumer funnel.

## Why It Matters

Market sizing errors and unvalidated customer assumptions are the two most common reasons technically capable data/AI teams build something nobody urgently needs, or something needed by too small or too fragmented a market to support a venture-scale business. Both are avoidable with structured, low-cost methods before significant engineering investment is made. On the sales side, public-data and AI startups frequently misjudge how their target buyer actually buys — treating a 9-month enterprise or government procurement cycle like a consumer sales motion, or vice versa — which stalls revenue even when the product itself is strong.

## Core Concepts

### TAM, SAM, SOM

**TAM**(Total Addressable Market) is the total revenue opportunity if you captured 100% of demand for your category globally. **SAM**(Serviceable Addressable Market) narrows this to the segment your product can actually serve given your geography, product scope, and regulatory constraints. **SOM**(Serviceable Obtainable Market) is the realistic share you can capture in a defined time horizon given your go-to-market capacity and competition.

For public-data and AI ventures, resist the common shortcut of sizing TAM as "all of the AI market" or "all of government spending." Build the estimate bottom-up wherever possible: number of target organizations × realistic price per organization × expected penetration, cross-checked against a top-down industry report figure. Investors are far more persuaded by a defensible bottom-up SOM than by an enormous, unsubstantiated TAM.

### Competitive Analysis

A useful competitive analysis for data/AI products maps competitors along at least two axes beyond feature lists: **data/model defensibility**(do they have a real feedback loop, per the Business Model page) and **distribution**(who already owns the buyer relationship — incumbents selling to the same government agency or enterprise function often matter more than better-funded startups with no distribution). Include adjacent substitutes, not just direct competitors — for many public-data products, the real competitor is a customer's internal spreadsheet-and-manual-process workflow, not another vendor.

### Customer Discovery and Development

**Steve Blank's Customer Development Model**, formalized in *The Four Steps to the Epiphany*, sequences startup validation as Discovery → Validation → Creation → Building, and is the foundation of the broader Lean Startup movement. The critical discipline it enforces: define your market using **Jobs-to-be-Done** thinking — what job is the customer "hiring" a product to do — before running discovery interviews, and do not let the defined market shift opportunistically as interviews surface convenient-sounding adjacent problems.

Practical customer discovery for a data/AI product means running 15-30 structured interviews with target users before writing significant product code, asking about their current workflow and pain (not pitching your solution), and explicitly probing what they currently do without your product (the true "competitor" per above). A good discovery program produces a short list of validated problem statements ranked by frequency and pain intensity — this list should visibly shape the RICE-prioritized feature roadmap referenced in the Service Planning page.

### B2B/B2C Sales Process Design

For B2B (and especially B2G/enterprise) data and AI products, expect a multi-stage process: lead qualification → discovery call → technical/data validation (often a pilot or proof-of-concept against the buyer's own data) → procurement/legal review → contract. Data and AI products frequently require an extra "trust" stage beyond typical B2B SaaS sales — buyers want to validate accuracy, data provenance, and security before committing, especially when the output feeds a regulated or public-facing decision.

For B2C or self-serve B2B (small teams, PLG motion), the sales process is largely replaced by the product itself: the sales "funnel" is signup → activation → conversion → expansion, with human sales intervening only for larger accounts (the common "product-led sales" hybrid, where PLG drives top-of-funnel and a sales team closes and expands larger deals).

## Current Landscape (2025-2026)

Enterprise AI buyers in 2025-2026 have grown considerably more sophisticated about evaluating vendor claims, largely because the market is saturated with thin AI wrappers around commodity foundation models. This raises the bar for the "technical validation" stage of B2B sales: buyers increasingly expect a proof-of-concept against their own data before signing, not marketing claims about model accuracy. For public-data startups, this favors building a repeatable, fast pilot process (a scoped, time-boxed trial with clear success criteria) as a core sales asset rather than a one-off cost.

On market sizing, the broader 2026 venture climate (see the Fundraising page for detail — Q1 2026 global venture funding hit roughly $300 billion, with AI companies capturing around 80% of that total per Crunchbase) has made investors more skeptical of AI-category TAM claims specifically, given how crowded and commoditized many AI application layers have become; a defensible bottom-up SAM/SOM and evidence of actual paying pilot customers now carries more weight in fundraising conversations than a large top-down TAM slide.

## Playbook

{{% steps %}}

### Step 1: Build a bottom-up TAM/SAM/SOM model

Start from the number of organizations (or individuals) who plausibly have the job-to-be-done your product solves, multiply by a realistic price point, and narrow by geography, regulatory scope, and your actual go-to-market reach. Cross-check against a top-down industry estimate for sanity, but lead with the bottom-up number.

### Step 2: Map competitors on defensibility and distribution, not just features

For each competitor and adjacent substitute (including "do nothing" / manual process), note who owns the buyer relationship today and whether they have a real data/feedback-loop moat. This map should directly inform your unfair-advantage claim from the Business Model Canvas.

### Step 3: Run structured customer discovery before building

Interview 15-30 target users using open-ended, job-focused questions ("walk me through the last time you had to do X") rather than pitching. Rank the problems you hear by frequency and pain intensity.

### Step 4: Design the sales motion to match the buyer, not your preference

If your buyer is an enterprise or government function, build a scoped pilot/POC process with clear success criteria as a core sales asset. If your buyer is a small team or individual, invest in self-serve activation and let a sales team focus on expansion, not initial acquisition.

### Step 5: Instrument the funnel end to end

Whether B2B or B2C, define and track conversion rate at each stage (discovery call booked → pilot started → pilot converted → contract signed, or signup → activation → paid conversion). Without stage-level data you cannot tell whether a stalled deal pipeline is a market problem, a product problem, or a process problem.

### Step 6: Revisit market sizing and competitive maps quarterly

Both shift quickly in AI-adjacent categories; a SAM/SOM model or competitive map older than two quarters should be treated as stale, especially in a market this dynamic.

{{% /steps %}}

```mermaid
flowchart LR
    A[Lead / Target Account] --> B[Discovery Call]
    B --> C[Technical / Data Validation - Pilot or POC]
    C --> D[Procurement & Legal Review]
    D --> E[Contract Signed]
    E --> F[Onboarding & Expansion]
```

{{< callout type="warning" >}}
A TAM slide with no bottom-up SAM/SOM backing it, and no named pilot customers, is one of the fastest ways to lose credibility with an experienced investor in the current market.
{{< /callout >}}

## Common Pitfalls

- **Sizing TAM top-down only.** "1% of a $500B market" is not a credible model; investors will ask for the bottom-up build.
- **Pitching instead of listening in discovery interviews.** Asking "would you use a product that does X" produces unreliable, socially-biased answers; ask about past behavior instead.
- **Ignoring the "do nothing" competitor.** Manual spreadsheets and internal processes are the real incumbent for many public-data products.
- **Running a self-serve motion against an enterprise/government buyer.** Long procurement and validation cycles need a relationship-driven process, not a signup flow.
- **Treating a pilot as a sale.** A successful proof-of-concept without a defined conversion path and success criteria often stalls indefinitely; define the path to contract before starting the pilot.
- **Letting discovery interviews redefine your market opportunistically.** Chasing every adjacent problem surfaced in interviews fragments focus; validate against the job you defined upfront.

## Tools & Frameworks

| Tool / Framework | Use For | Notes |
|---|---|---|
| TAM/SAM/SOM | Market sizing | Lead with bottom-up, cross-check top-down |
| Jobs-to-be-Done | Framing discovery interviews and market definition | Steve Blank recommends defining market via JTBD before discovery |
| Customer Development Model (Blank) | Sequencing discovery → validation → creation → building | Foundational to Lean Startup |
| RICE / ICE | Turning discovery findings into a prioritized roadmap | Shared with Service Planning page |
| CRM (HubSpot, Salesforce, Pipedrive) | Sales pipeline tracking and stage conversion | Needed once pipeline has more than a handful of active deals |
| Proof-of-concept / pilot template | Enterprise & B2G sales validation stage | Define success criteria and conversion path before starting |

## References

- [The Four Steps to the Epiphany — Steve Blank, Customer Development](https://steveblank.com/tag/customer-development/)
- [Market Definition: Jobs-to-be-Done as the Front End of Customer Discovery — Steve Blank](https://steveblank.com/2021/11/04/market-definition-its-the-front-end-of-customer-discovery/)
- [The Customer Development Model — MaRS Entrepreneur's Toolkit](https://learn.marsdd.com/article/the-customer-development-model-cdm-product-development-and-technology-startups/)
- [RICE Scoring Framework Guide — Product Growth Intelligence](https://productgrowth.in/resources/frameworks/rice-prioritization/)
- [Lean Canvas — LEANSTACK](https://leanstack.com/lean-canvas)
- [Q1 2026 Shatters Venture Funding Records As AI Boom Pushes Startup Investment To $300B — Crunchbase News](https://news.crunchbase.com/venture/record-breaking-funding-ai-global-q1-2026/)
