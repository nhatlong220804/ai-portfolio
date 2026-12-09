# P0 — Portfolio Index & Packaging

**Repo:** `ai-portfolio`
**Thời lượng:** cập nhật dần; hoàn thiện tuần 13–14 (2 tuần)
**Vai trò:** người kể chuyện kỹ thuật (technical storyteller)

> Repo này không chứa model. Nó là **trang bìa** khiến recruiter click vào 3 repo còn lại.
> Recruiter/HM thường chỉ đọc 30–60 giây trước khi quyết định. Mọi thứ ở đây phục vụ 60 giây đó.

---

## 1. Mục tiêu

1. Trong **30 giây**, người đọc biết: bạn là ai, mạnh gì, đã làm gì có số.
2. Trong **3 phút**, họ thấy 3 project + metric + demo + code.
3. Trong **10 phút**, họ tin bạn làm được production, không chỉ notebook.

### Non-goals
- Không phải blog dài.
- Không liệt kê mọi công nghệ đã từng chạm.
- Không nói "passionate about AI".

---

## 2. Cấu trúc repo

```
ai-portfolio/
  README.md                    # trang chính, 60 giây
  assets/
    architecture-p1.png
    architecture-p2.png
    architecture-p3.png
    demo-p1.gif
    demo-p2.gif
  projects/
    p1-fraud.md                # 1 trang sâu, link repo
    p2-rag.md
    p3-mlops.md
  writing/
    leakage-in-fraud.md
    rag-eval-notes.md
    canary-vs-shadow.md
  cv/
    CV_DataEngineer.pdf
    CV_AI_LLM_Engineer.pdf
  .github/workflows/
    link-check.yml
```

---

## 3. README — nội dung chính xác

### Khối 1 — Header (5 dòng)
```markdown
# Nguyen Hong Nhat Long
**AI / Data Engineer** — production ML, RAG, data pipelines.
Ho Chi Minh City, Vietnam · [Email] · [LinkedIn] · [CV PDF]

I build systems that are measured, monitored and deployable — not notebooks.
```

### Khối 2 — 3 project card (mỗi card 3 dòng)
```markdown
### 1. Fraud Detection & Risk Scoring — [repo]
XGBoost + calibration + cost-based threshold on 590k transactions.
PR-AUC 0.xx (95% CI) · recall 0.xx @1%FPR · p95 xx ms @xxx RPS.
`Python` `XGBoost` `FastAPI` `Redis` `MLflow` `Docker`

### 2. Production RAG Assistant — [repo]
Hybrid retrieval + citations + refusal over 200+ policy PDFs.
recall@5 0.xx · citation precision 0.xx · kappa 0.xx · $0.0xx/query.
`Python` `Qdrant` `BM25` `FastAPI` `LLM`

### 3. MLOps Platform — [repo]
Canary deploy + drift + retrain gate for the fraud model.
Lead time xx min · rollback MTTR xx min · cost $0.0xx/1k.
`GitHub Actions` `MLflow` `Prometheus` `Terraform` `Azure`
```

### Khối 3 — Bảng metric tổng
| Project | Bài toán | Metric chính | Kết quả | Bài học |
|---|---|---|---|---|
| P1 | fraud imbalanced | PR-AUC, recall@FPR | ... | leakage, cost threshold |
| P2 | RAG có citation | recall@5, citation precision | ... | retrieval > prompt |
| P3 | vòng đời model | MTTR, lead time | ... | gate + rollback |

### Khối 4 — "What I'd do next"
3 gạch đầu dòng thể hiện bạn biết giới hạn:
- P1: thêm graph feature cho fraud ring.
- P2: fine-tune Vietnamese reranker.
- P3: multi-model registry + shadow thống kê.

### Khối 5 — Stack thật (chỉ cái đã dùng)
Chia 4 nhóm: Data, ML, LLM, Platform. Không liệt kê thứ chưa chạm.

---

## 4. Trang project (mỗi project 1 file)

Cấu trúc cố định `projects/pX-*.md`:
1. **Problem** — 2 câu, có con số.
2. **Constraint** — thời gian, dữ liệu, chi phí.
3. **Architecture** — ảnh + 1 đoạn.
4. **What I measured** — bảng metric, kèm baseline.
5. **Design** — link tới design doc + ADR; 1 câu nói spec đã sai ở đâu sau khi đo.
6. **What failed / trade-off** — 3 gạch, đây là phần tạo niềm tin.
6. **What I'd do differently** — 2 gạch.
7. **Links** — repo, demo, notebook, model card.

> Phần 5 là phần quan trọng nhất. Ai cũng khoe thành công; người làm thật kể được thất bại có số.

---

## 5. 2-week packaging plan

### Tuần 13 — Viết & đo
| Ngày | Việc |
|---|---|
| 1 | Chốt số thật từ 3 repo; điền bảng metric; kiểm tra mọi số có nguồn |
| 2 | Viết README khối 1–3 |
| 3 | Viết `projects/p1-fraud.md` |
| 4 | Viết `projects/p2-rag.md` |
| 5 | Viết `projects/p3-mlops.md` |

### Tuần 14 — Hình ảnh, video, CV, apply
| Ngày | Việc |
|---|---|
| 1 | Vẽ 3 architecture (draw.io/Excalidraw), xuất PNG |
| 2 | Quay 3 demo GIF 15–25s (API call thật, terminal + response) |
| 3 | Viết 2 bài writing ngắn (800–1200 từ) từ lỗi thật đã gặp |
| 4 | Xuất 2 CV PDF, kiểm tra 1 trang, kiểm tra ATS text |
| 5 | Cập nhật `APPLICATIONS.md`, apply 5 job, gửi follow-up |

---

## 6. Demo video — checklist

- 15–25s, không lan man.
- Hiện terminal/API call thật, không slide.
- Có 1 con số xuất hiện trên màn hình (latency, metric).
- Có 1 tình huống failure được xử lý (refusal, rollback).
- GIF ≤ 5MB để GitHub render.

---

## 7. Bài writing — chọn từ trải nghiệm thật

| Bài | Nội dung | Vì sao đáng viết |
|---|---|---|
| Leakage trong fraud | random split vs time split, chênh lệch metric | chứng minh hiểu bản chất |
| RAG eval notes | vì sao prompt không cứu được retrieval sai | chứng minh tư duy hệ thống |
| Canary vs shadow | phát hiện sự cố, chi phí, độ trễ | chứng minh hiểu production |

Viết ngắn, có số, có "tôi đã sai gì".

---

## 8. Definition of Done

- [ ] README đọc 30 giây hiểu: ai, mạnh gì, 3 project, số.
- [ ] 3 project card có metric thật, không placeholder.
- [ ] 3 trang project có phần "what failed".
- [ ] 3 architecture PNG + 3 demo GIF.
- [ ] 2 CV PDF 1 trang, ATS đọc được.
- [ ] Link check CI xanh (không link chết).
- [ ] Pinned 4 repo trên GitHub profile.
- [ ] Profile README (nếu muốn) trỏ về `ai-portfolio`.
