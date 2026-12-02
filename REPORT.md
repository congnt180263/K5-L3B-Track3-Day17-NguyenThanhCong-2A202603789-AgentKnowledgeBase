# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Thành Công · **MSSV:** 2A202603789 · **Provider / model:** `LLM_PROVIDER=openai` (`https://api-sf1-cdn.deploy.com/api/v1`), `MODEL_STRONG=deepseek-ai/deepseek-v4.1-flash-1017`, `MODEL_FAST=deepseek-ai/deepseek-v4.1-flash-1017`

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng của benchmark & cộng dồn token đa luồng:** Trong `kb/llm.py`, mọi hệ thống đều gọi chung hàm `llm.chat()`, dùng chung `MODEL_STRONG`, cùng `generate()`/`ANSWER_SYSTEM` trong `kb/flat_rag.py` và cùng LLM-as-judge (`judge()` trong `kb/benchmark.py`), chỉ khác phần `context` đưa vào prompt; cache `out/cache/llm_cache.jsonl` lưu cả latency gốc (`sec`) để chạy lại không làm sai lệch thời gian. Token của các thread song song được tích luỹ qua biến thread-local `_local.usage` (`Usage`), rồi `imap()`/`pmap()` thu hồi counter của từng worker thread và cộng gộp an toàn (có `_lock`) vào `Usage` của luồng cha (`_merge`).
2. **Metadata của trang trong `data/raw/` (`kb/crawl.py`):** Mỗi file có front-matter gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (và `slug` lấy từ tên file khi đọc lại). `prev`/`next`/`links` được dùng cho điều hướng `tool_follow_links` trong `agentic_rag.py` (Part 3) và tạo cạnh `NEXT`, `LINKS_TO` trong `deterministic_layer` (Part 5); `symbols` tạo cạnh `MENTIONS` và tách object prefix để tạo `MEMBER_OF` (Part 5).
3. **Các loại câu hỏi trong `data/questions.json` (25 câu):** `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán trước khi chạy: `flat` RAG dễ thua ở `multi_hop` / `cross_component` (thông tin rải nhiều trang), `aggregation` (liệt kê đầy đủ trong trang dài) và `conflict` (nhặt một chiều mà không cảnh báo mâu thuẫn như `q11`).

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---|---|---|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng** | **110** |

- **Trang dài nhất / ngắn nhất / trung vị:** Dài nhất `graph-nexus-timeline-js-api` (41.246 ký tự); ngắn nhất `examples-teammessages` (105 ký tự); trung vị `graph-nexus-installing-using-graph-nexus-with-vue` (2.841 ký tự).
- **Số cặp gần trùng (khác section, Jaccard 5-word shingle ≥ 0.5):** **16 cặp**, toàn bộ là `timeline-react-*` trùng với `timeline-js-*` (ví dụ `graph-nexus-timeline-react-api` → `graph-nexus-timeline-js-api`).
- **Top symbol (số trang nhắc tới):** `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Graph.neighbours`, `Chart.options`, `Chart.expand`, `Chart.setProperties`, `Chart.merge` (cùng 6 trang).
- **Nhận xét:** Corpus có nhiều trang gần trùng giữa `timeline-js` và `timeline-react` dễ chiếm hết top-k của chunk retrieval bằng hai bản sao cùng nội dung. Ngoài ra, trang API rất dài (tới 41 KB) trong khi kiến thức về cùng một tính năng bị rải ở nhiều trang (`pdf-export` vs `security` vs `third-party-libraries`) và có mâu thuẫn trực tiếp, khiến truy hồi một lượt theo từng đoạn dễ bỏ sót ngữ cảnh chéo hoặc chỉ thấy một phía.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Loại | Gold pages | `fixed` top-6 có đủ gold? | `heading` top-6 có đủ gold? |
|---|---|---|---|---|
| `q01` | `single_hop` | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q04` | `single_hop` | `basics-combos`, `basics-layout-basics` | Có (2/2) | Có (2/2) |
| `q06` | `multi_hop` | `features-self-links`, `features-graph-centrality` | Có (2/2) | Có (2/2) |
| `q10` | `cross_component` | `features-3d-view`, `basics-map-mode` | Thiếu (1/2) | Thiếu (1/2) |
| `q11` | `conflict` | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | **Thiếu (2/3)** | **Đủ (3/3)** |
| `q16` | `single_hop` | `features-aggregate-links` | Có (1/1) | Có (1/1) |
| `q18` | `multi_hop` | `about-deprecation-process`, `installing-upgrading` | Thiếu (1/2) | Thiếu (1/2) |
| `q23` | `multi_hop` | `about-performance`, `basics-combos`, `basics-layout-basics` | Có (3/3) | Có (3/3) |

