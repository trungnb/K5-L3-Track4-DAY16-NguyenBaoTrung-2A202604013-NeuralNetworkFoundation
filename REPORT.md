# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Mã số:** `2A202604013` · **Seed (in từ `set_student`):** `273307697` (`seed_offset = 0`, `session_tag = 351b05ab`)

## 0. Kết quả
- Accuracy val của bản nộp (`final`): **92,76%** (macro-F1: **91,54%**, biển STOP lớp 14: precision **1,00**, recall **0,99**).
- Số lần chạy trong `runs.csv`: **53** lượt (dự đoán trước: 53/53; sai lệch trung bình thực tế − dự đoán: **+1,5 điểm %**; bất ngờ nhất: **M (sigmoid)** đoán 90,0%, ra 4,65%).

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?

- **Quan sát ở A:** Train (`51,73%`) và val (`43,93%`) cách nhau ít, loss đang giảm và accuracy đang tăng -> mô hình chưa học đủ (underfit); ảnh sai chủ yếu nhầm trong cùng nhóm biển; gradient ổn định.
- **Loss bước 0:** `3,78` so với $\ln 43 = 3,76$ -> khớp, chứng tỏ mạng chưa biết gì, đoán gần đều cho cả 43 lớp -> loại trừ các lỗi sai cơ bản (hàm loss, nhãn, khởi tạo lệch mạnh).
- **Overfit 1 batch (16 ảnh, 200 bước):**
  - Cấu hình A (`normalize=False`): `3,7637 → 3,2958 (bước 50) → 1,4282 (bước 199)` -> không học thuộc được.
  - Bật `normalize=True`: `3,7056 → 0,1321 (bước 50) → 0,0150 (bước 199)` -> học thuộc gần như hoàn toàn.
  - -> Loại trừ lỗi code huấn luyện/backprop, chứng tỏ vấn đề nằm ở thang đo đầu vào.
- **Thống kê đầu vào (`feature_stats`):**
  - HOG (1764 cột): mean `0,019…0,318`, std `0,047…0,205`.
  - Lưới màu (48 cột): mean `0,267…0,390`, std `0,186…0,275`.
  - Thang đo giữa các cột không đồng đều và đều lệch dương -> đề xuất chuẩn hoá đầu vào về phân phối chuẩn (`normalize=True`); chỉ tính mean/std trên tập train để tránh data leakage (và đúng với lúc suy luận ảnh lẻ ngoài thực tế).
- **So sánh B với A:** Bật `normalize=True` kéo train từ `51,73% → 97,43%`, val từ `43,93% → 88,48%` (+44,55 điểm).

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)

| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng | Vì sao |
|---|---|---|---:|---:|---|---|
| A | Khởi điểm | `CONFIG_A` (`normalize=False`, `sgd`, `lr=0.01`, `hid=(128,)`, `ep=10`) | 0.4 *(nhầm thang 0–1)* | 43.93 | Underfit | Chưa học đủ, đầu vào chưa chuẩn hoá nên SGD tiến chậm |
| B | A | `normalize=True` | 80.0 | 88.48 | Ổn, hội tụ nhanh | Chuẩn hoá đầu vào giúp gradient cân bằng hơn -> loss giảm mạnh |
| C (0.9) | B | `momentum=0.9` | 85.0 | 90.93 | Overfit nhẹ (từ ep6) | Momentum tích luỹ quán tính giúp học nhanh, đẩy train chạm 100% sớm |
| C (0.5) | B | `momentum=0.5` | 85.0 | 90.28 | Ổn | Momentum vừa phải, loss giảm mượt hơn B (`val_loss` `0,338`) |
| D | C (0.5) | `lr=1e-4` | 85.0 | 27.49 | Underfit nặng | Bước cập nhật quá nhỏ -> tiến triển quá chậm |
| D | C (0.5) | `lr=1e-3` | 50.0 | 65.06 | Underfit | `lr` còn nhỏ -> 10 epoch chưa học đủ |
| D | C (0.5) | `lr=0.01` | 90.0 | 90.28 | Ổn | Nằm trong vùng `lr` hợp lý cho SGD |
| D | C (0.5) | `lr=0.1` | 90.0 | 91.27 | Tốt, overfit nhẹ | `lr` tối ưu trong dải SGD (`train 100%`, `val_loss` đáy ở ep6) |
| D | C (0.5) | `lr=0.5` | 50.0 | 83.62 | Phân kỳ / nổ loss | `lr` quá lớn -> vọt qua đáy, `val_loss` vọt lên `57,14` |
| E | C (0.5) | `adam` / `adamw` / `rmsprop` (`lr=0.01`) | 85 / 85 / 90 | 86.38 / 86.38 / 85.92 | Mất ổn định / overfit | `lr=0.01` của SGD quá lớn cho optimizer thích nghi (`val_loss` vọt `14,28` và `36,15`) |
| F | C (0.5) | `batch_size=16` / `1024` | 85.0 / 85.0 | 90.90 / 71.94 | 16: hơi overfit · 1024: underfit | Batch nhỏ cập nhật nhiều bước/epoch nên học nhanh; batch quá lớn ít bước -> chưa học đủ |
| F-lr | F (`bs=16`) | `lr=1e-3` / `lr=0.1` | 85.0 / 85.0 | 90.10 / 63.82 | `1e-3`: ổn · `0.1`: phân kỳ nặng | Batch nhỏ gradient nhiễu hơn -> `lr=0.1` làm nổ loss (`val_loss ~ 5,8e30`) |
| G | C (0.5) | `hidden=(64,)` / `(512,256)` / `(1024,512,256)` | 50 / 85 / 85 | 89.72 / 91.09 / 89.25 | `(64,)` thiếu sức chứa · `(512,256)` tốt | Mạng nhỏ bị giới hạn; `(512,256)` vừa sức dữ liệu; mạng 3 lớp lớn học chậm hơn trong 10ep |
| H | G `(1024,512,256)` | `epochs=20` | 90.0 | 89.97 | Bắt đầu overfit (ep17) | Thêm epoch giúp học kỹ hơn nhưng kéo dài thì train sát 100%, val chững lại |
| M | C (0.5) | 6 lớp `(256,)*6`: `relu` / `tanh` / `sigmoid` | 90.0 | 29.33 / 70.80 / 4.65 | Vanishing gradient (sigmoid) | Sigmoid 6 lớp: tỉ số gradient lớp đầu/cuối `5,53e-05` -> lớp đầu gần như không đổi, val ngang đoán lớp đông nhất (`5,4%`) |
| I | C (0.5) | `dropout=0.2 / 0.4 / 0.5 / 0.6` | 85.0 | 90.36 / 89.95 / 89.90 / 89.43 | `0.2` tăng nhẹ · `≥0.4` tụt | Mạng mốc chỉ 128 nơ-ron -> dropout cao làm mất nhiều dung lượng |
| J | C (0.5) | `weight_decay=1e-4 / 5e-4 / 1e-3` | 85.0 | 90.28 / 90.28 / 90.41 | Ổn, tăng nhẹ ở `1e-3` | Weight decay nhỏ trên SGD thu hẹp nhẹ khoảng cách train–val |
| K | C (0.5) | `scheduler="cosine"` / `"onecycle"` | 85.0 | 88.66 / 90.47 | `cosine` underfit · `onecycle` tốt hơn | Với `lr=0.01` vừa phải, `cosine` giảm lr sớm làm học chậm; `onecycle` tăng rồi hạ nên hội tụ tốt hơn |
| L | C (0.5) | `input_noise=0.1` / `0.01` | 85.0 | 90.21 / 90.31 | Gần như không đổi | Nhiễu nhỏ ở mốc SGD 10ep chưa tạo chênh lệch rõ hơn nhiễu seed |
| X | C (0.5) | `weight_decay=0.5 / 0.1 / 0.01` | 85.0 | 38.17 / 81.78 / 90.44 | `0.5, 0.1` underfit nặng · `0.01` ổn | Weight decay quá lớn ép trọng số sát 0 -> mạng không học nổi đặc trưng |
| E-lr | E (`adamw`) | `lr=1e-3` | 90.0 | 90.75 | Overfit sớm (ep3) | Giảm `lr` xuống `1e-3` hợp với AdamW hơn `0.01` (+4,37 điểm), nhưng train chạm 100% từ ep3 |
| T1 | E-lr | `dropout=0.3` | 92.0 | 90.72 | Đáy `val_loss` giảm (`0,330 → 0,313`) | Dropout giúp giảm overfit ban đầu, nhưng cuối trận `val_loss` vẫn bật lên `0,407` |
| T2 | T1 | `hidden=(512, 256)` | 92.0 | 90.23 | Overfit & dao động mạnh | Ep1 `val_loss` xuống `0,309` nhưng do `lr=1e-3` cố định nên từ ep2→10 bật lên `0,515` |
| T3 | T2 | `scheduler="cosine"` | 92.0 | 92.51 | Cải thiện rõ (+2,28 điểm) | Hạ `lr` mượt ở các epoch cuối -> hết dao động, `val_loss` cuối giảm `0,515 → 0,320` |
| T4 | T3 | `weight_decay=0.01` | 93.0 | 92.76 | Tốt nhất | Bật decoupled weight decay cho AdamW -> giảm overfit thêm, `val_loss` xuống `0,308` |
| T5 | T4 | `label_smoothing=0.1` | 93.0 | 92.66 | Tương đương T4 | Giảm quá tự tin trên 43 lớp; chênh `-0,10` điểm so với T4 (nằm trong nhiễu seed) |
| final | T4 | Chạy lại T4 (`seed_offset=0`) | 93.0 | 92.76 | Ổn định / tái lập khớp | Khớp đúng `92,76%` như T4 -> đóng gói nộp bài |

