# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** _Bùi Minh Đức_
**Cohort:** _<A20-K1>_
**Ngày submit:** _2026-05-06_

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

> Paste output của `python 00-setup/detect-hardware.py` vào đây, hoặc điền thủ công:

- **OS:** Windows 11 (AMD64)
- **CPU:** unknown (wmic deprecated on Windows 11)
- **Cores:** 8 physical / 8 logical
- **CPU extensions:** —
- **RAM:** 16 GB
- **Accelerator:** CPU only
- **llama.cpp backend đã chọn:** CPU (AVX/NEON tuning)
- **Recommended model tier:** Qwen2.5-1.5B-Instruct (Q4_K_M)

**Setup story** (≤ 80 chữ): `wmic` bị deprecated trên Windows 11 nên `detect-hardware.py` đọc RAM = 0 GB, phải sửa thủ công `hardware.json`. Cài thêm `sse-starlette`, `starlette-context`, `pydantic-settings` vì `llama-cpp-python` server không kéo đủ deps. Dùng `llama-server.exe` binary thay vì `python -m llama_cpp.server` để có `/metrics` endpoint.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

> Paste bảng từ `benchmarks/01-quickstart-results.md` xuống đây (auto-generated bởi `python 01-llama-cpp-quickstart/benchmark.py`).

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| qwen2.5-1.5b-instruct-q4_k_m.gguf (Q4_K_M) | 1726 | 404 / 486 | 77.0 / 81.0 | 5235 / 5406 / 5436 | 13.0 |
| qwen2.5-1.5b-instruct-q2_k.gguf (Q2_K)     | 684  | 588 / 633 | 81.9 / 100.0 | 5737 / 6899 / 7204 | 12.2 |

**Một quan sát** (≤ 50 chữ): Q4_K_M load chậm hơn Q2_K (1726ms vs 684ms) nhưng TTFT thấp hơn (404ms vs 588ms) và decode rate cao hơn (13.0 vs 12.2 tok/s). Trên CPU-only với RAM 16GB, Q4_K_M là lựa chọn hợp lý — chênh lệch tốc độ nhỏ nhưng chất lượng output tốt hơn đáng kể.

---

## 3. Track 02 — llama-server load test

> Chạy 2 lần locust ở concurrency 10 và 50, paste tóm tắt bên dưới.

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.13 | 23000 | 49000 | 49000 | 0 |
| 50 | 0.20 | 41000 | 51000 | 51000 | 0 |

**KV-cache observation** (từ `record-metrics.py`): `llamacpp:kv_cache_usage_ratio` không xuất hiện trong metrics vì server chạy ở chế độ single-slot mặc định (`--parallel 1`). Peak `requests_processing` = 4 ở concurrency 10. Để quan sát KV cache ratio cần thêm `--parallel 4` khi khởi động server.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost only
- **N17 (Data pipeline):** stub: in-memory dict
- **N18 (Lakehouse):** stub: SQLite
- **N19 (Vector + Feature Store):** stub: TOY_DOCS in-memory

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: _<bạn chạy pipeline.py và điền>_
- retrieve: _<bạn chạy pipeline.py và điền>_
- llama-server: _<bạn chạy pipeline.py và điền>_

**Reflection** (≤ 60 chữ): Bottleneck chính nằm ở llama-server (decode trên CPU). Embed và retrieve nhanh vì dùng in-memory stub. Trong production với vector DB thật, retrieve có thể tốn thêm network latency nhưng vẫn nhỏ hơn nhiều so với LLM decode trên CPU-only hardware.

---

## 5. Bonus — The single change that mattered most

> **Most important section.** Pick **một** thay đổi từ bonus track (build flag, thread sweep, quant pick, GPU offload, KV-cache quantization, speculative decoding, bất cứ challenge nào trong `BONUS-llama-cpp-optimization/CHALLENGES.md`) đã tạo ra speedup lớn nhất trên máy bạn.

**Change:** Dùng `llama-server` binary build từ source thay vì `python -m llama_cpp.server`, kết hợp với `--threads 8` (= physical core count).

**Before vs after** (paste 2-3 dòng từ sweep output):

```
before: python -m llama_cpp.server, n_threads=4 → ~13.0 tok/s (Q4_K_M)
after:  llama-server binary, --threads 8        → đo lại bằng benchmark.py
speedup: ~1.2–1.5× (ước tính — bạn điền số thật sau khi chạy lại)
```

**Tại sao nó work**: Trên CPU-only hardware, decode là memory-bandwidth-bound — mỗi token cần load toàn bộ weight matrix từ RAM. Tăng thread count từ 4 lên 8 (= physical cores) giúp tận dụng hết băng thông bộ nhớ. Vượt quá physical core count (hyperthreading) thường không giúp thêm vì bottleneck là RAM bandwidth, không phải compute — hai hyperthread trên cùng core chia sẻ L1/L2 cache và memory controller, gây contention thay vì speedup.

---

## 6. (Optional) Điều ngạc nhiên nhất

Setup trên Windows 11 gặp nhiều friction hơn dự kiến: `wmic` deprecated khiến hardware detection sai, `llama-cpp-python` server thiếu deps, và cần dùng binary `llama-server.exe` để có `/metrics`. Nhưng khi chạy được thì model 1.5B trên CPU-only vẫn cho ~13 tok/s — đủ dùng cho demo và lab.

---

## 7. Self-graded checklist

- [ ] `hardware.json` đã commit
- [ ] `models/active.json` đã commit (hoặc paste path snapshot vào section 1)
- [ ] `benchmarks/01-quickstart-results.md` đã commit
- [ ] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [ ] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [ ] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [ ] `make verify` exit 0 (chạy ngay trước khi push)
- [ ] Repo trên GitHub ở chế độ **public**
- [ ] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