Trên toàn bộ 23 câu có gold page, `heading_chunks` đạt đủ gold ở **20/23** câu so với **19/23** của `fixed_chunks` (cả hai đều có ít nhất 1 gold page ở 23/23 câu). **Vai trò của breadcrumb và tokenizer:** `heading_chunks` không cắt ngang khối code fence và gắn tiền tố `Title > H2 > H3` (ví dụ `PDF Export > Dependencies`) vào mỗi chunk, giúp các mục ngắn vẫn mang đủ từ khóa ngữ cảnh cho BM25; còn `tokenize()` tách tên chấm và `camelCase` (`GraphNexus.webGLSupport` → `graphnexus.webglsupport`, `graph`, `nexus`, `web`, `gl`, `support`) để câu hỏi tiếng Anh thông thường vẫn khớp được định danh API.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động (`action(arg)[+new]`) | Dừng vì |
|---|---|---|---|
| `q01` (dừng ngay bước 1) | 1 | `answer(graph-nexus-integrations-webgl)[+0]` | Judge báo `sufficient=True` ngay sau `search` ban đầu |
| `q25` (phải `follow_links`, unanswerable) | 4 | `search("graph-nexus svelte getting started install")[+2]` → `search("graph-nexus svelte integration")[+4]` → `follow_links(graph-nexus)[+1]` → `search("Svelte framework support platforms dependencies")[+4]` | Đạt `max_steps=4` (`sufficient=False`) |
| `q24` (unanswerable) | 2 | `search("Nexus commercial license pricing developer seat")[+2]` → `search("Nexus license agreement cost per developer seat pricing plans")[+0]` | Kẹt: bước 2 không thêm được chunk mới (`+0`, `sufficient=False`) |

So với `flat` (1,0 lời gọi LLM, 1.048 token vào / 192 token ra, \$0,0040/câu), `agentic` tốn trung bình **2,3 lời gọi LLM** (+1,3 lời gọi), **2.301 token vào** (+1.253) và **427 token ra** (+235), tương đương **\$0,0089/câu** (gấp 2,2 lần chi phí của `flat`). Lý do `output_tokens` và độ trễ của `agentic` tăng mạnh (8,66s so với 2,62s) là mỗi bước `judge()` dùng model suy luận (ở đây `MODEL_FAST` cũng là `deepseek-v4.1-flash-1017`).

## 4. Compiled wiki

- **Dòng `CONFLICT:` về PDF export trong `data/wiki/export.md` và `data/wiki/_lint.md`:**
  > `CONFLICT: PDF export needs no dependencies because the PDF writer is built into Nexus [graph-nexus-features-pdf-export] vs Nexus PDF export uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries].`
- **Kiểm tra trên trang gốc:** Chính xác. `data/raw/graph-nexus-features-pdf-export.md` (mục `## Dependencies`) ghi *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."*, trong khi `data/raw/graph-nexus-integrations-third-party-libraries.md` ghi *"PDF export uses PDFKit and can also use SVG-to-PDFKit."* và `data/raw/graph-nexus-about-security.md` cũng ghi *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."* Tổng cộng `_lint.md` thu được 37 dòng conflict/caveat trên 22 bài chủ đề (và loại được 16 trang trùng lặp).
- **Chi phí index wiki (`out/index_costs.json`):** **132** lời gọi (110 `page_notes` + 22 `compile_topic`), **215.005** token vào / **294.071** token ra, tổng thời gian LLM 3.278,2s, chi phí **\$3,3707** (với giá placeholder 2 / 10 USD per 1M tokens).

