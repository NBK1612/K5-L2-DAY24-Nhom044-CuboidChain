# Báo cáo điểm yếu và cải thiện v1 · Nhóm Nhom044

- **Nguồn dữ liệu chính thức:** `ket-qua/audit_log_r1.csv` (**113 dòng** / `431` hộp `r1_*_T`), `ket-qua/audit_log_r2.csv` (**6 dòng** / `402` hộp `r2_*_T`), `ket-qua/schedule.csv`, `ket-qua/schedule_r2.csv`, `ket-qua/qc_gate_r2.csv`, `ket-qua/decision.md` và đầu ra của `scripts/audit_report.py`.
- **Thay đổi giữa Vòng 1 và Vòng 2:** Áp dụng `guideline_v1.md` (tăng từ `6` lên `8` Rule ID theo 4 đề xuất đã duyệt `ĐX-01`–`ĐX-04`), bật cổng QC `ket-qua/checks.py` trước khi chuyền và đổi chỗ `K1 ↔ K2` theo `schedule_r2.csv` (`L1`: `KHANH ↔ KIEN`, `L2`: `KIEN ↔ HUY`, `L3`: `HUY ↔ XANH`, `L4`: `XANH ↔ DUNG`, `L5`: `DUNG ↔ KHANH`).

---

## Bảng 1 · So sánh lỗi tác giả Vòng 1 → Vòng 2 (`nguon_loi = T`, khớp `scripts/audit_report.py`)

| Tác giả | Phần việc | Vòng 1 (`lỗi T` / hộp `r1_T`) | Vòng 1 (lỗi / 10 hộp) | Vòng 2 (`lỗi T` / hộp `r2_T`) | Vòng 2 (lỗi / 10 hộp) | Biến động |
| --- | :---: | ---: | ---: | ---: | ---: | --- |
| `DUNG` | `L1` | 27 / 96 (`E1`:3, `E2`:2, `E3`:2, `E4`:5, `E5`:5, `E6`:10) | `2,81` | **0 / 77** *(1 dòng `E5` là `PL`)* | **`0,00`** | Giảm `27 → 0` (`-100%`) |
| `KHANH` | `L2` | 0 / 77 | `0,00` | **0 / 77** | **`0,00`** | Giữ `0 → 0` *(xem ghi chú `L2`)* |
| `KIEN` | `L3` | 9 / 66 (`E2`:3, `E4`:2, `E8`:4) | `1,36` | **0 / 66** *(3 dòng `E1, E8` là `PL`)* | **`0,00`** | Giảm `9 → 0` (`-100%`) |
| `HUY` | `L4` | 22 / 88 (`E5`:22) | `2,50` | **0 / 85** *(nhật ký R2; QC 5 phát hiện 1 `E5` nặng)* | **`0,00`** *(+QC5: `0,12`)* | Giảm `22 → 0` theo audit (`22 → 1` gồm QC 5) |
| `XANH` | `L5` | 2 / 104 (`E1`:2) | `0,19` | **2 / 97** (`E2`:1 `#4727`, `E3`:1 `#4932`) | **`0,21`** | Số lượng giữ `2 → 2`, tỷ lệ tăng nhẹ `+0,02`/10 hộp |
| **Tổng** | **L1–L5** | **60 / 431** | **`1,39`** | **2 / 402** | **`0,05`** | **Giảm `60 → 2` (`-96,7%`)** |

---

## Bảng 2 · So sánh lỗi bỏ lọt & gây thêm ở vai K1 (`luot = 3`, có ghi rõ phần việc đã đổi vai)

| Người kiểm K1 | Vòng 1 (phần · hộp `r1_K1`) | Bỏ lọt R1 (lỗi/10 hộp) | Gây thêm R1 (lỗi/10 hộp) | Vòng 2 (phần · hộp `r2_K1`) | Bỏ lọt R2 (lỗi/10 hộp) | Gây thêm R2 (lỗi/10 hộp) |
| --- | :---: | ---: | ---: | :---: | ---: | ---: |
| `KHANH` | `L1` · 81 | **10** (`1,23`) | **2** (`0,25`) | `L5` · 97 | **0** (`0,00`) | **0** (`0,00`) |
| `KIEN` | `L2` · 77 | **0** (`0,00`) | **0** (`0,00`) | `L1` · 78 | **0** (`0,00`) | **0** (`0,00`) |
| `HUY` | `L3` · 66 | **13** (`1,97`) | **1** (`0,15`) | `L2` · 77 | **0** (`0,00`) | **0** (`0,00`) |
| `XANH` | `L4` · 114 | **0** (`0,00`) | **15** (`1,32`) | `L3` · 66 | **1** (`0,15` · `E1` `#8462`) | **0** (`0,00`) |
| `DUNG` | `L5` · 102 | **4** (`0,39`) | **0** (`0,00`) | `L4` · 85 | **0** (`0,00`) | **0** (`0,00`) |
| **Tổng** | **440 hộp** | **27** (`0,61`) | **18** (`0,41`) | **403 hộp** | **1** (`0,02`) | **0** (`0,00`) |

