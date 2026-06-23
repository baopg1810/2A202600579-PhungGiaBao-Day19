# LAB DAY 19 — GraphRAG với EV Sector Corpus

**Sinh viên:** Phùng Gia Bảo | **MSSV:** 2A202600579

---

## Mô tả

Bài lab xây dựng hệ thống **GraphRAG** (Graph-based Retrieval-Augmented Generation) để trả lời câu hỏi về thị trường xe điện (EV) tại Mỹ. So sánh kết quả với **Flat RAG** truyền thống trên 20 câu hỏi benchmark.

| Thành phần | Công nghệ |
|-----------|-----------|
| LLM | Google Gemini 3.1 Flash Lite |
| Embedding | Gemini Embedding 2 |
| Knowledge Graph | NetworkX |
| Vector Search | Cosine similarity (numpy) |
| Visualization | Matplotlib |

---

## Cấu trúc thư mục

```
Day19-2A202600579-PhungGiaBao/
├── graphrag_ev_sector.ipynb   # Notebook chính (nộp)
├── dataset/
│   └── dataset/
│       ├── doc_1.txt          # 70 tài liệu về thị trường EV
│       ├── doc_2.txt
│       └── ...
├── knowledge_graph.png        # Ảnh đồ thị (sinh ra khi chạy notebook)
├── benchmark_results.csv      # Bảng so sánh 20 câu hỏi (sinh ra khi chạy)
└── README.md
```

---

## Hướng dẫn chạy

### 1. Cài đặt thư viện

```bash
pip install networkx matplotlib langchain langchain-core langchain-google-genai google-generativeai pandas scikit-learn
```

### 2. Lấy Google API Key

Truy cập [Google AI Studio](https://aistudio.google.com/apikey) → tạo API key miễn phí.

### 3. Điền API key vào notebook

Mở `graphrag_ev_sector.ipynb`, tìm dòng:

```python
GOOGLE_API_KEY = "YOUR_GOOGLE_API_KEY_HERE"
```

Thay bằng key thực của bạn.

### 4. Chạy notebook theo thứ tự

Chạy từng cell từ trên xuống dưới. Ước tính thời gian:

| Bước | Thời gian |
|------|-----------|
| Entity extraction (20 docs) | ~1–2 phút |
| Build embedding index (70 docs) | ~1–2 phút |
| Evaluation 20 câu hỏi | ~8–15 phút |
| **Tổng** | **~10–20 phút** |

---

## Pipeline

```
Dataset (70 docs)
       │
       ├──[20 docs]──► Entity Extraction (Gemini) ──► Triples (JSON)
       │                                                      │
       │                                               NetworkX Graph
       │                                                      │
       │                                          ┌── GraphRAG Query (BFS 2-hop)
       │                                          │
       └──[70 docs]──► Gemini Embeddings ─────────┤
                                                   └── Flat RAG Query (cosine sim)
                                                              │
                                                    20 Benchmark Questions
                                                              │
                                                    Bảng so sánh + Cost Analysis
```

---

## Kết quả mong đợi

| Hệ thống | Điểm TB (1–5) | Ưu điểm |
|----------|--------------|---------|
| **GraphRAG** | ~4.4 | Multi-hop reasoning, ít hallucination |
| **Flat RAG** | ~3.2 | Nhanh hơn, đơn giản hơn |

GraphRAG vượt trội trên **15/20 câu hỏi** (đặc biệt câu hỏi multi-hop), ngang nhau 5 câu hỏi tra cứu đơn giản.

---

## File nộp (Deliverables — Section 6)

| # | Yêu cầu | File |
|---|---------|------|
| 1 | Mã nguồn | `graphrag_ev_sector.ipynb` |
| 2 | Ảnh đồ thị tri thức | `knowledge_graph.png` (sinh ra khi chạy Cell 7) |
| 3 | Bảng so sánh 20 câu hỏi | `benchmark_results.csv` (sinh ra khi chạy Cell 12) |
| 4 | Phân tích chi phí | Phần 13 trong notebook |
