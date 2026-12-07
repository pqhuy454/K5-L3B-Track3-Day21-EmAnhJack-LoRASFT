# LAB 21 · Nhóm

Tên nhóm: EmAnhJack · Lớp: L3B · Repo: https://github.com/pqhuy454/K5-L3B-Track3-Day21-EmAnhJack-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Phạm Quốc Huy (trưởng nhóm) | 2A202603897 | Setup, mask audit (CP1), train (CP2), so sánh (CP3), REPORT §1–§3, §5 | có |
| 2 | Trần Bảo Long | 2A202604012 | Export GGUF (CP4), REPORT §4, bonus | có |

Nhóm 1 người chỉ cần điền dòng 1. Xoá các dòng không dùng.

# Cá nhân

Mỗi thành viên có một mục, đặt tên theo mẫu `## HoVaTen-MSSV` (không dấu).

## PhamQuocHuy-2A202603897

- Checkpoint đã làm: CP1, CP2, CP3
- Đã làm gì: Dựng môi trường Colab T4, chạy mask audit và viết nhận xét, train adapter LoRA (r=16, α=32, all-linear, 1 epoch, 1,040 row) rồi chạy so sánh base và adapted trên 60 dev task với k=3. Điền REPORT §1–§3 và §5, và viết TASK.md.
- Đóng góp: 60%

## TranBaoLong-2A202604012

- Checkpoint đã làm: CP4
- Đã làm gì: Kiểm tra môi trường (`pytest`) và dữ liệu train, thực hiện export adapter sang GGUF (`n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) và đánh giá round-trip trên 30 dev tasks qua `llama-server` (`results/export.json`, `results/export-n21-*.json`), viết REPORT §4, hoàn thiện `REPORT.md` và chạy `verify.py` kiểm tra toàn bộ bài nộp.
- Đóng góp: 40%