## 5. Knowledge graph

Tổng đồ thị có **1.203 node** và **4.346 cạnh** (chi phí trích xuất lớp LLM: 110 lời gọi, 121.235 token vào / 436.877 token ra, \$4,6112).

| Loại node | Số lượng | Quan hệ (theo lớp) | Số lượng | Lớp |
|---|---|---|---|---|
| `Symbol` / `Object` | 266 / 11 | `IN_SECTION` / `NEXT` / `LINKS_TO` / `MENTIONS` / `MEMBER_OF` | 110 / 95 / 347 / 434 / 256 (tổng 1.242) | `deterministic` |
| `Page` / `Section` | 110 / 11 | `CONFIGURED_BY` / `REQUIRES` / `PART_OF` / `DEFAULT_IS` | 261 / 247 / 207 / 94 | `llm` |
| `Feature` / `Option` / `Value` | 262 / 174 / 103 | `IGNORES` / `ALTERNATIVE_TO` / `INCOMPATIBLE_WITH` / `REPLACED_BY` | 61 / 44 / 35 / 22 (tổng `llm` = 971) | `llm` |
| `Component` / `Method` / `Library` / `Event` / `Mode` | 78 / 73 / 50 / 36 / 29 | `MENTIONED_IN` / `RELATED` | 1.375 / 758 (tổng 2.133) | `derived` |

- **Tỉ lệ triple bị loại:** Trong 972 triple thô trích từ cache của 110 trang, bị loại vì sai ontology (`relation not in RELATIONS`): **0,0%** (0/972); bị loại vì sai evidence: **0,1%** (1/972 — triple từ `graph-nexus-timeline-react-api` có `evidence="options ExportOptions required"` không khớp chuỗi con hoặc ≥70% từ trong trang).
- **3 triple hữu ích nhất:**
  1. `view3d -[INCOMPATIBLE_WITH]-> map mode` (`[graph-nexus-features-3d-view]`, *"Map mode is always 2D: `view3d` is ignored while a map is shown."*)
  2. `PDF export -[REQUIRES]-> PDFKit` (`[graph-nexus-integrations-third-party-libraries]`, *"PDF export uses PDFKit and can also use SVG-to-PDFKit."*)
  3. `closed groups -[REPLACED_BY]-> lens` (`[graph-nexus-timeline-js-migration]`, *"instead of groups users can now open and close the lens."*)
- **1 triple sai/nhiễu lọt qua bộ lọc:** `[examples-shipmentlanes] Combos -[PART_OF]-> Shipment lanes` với `evidence="## Combos"`. Lọt qua vì `"## Combos"` xuất hiện nguyên văn trong trang nên `evidence_ok()` trả `True`, dù đây chỉ là tiêu đề mục trong một trang ví dụ, không phải quan hệ ngữ nghĩa hữu ích — và kéo theo các nhãn quá chung như `ent:party` hay `ent:nexus` gây nhiễu khi seed.

## 6. GraphRAG

- **Với `q11` (mâu thuẫn PDF):** `seeds()` bắt được `ent:pdf export`, `ent:export`, `ent:party`, `ent:nexus` cùng 3 trang BM25; qua 2-hop BFS (có hub cut-off `HUB_DEGREE=40`), subgraph đạt **262 node / 587 cạnh** (chạm tới 68 trang), và `textualize()` chọn `MAX_PAGES=6` trang gồm đủ cả 3 trang gold (`graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries`) cùng `graph-nexus`, `graph-nexus-installing-using-graph-nexus-with-webpack`, `graph-nexus-installing-using-graph-nexus-with-plain-javascript`. So với `flat` top-6 (cũng chứa đủ 3 trang gold nhưng chỉ gồm chunk rời), `graph` cung cấp thêm cạnh `PDF export -[REQUIRES]-> PDFKit`, tuy nhiên cả `flat` và `graph` đều chỉ đạt `0.5` ở `q11` vì generator nghiêng về phía "cần PDFKit" thay vì nêu rõ mâu thuẫn.
- **Nếu bỏ hub cut-off (`HUB_DEGREE=999999`):** Subgraph của `q11` phình từ **262 → 456 node**, **587 → 1.320 cạnh**, chạm tới **103/110 trang** (gần như toàn bộ corpus) do đi xuyên qua các node siêu bậc như `page:graph-nexus-api-signatures` (bậc 221), `page:graph-nexus-basics-combos` (124), `page:graph-nexus-basics-map-mode` (115), `obj:Chart` (69). Điều này làm loãng điểm xếp hạng trang ở `textualize()`, đẩy trang nhiễu vào top-6 và giảm chất lượng ngữ cảnh.

