---
title: "Data Analysis, Visualization & Dashboards"
weight: 2
description: "An exploratory analysis workflow, current BI and visualization tooling, and dashboard design practices for turning public data into decisions."
---

A clean dataset is inventory, not insight. The step that turns public data into something a policymaker, investor, or product team can act on is exploratory analysis followed by deliberate visualization, and in 2026 that step is done with a much richer, more AI-augmented toolchain than it was even two years ago. This guide covers the EDA workflow, how to choose among today's BI and visualization stack, how to design dashboards that survive contact with a real decision-maker, and the curation discipline that keeps a dashboard trustworthy after launch.

## Why It Matters

Public-data projects fail more often at the "so what" stage than at the data-collection stage. A dataset can be complete, accurate, and well-documented and still produce a dashboard nobody uses, because the chart types don't match the question, the KPI count overwhelms the viewer, or the underlying numbers were never sanity-checked before publication. Since mobile BI usage is projected by Gartner-tracked research to exceed 60% of enterprise BI consumption in 2026, a dashboard also has to work as a glanceable mobile artifact, not just a desktop analyst tool, which changes layout and interaction decisions from the start rather than as an afterthought.

## Core Concepts

**Exploratory Data Analysis**(EDA) is the disciplined process of understanding a dataset's shape, distributions, outliers, and relationships before you build anything for an audience. It is not the same activity as building a dashboard: EDA is for you, dashboards are for someone else, and conflating the two produces dashboards cluttered with charts that were useful for debugging the data but meaningless to a viewer.

**Visualization principles** that hold regardless of tool: match chart type to the analytical question (trend to line, comparison to bar, part-to-whole to stacked bar or treemap rather than pie beyond three or four slices, correlation to scatter, geography to choropleth), preserve a consistent color encoding across a dashboard so the same category always reads the same color, and default to showing uncertainty (confidence bands, sample size) rather than a misleadingly precise single number, which matters especially with public statistical data that carries real margins of error.

**Dashboard curation** is the ongoing practice of pruning and validating what's on a dashboard after it ships: removing stale metrics, re-verifying formulas when source data schemas change, and treating a dashboard as a maintained product with an owner, not a one-time deliverable.

## Current Landscape (2025-2026)

The commercial BI field in 2026 is still anchored by Tableau, Microsoft Power BI, and Looker/Looker Studio, but the differentiation has shifted toward embedded AI. Power BI Copilot generates DAX formulas and answers natural-language questions directly against a semantic model; Tableau Pulse pushes personalized, AI-summarized metric digests to stakeholders instead of waiting for them to open a dashboard; and Looker's Gemini integration supports natural-language querying against its LookML semantic layer, which remains the strongest governance story of the three for teams that need one auditable definition of "revenue" or "active user" across an organization. Power BI continues to dominate on price-to-value within Microsoft-centric organizations; Looker Studio is free and remains the easiest on-ramp for lightweight public-data dashboards pulling from Google Sheets or BigQuery.

On the open-source side, Apache Superset (originally built at Airbnb, now an Apache top-level project) and Metabase have matured into genuinely production-viable options. Superset in particular suits teams that want a governed, SQL-native BI layer without per-seat licensing, which matters for public-sector and civic-tech projects operating on constrained budgets. For code-first, narrative-driven analysis and interactive public-facing visualizations, Observable (notebooks built around D3, now with Observable Framework for static-site data apps) and Plotly/Dash remain the standard for teams that need custom, publication-quality interactive charts rather than a drag-and-drop dashboard grid, which is the common choice for newsroom-style data journalism built on public datasets.

The design consensus for 2026 dashboards converges on three things regardless of tool: a hard cap of roughly five to nine metrics per screen to avoid overload, a clear visual hierarchy that puts the decision-relevant KPI in the top-left or primary-focus position, and explicit data-freshness timestamps shown on the dashboard itself so viewers know whether they are looking at real-time or batch-refreshed numbers, a practice that matters even more for public-data dashboards where source portals refresh on inconsistent schedules.

## Playbook

{{% steps %}}

