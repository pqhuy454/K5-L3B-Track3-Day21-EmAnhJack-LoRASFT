# LAB 21 · Báo cáo (1 trang)

Nhóm: [điền tên thành viên] · Máy: [điền: Colab T4 / GPU / Mac / CPU] · Adapter: [điền: live do nhóm train / recorded của GV]
Đường: [điền: LogiX / tự do: dữ liệu của nhóm, benchmark của nhóm, hay cả hai] · Model: [điền: Qwen3-0.6B hoặc model nhóm chọn]
Repo: [điền tên repo theo SUBMISSION.md] · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: [điền, hoặc "không"]

## 1 · Mask audit
Chỉ quyết định cuối của dòng (`<tool_call>…</tool_call><|im_end|>`) được tính loss: 37/1194 token ở dòng mẫu, 3.1% token toàn bộ tập train (34,400/1,118,648). System prompt, câu hỏi người dùng và mọi tool result nằm trong phần context bị loại khỏi loss, vì tool result là lời của thế giới chứ không phải quyết định của model; train lên nó sẽ dạy model tự bịa observation (mode `everything` tính loss cả tool result, 100% token). Script kiểm tra prompt lúc inference là prefix của text lúc train, nên model học đúng trên cái nó sẽ thấy khi chạy thật.

## 2 · Train
Config: r=16, α=32, target modules all-linear (10,092,544 tham số train), lr 2e-4, 1 epoch, fp16 trên Colab T4 · rows: 1,040 (727 trajectory sau lọc verdict và khử trùng, tách theo `task_id`) · thời gian: 11.7 phút.
Loss giảm từ 0.645 (step 5) xuống khoảng 0.002–0.005 (step 130), nhưng đây chỉ là độ khớp với dòng train, không cho biết model gọi đúng tool trên task mới. Vì vậy chúng tôi không chọn adapter theo loss; kết luận chỉ dựa vào pass^k trên dev task ở mục 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13,283 |
| adapted | zero | 0.97 | 3,446 |
| regression: contract còn lại | base → adapted | 0.17 → 0.13 | |

Kết luận: Trên contract tool-call, adapter thắng rõ prompt mạnh nhất của base (few-shot): pass^k 0.27 → 0.97 trên cùng 60 dev task, và số token tiêu cho mỗi task giải được giảm khoảng 3.9 lần (13,283 → 3,446), vì adapted chạy prompt zero ngắn hơn (1,056 so với 1,920 token/call) và ít lượt hỏng hơn. Cả hai bên đều sinh JSON hợp lệ (format 1.00), nên phần adapter cải thiện là chọn đúng tool và đúng quyết định, không phải cú pháp. Đổi lại, trên contract SQL (không được train) pass^k giảm nhẹ từ 0.17 xuống 0.13 (−0.03, tương đương 2 task trong 60); với cỡ mẫu này chúng tôi không kết luận được là adapter làm hỏng SQL, chỉ có thể nói không thấy cải thiện. Tỉ lệ đúng định dạng SQL tăng từ 0.68 lên 0.88 nhưng điểm đúng không tăng theo.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
- **Cỡ mẫu nhỏ:** 60 dev task mỗi contract, k = 3. Một task chênh lệch bằng khoảng 0.017 pass^k, nên khác biệt regression SQL (−0.03) nằm trong nhiễu; chúng tôi không có khoảng tin cậy.
- **Một seed, một cấu hình:** train một lần (r=16, α=32, lr 2e-4, 1 epoch), sampling temperature 0.7. Chưa lặp lại với seed khác nên chưa biết độ dao động giữa các lần train.
- **Baseline chỉ có zero và few-shot (4 ví dụ):** chưa thử many-shot hay prompt do nhóm tối ưu, nên mức thắng 0.27 → 0.97 là so với hai prompt này, không phải mọi prompt có thể.
- **Phép đo regression yếu:** SQL chạy với prompt few-shot, và base cũng chỉ đạt 0.17, nên có ít chỗ để thấy adapter làm hỏng thêm; không dùng để khẳng định adapter "an toàn" trên mọi thứ không được train.
- **Dữ liệu synthetic:** dev task và checker cùng nguồn LogiX-VN, nên kết quả chưa nói gì về tác vụ thật.
- **Môi trường:** mọi run đều live trên Colab T4 (fp16); thời gian và token/solved phụ thuộc phần cứng và cách gộp batch.
