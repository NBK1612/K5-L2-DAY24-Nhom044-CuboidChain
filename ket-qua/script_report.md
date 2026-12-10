# Báo cáo script · Nhom044 · Day 24

- **Script lead:** KHANH · Script: `ket-qua/checks.py` (6 luật)
- **Đo bằng:** `scripts/script_eval.py`, chạy trên snapshot `_T` và `_K1` của cả 5 phần việc (lượt 2 ↔ `_T`, lượt 3 ↔ `_K1`), không đo trên `_K2`.
- **Số liệu gốc:** `script_eval_r1.json`, `script_eval_r2.json`, `flags_eval_r1.csv`, `flags_eval_r2.csv`.

## 1. Kết luận chính

- Vòng 1: script bắt **15/82 = 18,3%** lỗi người ghi (recall), và **15/154 = 9,7%** cờ khớp đúng dòng audit (precision tối thiểu).
- Luật tốt nhất là **R_DAY**: bắt **10/11 = 90,9%** lỗi E2. Đổi lại, R_DAY gắn 88 cờ, chỉ 10 cờ khớp mã E2 (11,4%).
- **42/154 cờ** trúng đúng hộp mà người kiểm đã ghi lỗi, nhưng với mã khác. Phần lớn là hộp ma trên bụi cây: R_DAY gắn cờ đáy lơ lửng, còn người ghi E6. Tính theo hộp thì **57/154 = 37,0%** cờ chỉ vào hộp có lỗi thật.
- Script **không bắt được E6** (0/43): hộp ma trong dữ liệu này là bụi cây và cột có nhiều điểm, không phải hộp thưa điểm.

## 2. Bộ luật

| Luật | Mã lỗi | Rule ID | Điều kiện gắn cờ | Nguồn |
| --- | --- | --- | --- | --- |
| R_DAY | E2 | R-N044-04 | Đáy hộp lệch > 0,30 m so với mặt đường ước lượng (bách phân vị 5 của điểm quanh hộp) | Starter |
| R_SIZE | E3 | R-N044-06 | Một chiều ngoài khoảng Bảng 4.3 ± 15% | Starter |
| R_PTS | E6 | R-N044-02 | < 5 điểm LiDAR trong hộp | Starter |
| R_TRUNG | E6 | R-N044-02 | BEV-IoU > 0,30 với hộp khác cùng frame; chỉ cờ hộp ít điểm hơn | Mới |
| R_MA_NEN | E6 | R-N044-02 | ≥ 5 điểm nhưng 95% điểm cao < 0,40 m so với mặt đường | Mới |
| R_NGUOC_DAU | E1 | R-N044-03 | Số xe cùng làn (lệch ngang ≤ 1,5 m, cách 2–25 m, song song ±20°) đi ngược chiều nhiều hơn số đi cùng chiều | Mới |

## 3. Vòng 1

82 dòng audit đối chiếu được. 31 dòng nằm ngoài mẫu đo (29 E5, 2 E4), vì hộp được thêm ở lượt kiểm nên không có trong snapshot trước lượt đó.

### Theo mã lỗi

| Mã | Dòng audit | Cờ | Khớp | Recall | Precision tối thiểu |
| --- | ---: | ---: | ---: | --- | --- |
| E1 | 9 | 37 | 4 | 4/9 = 44,4% | 4/37 = 10,8% |
| E2 | 11 | 88 | 10 | 10/11 = 90,9% | 10/88 = 11,4% |
| E3 | 3 | 21 | 1 | 1/3 = 33,3% | 1/21 = 4,8% |
| E4 | 6 | 0 | 0 | 0/6 = 0% | null (0 cờ, không có luật E4) |
| E5 | 2 | 0 | 0 | 0/2 = 0% | null (0 cờ, không có luật E5) |
| E6 | 43 | 8 | 0 | 0/43 = 0% | 0/8 = 0% |
| E7 | 1 | 0 | 0 | 0/1 = 0% | null (0 cờ, không có luật E7) |
| E8 | 7 | 0 | 0 | 0/7 = 0% | null (0 cờ, không có luật E8) |
| **Tổng** | **82** | **154** | **15** | **15/82 = 18,3%** | **15/154 = 9,7%** |

### Theo luật

| Luật | Cờ | Khớp đúng mã | Precision tối thiểu | Cờ trúng hộp có audit (mọi mã) |
| --- | ---: | ---: | --- | --- |
| R_DAY | 88 | 10 | 11,4% | 38/88 = 43,2% |
| R_NGUOC_DAU | 37 | 4 | 10,8% | 13/37 = 35,1% |
| R_SIZE | 21 | 1 | 4,8% | 5/21 = 23,8% |
| R_MA_NEN | 4 | 0 | 0% | 1/4 |
| R_PTS | 4 | 0 | 0% | 0/4 |
| R_TRUNG | 0 | 0 | null (0 cờ) | — |

Precision là cận dưới. Trong 78 cờ R_DAY không khớp, có 22 hộp bị xóa ở lượt kiểm sau, 3 hộp bị sửa đáy ở lượt sau mà không có dòng E2, và 53 hộp giữ nguyên. Nhóm chưa mở BEV cho từng cờ trong 53 hộp này, nên chưa tách được cờ nhầm với lỗi người bỏ sót.

## 4. Ví dụ

### Cờ đúng

