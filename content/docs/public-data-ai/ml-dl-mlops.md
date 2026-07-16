---
title: "ML/DL Model Development & MLOps"
weight: 3
description: "The model development lifecycle and the MLOps practices that keep machine learning systems reliable, observable, and reproducible in production."
---

Training a model that scores well on a holdout set is the easy 20% of the job. The other 80% is the machinery around it: tracking which data and code produced which model, deploying it without downtime, watching it in production, and catching the moment it starts silently degrading. That machinery is MLOps, and in 2026 the tooling for it has consolidated around a fairly clear set of platforms and patterns. This guide walks through the ML/DL development lifecycle and the MLOps practices — experiment tracking, CI/CD, registries, monitoring, drift detection, and serving — that turn a notebook model into a production service.

## Why It Matters

Public-sector and public-data-driven ML projects carry a specific risk: the underlying data changes on a schedule you don't control. A model trained on last year's 공공데이터포털 census extract, real-time transit feed, or public health dataset can degrade the moment the source agency revises its schema, backfills a correction, or shifts a measurement methodology — and without monitoring, nobody notices until a stakeholder complains that the numbers "feel wrong." MLOps discipline is what converts that failure mode from a silent, months-long drift into an alert that fires the week it starts.

## Core Concepts

**The ML/DL lifecycle** runs from problem framing through data preparation, feature engineering, model training/tuning, evaluation, deployment, and monitoring — and critically, it loops: monitoring findings feed back into retraining, not just into a postmortem. Treating this as a one-way pipeline instead of a loop is the single most common structural mistake in early-stage ML teams.

**Experiment tracking** is the practice of logging every training run's parameters, metrics, code version, and data version so that any past result is reproducible and comparable. Without it, "which run produced our best model" becomes an unanswerable question within weeks.

**A model registry** is a versioned catalog of trained model artifacts with a defined promotion lifecycle (e.g., staging → production → archived), giving deployment a single source of truth instead of a folder of pickle files with ad hoc names.

**Drift** comes in two flavors that require different responses: data drift (the distribution of input features shifts) and concept drift (the relationship between inputs and the target shifts even if inputs look the same) — a public-data example is a housing-price model where feature distributions stay stable but the price-per-square-meter relationship shifts after a policy change, which is concept drift, not data drift, and needs different monitoring signals to catch.

## Current Landscape (2025-2026)

**MLflow** has become the de facto open, cloud-agnostic glue layer for teams that want to avoid vendor lock-in: it covers experiment tracking, a model registry, and deployment, and as of MLflow 3.0 it extends into LLM tracing and evaluation, reflecting how MLOps and LLMOps tooling are converging rather than staying separate disciplines. **Kubeflow** remains the choice for platform teams that want a Kubernetes-native stack for pipeline orchestration, distributed training, and model serving (via KServe) and are willing to own that infrastructure. **Weights & Biases**(W&B) is what teams graduate to once collaboration and visualization matter more than self-hosting cost — its hyperparameter sweep tooling and shareable experiment reports are frequently cited as the reason larger ML orgs pay for it over free alternatives. **BentoML** focuses narrowly and effectively on the last mile: packaging a trained model into a production-grade serving API with minimal boilerplate, which pairs well with MLflow for tracking plus BentoML for serving in small-to-mid-size teams. **Amazon SageMaker** continues to offer the most mature managed infrastructure on AWS, and in 2026 increasingly functions as an execution layer underneath Bedrock's agent orchestration — relevant for teams whose public-data ML models feed into a broader generative AI product.

On monitoring, the field has split into two credible open-source starting points and several specialized commercial platforms. **Evidently AI** paired with **Prometheus/Grafana** is a common, fully free, production-grade stack for teams starting out: Evidently computes drift and performance metrics, Prometheus stores them, Grafana dashboards and alerts on them. Commercial platforms differentiate on what they add: **Arize AI** treats model monitoring like APM for services, ingesting predictions, ground truth, SHAP explainability values, and business metadata for slice-based analysis; **Fiddler AI** pairs every drift alert with an explainability trace showing which features drove the shift; **WhyLabs** targets massive-scale, privacy-conscious deployments via statistical profiling rather than raw data retention; and **NannyML** specializes in estimating performance when ground-truth labels are delayed or unavailable — a common situation for public-data models where outcome labels (e.g., actual program uptake) lag predictions by months.

## Playbook

{{% steps %}}

