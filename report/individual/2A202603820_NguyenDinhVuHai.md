# Báo cáo cá nhân — Lab 19


## 1. Thông tin

- Họ và tên: Nguyễn Đình Vũ Hải 
- MSSV: 2A202603820
- Lớp: L3L4-Track2
- Repo bài nộp: https://github.com/HaiVuuu/K5-L3L4-Track2-Day19-NguyenDinhVuHai-2A202603820-Lakehouse-AI-Data.git
- Commit được nộp: `928a42e` *(cập nhật lại bằng `git rev-parse --short HEAD` sau khi commit bài làm)*
- Python, hệ điều hành và phiên bản dependency thực tế: `Python 3.11.9`, `Windows`, `pytest==8.4.2`, `numpy==2.0.2` (cài trong `.venv`)

## 2. Tóm tắt cách làm

Trong [lab/src/template.py](../../lab/src/template.py), tôi đã hoàn thiện cả 5 milestone core (TODO 1–6) và phần mở rộng Stretch S1 (TODO 7):
- **Ghim Run Manifest & Time Travel (M1):** Tạo `run_manifest.json` ghi nhận `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`; sau khi cập nhật bảng lên v2, đọc lại đúng snapshot v1 từ manifest mà không làm thay đổi `current_snapshot_id`.
- **Direct Path vs. Catalog (M2):** Kiểm chứng `DirectPathTableReader` chỉ đọc được metadata và chặn ghi (`PermissionError`), còn `LocalIcebergCatalog` ghi atomic qua CAS tạo snapshot mới.
- **Xóa logic và xóa vật lý (M3):** Ghi chunk thu hồi ở file riêng, thực hiện `logical_delete`, `expire_snapshots(keep_last=1)` và `remove_orphan_files()` để quan sát vòng đời tồn tại của file vật lý.
- **Incremental Re-Embed (M4):** Dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để bỏ qua các chunk không đổi và giữ song song cả vector `64d` và `128d` khi cutover.
- **Partition Pruning (M5) & Upgrade v2→v3 (S1):** Tách dữ liệu thành 4 file theo `depot_id` với `bucket(4, depot_id)` và `truncate(2, region)` để bỏ qua file không khớp; nâng bảng lên `format-version: 3` tạo sidecar deletion vector (`puffin/dv-*.json`) và `_row_id`.
- **Giới hạn mô phỏng:** Engine dùng JSON/JSONL cục bộ mô phỏng khái niệm Iceberg v2/v3 (không tạo file Parquet/Puffin nhị phân chuẩn cho DuckDB/Spark); `DeterministicMrlEmbedder` tạo vector xác định từ hash token để đếm số lần gọi chứ không chạy model Qwen thật.

## 3. Kết quả và bằng chứng