| Luật | Snapshot | Frame · hộp | Bằng chứng trong audit |
| --- | --- | --- | --- |
| R_DAY | r1_L3_K1 | s03f09 · 8489 Car | K2 (XANH): đáy cao hơn mặt đường 0,50 m ở view Side, hạ 0,46 m |
| R_NGUOC_DAU | r1_L1_T | s01f53 · 2888 Car | K1 (KHANH): camera thấy đèn hậu ở phía mũi tên, xoay 180° |
| R_SIZE | r1_L1_K1 | s05f18 · 3804 Car | K2 (KIEN): rộng 2,5 m > 2,4 m, sửa còn 2,1 m |

### Cờ nhầm

| Luật | Snapshot | Frame · hộp | Vì sao nhầm |
| --- | --- | --- | --- |
| R_DAY | r2_L5_K1 | s01f47 · 4727 Car, 34 m | Phân xử kết luận K1 đúng: vị trí thấp ôm 141 điểm, vị trí cao ôm 87 điểm. Mặt đường ước lượng quanh hộp sai, nên R_DAY báo chìm 0,78 m. |
| R_NGUOC_DAU | r2_L1_K2 (v1) | s05f18 · 3013 Car, 12 m, 901 điểm | Tác giả và người kiểm xác nhận hướng đúng. Luật giả định xe cùng làn đi cùng chiều, nên sai khi có xe đỗ hoặc xe ngược chiều sát làn. |

### Luật mới, minh họa bằng ca thật và ca tự tạo

Các ca tự tạo dưới đây không được tính vào số đo ở mục 3.

| Luật | Ca | Kết quả |
| --- | --- | --- |
| R_NGUOC_DAU | Thật: r0_L2, s02f07 · 7714 Car ngược 180° | Gắn cờ đúng hộp; 0 cờ trên r1_L2_T và r2_L2_K2 |
| R_TRUNG | Tự tạo: chép hộp 7691 (s01f08), lệch 0,3 m | Cờ hộp chép 990001, không cờ hộp gốc |
| R_MA_NEN | Tự tạo: hộp 4,5×1,9×1,6 m đặt trên mặt đường trống (s01f08) | Cờ hộp 990003 |

## 5. Điểm yếu và việc sửa

| Điểm yếu | Số đo | Việc sửa đề xuất |
| --- | --- | --- |
| Không bắt hộp ma trên cây, cột | E6 recall 0/43; 16 hộp ma bị xóa ở L2 có 9–318 điểm, cao 1–2,4 m | Thêm luật hình dạng: cụm điểm không có mặt phẳng nóc xe, hoặc phần dưới 0,5 m gần như không có điểm |
| R_NGUOC_DAU báo nhầm nhiều | 4/37 khớp; 10 cờ trên bản v1 đều được xác nhận là hướng đúng | Chỉ so với Car/Truck/Bus, bỏ Cyclist; yêu cầu ≥ 2 xe cùng làn |
| R_DAY sai khi mặt đường ước lượng sai | Ca 4727; 53 cờ R_DAY giữ nguyên chưa phân loại | Bỏ cờ khi điểm mặt đường quanh hộp không phẳng (độ lệch chuẩn z lớn) |
| Ngưỡng R_NGUOC_DAU chọn trên một phần việc | Chọn trên L2: 1/1 đúng; trên 5 phần: 4/37 | Chọn ngưỡng trên ít nhất 3 phần việc rồi đo trên phần còn lại |

## 6. Vòng 2 và cổng QC

- Đo vòng 2 (`schedule_r2.csv`): 5 dòng audit đối chiếu được, 1 dòng E5 ngoài mẫu. Script gắn 44 cờ, khớp 0. Recall 0/5 = 0%, precision tối thiểu 0/44 = 0%. Mẫu vòng 2 quá nhỏ (5 dòng) nên không kết luận được luật nào tốt hơn ở vòng này.
- Cổng QC: nhóm có bằng chứng chạy `checks.py` trước khi chuyền ở **L2** (0 cờ ở cả ba lượt) và **L4** (`qc_gate_r2.csv`). Ở L4, `checks.py` gắn 9 cờ ở mỗi lượt. `qc_gate_r2.csv` ghi 5 cờ R_SIZE, tác giả xem lại và giữ hộp. 4 cờ R_NGUOC_DAU (5503, 5695, 5700 ở s01f35; 5664 ở s03f15) không được ghi trong file cổng; chúng thuộc nhóm cờ R_NGUOC_DAU được xem lại trên v1 ở dòng dưới.
- Trên bản v1 (`r2_*_K2`): L1 còn 10 cờ, L3 còn 2, L4 còn 9; L2 và L5 còn 0. Cả 21 cờ đều được tác giả và người kiểm xem lại và giữ nguyên, lý do là hộp đúng nên cờ là cờ nhầm. Chia theo luật: R_NGUOC_DAU 10, R_DAY 5, R_SIZE 5, R_MA_NEN 1.

## 7. Dùng AI và nguồn audit

- Ba luật mới và ngưỡng của chúng do Claude gợi ý. Nhóm kiểm lại bằng ca thật trên L2, ca tự tạo, và `script_eval.py` trên cả 5 phần (mục 3).
- Một số dòng audit được soạn lại từ chênh lệch snapshot sau lượt kiểm, có AI hỗ trợ, rồi người kiểm xác nhận mã lỗi và bằng chứng:
  - KHANH: L1 vòng 1 K1; L5 vòng 1 K2; L5 vòng 2 K1.
  - DUNG: L4 vòng 1 K2; L5 vòng 1 K1.
  - File audit L1 do DUNG soạn có Claude hỗ trợ, đối chiếu camera; cột người kiểm đã sửa theo lịch.
- Hộp 4727 (L5) là ca phân xử: giữ dòng E2 của K1 (KHANH), bỏ dòng của K2 (DUNG) vì K2 nâng lại hộp sai.