## 7. Benchmark

Bảng chính từ `out/benchmark.md` (25 câu · `MODEL_STRONG=deepseek-ai/deepseek-v4.1-flash-1017` · giá placeholder 2 / 10 USD per 1M tokens · judge dùng cùng model, không tính vào chi phí hệ thống):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 40% | 0% | 9.81 | 1.0 | 70 / 1071 | 0.0108 | 0 |
| flat | 92% | 93% | 2.62 | 1.0 | 1048 / 192 | 0.0040 | 0 |
| agentic | 96% | 92% | 8.66 | 2.3 | 2301 / 427 | 0.0089 | 0 |
| wiki | 72% | 88% | 3.90 | 1.0 | 3679 / 248 | 0.0098 | 0 |
| graph | 82% | 93% | 4.50 | 1.0 | 2807 / 256 | 0.0082 | 0 |
| hybrid | 84% | 98% | 4.52 | 1.0 | 2909 / 256 | 0.0084 | 0 |

Accuracy theo loại câu: `single_hop` (`n=13`): `agentic` 100%, `flat` 96%, `graph`/`hybrid` 85%, `wiki` 69%; `multi_hop` (`n=4`): `flat`/`agentic`/`graph` 88%, `hybrid` 75%, `wiki` 62%; `cross_component` (`n=3`): `flat`/`agentic`/`hybrid` 100%, `wiki`/`graph` 67%; `aggregation` (`n=2`): `agentic` 100%, các hệ thống còn lại 75%; `conflict` (`n=1`): **`wiki` 100%**, các hệ thống khác 50%; `unanswerable` (`n=2`): mọi hệ thống RAG đều đạt 100% (`closed_book` 50%).

