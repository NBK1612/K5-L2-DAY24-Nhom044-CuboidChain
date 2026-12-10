# Báo cáo điểm yếu và cải thiện v1 · Nhóm Nhom044

- **Nguồn đối chiếu:** `ket-qua/audit_log_r1.csv`, `ket-qua/audit_report_r1.json` (vòng 1) và `ket-qua/audit_log_r2.csv`, `ket-qua/audit_report_r2.json` (vòng 2), cùng `ket-qua/schedule.csv` và `ket-qua/schedule_r2.csv`.
- **Phạm vi hiện có:** Đầy đủ 2 vòng cho phần việc `L3` (66 cuboid/6 frame; Vòng 1: `T=KIEN, K1=HUY, K2=XANH`; Vòng 2 đổi chỗ K1/K2: `T=KIEN, K1=XANH, K2=HUY`). *(Sẽ cộng dồn thêm `DUNG, KHANH, XANH` ngay khi gom đủ nhật ký của `L1, L2, L4, L5`.)*

---

## Bảng 1 · So sánh lỗi tác giả Vòng 1 → Vòng 2 (`nguon_loi = T`, trên cùng cơ sở 66 hộp)

| Tác giả | Phần việc | Vòng 1 (`lỗi T` / 66 hộp) | Vòng 1 (lỗi / 10 hộp) | Vòng 2 (`lỗi T` / 66 hộp) | Vòng 2 (lỗi / 10 hộp) | Ghi chú thay đổi |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `KIEN` | `L3` | 9 (`E2`: 3, `E4`: 2, `E8`: 4) | `1,36` | **0** (`E1–E8`: 0) | **`0,00`** | Giảm 100% lỗi `T` (9 → 0) nhờ chạy cổng QC `checks.py` trước khi chuyền (`r2_L3_T` tự sửa `10` hộp từ `22` cờ xuống `11` cờ). |
| `DUNG` | `L1` | *(chờ gom)* | - | *(chờ gom)* | - | |
| `KHANH` | `L2` | *(chờ gom)* | - | *(chờ gom)* | - | |
| `HUY` | `L4` | *(chờ gom)* | - | *(chờ gom)* | - | |
| `XANH` | `L5` | *(chờ gom)* | - | *(chờ gom)* | - | |

*(Lưu ý: Ở vòng 2 trên `L3`, cả **3/3 dòng** trong `audit_log_r2.csv` đều có `nguon_loi = PL` — là các lỗi pre-label bị bỏ sót từ vòng 1 như ngược đầu `#8477`, `#8462` và che khuất `#8491` — không có lỗi mới do `T` hay `K1` tạo ra.)*

## Bảng 2 · So sánh lỗi bỏ lọt & gây thêm ở lượt kiểm (`L3`, đã đổi vai `K1 ↔ K2`)

| Người kiểm | Vai trên `L3` vòng 1 | Bỏ lọt / Gây thêm vòng 1 | Vai trên `L3` vòng 2 | Bỏ lọt / Gây thêm vòng 2 | Ghi chú đổi vai |
| --- | --- | --- | --- | --- | --- |
| `HUY` | `K1` | Bỏ lọt **13** (`E2`: 5, `E4`: 1, `E8`: 7) · Gây thêm **1** (`E2`: `#8478`) | `K2` | Bắt **1** `E1` nặng (`#8462`) · Gây thêm **0** | Vòng 2 `HUY` chuyển sang làm `K1` trên `L2` (chờ gom audit `L2` để đo chỉ số K1 mới trên cùng định nghĩa). |
| `XANH` | `K2` | Bắt **14** lỗi (`E2`: 6, `E4`: 1, `E8`: 7) · Gây thêm **0** | `K1` | Bắt **2** lỗi (`E1`: `#8477`, `E8`: `#8491`) · Bỏ lọt **1** (`E1`: `#8462`) · Gây thêm **0** | Đổi từ `K2` sang `K1` trên `L3` theo `schedule_r2.csv`. |

## Bảng 3 · Đánh giá mức đạt mục tiêu cải thiện cá nhân (theo Rubric)

