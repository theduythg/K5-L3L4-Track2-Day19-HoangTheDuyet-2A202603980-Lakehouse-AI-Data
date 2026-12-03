# Báo cáo cá nhân — Lab 19: Lakehouse và quản lý dữ liệu AI có phiên bản

## 1. Thông tin

- **Họ và tên:** Hoàng Thế Duyệt
- **MSSV:** 2A202603980
- **Lớp:** K5 · L3/L4 · Track2 · Day19
- **Repo bài nộp:** `K5-L3L4-Track2-Day19-HoangTheDuyet-2A202603980-Lakehouse-AI-Data`
- **Commit được nộp:** `85a5227` (code) · `35c892f` (results) · nhánh `theduythg/dev`
- **Môi trường thực tế:** Python `3.11.9`, Windows, `pytest==8.4.2`, `numpy==2.0.2`

## 2. Tóm tắt cách làm

Bài làm hoàn thiện đầy đủ 7 hàm TODO (5 milestone Core M1–M5 và Stretch S1) trong `../../lab/src/template.py` trên bộ dữ liệu tổng hợp LogiX-VN (`logix_corpus_v1.json`, `logix_corpus_v2_update.json`, `logix_recalled_chunk.json`) mà không chỉnh sửa `lakehouse_engine.py`, dữ liệu gốc hay bộ test.

Các điểm chính đã triển khai:
- **Ghim run manifest & Time Travel (M1):** Tạo hợp đồng tái lập JSON ghim `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`, đọc lại snapshot cũ sau khi bảng đã cập nhật lên v2 mà không làm rollback `current_snapshot_id`.
- **Phân tách Direct Path và Catalog (M2):** Kiểm chứng `DirectPathTableReader` chỉ đọc và chặn ghi (`PermissionError`), trong khi `LocalIcebergCatalog` thực hiện commit atomic qua `os.replace`.
- **Xóa logic vs xóa vật lý (M3):** Quan sát 3 pha `logical_delete` → `expire_snapshots(keep_last=1)` → `remove_orphan_files()` để thấy file chỉ bị xóa khỏi đĩa ở bước cuối.
- **Re-embed gia tăng theo content hash (M4):** Dùng khóa `(chunk_hash, model_id, dimension)` để tái sử dụng vector không đổi và giữ song song `64d` và `128d` khi cutover.
- **Partition Pruning (M5) & Stretch v2→v3 (S1):** Phân vùng `bucket(4, depot_id)` + `truncate(2, region)` và mô phỏng nâng cấp v2 → v3 với `_row_id` và Puffin Deletion Vector sidecar (`puffin/dv-*.json`).

**Giới hạn mô phỏng:** Engine dùng JSON/JSONL cục bộ mô phỏng các khái niệm Iceberg v2/v3 (không phải file Parquet/Avro/Puffin nhị phân chuẩn cho DuckDB/Spark đọc trực tiếp) và `DeterministicMrlEmbedder` tạo vector xác định từ hash chứ không chạy model Qwen thực tế.

## 3. Kết quả và bằng chứng

