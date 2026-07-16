---
title: "Public Data Discovery, Quality & Preprocessing"
weight: 1
description: "How to find, license, evaluate, and clean open and public datasets before they ever touch a model or a dashboard."
---

Every AI or analytics product built on public data lives or dies on a decision nobody notices at the time: which dataset did you start with, and did you check it before you trusted it. Discovery, quality diagnosis, and preprocessing are the unglamorous first third of the lifecycle, but they determine whether everything downstream — dashboards, models, RAG pipelines — is built on solid ground or on a file someone exported once in 2019 and never updated. This guide covers where to find public data, how to judge whether it is usable, and how to clean it with tools that are actually current in 2026.

## Why It Matters

Public data portals now hold hundreds of thousands of datasets, but volume is not the bottleneck — trustworthiness is. Korea's 공공데이터포털 (data.go.kr) alone lists well over 100,000 datasets and tens of thousands of Open APIs, and a 2026 user survey is actively being run by the portal to track how companies use that inventory. The catch is that discoverability and licensing metadata are inconsistent across agencies, update cadences vary from real-time to "uploaded once," and file-level quality is rarely audited before publication. Teams that skip a formal discovery-and-quality step routinely discover mid-project that a "national" dataset is missing three provinces, that a "daily" feed hasn't updated in eight months, or that the license forbids commercial redistribution. Catching that in week one is a triage exercise; catching it after a product ships is a liability.

## Core Concepts

**Discovery** is the search for datasets that answer a defined question, not a browse session. Start from the question ("what public data would let me estimate foot traffic near transit stations") and work backward to catalogs, rather than browsing a portal for inspiration.

**Licensing and usage terms** determine what you're legally allowed to build. Korean public data is generally released under the 공공누리 (KOGL, Korea Open Government License) framework, which has four types (1 through 4) ranging from free commercial reuse with attribution to restrictions on modification or commercial use — always check the KOGL type per dataset, not per portal. Globally, data.europa.eu's own analysis of 1.8 million datasets found CC-BY 4.0 dominant but over 400 distinct licenses in circulation, meaning "open" is not a single legal state — read the specific terms every time.

**Data quality dimensions** give you a repeatable vocabulary for diagnosis instead of a vague sense that "the data looks off." The widely used dimension set is: completeness (are required fields and records present), accuracy (do values reflect reality), consistency (do the same entities look the same way across tables/time), timeliness (is the data current enough for the use case), uniqueness (are there duplicate records), and validity (do values conform to expected formats, ranges, and business rules). Treat these as six separate checks, not one aggregate "quality score" — a dataset can be 100% complete and still be badly stale.

## Current Landscape (2025-2026)

On the discovery side, Korea's data.go.kr remains the central hub, with 공공데이터활용지원센터 auto-converting Level 3+ open files into Open APIs (JSON/XML REST) and offering tiered API traffic (roughly 1,000 calls/day for a development key, up to 100,000/day for an operational key). City-level portals like Seoul's 열린데이터광장 (data.seoul.go.kr) supplement the national catalog with hyper-local feeds (subway, transit, real-time air quality). NIA (한국지능정보사회진흥원) runs parallel infrastructure specifically for AI: AI-Hub has opened 600+ types of labeled training data since 2017 and, since 2024, has been building large-scale Korean-language corpora explicitly for foundation-model training, plus a 2026 demand survey to prioritize what gets built next. Globally, the equivalents are data.gov (US federal catalog) and data.europa.eu, which unified the former EU Open Data Portal and European Data Portal into a single meta-catalogue in 2021 and now indexes millions of datasets from EU institutions and member states with a shared search layer over per-country licenses.

On the quality-tooling side, **Great Expectations**(GX) is the de facto open-source standard for expressing data quality as code — GX 1.0+ (shipped August 2024, actively maintained into 2026) lets you define declarative "Expectations" (schema shape, null thresholds, range checks, uniqueness, regex validity) and run them as automated gates inside a pipeline, producing human-readable data docs as a byproduct. It pairs naturally with **dbt** tests for warehouse-native checks and with **Soda** or **Monte Carlo** for teams that want managed data observability rather than a self-hosted framework. On the preprocessing side, **pandas** remains the default for exploratory cleaning, but **Polars** — a Rust-based, Arrow-backed DataFrame library with lazy evaluation — has become the practical choice once a dataset exceeds memory-comfortable size, because its lazy query planner can filter, join, and aggregate government-scale CSV/Parquet dumps far faster than eager pandas. **OpenRefine** remains unmatched for interactive, non-programmer-friendly cleanup of messy categorical fields (e.g., reconciling "서울", "서울특별시", "Seoul" as one entity via clustering), which is exactly the kind of inconsistency public data exports are full of.