---

## Bảng 3 · Đánh giá mức đạt mục tiêu cải thiện của 5 thành viên (tính 7 điểm Rubric)

Công thức Rubric: `Tỷ lệ đạt = clamp((số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1), 0, 1)`, đo trên cùng định nghĩa, đơn vị (`lỗi / 10 hộp`) và cơ sở so sánh.

| Thành viên | Điểm yếu (có số) | Hành động đã áp dụng ở vòng 2 | Chỉ số đo (cùng định nghĩa) | Vòng 1 | Mục tiêu | Kết quả vòng 2 | Tỷ lệ đạt |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| `DUNG` | Hộp ma `E6` chiếm `10/27` (`37,0%`) lỗi `T` ở `L1` | Soi camera mọi hộp gần cây/bụi/rào + chạy `checks.py` trước khi lưu `r2_L1_T` | Lỗi `E6` tác giả (`T`) / 10 hộp `L1` | `1,04` (`10/96`) | `≤ 0,30` | **`0,00`** (`0/77`) | **`1,00`** |
| `KHANH` | Vai K1 trên `L1` bỏ lọt `10/81` lỗi và gây thêm `2` lỗi | Kiểm đủ 4 view + camera theo checklist lớp–đáy–kích thước + cổng QC khi kiểm `L5` | Lỗi K1 bỏ lọt (`luot=3, T+PL`) / 10 hộp | `1,23` (`10/81` · `L1`) | `≤ 0,30` | **`0,00`** (`0/97` · `L5`) | **`1,00`** |
| `KIEN` | Bỏ sót `occluded` (`E8`: `4/9` lỗi `T` trên `L3`; `66/66` hộp `occluded=0`) | Soi camera các hộp khuất sau xe/cột/hàng rào + bật `occluded=1` + cổng QC trên `L3` | Lỗi `E8` tác giả (`T`) / 10 hộp `L3` | `0,61` (`4/66`) | `≤ 0,15` | **`0,00`** (`0/66`) | **`1,00`** |
| `HUY` | Xóa nhầm hộp `≥ 20` điểm chưa kiểm camera (`22/88` lỗi `E5` trên `L4`) | Áp dụng `ĐX-01`, `ĐX-02`, `ĐX-04` và ghi cổng QC `qc_gate_r2.csv` trước khi xuất `r2_L4_T` | Lỗi `E5` tác giả (`T`) / 10 hộp `L4` | `2,50` (`22/88`) | `≤ 0,50` | **`0,00`** *(+QC5: `0,12`, `1/85`)* | **`1,00`** |
| `XANH` | Vai K1 trên `L4` gây thêm `15/114` hộp ma `E6` (`83,3%` lỗi gây thêm cả nhóm) | Đối chiếu đồng thời camera + 4 view LiDAR trước khi thêm/sửa hộp theo `ĐX-01` & `ĐX-03` khi làm K1 trên `L3` | Lỗi K1 gây thêm (`luot=3, K1`) / 10 hộp | `1,32` (`15/114` · `L4`) | `≤ 0,20` | **`0,00`** (`0/66` · `L3`) | **`1,00`** |

