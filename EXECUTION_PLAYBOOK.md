# Execution Playbook — dùng Superpowers cho 3 project

File này là "cách chạy" cho 3 plan trong `projects/`. Plan nói **làm gì**; file này nói **làm theo nhịp nào** và **skill nào bật ở bước nào**.

---

## 1. Vòng lặp chuẩn (mỗi tuần)

```
Thứ 2  brainstorming   -> chốt tuần này đo cái gì, định nghĩa "xong"
Thứ 2  writing-plans   -> tách thành task 1-2h, ghi docs/superpowers/plans/
Thứ 3-4 test-driven-development -> viết test trước cho từng task
Thứ 4  systematic-debugging     -> khi metric/lỗi không như kỳ vọng
Thứ 5  requesting-code-review   -> review PR của chính mình (hoặc subagent)
Thứ 5  verification-before-completion -> chạy test + demo trước khi báo xong
Thứ 6  finishing-a-development-branch -> merge, tag, ghi report tuần
```

Nguyên tắc: **không merge khi chưa có số đo**. Không có report = tuần đó chưa xong.

---

## 2. Skill nào dùng khi nào

| Tình huống | Skill | Kết quả bắt buộc |
|---|---|---|
| Bắt đầu project/tuần mới | `brainstorming` | problem, metric, non-goals, rủi ro |
| Có spec, cần chia việc | `writing-plans` | file plan task 1–2h trong `docs/superpowers/plans/` |
| Viết code mới | `test-driven-development` | test fail trước, code sau |
| Metric tụt / lỗi lạ | `systematic-debugging` | root cause + bằng chứng, không đoán |
| Trước merge | `requesting-code-review` | review checklist, không tự khen |
| Trước khi nói "xong" | `verification-before-completion` | log test + demo thật |
| Merge/tag/release | `finishing-a-development-branch` | merge sạch, tag, release notes |
| Nhiều task độc lập | `subagent-driven-development` | task song song, review từng cái |
| Cần nhánh riêng | `using-git-worktrees` | worktree tách biệt |

---

## 3. Nhịp commit

- 1 task = 1 commit (hoặc 1 PR nhỏ).
- Message: `feat:`, `fix:`, `test:`, `docs:`, `chore:`, `exp:` (experiment).
- Mỗi tuần có ít nhất: 1 commit code, 1 commit test, 1 commit report.
- Không commit dataset/model; dùng script + GitHub Releases.

---

## 4. Definition of "tuần xong"

Mỗi tuần phải trả lời được 4 câu, ghi vào `reports/week-XX.md`:

1. **Đo được gì?** (metric + số + cách đo)
2. **Cái gì tệ hơn kỳ vọng?** (và vì sao)
3. **Quyết định gì?** (đổi cách làm gì, ghi ADR nếu lớn)
4. **Tuần sau làm gì?** (3 gạch đầu dòng)

Không có 4 câu này = tuần sau sẽ lặp lại tuần này.

---

## 5. Thứ tự thực thi 14 tuần

| Tuần | Repo | Trọng tâm | Artifact bắt buộc |
|---|---|---|---|
| 0 | tất cả | setup, CI xanh, repo public | 4 repo + CI xanh |
| 1 | P1 | data, leakage, baseline, metric harness | `reports/metrics.md`, `docs/leakage_audit.md` |
| 2 | P1 | feature, imbalance, model | `reports/ablation_imbalance.md` |
| 3 | P1 | calibration, cost threshold, SHAP | `reports/calibration.md` |
| 4 | P1 | realtime, load, chaos, drift | `reports/load_test.md`, `reports/chaos.md` |
| 5 | P1 | API, Docker, docs, release | tag `v0.1.0`, demo GIF |
| 6 | P2 | ingest, chunking, embedding | `reports/chunking_ablation.md` |
| 7 | P2 | hybrid, rerank, rewrite | `reports/retrieval_ablation.md` |
| 8 | P2 | citation, refusal, judge | `reports/answer_eval.md` |
| 9 | P2 | agent, guardrails, load | tag `v0.1.0`, trace + cost |
| 10 | P3 | CI/CD, registry, IaC | image + registry + `terraform plan` |
| 11 | P3 | canary, drift, retrain gate | `reports/canary.md` |
| 12 | P3 | chaos, security, cost | `reports/chaos.md`, runbook |
| 13 | P0 | viết, đo, ảnh, video | README + 3 project page |
| 14 | P0 | CV, apply | 2 CV PDF, 5 application |

---

## 6. Guardrail chống over-engineering

- Mỗi tính năng phải trả lời: **metric nào chứng minh nó có ích?** Không có → cắt.
- L4 (research) chỉ làm **1 cái**, sau khi L1–L3 xong.
- Nếu trễ 2 ngày: cắt L4 trước, không cắt test/docs.
- Không thêm công nghệ mới nếu plan không ghi. Mỗi công nghệ mới = 1 ngày học + 1 ngày sửa lỗi.

---

## 7. Cách dùng file plan trong repo

Mỗi repo có `PLAN.md`. Khi bắt đầu tuần:

```text
1. Đọc mục tuần tương ứng trong PLAN.md
2. brainstorming: chốt acceptance của tuần
3. writing-plans: tạo docs/superpowers/plans/YYYY-MM-DD-week-XX.md
4. Làm theo TDD, commit từng task
5. Cuối tuần: verification-before-completion + reports/week-XX.md
```
