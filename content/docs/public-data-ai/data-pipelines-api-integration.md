---
title: "Data Pipelines & API Integration"
weight: 6
description: "Batch and streaming pipeline architecture, API design patterns for public data sources, and the orchestration practices that keep both reliable."
---

Every other guide in this track assumes data arrives reliably, on schedule, in the shape you expect. That assumption is earned, not given — it's the output of a pipeline and API integration layer that most public-data teams underinvest in relative to the model or dashboard work it feeds. This guide covers batch and streaming pipeline architecture, patterns for integrating public data APIs (which have real quirks: rate limits, inconsistent auth, schema drift), and the orchestration practices that keep the whole thing running unattended.

## Why It Matters

Public data APIs are not built to the same reliability standards as commercial SaaS APIs. Korea's 공공데이터포털 Open APIs enforce daily traffic caps (roughly 1,000 calls/day on a development key, up to 100,000/day on an operational key) that a naive integration will blow through silently; government endpoints undergo unannounced maintenance windows; and schemas change between annual or quarterly data releases without a formal deprecation process. A pipeline that isn't explicitly engineered for these failure modes doesn't fail loudly — it fails by silently ingesting stale or malformed data, which is far more damaging than an outage because nobody notices until the downstream dashboard or model is already wrong.

## Core Concepts

**Batch pipelines** process data on a schedule (hourly, daily) in complete chunks and are the right default for most public-data integration, since most government sources publish on daily-or-slower cadences anyway — reaching for streaming when the source only updates once a day adds real operational complexity for no benefit.