- **Code bài làm:** `../../lab/src/template.py`
- **Kiểm tra file khóa:** `python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`
- **Log Core:** `../../lab/results/pytest-core.txt` (`8 passed, 2 deselected in 1.63s`)
- **Log Edge & Frozen:** `../../lab/results/pytest-edge.txt` (`20 passed in 8.80s`)
- **Log Stretch:** `../../lab/results/pytest-stretch.txt` (`2 passed, 8 deselected in 0.87s`)
- **Run Manifest M1:** `../../lab/results/run_manifest.json` (`snapshot_id: 1001`)

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M1 passed, log tại `../../lab/results/pytest-core.txt`) và smoke run `template.py` (`read_did_not_rollback=True`).
- **Hành vi quan sát & giải thích:** Sau khi nạp `logix_corpus_v1.json` tạo `snap_v1` (`1001`) và ghi `run_manifest.json`, bảng được cập nhật `logix_corpus_v2_update.json` tạo `snap_v2`. Khi đọc ngược `run_manifest.json` và gọi `table.read_rows(snapshot_id=manifest["snapshot_id"])`, `CHUNK-COD-01A` trả về chính sách cũ `1.5%` (với đủ 8 `chunk_hash`), trong khi `table.read_rows()` trả về `2.0%` và `table.current_snapshot_id` vẫn giữ nguyên ở `snap_v2`.

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test M2 passed, log tại `../../lab/results/pytest-core.txt`) và smoke run (`direct_write_blocked=True`).
- **Hành vi quan sát & giải thích:** `DirectPathTableReader(table.metadata_path)` đọc được 8 dòng từ metadata nhưng ném `PermissionError` khi gọi `write_rows`. Khi mở lại bảng qua `LocalIcebergCatalog.load_table`, lệnh `append_rows` thêm chunk thứ 9 thành công và `snapshot_id` tăng lên so với trước khi ghi.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M3 passed, log tại `../../lab/results/pytest-core.txt`) và smoke run (`exists_after_delete=True | exists_after_purge=False`).
- **Hành vi quan sát & giải thích:**
  1. Sau `logical_delete(["CHUNK-RECALL-01"])`: bản `latest` không còn chunk thu hồi (`present_in_latest=False`), nhưng đọc `snap_before_delete` vẫn thấy (`present_in_prior_snapshot=True`) và file vật lý `recall_file.exists()` vẫn là `True`.
  2. Sau `expire_snapshots(keep_last=1)`: đọc `snap_before_delete` qua catalog ném `KeyError` (`prior_snapshot_readable_after_expire=False`), nhưng file vật lý trên đĩa vẫn còn (`True`).
  3. Sau `remove_orphan_files()`: file mồ côi mới bị xóa khỏi đĩa (`physical_file_exists_after_orphan_cleanup=False`).

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M4 passed, log tại `../../lab/results/pytest-core.txt`) và smoke run (`initial=8 | incremental=2`).
- **Hành vi quan sát & giải thích:** Lần đầu nhúng `v1` ở `64d` gọi embedder 8 lần. Khi cập nhật `v2` ở `64d`, chỉ có 2 chunks đổi `chunk_hash` nên chỉ gọi embedder 2 lần. Khi cutover lên `128d`, gọi thêm 8 lần và giữ nguyên toàn bộ các hàng `64d` trong danh sách kết quả (`output = list(existing_embeddings)`), tạo tổng cộng 18 hàng vector (10 hàng `64d` + 8 hàng `128d`).

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test M5 passed, log tại `../../lab/results/pytest-core.txt`) và smoke run (`files_pruned=3`).
- **Hành vi quan sát & giải thích:** Nhóm 8 chunks của `v1` theo 4 `depot_id` (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`) và `append_rows` thành 4 file riêng trên bảng có `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, tầng Manifest bỏ qua 3/4 file không khớp (`files_pruned=3`, `files_scanned=1`) và trả về đúng `["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m stretch` (2 test stretch passed, log tại `../../lab/results/pytest-stretch.txt`) và smoke run (`format_version=3`).
- **Hành vi quan sát & giải thích:** Tạo bảng v2 với 8 dòng (`snap_v2`), gọi `upgrade_to_v3()` nâng `format-version` lên `3`, rồi xóa `CHUNK-SLA-04B` (`snap_v3`). Engine tạo tệp sidecar JSON mô phỏng Puffin Deletion Vector trong `puffin/dv-*.json`, đọc được song song 8 dòng ở `snap_v2` và 7 dòng ở `snap_v3` (tất cả đều có trường `_row_id`).

## 4. Quyết định kỹ thuật

- **Giữ nguyên các hàng cũ trong `reembed_incremental` (`output = list(existing_embeddings)`):** Thay vì ghi đè hoặc chỉ trả về các vector của dimension mới, hàm giữ lại toàn bộ bản ghi cũ để khóa `(chunk_hash, model_id, dimension)` hỗ trợ hai chiều `64d` và `128d` tồn tại song song trong giai đoạn cutover. Đánh đổi là dung lượng lưu trữ tăng tạm thời cho đến khi hoàn tất chuyển đổi.
- **Tách `append_rows` theo từng `depot_id` trong M5:** Nếu nạp cả 8 chunks trong 1 lần gọi, mọi dòng nằm chung 1 file nên `explain_pruning` không thể loại file. Tách theo `depot_id` tạo 4 data files riêng biệt giúp Manifest lưu partition summary chính xác cho từng phân vùng.
- **Phân biệt với Production:** Trong Apache Iceberg thực tế, metadata dùng Avro/Parquet và Puffin dùng định dạng nhị phân chuẩn, Catalog sử dụng REST/Hive/Glue/BigLake để điều phối đa máy chủ; còn engine của lab dùng JSON/JSONL + khóa file cục bộ `os.replace` để mô phỏng cơ chế.

## 5. Khó khăn và cách xử lý

- Khi chạy `pip install` trong môi trường sandbox không có mạng bị lỗi kết nối PyPI (`NewConnectionError`); đã xử lý bằng cách cài đặt `lab/config/requirements.txt` vào `.venv` có kết nối mạng, sau đó chạy toàn bộ kiểm thử cục bộ.
- PowerShell không hỗ trợ cú pháp `&&` như Bash nên các lệnh kiểm tra được tách thành từng lệnh hoặc nối bằng `;`.

## 6. Tự đánh giá và sử dụng AI

- **Tự đánh giá theo `docs/RUBRIC.md`:**
  - CP1 / M1 (25/25): Đạt (`2 passed`, có `run_manifest.json`).
  - CP2 / M2 (10/10): Đạt (`1 passed`).
  - CP3 / M3 (25/25): Đạt (`2 passed`).
  - CP4 / M4 (25/25): Đạt (`2 passed`).
  - CP5 / M5 (15/15): Đạt (`1 passed`).
  - **Tổng điểm chính dự kiến:** 100/100 (đạt điều kiện ≥ 75 và đủ M1, M3, M4).
  - **Bonus Stretch S1:** +5/5 (`2 passed`).
- **Sử dụng AI:** Có sử dụng trợ lý AI để giải thích kiến trúc Lakehouse/Iceberg trong Lab 19, hướng dẫn triển khai các hàm TODO trong `lab/src/template.py`, và hỗ trợ tổng hợp báo cáo từ kết quả chạy test thật. Toàn bộ các lệnh kiểm tra (`check_frozen.py`, `template.py`, `pytest-core`, `pytest-edge`, `pytest-stretch`) đều đã được chạy trực tiếp trên máy và đối chiếu log thực tế.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn và đề bài trong repo: `docs/student_guide.md`, `docs/exercises.md`, `docs/RUBRIC.md`, `docs/SUBMISSION.md`, `lab/src/lakehouse_engine.py`.
