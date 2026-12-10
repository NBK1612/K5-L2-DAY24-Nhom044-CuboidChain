# Báo cáo điểm yếu v0 · Nhóm Nhom044

Nguồn: `ket-qua/audit_log_r1.csv` và `ket-qua/audit_report_r1.json` (hiện đã tổng hợp đầy đủ **20 dòng lỗi của phần việc `L3`** sau lượt 3 — 6 dòng K1 + 14 dòng K2; sẽ cập nhật cộng dồn ngay khi gom đủ nhật ký của `L1, L2, L4, L5`).

## Bảng 1 · Mã lỗi × tác giả (tính các dòng `nguon_loi = T`)

| Tác giả | Phần việc | Số hộp (`r1_*_T`) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng lỗi `T` | Lỗi `T` / 10 hộp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `DUNG` | `L1` | *(chờ gom)* | - | - | - | - | - | - | - | - | - | - |
| `KHANH` | `L2` | *(chờ gom)* | - | - | - | - | - | - | - | - | - | - |
| `KIEN` | `L3` | 66 | 0 | 3 | 0 | 2 | 0 | 0 | 0 | 4 | **9** | **1,36** |
| `HUY` | `L4` | *(chờ gom)* | - | - | - | - | - | - | - | - | - | - |
| `XANH` | `L5` | *(chờ gom)* | - | - | - | - | - | - | - | - | - | - |

*(Lưu ý: Trên `L3`, ngoài 9 lỗi có `nguon_loi = T`, còn **10 lỗi kế thừa từ pre-label `PL`** chưa được tác giả sửa — gồm `E1`: 2, `E2`: 5, `E8`: 3 — và **1 lỗi `E2` phát sinh ở K1** trên `s02f20 #8478`.)*

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm K1 (K1 bỏ qua, K2 mới bắt ở lượt 3; `nguon_loi ∈ {T, PL}`) và lỗi gây thêm (`nguon_loi = K1`)

| Người kiểm K1 | Phần kiểm vòng 1 | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Gây thêm (`K1`) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `KHANH` | `L1` | - | - | - | - | - | - | - | - | *(chờ gom)* | - |
| `KIEN` | `L2` | - | - | - | - | - | - | - | - | *(chờ gom)* | - |
| `HUY` | `L3` | 0 | 5 | 0 | 1 | 0 | 0 | 0 | 7 | **13** | **1** (`E2`: `#8478`) |
| `XANH` | `L4` | - | - | - | - | - | - | - | - | *(chờ gom)* | - |
| `DUNG` | `L5` | - | - | - | - | - | - | - | - | *(chờ gom)* | - |

## Mỗi người một điểm yếu, một hành động đo được (chốt trước Vòng 2)

| Thành viên | Điểm yếu (có số liệu vòng 1) | Hành động đo được ở vòng 2 | Số đo vòng 1 | Mục tiêu vòng 2 |
| --- | --- | --- | --- | --- |
| `KIEN` | Chưa kiểm thuộc tính che khuất (`E8` chiếm **4/9 = 44,4%** lỗi `T` trên `L3`; 66/66 hộp để `occluded=0`) và còn để lơ lửng đáy (`E2`: **3/9** lỗi `T`, **8** lỗi cả `T+PL` trên `L3`) | Trước khi Save mọi hộp ở `L3`, soi `cam` để bật `occluded=1` cho xe bị che ≥ 20% và chạy `checks.py` hạ hết cờ đáy `E2` ở view Side | **4 lỗi `E8` / 66 hộp** (`0,61` lỗi/10 hộp) *(hoặc tổng 3 lỗi `E2` / 66 hộp)* | **≤ 1 lỗi `E8` / 66 hộp** (`≤ 0,15` lỗi/10 hộp) |
| `HUY` | Khi làm K1 trên `L3`, còn bỏ lọt **5/8** lỗi đáy `E2` và **7/7** lỗi `E8`, đồng thời gây thêm **1** lỗi đáy `E2` (`s02f20 #8478` bị nâng từ `+0,28 m` lên `+0,44 m`) | Khi kiểm K1 (vòng 2 trên `L2`), luôn chạy cổng QC `checks.py` và kéo nguyên khung ở view Side khi chỉnh đáy để không làm lệch `z` | **5 lỗi `E2` bỏ lọt + 1 gây thêm** (6 ca `E2` / 66 hộp = `0,91` ca/10 hộp) | **≤ 1 ca `E2` bỏ lọt/gây thêm** (`≤ 0,15` ca/10 hộp) |
| `DUNG` | *(điền sau khi gom nhật ký `L1` và `L5`)* | *(chốt trước Vòng 2)* | *(số vòng 1)* | *(mục tiêu vòng 2)* |
| `KHANH` | *(điền sau khi gom nhật ký `L2` và `L1`)* | *(chốt trước Vòng 2)* | *(số vòng 1)* | *(mục tiêu vòng 2)* |
| `XANH` | *(điền sau khi gom nhật ký `L5` và `L4`)* | *(chốt trước Vòng 2)* | *(số vòng 1)* | *(mục tiêu vòng 2)* |

## Lỗi lặp lại → Đề xuất đổi quy tắc đã gửi (`ket-qua/cr_form.csv`)

| Mã lỗi | Số lần (trên `L3`) | Quy tắc liên quan | Mã đề xuất đổi quy tắc |
| --- | ---: | --- | --- |
| `E2` (cờ nhầm do địa hình/vật cản) | 9 lỗi thật + 2 cờ nhầm (`#8536`, `#8492`) | `R-N044-04` | `DX-01` (`cho_duyet`) |
| `E8` (bỏ sót `occluded`) | 7/20 dòng (35,0%) | `R-N044-01` | `DX-02` (`cho_duyet`) |
| `E4` (nhầm `Car` với `Cyclist`/`Truck`) | 2/20 dòng + 1 ca script phát hiện (`#8494`) | `R-N044-05` | `DX-03` (`cho_duyet`) |

## Lưu ý
Báo cáo này là phản hồi nghề nghiệp nhằm cải thiện quy trình và chất lượng nhãn ở vòng 2, không dùng để xếp hạng thành viên.