Code bài làm: [../../lab/src/template.py](../../lab/src/template.py)  
Log kiểm thử và manifest:
- [../../lab/results/pytest-core.txt](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected`)
- [../../lab/results/pytest-edge.txt](../../lab/results/pytest-edge.txt) (`20 passed`)
- [../../lab/results/pytest-stretch.txt](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected`)
- [../../lab/results/run_manifest.json](../../lab/results/run_manifest.json)

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → `2 passed, 8 deselected`.
- **Bằng chứng:** [../../lab/results/run_manifest.json](../../lab/results/run_manifest.json), [../../lab/results/pytest-core.txt](../../lab/results/pytest-core.txt).
- **Kết quả quan sát:** `snap_v1 = 1001`, `snap_v2 = 1002`. Sau khi đọc Time Travel theo `snapshot_id` trong `run_manifest.json`, `historical_cod_text` trả về chính xác mức phí `1.5%` của v1, `latest_cod_text` trả về `2.0%` của v2, `current_snapshot_after_time_travel = 1002` và `read_did_not_rollback = True` (đọc quá khứ không làm rollback bảng).

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` → `1 passed` (nằm trong `8 passed` ở [../../lab/results/pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả quan sát:** `direct_read_count = 8`, `direct_write_blocked = True` (bị chặn bởi `PermissionError` khi gọi `DirectPathTableReader.write_rows`). Khi ghi thêm 1 chunk qua `LocalIcebergCatalog`, `catalog_count_after_write = 9` và `catalog_snapshot_advanced = True`.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` → `2 passed` (nằm trong [../../lab/results/pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả quan sát:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False`, `present_in_prior_snapshot = True`, `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: đọc snapshot cũ qua catalog báo `KeyError` (`prior_snapshot_readable_after_expire = False`), nhưng `physical_file_exists_after_expire_before_orphan = True`.
  - Sau `remove_orphan_files()`: `physical_file_exists_after_orphan_cleanup = False`, file mồ côi bị xóa khỏi đĩa (`removed_orphan_files = ['data/part-a6f916f64c.jsonl']`).

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` → `2 passed` (nằm trong [../../lab/results/pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả quan sát:** `initial_embed_calls = 8` (v1 ở 64d), `incremental_embed_calls = 2` (v2 ở 64d chỉ nhúng 2 chunk đổi nội dung), `cutover_dim128_calls = 8` (v2 ở 128d). Tổng số hàng vector là `total_embedding_rows = 18` (`8 + 2 + 8`) và `has_both_dim64_and_dim128 = True`, giữ song song cả 2 dimension khi cutover.

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` → `1 passed` (nằm trong [../../lab/results/pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả quan sát:** Bảng phân vùng theo `bucket(4, depot_id)` và `truncate(2, region)` có `total_files = 4`. Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, hệ thống chỉ quét `files_scanned = 1`, bỏ qua `files_pruned = 3` (≥ 2 file) ngay ở tầng manifest và trả về đúng `matched_chunk_ids = ['CHUNK-COD-01A', 'CHUNK-COD-01B']`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` → `2 passed, 8 deselected` ([../../lab/results/pytest-stretch.txt](../../lab/results/pytest-stretch.txt)).
- **Kết quả quan sát:** `format_version_after_upgrade = 3`, `v2_snapshot_count = 8`, `v3_snapshot_count = 7`, `puffin_dv_created = True` (tạo sidecar JSON `puffin/dv-*.json` mô phỏng deletion vector), `row_ids_present = True` (các dòng đều có `_row_id`). Điểm +5 tách riêng ngoài 100 điểm core.

## 4. Quyết định kỹ thuật

- **Quyết định:** Trong `reembed_incremental` (M4), dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` và sao chép toàn bộ `existing_embeddings` trước khi nối thêm vector mới.
  - **Đầu vào / Đầu ra:** Đầu vào là danh sách `chunks`, `existing_embeddings`, `embedder`, `model_id`, `dimension`; đầu ra là danh sách đầy đủ các hàng vector cũ + mới.
  - **Đánh đổi:** Giữ lại vector cũ làm tăng dung lượng lưu trữ tạm thời khi chuyển đổi (18 hàng thay vì 8 hàng), nhưng đảm bảo không phải nhúng lại chunk không đổi (tiết kiệm 6/8 lần gọi ở v2) và giúp hệ thống phục vụ song song cả 64d lẫn 128d trong quá trình cutover không gián đoạn.
- **Phân biệt với production:** Trong production, Iceberg lưu dữ liệu dạng Parquet/ORC, dùng catalog phân tán (REST/Glue/Hive) với locking/CAS trên object storage và deletion vector nhị phân theo chuẩn Puffin; còn trong lab, `lakehouse_engine.py` mô phỏng các cơ chế này bằng JSON/JSONL và khóa file cục bộ.

## 5. Khó khăn và cách xử lý

- **Môi trường Python thiếu thư viện:** Ban đầu chạy Python hệ thống báo `ModuleNotFoundError: No module named 'numpy'`. Cách xử lý: tạo môi trường ảo `.venv`, cài đặt đúng `lab/config/requirements.txt` (`pytest==8.4.2`, `numpy==2.0.2`), sau đó chạy kiểm tra `python lab/tools/check_frozen.py` (`17/17` OK) và chạy lại toàn bộ các bộ test qua `.venv\Scripts\python.exe`.

## 6. Tự đánh giá và sử dụng AI

### Tự đánh giá theo Rubric

Đối chiếu với [docs/RUBRIC.md](../../docs/RUBRIC.md):

| Tiêu chí | Điểm tối đa | Tự đánh giá | Trạng thái & bằng chứng đối chiếu |
|---|---:|---:|---|
| CP1 / M1 — Time Travel và Run Manifest | 25 | 25 | Đạt: tạo `run_manifest.json` ghim `snap_v1 = 1001`, đọc lại `1.5%` ở v1 và `2.0%` ở v2, `read_did_not_rollback = True` (`pytest-core.txt`, `run_manifest.json`). |
| CP2 / M2 — Direct Path và Catalog | 10 | 10 | Đạt: `DirectPathTableReader` đọc 8 dòng và chặn ghi (`PermissionError`), ghi dòng thứ 9 qua `LocalIcebergCatalog` thành công (`pytest-core.txt`). |
| CP3 / M3 — Delete-But-Still-There | 25 | 25 | Đạt: kiểm chứng đủ 3 bước `logical_delete`, `expire_snapshots(keep_last=1)` và `remove_orphan_files()` (`pytest-core.txt`). |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | 25 | Đạt: số lần gọi `8 → 2 → 8`, tổng `18` hàng vector giữ song song `64d` và `128d` (`pytest-core.txt`). |
| CP5 / M5 — Partition Pruning | 15 | 15 | Đạt: tách 4 file theo `depot_id`, lọc `HN-CG` quét `1` file và bỏ qua `3` file (≥ 2), trả đúng 2 chunk (`pytest-core.txt`). |
| **Tổng điểm chính (Core)** | **100** | **100** | Đạt điều kiện bắt buộc (≥ 75/100 và hoàn thành M1, M3, M4); `check_frozen.py` (`17/17` OK), `pytest-edge.txt` (`20 passed`). |
| Stretch S1 — v2→v3 (tùy chọn) | +5 | +5 | Đạt: nâng lên `format-version: 3`, tạo sidecar `puffin/dv-*.json` và `_row_id`, đọc v2 `8` dòng / v3 `7` dòng (`pytest-stretch.txt`). |

- **Phần chưa đạt / lưu ý trước khi nộp:** Chưa có tiêu chí kỹ thuật nào chưa đạt

### Sử dụng AI

- Công cụ AI đã dùng: Antigravity (trợ lý AI trong IDE).
- Mục đích sử dụng: dùng AI để hỏi giải thích khái niệm bài lab, gợi ý hướng xử lý cho các TODO 1–7 trong `lab/src/template.py`, hỗ trợ kiểm tra lỗi và đối chiếu checklist nộp bài; tôi tự rà soát code, tự chạy các bộ kiểm thử xuất log vào `lab/results/` và tự hoàn thiện nội dung báo cáo.
- Cách tôi tự kiểm chứng: Tôi tự đọc lại code trong `template.py`, tự chạy lại các lệnh `check_frozen.py`, `test_lab.py` (core, edge, stretch), đối chiếu số liệu trong `lab/results/` và đảm bảo hiểu rõ cơ chế để trả lời vấn đáp tại lớp.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn và quy định trong repo: [docs/student_guide.md](../../docs/student_guide.md), [docs/exercises.md](../../docs/exercises.md), [docs/CHECKPOINTS.md](../../docs/CHECKPOINTS.md), [docs/RUBRIC.md](../../docs/RUBRIC.md), [docs/RULES.md](../../docs/RULES.md).
- Cú pháp đối chiếu DuckDB Iceberg: [docs/references/duckdb/iceberg_duckdb_reference.sql](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
