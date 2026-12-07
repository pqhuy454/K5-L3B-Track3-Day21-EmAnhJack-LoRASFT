# TASK · Chia việc LAB 21 (nhóm 2 người, đường LogiX, Colab T4)

Ký hiệu: **Người 1** = trưởng nhóm, chủ repo. **Người 2** = thành viên còn lại. Điền tên và MSSV vào `TEAM.md` khi có.
Quy tắc nền: mỗi file chỉ một người sửa. Mỗi người làm trên nhánh riêng (`p1/...`, `p2/...`), Người 1 merge vào `main`. Số liệu chỉ lấy từ `results/`.

## Phân công tổng quan

| Hạng mục | Người 1 | Người 2 |
|---|---|---|
| Setup repo, môi trường, Colab | ✅ | hỗ trợ kiểm tra |
| CP1 Mask audit + nhận xét | ✅ làm | đọc và phản biện nhận xét |
| CP2 Train (Colab T4) | ✅ làm | đọc 10 row PASS ngẫu nhiên để kiểm dữ liệu |
| CP3 So sánh + regression | chạy `3_compare.py` bản chính thức | ✅ chuẩn bị, chạy `--limit` thử, phân tích `summary.md` |
| CP4 Export GGUF + round-trip | | ✅ làm |
| REPORT §1, §2 | ✅ | |
| REPORT §3, §4, §5 | | ✅ |
| TEAM.md, tên repo, nộp LMS | ✅ phần chung và mục của mình | ✅ mục của mình |
| Bonus | sweep r × lr (+5) | q_proj/v_proj (+3) và `--no-template-kwargs` (+2) |
| `verify.py`, commit cuối | ✅ | kiểm lại chéo |

Cả hai phải giải thích được toàn bộ bài khi GV hỏi (RULES.md).

## Người 1 · Trưởng nhóm

**File sở hữu:** `TEAM.md` (phần bảng chung + mục mình), `submission/mask_audit.md`, `results/mask_audit.json`, `submission/REPORT.md` (header, §1, §2), `adapters/` (không commit).

1. Setup: `pip install -r requirements.txt`, `python -m pytest -q tests` (kỳ vọng 43 test pass), mở `notebooks/Lab21_colab.ipynb` với Runtime T4 GPU.
2. **CP1:** chạy `python steps/1_mask_audit.py` và `--mode everything`. Viết 3–5 câu nhận xét vào cuối `mask_audit.md` (vì sao tool result bị loại, % token tính loss, prefix assert), xoá dòng `<!-- auto -->`.
3. **CP2:** `python steps/2_train.py --smoke` rồi `python steps/2_train.py`. Ghi lại config (r=16, α=32, all-linear, lr 2e-4, 1 epoch), số row, thời gian train. Đẩy adapter lên HF hoặc Drive, lấy link.
4. Chạy `python steps/3_compare.py --adapter adapters/n21-lora` bản chính thức (hoặc giao Người 2 chạy nếu Colab của họ rảnh; chỉ một người chạy mỗi lần).
5. Bonus sweep: `--r 4/16/64` và `--lr 5e-5/2e-4/5e-4`, mỗi lần đổi một thứ. Tự lập bảng kết quả từ `results/`.
6. Điền REPORT header, §1, §2. Điền TEAM. Chạy `python verify.py`, commit cuối, nộp link LMS.

**Nghiệm thu:** `verify.py` có hai dòng `PASS 1 · …`. Smoke run chạy hết. `adapter_config.json` tồn tại. Giải thích được vì sao không chọn adapter theo loss.

## Người 2 · Thành viên

**File sở hữu:** `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md`, `results/export.json` (nếu Người 2 là người chạy lệnh), `submission/REPORT.md` (§3, §4, §5), mục cá nhân trong `TEAM.md`.

1. Trong lúc chờ adapter của Người 1: đọc `labkit/evaluate.py`, `labkit/data.py`, `logix/tasks.py` để hiểu pass^k, token / solved, checker. Thử `python steps/3_compare.py --adapter <adapter của GV> --label recorded --limit 5` để kiểm môi trường. Không ghi đè `results/` chính thức bằng run thử, hoặc đổi tên run thử trước khi commit.
2. **CP3:** khi có adapter live, chạy hoặc phối hợp chạy `3_compare.py`. Đọc `summary.md`, ghi bảng REPORT §3: base (prompt tốt nhất) vs adapted, pass^k, token / solved, regression SQL (base → adapted). Viết kết luận phản ánh đúng số, kể cả khi adapter thua.
3. **CP4:** `python steps/4_export.py --adapter adapters/n21-lora --limit 30`. Điền REPORT §4: file, MB, pass^k trước và sau export, nói rõ chat template có trong GGUF không, có mất điểm không. Lấy link GGUF (HF/Drive).
4. Bonus:
   - `--target q_proj,v_proj` so với all-linear ở số tham số tương đương (+3).
   - Export với `--no-template-kwargs` và giải thích điểm thay đổi (+2).
5. REPORT §5: nêu giới hạn thật (60 task dev, k=3, một seed, Colab T4, thời gian chạy khác nhau). Ghi dòng "Công cụ AI đã dùng".
6. Điền mục cá nhân trong `TEAM.md`, nộp link LMS.

**Nghiệm thu:** `verify.py` báo base và adapted cùng task IDs, ít nhất 2 prompt mode, có regression, có nhãn live/recorded. Hai số pass^k trong REPORT khớp `compare.json`. `export.json` có ít nhất 2 file.

## Điểm phụ thuộc và thứ tự

```text
Người 1: setup → CP1 → CP2 (adapter) ──┐
                                       ├→ CP3 → CP4 → REPORT §3–§4 (Người 2)
Người 2: đọc code, thử recorded ───────┘
Cuối: REPORT hoàn chỉnh → verify.py → commit → mỗi người nộp LMS
```

- Chặn: Người 2 cần adapter của Người 1 cho CP3/CP4 chính thức. Nếu Người 1 trễ, dùng adapter của GV với nhãn `recorded` và ghi rõ trong REPORT.
- Colab T4 chỉ chạy một job GPU một lúc. Hai người thống nhất lịch dùng GPU trước khi chạy.
- Mọi lệnh chạy GPU do mỗi người tự chạy và tự kiểm kết quả.

## Mốc thời gian (điều chỉnh theo ngày lab thật)

| Mốc | Việc | Người |
|---|---|---|
| Trước buổi | Setup, pytest, thử notebook Colab | 1 và 2 |
| Giờ 0:15 | CP1 xong | 1 |
| Giờ 1:00 | CP2 xong, adapter có link | 1 |
| Giờ 1:25 | CP3 xong | 2 (hoặc 1) |
| Giờ 1:45 | CP4 xong, bản đầu đẩy lên repo (12:45–13:00) | 2 |
| Trước 23h59 | REPORT, TEAM đủ, bonus, `verify.py`, nộp LMS | 1 và 2 |

## Checklist chéo trước khi nộp

- [ ] `python verify.py` không còn `FAIL`
- [ ] Không còn `[điền …]` trong REPORT, TEAM; không còn `<!-- auto -->` trong mask_audit
- [ ] Hai số pass^k trong REPORT khớp `results/compare.json`
- [ ] Nhãn live/recorded đúng sự thật
- [ ] `results/` đã commit, adapter và GGUF không commit
- [ ] Link adapter và GGUF mở được khi đăng xuất
- [ ] Tên repo đúng mẫu nhóm; GV/TA truy cập được
- [ ] Hai người cùng nộp link LMS