### 2b. Ba hình đã chọn để trình chiếu
1. **Hình 1 — Underfit (`A`):** Train (`51,73%`) và val (`43,93%`) đều thấp trong khi loss vẫn đang đi xuống -> do đầu vào chưa chuẩn hoá nên SGD học rất chậm -> sửa bằng `normalize=True` (`B` lên `88,48%`).
2. **Hình 2 — Overfit (`T2`):** Ep1 `val_loss` đã xuống `0,309` nhưng từ ep2→10 bật ngược lên `0,515` trong khi train đạt `99,97%` -> do mạng lớn `(512, 256)` chạy AdamW với `lr=1e-3` cố định -> sửa bằng `scheduler="cosine"` (`T3` lên `92,51%`) + `weight_decay=0.01` (`T4` lên `92,76%`).
3. **Hình 3 — Phân kỳ / nổ loss (`F-lr`, `bs=16, lr=0.1`) & Gradient biến mất (`M sigmoid`):**
   - `F-lr` (`bs=16, lr=0.1`): `val_loss` nổ lên `~5,8e30`, val tụt `63,82%` -> do batch nhỏ gradient nhiễu mà `lr` quá lớn -> sửa bằng hạ `lr` xuống `0.01` (`90,90%`).
   - *(Bổ sung)* `M sigmoid`: tỉ số gradient lớp đầu/cuối chỉ `5,53e-05`, val kẹt ở `4,65%` -> do đạo hàm sigmoid nhỏ nhân qua 6 lớp làm gradient biến mất -> sửa bằng ReLU / khởi tạo He hoặc giảm độ sâu.

