# LAB 21 · Báo cáo (1 trang)

Nhóm: Mai Văn Thành (cá nhân) · Máy: Colab T4 (fp16) cho train và §3, RTX 3050 local cho export §4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-MaiVanThanh-2A202603696-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1DPFWT8ldSZhJ1UcBYlb422TSva3j5MP3?usp=sharing · Link GGUF: https://drive.google.com/drive/folders/1Il_JK8as7RJzkFgf0SQm2UDhqS06SQW6?usp=drive_link (n21-f16, n21-Q8_0, n21-Q4_K_M) · Công cụ AI đã dùng: Claude Code (đọc yêu cầu, kiểm tra deliverable, soạn báo cáo từ số trong `results/`)

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) được tính loss: 37/1194 token (~3%). System prompt, câu của user, các tool call ở lượt trước và toàn bộ `<tool_response>` đều bị mask. Tool result là lời của thế giới (database trả về), không phải của model. Nếu học nó, model sẽ tự bịa kết quả tool thay vì dừng lại chờ. Mỗi quyết định được tách thành một dòng, nên prompt lúc inference luôn là prefix của text train. Nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt đạt điều này.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear (attention + MLP), lr 2e-4, 1 epoch, effective batch 8 (2 × accum 4), max_length 1536, seed 21. Contract train: `tool`. 10,092,544 tham số train được (1.67%) · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng, mỗi quyết định một dòng; 1,118,648 token, 3.1% supervised) · thời gian: 11.4 phút (684.5 s, 130 step trên T4, theo `train_meta.json` của adapter).
Split theo `task_id`: 360 task tool train, 60 task tool dev. Task dev không vào train (script `assert`). Loss giảm từ 0.646 (step 5) xuống 0.0036 (step 130), và đã dưới 0.01 từ khoảng step 30. Con số này chỉ cho thấy model chép lại được định dạng của 3% token supervised, không cho biết nó gọi đúng tool trên task chưa thấy. Vì vậy chúng tôi không chọn hay kết luận về adapter theo loss, mà theo pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev của contract tool, tất cả run gắn nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.97 | 3418 |
| regression: contract còn lại (sql, few-shot) | base → adapted | 0.17 → 0.23 | |

Base zero-shot chỉ đạt pass^k 0.07, nên baseline được chọn là few-shot (0.27). Kết luận: adapter (prompt zero) thắng rõ prompt mạnh nhất của base trên contract tool, pass^k từ 0.27 lên 0.97 (pass^1 từ 0.30 lên 0.98). Token cho mỗi task giải được giảm khoảng 3.9 lần (13283 → 3418), vì không cần ví dụ few-shot trong prompt và ít lượt hỏng hơn. Trên SQL, contract không được train, adapter không làm hỏng mà còn tăng nhẹ (0.17 → 0.23, format 0.68 → 0.86). Tuy vậy, với 60 task và k=3, mức chênh +0.07 có thể nằm trong nhiễu, nên chúng tôi chỉ kết luận là "không thấy regression", không nói là "SQL tốt lên".

## 4 · Export
Chạy lại 30 task dev đầu tiên của contract tool (`--limit 30`), k=3, prompt zero, qua `llama-server --jinja` (llama.cpp b12977, bản CUDA, máy local RTX 3050 6 GB). Tất cả run gắn nhãn `live`. Điểm trước export được tính lại trên đúng 30 task đó.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Bản f16 và Q8_0 giữ nguyên điểm (pass^k 0.97, pass^1 0.99, format 1.00). Bản Q4_K_M mất 1 task trên 30 (pass^k 0.93, pass^1 0.98), format vẫn 1.00. Với 30 task, mức chênh này nhỏ và có thể là nhiễu, nhưng nếu cần an toàn thì nên dùng Q8_0. Chat template nằm trong GGUF (`tokenizer.chat_template`, 4168 ký tự), và server dùng chính template đó (`--jinja`, có gửi `enable_thinking=false`). Vì format không giảm, template trong GGUF khớp với lúc train.

## 5 · Điều chúng tôi chưa chắc
- Adapter dùng ở §2–§4 là một bản duy nhất, chính là bản trong link Drive (§4 tải lại từ link đó về máy local để export). Có một lần train lại sau đó (cùng config, cùng seed, 11.6 phút) nhưng bản đó bị mất khi Colab reset, không được dùng để chấm hay export.
- Số lượng nhỏ: 60 task dev mỗi contract, k=3, một seed (21), một lần train. Chưa đo phương sai giữa các seed, nên khoảng chênh nhỏ (như regression SQL +0.07) chưa đủ tin cậy.
- Adapter đạt 0.97 trên dev được sinh từ cùng thế giới LogiX và cùng phân phối với train (chỉ khác `task_id`). Đây là held-out theo task, không phải theo miền, nên chưa nói được gì về tác vụ ngoài LogiX.
- Regression chỉ đo một contract (SQL) bằng prompt few-shot. Các năng lực khác của model (hội thoại tự do, suy luận) không được đo.
- Lần train lại có cảnh báo OOM của CUDA allocator trên T4 nhưng vẫn chạy hết 130/130 step. Điều này cho thấy batch 2 đang sát giới hạn VRAM của T4.
