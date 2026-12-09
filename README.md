# Nguyen Hong Nhat Long

[![link-check](https://github.com/nhatlong220804/ai-portfolio/actions/workflows/link-check.yml/badge.svg)](https://github.com/nhatlong220804/ai-portfolio/actions/workflows/link-check.yml)

**AI / Data Engineer** — production ML, retrieval systems, data pipelines.

Ho Chi Minh City, Vietnam · [Email] · [LinkedIn] · [CV](./cv/)

I build systems that are measured, monitored and deployable — not notebooks.

---

## Projects

### 1. Fraud Detection & Risk Scoring — [`fraud-detection-platform`](https://github.com/nhatlong220804/fraud-detection-platform)

XGBoost + calibration + cost-based decision threshold on 590k transactions with a
time-based split.

`PR-AUC —` · `recall@1%FPR —` · `p95 — ms` · `— RPS`
`Python` `XGBoost` `FastAPI` `Redis` `MLflow` `Docker`

### 2. Production RAG + Agent — [`rag-banking-assistant`](https://github.com/nhatlong220804/rag-banking-assistant)

Hybrid retrieval with page-level citations, calibrated refusal, and an agent with
read-only SQL + document tools over 200+ policy PDFs.

`recall@5 —` · `citation precision —` · `judge kappa —` · `$— / query`
`Python` `Qdrant` `BM25` `FastAPI` `LLM`

### 3. MLOps Platform — [`mlops-fraud-platform`](https://github.com/nhatlong220804/mlops-fraud-platform)

Canary deploys, automated rollback, drift monitoring and a retraining gate for the
fraud model.

`lead time — min` · `rollback MTTR — min` · `$— / 1k predictions`
`GitHub Actions` `MLflow` `Prometheus` `Terraform` `Azure`

> Metrics are intentionally blank until measured. Each repo links to the measured
> report (`reports/`) — no invented numbers.

---

## Results

| Project | Problem | Primary metric | Result | What it taught me |
|---|---|---|---|---|
| P1 | Imbalanced fraud scoring | PR-AUC, recall@1%FPR | — | Leakage and cost thresholds matter more than model choice |
| P2 | Answers users can verify | recall@5, citation precision | — | Retrieval failures cannot be prompted away |
| P3 | Safe model lifecycle | MTTR, lead time | — | A gate and a rollback are worth more than a better model |

---

## What I'd do next

- **P1** — add graph features to catch fraud rings, and measure the lift against the tabular baseline.
- **P2** — fine-tune a Vietnamese reranker and report the delta against the off-the-shelf cross-encoder.
- **P3** — statistical comparison of canary vs shadow detection latency across simulated incidents.

---

## Stack

- **Data** — Python, SQL, pandas, PySpark, PostgreSQL, Delta Lake
- **ML** — scikit-learn, XGBoost, calibration, SHAP, evaluation design
- **LLM** — RAG, hybrid retrieval, embeddings, citation validation, MCP
- **Platform** — Docker, GitHub Actions, MLflow, Prometheus, Grafana, Terraform, Azure

---

## Writing (planned, not yet published)

- Leakage in fraud detection: why random splits lie — from P1 M1
- RAG evaluation notes: prompt cannot fix retrieval — from P2
- Canary vs shadow deploys — from P3

---

## How I work

See [`EXECUTION_PLAYBOOK.md`](./EXECUTION_PLAYBOOK.md): the per-milestone loop, which
Superpowers skill fires at which step, and the definition of a finished milestone.

Every project here is written **spec-first**: design docs and ADRs land before the
code and get a *Spec vs reality* section after measurement. See
[`SPEC_TRACK.md`](./SPEC_TRACK.md).

## Layout

```
assets/     # architecture diagrams, demo GIFs
projects/   # one deep page per project
writing/    # short technical notes
cv/         # exported CV PDFs
```