## 3. Cấu hình cuối
- **Cấu hình `final` (`submission/config.json`):** `normalize=True`, `hidden=(512, 256)`, `activation="relu"`, `optimizer="adamw"`, `lr=0.001`, `dropout=0.3`, `weight_decay=0.01`, `scheduler="cosine"`, `batch_size=128`, `epochs=10`, `input_noise=0.0`, `label_smoothing=0.0`.
- **Lý do chọn từng thành phần:**
  - `normalize=True`: gỡ nút thắt thang đo đầu vào (từ B).
  - `adamw` + `lr=1e-3`: hội tụ nhanh hơn SGD mà không bị nổ như `lr=0.01` ở E.
  - `hidden=(512, 256)`: đủ dung lượng biểu diễn cho 1812 đặc trưng đầu vào (tốt nhất nhánh G).
  - `dropout=0.3`: giảm overfit sớm khi kết hợp mạng rộng.
  - `scheduler="cosine"` + `weight_decay=0.01` *(kỹ thuật nâng cao)*: `cosine` hạ `lr` dần ở cuối giúp tắt hẳn hiện tượng bật `val_loss` ở `T2` (`90,23% → 92,51%`), còn `weight_decay=0.01` phát huy thế mạnh decoupled weight decay của AdamW để đẩy tiếp lên `92,76%` (`val_loss` `0,308`).
- **3 lần chạy tốt nhất (khác cấu hình):**
  1. `T4` / `final`: **92,76%** (`adamw`, `lr=1e-3`, `hid=(512,256)`, `drop=0.3`, `cosine`, `wd=0.01`)
  2. `T5`: **92,66%** (`T4` + `label_smoothing=0.1`)
  3. `T3`: **92,51%** (`T4` với `wd=0.0`)
- **3 lần chạy tệ nhất:**
  1. `M` (`sigmoid`, 6 lớp): **4,65%**
  2. `D` (`lr=1e-4`): **27,49%**
  3. `M` (`relu`, 6 lớp): **29,33%**
- **Phân tích theo lớp (từ ô Precision / Recall / F1):**
  - `accuracy = 92,76%`, `macro-F1 = 91,54%`, biển **STOP (lớp 14)**: precision `1,00`, recall `0,99`.
  - Hai lớp yếu nhất theo F1 là lớp 37 *Go straight or left* (precision `0,85`, recall `0,37`, F1 `0,51`) và lớp 40 *Roundabout mandatory* (precision `1,00`, recall `0,37`, F1 `0,54`) -> các biển mũi tên nền xanh khá hiếm và dễ lẫn với biển chỉ hướng khác. Ngoài ra trên `confusions`, cặp *Speed limit 60* và *80* hay bị nhầm do hình dáng chữ số tương đối giống nhau.

## 4. Điều tôi KHÔNG chắc
- **Nhiễu theo seed:** Chạy Xổ số seed (3 seed) trên cấu hình `CC` dao động **89,84% → 90,28%** (chênh **0,44 điểm**). Vì chênh lệch giữa `T4 (92,76%)` và `T5 (92,66%)` chỉ **0,10 điểm** — nhỏ hơn biên độ nhiễu seed — nên chưa chắc `T4` thật sự hơn `T5` trên tập test.
- **Giới hạn của tập `val`:** Mọi quyết định tinh chỉnh đều chọn theo `val` (3.870 ảnh), nên điểm thực tế trên tập `test` có thể chênh nhẹ.
- **Điều chưa thử:** Chưa chạy Xổ số seed trực tiếp trên `T4`, chưa thử kéo dài `epochs` hoặc tăng `dropout` / thêm `input_noise` trên mốc `T4`.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả
- **Thử 1:** Trên mốc `T4`, chỉ tăng `epochs` từ `10 → 15` hoặc `20` (vì `val_acc` ở `T4` vẫn nhích dần tới ep10: `92,56 → 92,61 → 92,71 → 92,76%` cùng `cosine`) -> dự đoán `val` tăng nhẹ cỡ `+0,3` đến `+0,5` điểm (khoảng `93,1–93,3%`).
- **Thử 2:** Trên mốc `T4`, chỉ tăng `dropout` từ `0.3 → 0.4` hoặc thêm `input_noise=0.05` (do `train_acc` vẫn `100%`) -> dự đoán thu hẹp gap train–val, `val` nhích khoảng `+0,2` điểm.
