# Nguyen Hong Nhat Long

[![ci](https://github.com/nhatlong220804/fraud-detection-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/nhatlong220804/fraud-detection-platform/actions/workflows/ci.yml)

**AI / Data Engineer** — Ho Chi Minh City.

I build systems that are measured, deployed and honest about what they cannot do.
Three projects, each with a report that anyone can rerun.

---

## 1. Fraud detection and risk scoring

[`fraud-detection-platform`](https://github.com/nhatlong220804/fraud-detection-platform) ·
[design doc](https://github.com/nhatlong220804/fraud-detection-platform/blob/main/docs/design/001-scoring-service.md) ·
[model card](https://github.com/nhatlong220804/fraud-detection-platform/blob/main/docs/model_card.md)

590,540 card transactions over 183 days, 3.5% fraud. XGBoost, time-based split, an API
that returns a decision and the fields that drove it.

| Measured | Value |
|---|---|
| PR-AUC | 0.5109, 95% CI [0.4956, 0.5306] |
| Recall at 1% false positives | 0.4346 |
| Throughput / latency | 607 req/s, p95 118 ms |
| Drift | 9 of 394 features above PSI 0.25 |
| Block rate shipped | 2.4% blocked, 2.3% reviewed (cost curve wanted 13.3%) |
| Tests | 77 |

Two things this project taught me, both measured rather than assumed:

- A random split inflates recall@1%FPR by 12.9 points on the small dataset I started
  with, while PR-AUC moves 1.6. If I had only reported PR-AUC, the split mistake would
  have been invisible.
- Letting the model see raw card ids adds 3.6 PR-AUC points under a random split and
  nothing under a time split. That is memorisation of the card, so entity ids are out of
  the feature set.

Known gaps: p95 misses the 100 ms target. The cost-optimal threshold blocks 13.3% of
traffic, which is not deployable, so the shipped policy fixes a 2% block capacity instead and
pays for it with recall: 43.0% against 71.7% at the cost threshold. That trade-off is the
point, not a footnote.

Under a dead Redis, 200 of 200 requests returned 200 with `degraded: true`. Before the fix,
none were flagged, which is the quiet version of the same outage.

## 2. Policy assistant with citations

[`rag-banking-assistant`](https://github.com/nhatlong220804/rag-banking-assistant) ·
[retrieval report](https://github.com/nhatlong220804/rag-banking-assistant/blob/main/reports/m1-retrieval.md) ·
[answer report](https://github.com/nhatlong220804/rag-banking-assistant/blob/main/reports/m2-answer.md)

61 policy PDFs (synthetic, generated because real bank policies cannot be
redistributed), 330 chunks, 130 evaluation questions. BM25 plus dense retrieval, routed by
question type, extractive answers with page-level citations and a refusal path.

| Measured | Value |
|---|---|
| Recall@5, questions naming a document | 0.566 |
| Recall@5, questions that do not | 0.910 |
| Citation precision (top-1) | 0.525 |
| Refusal on out-of-scope questions | 70% |

The finding I did not expect: dense retrieval scores **zero** when the question contains
a document id, because an id is not a paraphrase. Fusing both indexes unconditionally cost
36 points of recall there. Routing identifier questions to BM25 and the rest to hybrid is
the only configuration that is not worse than its best component on either half.

Known gaps: the answerer is extractive, so it cannot hallucinate — which means these
numbers are a floor, not a substitute for judge-based evaluation.

## 3. Release platform for the fraud model

[`mlops-fraud-platform`](https://github.com/nhatlong220804/mlops-fraud-platform) ·
[ADR](https://github.com/nhatlong220804/mlops-fraud-platform/blob/main/docs/adr/001-registry-gate.md) ·
[SLO](https://github.com/nhatlong220804/mlops-fraud-platform/blob/main/docs/slo.md)

A SQLite registry with staging and production stages, an append-only event log, rollback,
and a gate that refuses a retrained model when either PR-AUC or recall at 1% FPR drops more
than 0.01. Promotion can require a named approver, and a weekly job runs the whole decision
path as a dry run inside a protected environment.

The platform does not own the training code. It runs the model repo's training entrypoint
and reads the artefact, so there is one implementation and its interface is a file, not a
function call.

| Measured | Value |
|---|---|
| Retrain runs | promoted on first release, then delta 0.0000 |
| Gate | rejects on a 0.01 metric regression; missing metrics reject too |
| Approval | without an approver the run stops at `awaiting-approval` |
| Tests | 28 |

Known gaps: the scheduled job runs a dry run because a fresh runner has neither data nor
the model repo, and the canary rules are tested but not wired to live traffic.

---

## How I work

Each repo is built spec-first: a design doc and ADRs land before the code, and every report
can be reproduced by running a script. Commits are small and pushed while working, not
dumped at the end.

- [Execution playbook](https://github.com/nhatlong220804/ai-portfolio/blob/main/EXECUTION_PLAYBOOK.md) — per-milestone loop, commit and push rules.
- [Spec track](https://github.com/nhatlong220804/ai-portfolio/blob/main/SPEC_TRACK.md) — what makes a design doc a design doc.
- [JD calibration](https://github.com/nhatlong220804/ai-portfolio/blob/main/JD_CALIBRATION.md) — why every deliverable maps to a job requirement.

## Stack

Python, pandas, scikit-learn, XGBoost, FastAPI, Docker, GitHub Actions, SQLite,
BM25, fastembed, PyMuPDF.

## What I would do next

- P2: an LLM adapter behind the current answerer interface, so hallucination can be measured.
- P3: wire the canary rules to real traffic and add a manual approval gate.
- P1: Redis for the velocity store, which is currently per-process.
