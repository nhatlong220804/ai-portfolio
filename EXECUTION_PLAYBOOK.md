# Execution Playbook

Cách chạy 3 project trong `projects/`. Plan nói **làm gì**; file này nói **nhịp nào**,
**push khi nào**, và **skill nào bật ở bước nào**.

Không có lịch. Có mốc, có điều kiện qua, và có lịch sử commit đọc được.

---

## 1. Vòng lặp mỗi phiên làm việc

```
Mở phiên   -> chọn đúng 1 mốc đang làm, đọc điều kiện qua của nó
Làm        -> TDD: test đỏ trước, code sau
Giữa phiên -> nếu bí: systematic-debugging, không đoán
Kết phiên  -> chạy test + review + push
```

Một phiên nên kết thúc bằng **một lần push**. Không mang việc qua nhiều ngày rồi đẩy một cục.

---

## 2. Skill nào dùng khi nào

| Tình huống | Skill | Kết quả bắt buộc |
|---|---|---|
| Bắt đầu mốc mới | `brainstorming` | chốt điều kiện qua, non-goals |
| Có spec, chia việc | `writing-plans` | task 1–2h trong `docs/superpowers/plans/` |
| Viết code | `test-driven-development` | test đỏ trước |
| Metric tụt / lỗi lạ | `systematic-debugging` | root cause + bằng chứng |
| Trước merge | `requesting-code-review` | review thật, không tự khen |
| Trước khi nói xong | `verification-before-completion` | log test + demo |
| Merge/tag | `finishing-a-development-branch` | merge sạch, tag |
| Nhiều task độc lập | `subagent-driven-development` | task song song |

---

## 3. Commit: một việc, một commit

Đơn vị commit là **một thay đổi giải thích được trong một câu**, không phải "hết buổi".

| Nên | Không nên |
|---|---|
| `fix threshold grid, it stopped at 0.95` | `feat: comprehensive ML pipeline implementation` |
| `add entity leak experiment` | `update files` |
| `test: recall at fpr keeps all roc points` | `final`, `done`, `fix bug` |
| 1 commit đổi 1–3 file liên quan | 1 commit đổi 40 file |

Quy tắc:

- Commit message viết như ghi chú cho chính mình 6 tháng sau. Chữ thường sau tiền tố.
- Không emoji. Không "comprehensive", "robust", "production-ready" nếu chưa deploy.
- Nếu một commit cần chữ "and" trong message → tách làm hai.
- Commit lúc làm, không gom lại cuối. Lịch sử là bằng chứng bạn hiểu từng bước.

## 4. Push: ít nhất mỗi phiên, mỗi mốc một nhánh

Đây là chỗ dễ bị đọc là "vibe code": cả project nằm trong một lần push cuối.

| Việc | Cách làm |
|---|---|
| Bắt đầu mốc | nhánh `m1-data-split`, `m2-model` (theo tên mốc) |
| Trong mốc | push mỗi phiên, kể cả khi chưa xong (nhánh riêng, không ảnh hưởng `main`) |
| Xong mốc | mở PR, mô tả ngắn, merge |
| `main` | luôn chạy được; không push code đỏ lên `main` |

PR body 4 dòng, đủ để người khác hiểu:

```markdown
Đo được: PR-AUC 0.5148 [0.4956, 0.5306], recall@1%FPR 0.4252
Đổi gì: thêm XGBoost, bỏ entity id khỏi feature, thêm ADR 002
Hỏng gì: logistic full-feature recall@1%FPR = 0
Tiếp: calibration ở mốc sau
```

Nếu lỡ dồn một cục: **không rewrite lịch sử đã push**. Ghi trong PR là đã gom, và từ mốc sau
chia nhỏ. Sửa lịch sử để trông đẹp hơn là tự bịa bằng chứng.

---

## 5. Review trước push (60 giây)

- [ ] `pytest` xanh, `ruff` sạch, CI xanh.
- [ ] `python scripts/human_check.py` — đọc cảnh báo, sửa cái thật.
- [ ] Đọc to đoạn mở đầu README. Nghe như giới thiệu sản phẩm → viết lại.
- [ ] Mỗi con số trong README có file trong `reports/` sinh ra nó.
- [ ] Có ít nhất một câu thừa nhận giới hạn.
- [ ] Commit message không có emoji, không có từ rỗng.