1. **Hệ thống thắng ở từng loại câu:** `agentic` dẫn đầu chung (96%) và đặc biệt thắng ở `aggregation` (100% — ở `q07`, nhờ `open_page(graph-nexus-features-graph-centrality)` ở bước 2 để đọc trọn bảng centrality nên nêu đủ cả `betweenness`, `PageRank` và `eigencentrality`, trong khi `flat`/`graph`/`hybrid` thiếu `betweenness` và chỉ đạt 0.5). `wiki` thắng duy nhất ở `conflict` (`q11`: 100%) nhờ bài biên dịch `export.md` đặt hai nguồn đối nghịch cạnh nhau với nhãn `CONFLICT:`. `flat` giữ vị thế rất mạnh ở `single_hop` (96%), `multi_hop` (88%) và `cross_component` (100%) với chi phí bằng một nửa `agentic`/`graph`/`hybrid`.
2. **Gold-page recall có giải thích được accuracy không?** Không hoàn toàn — thậm chí `hybrid` đạt recall cao nhất (**98%**) nhưng accuracy chỉ **84%** (thấp hơn `flat` 92% ở 93% recall). Hai ví dụ điển hình có **recall 100% nhưng điểm 0.0** là `q03` và `q19` ở `graph`/`hybrid`: `textualize()` chỉ lấy **1 chunk BM25 tốt nhất cho mỗi trang** nên ở `q03` lại lấy `layout-basics#0 (Introduction)` thay vì mục `Organic Layout` (nơi giải thích *force-directed*), và ở `q19` lấy `upgrading#5` (chứa mô tả lỗi) nhưng thiếu `upgrading#6`/`#7` (chứa cách sửa); `hybrid` sau đó lại lọc `if c["slug"] not in pages` nên bỏ qua luôn hai chunk cách sửa dù `flat` tìm thấy chúng! Ngoài ra ở `q04`, `flat` đạt recall 100% nhưng bị chấm `0.5` vì tổng hợp hai trang hơi vênh nhau (`lens` vs `grid`).
3. **Điểm hoà vốn của wiki / graph:** Chi phí index ban đầu là **\$3,3707** (`wiki`) và **\$4,6112** (`graph`). Khi trả lời, `wiki` tốn **\$0,00984/câu** và `graph` tốn **\$0,00817/câu**, đều **đắt hơn `flat` (\$0,00402/câu)** do context của `wiki` (3.679 token) và `graph` (2.807 token) dài hơn `flat` (1.048 token) — nên **không bao giờ hoà vốn so với `flat`**. Nếu so `graph` với `agentic` (\$0,00887/câu), `graph` rẻ hơn **\$0,00070/câu**, cần tới **~6.595 câu hỏi** mới bù được chi phí dựng đồ thị (\$4,6112 / \$0,00070).
4. **Kiểm tra tay 5 câu của judge & độ tin cậy thống kê:** Kiểm tra tay 5 cặp: `(flat, q04)` judge chấm `0.5` (đồng ý — câu trả lời thêm ý gây mâu thuẫn nội tại), `(flat, q11)` judge chấm `0.5` (đồng ý — né tránh nêu mâu thuẫn), `(wiki, q03)` judge chấm `0.0` (đồng ý — từ chối sai), `(hybrid, q03)` judge chấm `0.0` (đồng ý), `(hybrid, q19)` judge chấm `0.0` (đồng ý) → **đồng ý 5/5**. Khi judge dùng cùng model (`deepseek-v4.1-flash-1017`) với generator, rủi ro thiên lệch gồm: tự ưu tiên văn phong/cách diễn đạt giống mình (self-preference bias) và ưu tiên câu dài có nhiều chi tiết dù có thể kèm ý dư (verbosity bias). Về mặt thống kê (bootstrap 1.000 lần trên 25 câu): `flat` hơn `wiki` **+20,0 điểm %** (CI 95%: `[+6,0, +34,0]`, có ý nghĩa) và `agentic` hơn `hybrid` **+12,0 điểm %** (CI 95%: `[+2,0, +24,0]`, có ý nghĩa); nhưng `agentic - flat` (**+4,0 điểm %**, CI `[0,0, +10,0]`) và `flat - hybrid` (**+8,0 điểm %**, CI `[-2,0, +22,0]`) đều chạm/chứa 0 nên **cần chênh lệch ≥ ~12–15 điểm % trên 25 câu** mới đủ bằng chứng thống kê.
- **Giới hạn kết quả:** Cỡ mẫu nhỏ (25 câu, đặc biệt `conflict` chỉ có `n=1`, `aggregation` `n=2`), chạy 1 lần ở `temperature=0.7` (ổn định qua cache nhưng có phương sai lấy mẫu), judge cùng model với generator, `MODEL_FAST` trùng `MODEL_STRONG`, và đơn giá token 2 / 10 USD là placeholder.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **Flat RAG (heading-aware chunking + BM25/RRF) làm mặc định, kết hợp Agentic loop (`open_page`/`follow_links`) cho các câu hỏi phức tạp hoặc độ tin cậy thấp**, vì trên 25 câu benchmark của chính corpus SDK này, `flat` đạt **92% accuracy** với chi phí thấp nhất (**\$0,0040/câu**, **2,62s**), còn `agentic` đẩy lên **96% accuracy** (thắng 100% ở `aggregation`) mà không tốn \$3,37–\$4,61 chi phí dựng trước như `wiki`/`graph`. Kiến trúc `wiki` chỉ đáng làm thêm một pipeline lint định kỳ để phát hiện mâu thuẫn tài liệu (vì thắng tuyệt đối ở `q11`), còn `graph` chỉ nên triển khai nếu cải thiện phần `textualize()` (cho phép lấy nhiều chunk trên cùng một trang gold như `q03`/`q19`) và lượng truy vấn đủ lớn (>6.600 câu) để bù chi phí index."*