### Step 1: Scope the decision, not the dataset
Before opening any tool, write down the specific decision or question the audience needs answered, such as whether a program should expand to three more districts. Every chart on the eventual dashboard should trace back to that decision.

### Step 2: Run EDA as a separate, throwaway phase
Use a notebook (Jupyter, Observable notebook, or Polars/pandas in a script) to profile distributions, check for outliers and missing segments, and test hypotheses. Tools like `ydata-profiling` or Great Expectations data docs (from the discovery stage) accelerate this. Nothing built here needs to survive into the final dashboard.
```python
import pandas as pd
df = pd.read_csv("public_dataset.csv")
df.describe(include="all")
df.isna().mean().sort_values(ascending=False)  # missingness by column
```

### Step 3: Choose the tool by audience and governance need, not habit
- Executive or organizational reporting with a single source of truth: Looker or Power BI with a semantic model.
- Fast, polished, exploratory dashboards for a small team: Tableau or Looker Studio.
- Budget-constrained, self-hosted, SQL-native: Apache Superset or Metabase.
- Custom, narrative, publication-grade public-facing visualization: Observable or Plotly/Dash.

### Step 4: Design the layout around a visual hierarchy
Place the single most decision-relevant metric top-left or as the largest element. Group related metrics. Cap the dashboard at five to nine top-level metrics; push detail into drill-downs rather than the first screen.

### Step 5: Encode consistently and show uncertainty
Fix a color-to-category mapping and reuse it across every chart on the dashboard. Where the underlying public data carries sampling error or is a projection or estimate, common in survey-based government statistics, show a confidence interval or a footnote. Never present an estimate with false precision.

### Step 6: Ship a freshness indicator and an owner
Display a "data as of" timestamp prominently, and assign a named owner responsible for re-validating formulas whenever the source schema changes. Treat the dashboard as a living product with a maintenance cadence, not a one-time export.

{{% /steps %}}

```mermaid
flowchart LR
    A[Public dataset] --> B[EDA notebook]
    B --> C{Decision defined?}
    C -->|No| A
    C -->|Yes| D[Chart type selection]
    D --> E[Dashboard build]
    E --> F[Freshness + ownership]
    F --> G[Stakeholder review]
    G -->|Prune stale metrics| E
```

## Common Pitfalls

- Building the dashboard during EDA. Exploratory charts optimized for your own debugging rarely communicate well to a decision-maker; redesign rather than repurpose.
- Pie charts and 3D charts on public-data dashboards with more than a handful of categories, which actively distort comparison and should be replaced with sorted bars.
- No confidence interval on survey-derived public statistics, which implies precision the underlying methodology does not support.
- Metric sprawl: dashboards that grow past fifteen or twenty metrics because nobody prunes them, while usage typically concentrates on three to five metrics regardless of how many exist.
- Stale data with no visible timestamp, which erodes trust silently until someone catches a wrong number in a meeting.
- Inconsistent color mapping across charts within the same dashboard, forcing the viewer to re-learn the legend on every panel.

## Tools & Frameworks

| Category | Tools | Best fit |
|---|---|---|
| Enterprise BI | Tableau, Power BI, Looker | Governed, org-wide reporting; Looker for semantic-layer consistency |
| Free / lightweight | Looker Studio | Fast on-ramp for Google-ecosystem public-data dashboards |
| Open-source BI | Apache Superset, Metabase | Self-hosted, SQL-native, no per-seat licensing |
| Code-first / narrative viz | Observable Framework, Plotly/Dash, D3.js | Custom, publication-grade interactive visualization |
| EDA / profiling | pandas, Polars, ydata-profiling, Jupyter | Throwaway exploratory analysis before dashboard design |

## References

- [Apache Superset documentation](https://superset.apache.org/docs/intro)
- [Metabase documentation](https://www.metabase.com/docs/latest/)
- [Observable Framework](https://observablehq.com/framework/)
- [Plotly / Dash documentation](https://dash.plotly.com/)
- [Tableau Public](https://public.tableau.com/)
- [Microsoft Power BI documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Looker documentation](https://cloud.google.com/looker/docs)
- [공공데이터포털 (data.go.kr)](https://www.data.go.kr/)