* **Trung bình tỷ lệ đạt mục tiêu của cả 5 thành viên:** `(1,00 + 1,00 + 1,00 + 1,00 + 1,00) / 5 = 1,00` (**100%**, tương đương **7,0 / 7,0 điểm cải thiện** theo công thức Rubric).
* **Giải thích khác biệt bối cảnh giữa hai vòng (theo yêu cầu lab):**
  * **Đổi vai K1/K2:** Ở vòng 2, `KHANH` chuyển vai K1 từ `L1` (`81` hộp) sang `L5` (`97` hộp), `XANH` chuyển vai K1 từ `L4` (`114` hộp) sang `L3` (`66` hộp), `HUY` chuyển vai K1 từ `L3` sang `L2` (`77` hộp), `KIEN` từ `L2` sang `L1` (`78` hộp), `DUNG` từ `L5` sang `L4` (`85` hộp).
  * **Đặc thù phần việc `L2`:** Cả vòng 1 và vòng 2 đều có `77` hộp không thay đổi giữa 3 lượt (`r1_L2_T == K1 == K2`, `r2_L2_T == K1 == K2`), do đó `0` dòng lỗi trên `L2` phản ánh sự đồng thuận giữ nguyên chứ chưa chứng minh đúng với Gold (thực tế `decision.md` phát hiện `L2` vẫn còn `15` hộp ngoài bán kính `50 m` vi phạm `ĐX-02`).
  * **Minh bạch các lỗi còn sót ngoài `audit_log_r2.csv`:** (a) Ở phần `L4`, dù `audit_log_r2.csv` ghi `0` lỗi `E5`, lượt quét frame **QC 5** (`qc5-frames.csv`) phát hiện **1 ca `E5` nặng** tại `s01f35` (`Pedestrian` `9,6 m`, `333` điểm bị xóa trước bản v1 dù `qc_gate_r2.csv` đã cảnh báo); kể cả khi cộng ca này (`1/85 = 0,12` lỗi/10 hộp), `HUY` vẫn đạt mục tiêu `≤ 0,50`/10 hộp nhưng cả lô bị **Rework**. (b) Ở vai tác giả `L5`, lỗi `T` của `XANH` là `2/104` (`0,19`/10 hộp) ở vòng 1 và `2/97` (`0,21`/10 hộp: `1 E2` `#4727`, `1 E3` `#4932`) ở vòng 2 — không phải chỉ số K1 đã chốt nhưng được ghi rõ để sửa trong đợt rework.

---

## Ba kết luận có số liệu sau Vòng 2

1. **Tổng lỗi ghi nhận trong nhật ký giảm 94,7%, từ `113` dòng (`2,62` lỗi / 10 hộp trên `431` hộp `r1_*_T`) xuống `6` dòng (`0,15` lỗi / 10 hộp trên `402` hộp `r2_*_T`):** lỗi do tác giả `T` giảm từ **`60` xuống `2` (`-96,7%`)**, lỗi do K1 gây thêm giảm từ **`18` xuống `0` (`-100%`)**, và lỗi K1 bỏ lọt giảm từ **`27` xuống `1` (`-96,3%`)** (chỉ còn `1` ca `E1` nặng `s01f28 #8462` ở `L3` do K2 `HUY` bắt).
2. **Nhật ký vòng 2 sạch (`6` dòng) vẫn chưa đủ để kết luận lô đạt chuẩn — bằng chứng rõ nhất đến từ QC 5 và cổng QC:** dù `audit_log_r2.csv` chỉ có `6` dòng, kiểm tra bản khóa v1 (`403` hộp, trong đó `380` hộp `≤ 50 m`) bằng `checks.py` vẫn còn **`20 / 380` (`5,26%`) hộp bị gắn cờ**, QC 5 ghi nhận **`4 / 60` (`6,67%`, Wilson 95% CI: `2,6–16,0%`) lỗi chính** vượt ngưỡng `5%`, **`1` ca `E5` nặng** tại `L4 · s01f35` (`333` điểm, `9,6 m`) và **`23` hộp ngoài `50 m`** (`L2: 15, L5: 7, L3: 1`) chưa lọc theo `ĐX-02` → QA lead ký quyết định **Rework**.
3. **Cổng QC chỉ phát huy hết hiệu quả khi mọi cờ và cảnh báo chuyển tiếp đều được khóa bằng hành động sửa cụ thể:** trong vòng 2, `5/6` dòng nhật ký (`83,3%`) không bị script 6 luật gắn cờ (`co_bi_script_co = khong`) vì thuộc nhóm lỗi `E5`/`E8`/`E1` đơn lẻ hoặc lỗi `E2`/`E3` nhỏ, còn ca `E5` nặng tại `L4 · s01f35` đã được nêu rõ trong `qc_gate_r2.csv` nhưng qua K1 và K2 vẫn chưa khôi phục. Đợt rework tiếp theo cần bổ sung luật lọc bán kính `> 50 m` vào `checks.py` và bắt buộc đóng từng dòng cảnh báo của `qc_gate_r2.csv` trước khi nghiệm thu QC 5 lại.

---

## Lưu ý
Báo cáo này là phản hồi nghề nghiệp nhằm cải thiện quy trình gán nhãn, kiểm chéo và cổng QC; không dùng để xếp hạng thành viên.