### Step 1: Frame the problem and freeze an evaluation metric before training
Define the business or policy decision the model informs, choose a metric that reflects that decision (not just accuracy), and write down the minimum acceptable performance before any training run — this prevents metric-shopping after the fact.

### Step 2: Version data, code, and environment together
Use DVC or a data-versioned lakehouse layer (e.g., Delta Lake) alongside git so every experiment is reproducible from a commit hash plus a data version, not just a commit hash.

### Step 3: Track every experiment automatically
```python
import mlflow

with mlflow.start_run():
    mlflow.log_params({"model": "xgboost", "max_depth": 6})
    mlflow.log_metric("val_auc", auc_score)
    mlflow.sklearn.log_model(model, "model")
```
Never rely on manually recorded spreadsheets of run results — they drift out of sync with reality within a week.

### Step 4: Promote through a registry, not a file copy
Register the winning model in MLflow Model Registry (or SageMaker Model Registry / W&B Artifacts) and move it through defined stages with an explicit approval step before production, so "what's live right now" is always a single query away.

### Step 5: Automate deployment through CI/CD
Gate promotion on automated tests: schema validation of inputs, a held-out regression test against the previous production model's outputs, and a latency/load test. Treat a model deployment pipeline with the same rigor as an application deployment pipeline — no manual scp of a pickle file to a server.

### Step 6: Serve with a pattern that matches latency needs
Use BentoML, KServe, or a managed endpoint (SageMaker, Vertex AI) for low-latency real-time inference; use batch scoring jobs orchestrated by Airflow/Dagster for large offline scoring runs against, for example, a full national dataset refresh.

### Step 7: Monitor drift and performance continuously, and close the loop
Stand up Evidently + Prometheus/Grafana (or a commercial equivalent) from day one of production, alert on both data drift and performance decay, and route alerts into a defined retraining trigger — not just a dashboard nobody watches.

{{% /steps %}}

```mermaid
flowchart TD
    A[Problem framing] --> B[Data & feature prep]
    B --> C[Training + experiment tracking]
    C --> D[Model registry]
    D --> E[CI/CD deployment gate]
    E --> F[Serving: real-time or batch]
    F --> G[Monitoring: drift + performance]
    G -->|Degradation detected| B
```

{{< callout type="info" >}}
For models built on Korean public data, budget monitoring rules specifically for schema and methodology changes announced by the publishing agency (통계청 revisions, 공공데이터포털 dataset version notes) — these are a more common cause of drift for public-sector models than organic real-world distribution shift.
{{< /callout >}}

## Common Pitfalls

- Treating the lifecycle as linear and skipping the monitoring-to-retraining feedback loop entirely.
- No experiment tracking, leading to an unreproducible "best model" that nobody can regenerate after the original author leaves.
- Deploying directly from a notebook rather than through a registry and CI/CD gate, which makes rollback impossible when a bad model ships.
- Monitoring only data drift and ignoring concept drift, missing the cases where inputs look normal but the input-output relationship has shifted.
- Assuming a managed platform (SageMaker, Vertex AI) removes the need for a monitoring strategy — it provides the infrastructure, not the alerting logic or thresholds.
- Retraining on a fixed calendar schedule instead of on drift/performance triggers, which either wastes compute or reacts too slowly to real degradation.

## Tools & Frameworks

| Category | Tools | Notes |
|---|---|---|
| Experiment tracking | MLflow, Weights & Biases | MLflow for open/self-hosted; W&B for collaboration-heavy teams |
| Orchestration platforms | Kubeflow, SageMaker, Vertex AI | Kubeflow for K8s-native control; managed platforms for less ops overhead |
| Model serving | BentoML, KServe, SageMaker endpoints | BentoML for lightweight packaging; KServe for K8s-native scale |
| Monitoring / observability | Evidently AI, Prometheus + Grafana, Arize AI, Fiddler AI, WhyLabs, NannyML | Evidently + Prometheus/Grafana is the common free starting stack |
| Data/pipeline versioning | DVC, Delta Lake | Pair with git for full reproducibility |

## References

- [MLflow documentation](https://mlflow.org/docs/latest/index.html)
- [Kubeflow documentation](https://www.kubeflow.org/docs/)
- [BentoML documentation](https://docs.bentoml.com/)
- [Amazon SageMaker documentation](https://docs.aws.amazon.com/sagemaker/)
- [Evidently AI documentation](https://docs.evidentlyai.com/)
- [Weights & Biases documentation](https://docs.wandb.ai/)
- [DVC (Data Version Control)](https://dvc.org/doc)