**Streaming pipelines** process events as they arrive, continuously, and are justified when the source is genuinely real-time (e.g., a city's live transit or air-quality feed) and the use case needs sub-minute freshness — most public-data use cases don't, so streaming should be a deliberate choice, not a default.

**Orchestration** is the layer that schedules pipeline runs, manages dependencies between tasks (don't run the transform step until the extract step succeeds), retries failures, and alerts humans when retries are exhausted — without it, a "pipeline" is really just a cron job with no visibility into whether it worked.

**API integration patterns** for public data specifically need to handle: rate limiting (respecting and backing off from published quotas), authentication variance (many Korean government APIs use a service-key-in-query-string pattern rather than OAuth), pagination, and schema-drift detection (validating the response shape hasn't silently changed before writing it downstream).

## Current Landscape (2025-2026)

**Apache Airflow** remains the most widely deployed orchestrator by installed base and community size, authoring workflows as Python-defined DAGs (directed acyclic graphs) with mature scheduling, retry, and alerting semantics — it's still the safe default for teams that want the largest ecosystem of existing operators and integrations, including ones built specifically for common government and cloud data sources. **Dagster** has become the fastest-growing choice for greenfield projects, particularly ones with heavy **dbt** usage, because of its asset-centric model: instead of thinking in terms of "tasks that ran," Dagster thinks in terms of "data assets that exist," which gives native lineage and freshness tracking that maps naturally onto a public-data catalog (this dataset, refreshed from this source, feeding this dashboard). **Prefect** remains a strong choice for smaller teams or solo data engineers who want Python-native orchestration with less operational overhead than Airflow. **dbt** itself has become the near-universal standard for the transformation layer regardless of which orchestrator sits above it — SQL-based, version-controlled, testable transformations that turn raw ingested public data into analysis-ready tables, with dbt's built-in testing framework overlapping usefully with the data-quality practices covered in the discovery guide.

For streaming, **Apache Kafka** remains the standard pub/sub and event-transport backbone when a public-data integration genuinely needs real-time characteristics (live transit positions, sensor telemetry, real-time alerts) — commonly paired with an orchestrator that reacts to Kafka events to trigger downstream batch enrichment, rather than replacing the orchestrator entirely. The practical 2026 pattern most teams land on is a hybrid: Kafka (or a managed equivalent like Amazon Kinesis or Confluent Cloud) for the narrow slice of genuinely real-time sources, Airflow or Dagster for everything else, and dbt as the shared transformation layer underneath both.

On the API integration side specifically, Korea's 공공데이터포털 has been standardizing around auto-generated Open APIs (JSON/XML REST) for Level 3+ open-format datasets through its 공공데이터활용지원센터, which reduces (but doesn't eliminate) the historical pain of scraping HTML or parsing inconsistent Excel exports — integration code should still validate response schemas defensively, since auto-generated wrappers around legacy government systems inherit those systems' inconsistencies.

## Playbook

{{% steps %}}

### Step 1: Classify each source as batch or streaming, honestly
Default to batch. Only justify streaming for sources that are both genuinely real-time at the origin and required to be fresh within minutes for the use case to work.

### Step 2: Design the API integration defensively
```python
import requests
import time

def fetch_with_backoff(url, params, max_retries=5):
    for attempt in range(max_retries):
        resp = requests.get(url, params=params, timeout=10)
        if resp.status_code == 429:  # rate limited
            time.sleep(2 ** attempt)
            continue
        resp.raise_for_status()
        return resp.json()
    raise RuntimeError(f"Failed after {max_retries} retries: {url}")
```
Respect published rate limits proactively (don't wait to get throttled), and validate the response schema against an expected contract before writing downstream — treat an unexpected field or missing key as a hard failure, not a warning to ignore.

### Step 3: Model transformations as versioned, tested SQL
Use dbt for the transformation layer regardless of orchestrator choice. Write tests (not_null, unique, accepted_values, relationships) on every model that feeds a dashboard or ML pipeline — this is where the data-quality dimensions from the discovery stage get enforced continuously, not just at ingestion.

### Step 4: Orchestrate with explicit dependencies and retries
Define the DAG (Airflow) or asset graph (Dagster) so that a failed extract blocks the transform step rather than letting it run on partial/stale data. Configure retries with exponential backoff and a hard alert after retries are exhausted — silent failure is the primary risk to design against.

### Step 5: Add schema-drift detection as a first-class pipeline step
Before writing new data into a production table, diff the incoming schema against the last known-good schema and fail the run (with an alert) on unexpected changes, rather than letting a renamed or dropped column silently corrupt downstream tables.

### Step 6: Separate real-time from batch explicitly in the architecture
If a Kafka stream exists for one source, don't force every other batch source through it. Let the streaming layer handle genuinely real-time feeds and let the orchestrator handle everything else, joining the two only where a use case actually needs both.

### Step 7: Instrument for observability, not just success/failure
Track row counts, null rates, and freshness lag per run, not just whether the job exited with status zero — a "successful" run that silently ingested zero new rows is a common and dangerous failure mode with government API integrations.

{{% /steps %}}

```mermaid
flowchart TD
    A[공공데이터포털 / data.gov / streaming feed] --> B{Batch or streaming?}
    B -->|Batch| C[Extract with backoff + schema check]
    B -->|Streaming| D[Kafka topic]
    C --> E[dbt transform + tests]
    D --> E
    E --> F[Warehouse / lakehouse]
    F --> G[Dashboards, ML, RAG index]
    C -.retry/alert on failure.-> H[Orchestrator: Airflow / Dagster]
    E -.schedule/lineage.-> H
```

## Common Pitfalls

- Defaulting to streaming architecture (Kafka) for sources that only update daily, adding operational complexity with no real freshness benefit.
- Not respecting published API rate limits proactively, getting throttled or IP-blocked by a government portal mid-pipeline.
- Treating a successful HTTP 200 response as proof the data is correct, without validating the response schema or row count.
- Running transformations as untested, unversioned ad hoc scripts instead of dbt models with explicit tests.
- No schema-drift detection, letting an upstream agency's silent column rename or type change corrupt a production table.
- Orchestration with no dependency graph, letting a downstream step run against incomplete upstream data after a partial failure.
- Alerting on job failure but not on job "success with zero rows" or "success with abnormal row count," which is often the more dangerous failure mode.

## Tools & Frameworks

| Category | Tools | Notes |
|---|---|---|
| Batch orchestration | Apache Airflow, Dagster, Prefect | Airflow for ecosystem maturity; Dagster for asset lineage and dbt-heavy stacks |
| Transformation | dbt | De facto standard SQL transformation layer, orchestrator-agnostic |
| Streaming | Apache Kafka, Amazon Kinesis, Confluent Cloud | Reserve for genuinely real-time public-data sources |
| API integration | requests/httpx (Python), Airbyte, Fivetran | Airbyte/Fivetran for managed connector maintenance at scale |
| Schema/contract validation | Great Expectations, dbt tests, Pydantic | Enforce contracts at both ingestion and transformation layers |

## References

- [Apache Airflow documentation](https://airflow.apache.org/docs/)
- [Dagster documentation](https://docs.dagster.io/)
- [dbt documentation](https://docs.getdbt.com/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [공공데이터포털 Open API 활용가이드](https://www.data.go.kr/ugs/selectPublicDataUseGuideView.do)
- [data.gov](https://www.data.gov/)
- [Airbyte documentation](https://docs.airbyte.com/)