Công thức Rubric: `Tỷ lệ đạt = clamp((số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1), 0, 1)`, đo trên cùng định nghĩa, đơn vị và cơ sở so sánh.

| Thành viên | Điểm yếu (có số liệu) | Hành động đã áp dụng ở vòng 2 | Số đo vòng 1 | Mục tiêu vòng 2 | Kết quả vòng 2 | Tỷ lệ đạt mục tiêu |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| `KIEN` | Bỏ sót `occluded` (`E8`: 4/9 lỗi `T`, 66/66 hộp `occluded=0` ở vòng 1) | Chạy cổng QC `checks.py` + soi camera cho mọi hộp bị xe khác che trước khi Save `r2_L3_T` | `0,61` lỗi `E8`/10 hộp (`4/66`) | `≤ 0,15` lỗi `E8`/10 hộp (`≤ 1/66`) | **`0,00` lỗi `E8`/10 hộp (`0/66`)** | **`1,00` (100%)** |
| `HUY` | Khi làm K1 vòng 1 trên `L3` bỏ lọt `5` `E2` và gây thêm `1` `E2` (`#8478`) | Chạy cổng QC + hạ nguyên khung ở view Side khi kiểm K1 vòng 2 (`L2`) | `0,91` ca `E2`/10 hộp (`6/66`) | `≤ 0,15` ca `E2`/10 hộp (`≤ 1/66`) | *(cập nhật từ `audit_log_r2` phần `L2` sau khi gom)* | *(chờ gom `L2`)* |
| `DUNG` | *(chờ gom `L1/L5`)* | *(chờ gom)* | - | - | - | - |
| `KHANH` | *(chờ gom `L2/L1`)* | *(chờ gom)* | - | - | - | - |
| `XANH` | *(chờ gom `L5/L4`)* | *(chờ gom)* | - | - | - | - |

## Ba kết luận có số liệu sau Vòng 2 (`L3`)

1. **Tổng lỗi tìm thấy trong nhật ký giảm mạnh từ 20 dòng (vòng 1) xuống 3 dòng (vòng 2, giảm 85,0%)** trên cùng 66 cuboid của `L3`, trong đó lỗi do tác giả `KIEN` (`nguon_loi=T`) giảm từ **9 lỗi (`1,36`/10 hộp)** xuống **0 lỗi (`0,00`/10 hộp)** nhờ áp dụng cổng QC `checks.py` ngay ở lượt 1 vòng 2 (giải quyết trước `11/22` cờ, gồm `1` lỗi ngược đầu `E1` `#8480`, `1` lỗi sai lớp `E4` `#8494`, và `9` cờ `E8`).
2. **Cổng QC tự động kết hợp kiểm chéo đổi vai đã xử lý 0 lỗi gây thêm (`Gây thêm = 0`, giảm từ 1 ca `#8478` ở vòng 1)** và loại bỏ thêm **3 ca ngược đầu 180° (`E1` nặng)** bị cả 3 người bỏ sót ở vòng 1 (`#8480` do `R_HEADING_LANE` bắt ở lượt `T`, `#8477` do `XANH` K1 bắt và `#8462` do `HUY` K2 bắt).
3. **Trên bản nhãn khóa `v1` (`r2_L3_K2.csv`, 66 cuboid), cổng QC chỉ còn 10/65 cờ (`15,4%`) và 10/10 cờ đều đã xác minh bằng camera/view Side là cờ nhầm** (2 cờ `R_DAY` do địa hình làn xe đạp/vây sát trên `#8536`, `#8492` và 8 cờ `R_OCCLUDED_SHADOW` trên vật thông thoáng ở camera); tổng chi phí sửa từ `r0_L3.csv` (82 hộp) → `r2_L3_K2.csv` (66 hộp) là **24,8 / 66** (tiết kiệm **62,4%** so với vẽ từ đầu).

## Lưu ý
Báo cáo là phản hồi nghề nghiệp nhằm cải thiện quy trình và chất lượng nhãn, không dùng để xếp hạng thành viên. Khi so sánh hai vòng đã ghi rõ việc đổi vai `K1 ↔ K2` (`HUY ↔ XANH` trên `L3`) và áp dụng `guideline_v1.md` (`DX-01`–`DX-03`).