## Playbook

{{% steps %}}

### Step 1: Define the question before you search
Write the specific analytical or product question first. "Housing price trends by 자치구 since 2020" is searchable; "housing data" is not. This determines the geographic grain, time range, and update frequency you actually need — which filters out 90% of superficially relevant datasets immediately.

### Step 2: Search catalogs, not just the top result
Query data.go.kr, sector-specific portals (e.g., 국토교통부 실거래가 for real estate), data.seoul.go.kr for city-level detail, and — for cross-border benchmarking — data.gov or data.europa.eu. Note the KOGL type or CC license, the publishing agency, and the last-updated timestamp for every candidate before downloading anything.

### Step 3: Run a quality triage
For each candidate dataset, check the six dimensions explicitly:
```
completeness  -> % non-null per required column
accuracy      -> spot-check against a known-good reference source
consistency   -> do categorical values match across files/years?
timeliness    -> last-updated date vs. your freshness requirement
uniqueness    -> duplicate rate on the natural/composite key
validity      -> schema conformance, value ranges, regex checks
```
A dataset failing two or more dimensions badly is a red flag — look for an alternate source or budget serious cleanup time.

### Step 4: Codify checks with Great Expectations
Turn the triage from Step 3 into an Expectation Suite so the checks are re-run automatically every time the dataset refreshes, not just once by hand. This is what turns "we checked it in January" into a durable guarantee.

### Step 5: Clean with the right tool for the job
Use OpenRefine for one-off, human-in-the-loop cleanup of categorical/text mess (name reconciliation, encoding fixes for legacy 공공데이터 files still in EUC-KR). Use Polars or pandas scripts for repeatable, versionable transformations that need to run in a pipeline. Never do both by hand in a spreadsheet — you lose reproducibility.

### Step 6: Document provenance and license terms
Record source URL, license type, retrieval date, and any transformations applied in a lightweight data catalog entry (even a structured README or a tool like DataHub/Amundsen). This is what protects you legally and lets a teammate — or an auditor — trust the pipeline six months later.

{{% /steps %}}

{{< callout type="warning" >}}
Korean public data files are frequently still published in EUC-KR encoding rather than UTF-8, and column headers sometimes change silently between annual releases of the "same" dataset. Always explicitly set encoding on read and diff the schema against the prior version before merging.
{{< /callout >}}

## Common Pitfalls

- **Trusting the portal's "Level" badge as a quality guarantee.** Korea's open-data maturity levels (1-4) describe machine-readability format, not accuracy or completeness — a Level 4 (linked-data) file can still have terrible data quality.
- **Assuming "Open API available" means real-time data.** Many Open APIs on data.go.kr wrap a batch file that refreshes daily or monthly; check the actual update cadence, not the interface type.
- **Ignoring license type 3/4 restrictions** (KOGL) that forbid commercial use or require the same license on derivatives — this can quietly disqualify an entire product line late in development.
- **Running quality checks once and never again.** Public datasets are revised without notice; a pipeline with no automated re-validation will silently ingest a broken update.
- **Conflating deduplication with normalization.** Removing duplicate rows without first standardizing categorical values (encoding variants of the same entity) undercounts uniqueness problems.

## Tools & Frameworks

| Category | Tools | Notes |
|---|---|---|
| Discovery / catalogs | data.go.kr, data.seoul.go.kr, data.gov, data.europa.eu, AI-Hub (NIA) | Check license + update cadence per dataset, not per portal |
| Data quality frameworks | Great Expectations (GX Core), Soda, Monte Carlo, dbt tests | GX is the open-source standard; Soda/Monte Carlo add managed observability |
| Cleansing (interactive) | OpenRefine | Best for categorical reconciliation, encoding fixes, non-programmers |
| Cleansing (programmatic) | pandas, Polars, PyJanitor | Polars for scale; pandas for ecosystem breadth |
| Data cataloging / lineage | DataHub, Amundsen, OpenMetadata | Track provenance and license terms alongside the data itself |

## References

- [공공데이터포털 (data.go.kr)](https://www.data.go.kr/)
- [공공데이터 이용가이드](https://www.data.go.kr/ugs/selectPublicDataUseGuideView.do)
- [서울 열린데이터광장](https://data.seoul.go.kr/)
- [NIA AI-Hub / 한국지능정보사회진흥원](https://www.nia.or.kr/)
- [The European Data Portal (data.europa.eu)](https://data.europa.eu/en)
- [Open data licensing — data.europa.eu Academy](https://data.europa.eu/en/academy/open-data-licensing)
- [Great Expectations documentation](https://docs.greatexpectations.io/)
- [OpenRefine](https://openrefine.org/)
