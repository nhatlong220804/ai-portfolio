# JD Calibration — project phải vượt JD target một bậc

Nguyên tắc bạn đặt ra: **làm gì cũng phải thực tế, có tác dụng với tuyển dụng, và scale
của project phải lớn hơn JD của vị trí target.**

File này biến nguyên tắc đó thành tiêu chí kiểm được, để không tự lừa mình.

---

## 1. Vì sao "vượt một bậc" chứ không phải "bằng"

Bằng đúng JD nghĩa là bạn giống 200 ứng viên khác. Nhà tuyển dụng không tuyển người
"đủ điều kiện"; họ tuyển người **giảm rủi ro cho họ**. Vượt một bậc = có bằng chứng của
công việc sẽ giao cho bạn sau 6–12 tháng, không phải bằng chứng của việc bạn đã học.

Nhưng "vượt" phải là **vượt thật**, không phải phồng. Ở VN, "junior thật" có nghĩa cụ thể:

| Cấp | Làm được gì một mình | Không cần ai |
|---|---|---|
| Fresher | task đã chia nhỏ, có spec | hỏi từng bước |
| **Junior thật (1–1.5 năm)** | nhận mục tiêu, **tự chia task**, tự viết test, tự debug dữ liệu, tự bàn giao | mentor chỉ review |
| Mid (2–3 năm) | sở hữu một hệ thống, on-call, quyết định trade-off, dẫn dắt 1 người | không cần ai |

Project của bạn phải chứng minh **dòng giữa**: tự chia việc, tự kiểm, tự bàn giao.

---

## 2. Bằng chứng của "junior thật" (không phải đồ án sinh viên)

| Dấu hiệu junior thật | Artifact bắt buộc | Điều kiện pass |
|---|---|---|
| Tự chia việc từ mục tiêu | `docs/superpowers/plans/`, `reports/week-XX.md` | có kế hoạch tuần + quyết định ghi lại |
| Tự kiểm chứng | `tests/`, CI | ≥20 test, lint sạch, CI xanh trên GitHub |
| Debug dữ liệu, không đoán | `docs/leakage_audit.md`, `reports/` | mỗi kết luận có số đo được |
| Bàn giao được | README, runbook, design doc | người khác chạy được theo README trong 10 phút |
| Hiểu production | failure modes, load test, rollback | có bảng failure + số p95 + 1 lệnh rollback |
| Viết được tiếng Anh kỹ thuật | design doc, README tiếng Anh | 2–3 trang, không dịch máy |

**Anti-signal** (bị đọc là "đồ án sinh viên", mất điểm ngay):
- chỉ có notebook, không có `src/` và test
- metric không có baseline, không có CI
- "sẽ xử lý sau", "có thể mở rộng" không kèm số
- README kiểu bài tập ("Bài toán: dự đoán giá nhà. Thuật toán: Random Forest.")
- không có gì chạy được ngoài máy tác giả

---

## 3. Rubric: JD nói gì → project phải có gì

Lấy từ ~20 JD đã mở trong `JOB_OPENINGS_HCM_REMOTE_1Y.md` và các JD đọc kỹ
(FPT LLM/RAG, NEXLAB Agentic AI, Beyondsoft Python/Data, Beyondsoft Data Scientist,
Tân Đông Hiệp AI App, Lửa Á Châu AI Executive, Crossian Decision Scientist).

| Yêu cầu xuất hiện trong JD | Tần suất gặp | Project chứng minh bằng | Điều kiện pass |
|---|---|---|---|
| Python sạch, có test | rất cao | `src/`, `tests/` | ≥20 test, ruff sạch |
| SQL + mô hình dữ liệu | rất cao | schema, query, lineage | có DDL + query có index + lineage doc |
| Docker | cao | `Dockerfile`, compose | build và chạy được từ repo sạch |
| CI/CD | cao | `.github/workflows/` | CI xanh, có gate thật (test + lint) |
| Cloud (Azure/AWS) | cao | deploy thật / IaC | có URL hoặc `terraform plan` chạy được |
| Databricks/Spark | trung bình | pipeline phân tán | có partition/optimize strategy, không chỉ `read_csv` |
| LLM/RAG/agent | cao ở nhóm AI | P2 | recall@5, citation precision, refusal |
| Xử lý dữ liệu phi cấu trúc (PDF/Word/Excel) | trung bình | ingestion P2 | đo được parsing quality |
| Tiếng Anh kỹ thuật | rất cao | design doc + README | viết được 2–3 trang, đọc hiểu JD |
| Debug/ops | trung bình | runbook + chaos | MTTR đo được |

**Quy tắc cắt:** một deliverable chỉ được giữ nếu nó map tới **≥1 yêu cầu xuất hiện trong
≥20% JD đã đọc**. Không map được → cắt hoặc hạ xuống "nice to have".

---

## 4. Scale tối thiểu (phải lớn hơn JD, không phải lớn cho đẹp)

JD junior ở VN thường chỉ nói "làm pipeline", "dùng Spark", "deploy model". Project phải
chứng minh ở mức **số cụ thể**, vì đó là thứ phân biệt đã làm và đã đọc:

| Project | Scale tối thiểu | Vì sao mức này |
|---|---|---|
| P1 Fraud | 500k+ giao dịch, 3+ model, 30+ feature, 1 URL deploy | dưới 100k thì không gặp vấn đề imbalance/memory thật |
| P1 serving | p95 ≤ 100ms @ 200 RPS, chaos Redis | JD production nào cũng hỏi latency |
| P2 RAG | 200+ PDF, 150 câu golden, 4 cấu hình retrieval | dưới 50 tài liệu thì retrieval chưa khó |
| P2 eval | citation precision + refusal + kappa | đây là phần "LLM engineer" thật, không phải prompt |
| P3 MLOps | 3 service, canary 10%, MTTR ≤ 5 phút | JD MLOps hỏi rollback, không hỏi "biết MLflow" |

Nếu không đạt scale: ghi rõ trong README là "sample" và nêu con số thật. **Không được để
người đọc tự suy ra quy mô lớn hơn thực tế.**

---

## 5. Cách kiểm trước khi đưa vào CV

1. Mở 5 JD target. Gạch đầu dòng từng yêu cầu.
2. Với mỗi yêu cầu: chỉ ra **một file** trong repo chứng minh. Không chỉ ra được → chưa có.
3. Với mỗi bullet CV: chỉ ra **một con số** trong `reports/` sinh ra nó. Không có → xoá bullet.
4. Đọc to bullet đó. Nếu một junior thật ở VN đọc xong hỏi được 3 câu sâu → đạt.
   Nếu chỉ hỏi được "làm bằng gì" → bullet đang mô tả công cụ, không mô tả việc.

---

## 6. Áp dụng ngay cho tuần 2

| Việc tuần 2 | Map tới JD nào |
|---|---|
| Chuyển sang IEEE-CIS (590k, card/merchant/device) | "xử lý dữ liệu lớn", "entity" — JD data nào cũng có |
| Entity-aware split (cùng thẻ không nằm 2 bên) | câu hỏi phỏng vấn fraud/risk thật |
| Imbalance ablation có bảng | "xử lý imbalanced data" |
| XGBoost + so sánh bằng CI | "ML model" |
| ADR 002 | "tài liệu thiết kế" |

Nếu tuần 2 xong mà chưa có bảng ablation + entity split, thì project **chưa vượt** JD junior
data ở VN — nó mới ngang.