Bộ luật đầy đủ: `01-fraud-detection/PLAN.md` §13.

---

## 6. Definition của "mốc xong"

Mỗi mốc phải trả lời được 4 câu, ghi vào `reports/m<N>-report.md`:

1. **Đo được gì?** metric + số + cách đo.
2. **Cái gì tệ hơn kỳ vọng?** và vì sao.
3. **Quyết định gì?** đổi cách làm gì, ADR nào.
4. **Mốc sau làm gì?** 3 gạch.

Không có 4 câu này thì mốc chưa xong, dù code chạy.

---

## 7. Thứ tự mốc

| Mốc | Repo | Trọng tâm | Artifact bắt buộc |
|---|---|---|---|
| M0 | tất cả | setup, CI xanh, repo public | 4 repo + CI xanh |
| P1-M1 | P1 | data, leakage, baseline, metric harness | `reports/metrics.md`, `docs/leakage_audit.md` |
| P1-M2 | P1 | feature, imbalance, model | `reports/m2-model-comparison.md`, ADR 002 |
| P1-M3 | P1 | calibration, cost, SHAP | `reports/calibration.md` |
| P1-M4 | P1 | realtime, load, chaos, drift | `reports/load_test.md`, `reports/chaos.md` |
| P1-M5 | P1 | API, Docker, docs, release | tag `v0.1.0`, demo GIF |
| P2-M1 | P2 | ingest, chunking, embedding | `reports/chunking_ablation.md` |
| P2-M2 | P2 | hybrid, rerank, rewrite | `reports/retrieval_ablation.md` |
| P2-M3 | P2 | citation, refusal, judge | `reports/answer_eval.md` |
| P2-M4 | P2 | agent, guardrails, load | tag `v0.1.0`, trace + cost |
| P3-M1 | P3 | CI/CD, registry, IaC | image + registry + `terraform plan` |
| P3-M2 | P3 | canary, drift, retrain gate | `reports/canary.md` |
| P3-M3 | P3 | chaos, security, cost | `reports/chaos.md`, runbook |
| P0-M1 | P0 | viết, đo, ảnh, video | README + 3 project page |
| P0-M2 | P0 | CV, apply | 2 CV PDF, 5 application |

---

## 8. Guardrail chống over-engineering

- Mỗi tính năng phải trả lời: **metric nào chứng minh nó có ích?** Không có → cắt.
- L4 (research) chỉ làm **1 cái**, sau khi L1–L3 xong.
- Trễ 2 ngày: cắt L4 trước, không cắt test/docs.
- Không thêm công nghệ mới nếu plan không ghi. Mỗi công nghệ mới = 1 ngày học + 1 ngày sửa lỗi.

---

## 9. Spec track theo mốc

| Mốc | Tài liệu phải xong |
|---|---|
| P1-M1 | `01/docs/design/001-scoring-service.md` + ADR time split |
| P1-M2 | ADR imbalance (có bảng ablation) |
| P1-M3 | ADR calibration + threshold (có cost curve) |
| P1-M4 | `docs/runbook.md` |
| P1-M5 | Spec vs reality + model card + data card |
| P2-M1 | `02/docs/design/001-ingestion-retrieval.md` + ADR chunking |
| P2-M2 | ADR hybrid + rerank |
| P2-M3 | ADR refusal policy + eval rubric |
| P2-M4 | Spec vs reality + prompt versioning |
| P3-M1 | `03/docs/design/001-release-pipeline.md` + ADR registry |
| P3-M2 | ADR canary vs shadow + ADR retrain trigger |
| P3-M3 | Spec vs reality + SLO + postmortem |
| P0-M1 | README mỗi repo có dòng "Design / ADRs / Results" |

Quy tắc: doc viết **trước** code của mốc đó, cập nhật sau khi đo.

---

## 10. Calibration theo JD

Project phải **vượt JD target một bậc**, mỗi deliverable map tới một yêu cầu thật.

- Không map được yêu cầu nào trong 5 JD đã mở → cắt.
- Scale tối thiểu: xem `JD_CALIBRATION.md`.
- Bullet CV chỉ giữ nếu chỉ ra được file + con số trong `reports/`.
