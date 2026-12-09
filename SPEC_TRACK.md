# Spec Track — biến kỹ năng viết spec thành lợi thế kỹ thuật

Mục đích: không bỏ phí thế mạnh IS (data + spec), nhưng **không** biến portfolio thành
hồ sơ BA. Spec ở đây là **engineering design doc**, không phải BRD.

Lý do thị trường (xem `IS_CAREER_MARKET_2026.md`):
- AI/Data có nhiều cửa entry nhất (ITviec HCM: AI 165 tin, 46 junior) nhưng cạnh tranh cao.
- Lớp dễ bị đào thải là lớp "output rẻ để kiểm tra": viết tài liệu, viết prompt, dashboard cơ bản.
- Lớp khó bị đào thải là lớp "sở hữu hệ thống có trạng thái": pipeline, serving, eval, cost, rollback.
- Người **viết được spec + dựng được pipeline + đo được kết quả** là giao điểm hiếm.
  Đó là vị trí cần bán, không phải "thêm một AI engineer".

---

## 1. Hai loại tài liệu — đừng lẫn

| Loại | Dùng để | Có trong portfolio? |
|---|---|---|
| **Design doc (kỹ thuật)** | chốt interface, data contract, failure mode, rollout, cách đo | **Có — artifact hạng nhất** |
| **ADR** | ghi 1 quyết định + phương án bị loại + hệ quả | **Có** |
| Model card / data card | mô tả model, data, giới hạn, cách dùng | Có |
| Runbook | vận hành, rollback, alert | Có (P3, P1) |
| BRD / user story / use case | đầu vào để hiểu yêu cầu | Không đưa làm artifact chính |

Lý do: BRD chứng minh bạn hiểu nghiệp vụ — ai cũng có thể viết. Design doc chứng minh bạn
**ra quyết định kỹ thuật có ràng buộc** — thứ ít người làm được, và là thứ interviewer đào.

---

## 2. Quality bar (6 tiêu chí, dùng để tự chấm)

1. **Mỗi quyết định có phương án bị loại** và lý do bị loại có số hoặc có ràng buộc cụ thể.
2. **Mỗi interface có type/schema thật** (tên field, kiểu, nullable, ví dụ payload).
3. **Mỗi failure mode có hành vi hệ thống** (trả gì, log gì, ai bị gọi, có 5xx không).
4. **Mỗi metric có cách đo** (trên tập nào, công thức, ngưỡng, ai đo).
5. **Mỗi rủi ro có mitigation + dấu hiệu phát hiện sớm**, không chỉ "sẽ xử lý".
6. **Không có câu "sẽ bổ sung sau"** cho phần nằm trong scope hiện tại.

Nếu thiếu 2 tiêu chí trở lên → chưa phải design doc, chỉ là ghi chú.

---

## 3. Artifact theo project

| Project | Design doc | ADR tối thiểu | Khác |
|---|---|---|---|
| P1 Fraud | `docs/design/001-scoring-service.md` — interface `/score`, feature availability, threshold policy, fallback | 001 time split vs random, 002 imbalance strategy, 003 calibration + cost threshold | model card, data card, runbook |
| P2 RAG | `docs/design/001-ingestion-retrieval.md` — chunk contract, metadata, hybrid/rerank, citation schema | 001 chunking, 002 embedding model, 003 hybrid + rerank, 004 refusal policy | prompt/spec versioning, eval rubric |
| P3 MLOps | `docs/design/001-release-pipeline.md` — registry stages, canary gate, rollback, drift → retrain | 001 registry/lineage, 002 canary vs shadow, 003 retrain trigger | SLO doc, runbook, postmortem |

Mỗi doc đều có mục **"Spec vs reality"** điền sau khi đo: chỗ nào spec sai, sửa gì, vì sao.
Đây là mục tạo niềm tin mạnh nhất — nó chứng minh bạn không chỉ viết, mà còn kiểm chứng.

---

## 4. Nhịp làm (spec-first, không phải spec-sau)

```
Ngày 1 của tuần  -> viết design doc (draft) + interface + failure mode
Ngày 2-4         -> code theo doc, TDD
Ngày 5           -> đo, điền "Spec vs reality", cập nhật ADR
Cuối tuần        -> review doc như review code (checklist dưới)
```

Quy tắc: **không code API/model trước khi có interface + failure mode trong doc.**
Nếu code trước rồi viết doc sau, doc sẽ là lời biện hộ — interviewer nhận ra ngay.

---

## 5. Cách thể hiện trong hồ sơ

### README của repo
Thêm 3 dòng ngay dưới phần Problem:
```markdown
**Design:** [docs/design/001-...](docs/design/001-....md) ·
**ADRs:** [docs/adr](docs/adr) ·
**Measured results:** [reports/](reports/)
```

### CV (1 dòng, chỉ khi có thật)
```
- Wrote the design doc and ADRs before implementation (interfaces, failure modes,
  rollout); recorded where the design was wrong after measurement.
```

### Phỏng vấn (câu trả lời mẫu, ngắn)
> "I wrote the interface and failure-mode table before coding. When I measured, the
> spec was wrong about X — here's the ADR that changed it."

Đó là câu trả lời mà phần lớn ứng viên engineering không có.

---

## 6. Review checklist (10 câu, tự chấm trước khi merge)

1. Người không biết project đọc 5 phút có hiểu bài toán và ràng buộc không?
2. Có ít nhất 2 phương án bị loại, kèm lý do có số?
3. Interface có schema thật, không phải mô tả bằng lời?
4. Failure mode có hành vi cụ thể (mã lỗi, fallback, alert)?
5. Có nói rõ cái gì **không** làm (non-goals)?
6. Metric nào chứng minh thiết kế này đúng? Đo ở đâu?
7. Rollout/rollback viết được 1 lệnh hoặc 1 bước?
8. Rủi ro chính có dấu hiệu phát hiện sớm?
9. Mục "Spec vs reality" đã điền sau khi đo chưa?
10. Có câu "sẽ xử lý sau" nào nằm trong scope không?

---

## 7. Anti-patterns

| Anti-pattern | Vì sao hỏng |
|---|---|
| Spec 20 trang không có interface | dài ≠ sâu; interviewer không đọc |
| Spec không có phương án bị loại | không chứng minh được ra quyết định |
| Spec viết sau khi code xong | thành biện hộ, lộ ngay khi hỏi "vì sao chọn X" |
| Spec dùng từ nghiệp vụ mơ hồ ("tối ưu trải nghiệm") | không đo được, không phải kỹ thuật |
| Copy template của công ty khác | không khớp constraint thật của project |
| Mọi thứ đều "sẽ được giám sát" | không có ngưỡng, không có alert thật |

---

## 8. Liên kết

- Plan từng project: `01-fraud-detection/PLAN.md`, `02-rag-agent/PLAN.md`, `03-mlops/PLAN.md`.
- Nhịp tuần + skill: `EXECUTION_PLAYBOOK.md`.
- Thị trường: `../IS_CAREER_MARKET_2026.md`.
- Template: `docs/design/000-template.md`, `docs/adr/000-template.md` trong mỗi repo.
