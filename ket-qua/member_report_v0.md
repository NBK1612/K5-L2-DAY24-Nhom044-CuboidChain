# Báo cáo điểm yếu v0 · Nhóm Nhom044

- **Nguồn dữ liệu:** `ket-qua/audit_log_r1.csv` (**113 dòng lỗi** tìm thấy sau lượt 3 trên **431 hộp** bản tác giả `r1_L*_T`, tương đương **2,62 lỗi / 10 hộp**; gồm `68` dòng lượt 2 K1 và `45` dòng lượt 3 K2; phân theo nguồn lỗi: `60` do tác giả `T`, `35` kế thừa từ pre-label `PL`, `18` do K1 gây thêm), đối chiếu bằng `scripts/audit_report.py --schedule ket-qua/schedule.csv` và tổng hợp từ nhật ký 5 thành viên (`DUNG`, `KHANH`, `KIEN`, `HUY`, `XANH`).
- **Tỷ lệ dòng đủ mã lỗi, mức và bằng chứng:** **113 / 113 (100%)**.

---

## Bảng 1 · Mã lỗi × tác giả (`nguon_loi = T`, khớp đầu ra `scripts/audit_report.py`)

| Tác giả | Phần việc | Số hộp (`r1_*_T`) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng lỗi `T` | Lỗi `T` / 10 hộp | Tổng mọi nguồn (`T+PL+K1`) |
| --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `DUNG` | `L1` | 96 | 3 | 2 | 2 | 5 | 5 | 10 | 0 | 0 | **27** | `2,81` | 47 *(T: 27, PL: 18, K1: 2)* |
| `KHANH` | `L2` | 77 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | `0,00` | 0 *(xem ghi chú L2)* |
| `KIEN` | `L3` | 66 | 0 | 3 | 0 | 2 | 0 | 0 | 0 | 4 | **9** | `1,36` | 21 *(T: 9, PL: 11, K1: 1)* |
| `HUY` | `L4` | 88 | 0 | 0 | 0 | 0 | 22 | 0 | 0 | 0 | **22** | `2,50` | 37 *(T: 22, PL: 0, K1: 15)* |
| `XANH` | `L5` | 104 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **2** | `0,19` | 8 *(T: 2, PL: 6, K1: 0)* |
| **Tổng** | **L1–L5** | **431** | **5** | **5** | **2** | **7** | **27** | **10** | **0** | **4** | **60** | **`1,39`** | **113** *(T: 60, PL: 35, K1: 18)* |

*Ghi chú phần việc `L2`:* Cả ba snapshot vòng 1 (`r1_L2_T.csv`, `r1_L2_K1.csv`, `r1_L2_K2.csv`) đều giữ nguyên `77` hộp không thay đổi giữa các lượt nên `audit_log_r1.csv` ghi nhận `0` dòng lỗi trên `L2` (chưa đồng nghĩa không có lỗi so với Gold; `KHANH` chọn điểm yếu và mục tiêu cải thiện theo vai **K1 trên `L1`**).

---

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm K1 (`luot = 3, nguon_loi ∈ {T, PL}`) và lỗi gây thêm (`nguon_loi = K1`)

| Người kiểm K1 | Phần kiểm vòng 1 | Số hộp (`r1_*_K1`) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Bỏ lọt / 10 hộp | Gây thêm (`K1`) | Gây thêm / 10 hộp |
| --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `KHANH` | `L1` | 81 | 0 | 2 | 2 | 3 | 2 | 1 | 0 | 0 | **10** | `1,23` | **2** (`E6`: 1, `E7`: 1) | `0,25` |
| `KIEN` | `L2` | 77 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | `0,00` | **0** | `0,00` |
| `HUY` | `L3` | 66 | 0 | 5 | 0 | 1 | 0 | 0 | 0 | 7 | **13** | `1,97` | **1** (`E2`: 1) | `0,15` |
| `XANH` | `L4` | 114 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | `0,00` | **15** (`E6`: 15) | `1,32` |
| `DUNG` | `L5` | 102 | 0 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | **4** | `0,39` | **0** | `0,00` |
| **Tổng** | **L1–L5** | **440** | **0** | **7** | **2** | **4** | **3** | **4** | **0** | **7** | **27** | **`0,61`** | **18** (`E2`: 1, `E6`: 16, `E7`: 1) | **`0,41`** |

*Diễn giải 18 lỗi do K1 gây thêm (`18 / 113 = 15,9%` tổng nhật ký vòng 1):*
* `XANH` (K1 trên `L4`): `15` hộp thêm mới trên `s01f35` và `s02f34` bị K2 (`DUNG`) lật lại thành hộp ma `E6` tranh chấp.
* `KHANH` (K1 trên `L1`): `2` lỗi (`s01f01 #3805` đặt `Bus` trên hàng cây — `E6`; `s05f18 #3810` lệch tâm `2,6 m` — `E7`).
* `HUY` (K1 trên `L3`): `1` lỗi (`s02f20 #8478` kéo chỉnh hộp làm đáy nâng từ `+0,28 m` lên `+0,44 m` so với mặt đường — `E2`).

---

## Mỗi người một điểm yếu, một hành động đo được (chốt trước Vòng 2)

Mỗi thành viên chốt **1 chỉ số đo nhất quán giữa hai vòng** (cùng định nghĩa, đơn vị `lỗi / 10 hộp` và cơ sở so sánh):

| Thành viên | Điểm yếu (có số liệu vòng 1) | Hành động đo được ở vòng 2 | Chỉ số & số đo vòng 1 | Mục tiêu vòng 2 |
| --- | --- | --- | ---: | ---: |
| `DUNG` | Để sót nhiều hộp ma `E6` trên cây, bụi và hàng rào ở `L1`: `E6` chiếm **10/27 (37,0%)** lỗi tác giả `T` (và `23/47` tổng dòng `L1`) | Đối chiếu ảnh camera mọi hộp gần lề đường/cây/hàng rào và chạy cổng QC `checks.py` trước khi lưu `r2_L1_T` | Lỗi `E6` tác giả (`T`) trên `L1`: **`1,04` lỗi / 10 hộp** (`10/96` hộp) | **`≤ 0,30` lỗi / 10 hộp** (giảm `≥ 70%`) |
| `KHANH` | Khi làm K1 trên `L1` (`81` hộp), bỏ lọt **10** lỗi (`E4`: 3, `E2`: 2, `E3`: 2, `E5`: 2, `E6`: 1) và gây thêm **2** lỗi (`#3805` `E6`, `#3810` `E7`) | Khi kiểm K1 vòng 2 (chuyển sang `L5`), rà đủ 4 view + camera cho từng hộp theo checklist lớp–đáy–kích thước và qua cổng QC `checks.py` trước khi xuất `r2_L5_K1` | Lỗi K1 bỏ lọt (`luot=3, T+PL`) trên phần K1 kiểm: **`1,23` lỗi / 10 hộp** (`10/81` hộp trên `L1`) | **`≤ 0,30` lỗi / 10 hộp** (và `0` lỗi gây thêm) |
| `KIEN` | Chưa kiểm thuộc tính che khuất (`occluded`) trên `L3`: `E8` chiếm **4/9 (44,4%)** lỗi tác giả `T` (`66/66` hộp ở `r1_L3_T` đều để `occluded=0`), kèm `3` lỗi `E2` và `2` lỗi `E4` | Trước khi Save `r2_L3_T`, soi camera mọi hộp khuất sau xe khác cùng làn hoặc sau cột/hàng rào để bật `occluded=1` khi bị che `≥ 15–20%`, kết hợp cổng QC | Lỗi `E8` tác giả (`T`) trên `L3`: **`0,61` lỗi / 10 hộp** (`4/66` hộp) | **`≤ 0,15` lỗi / 10 hộp** (`≤ 1/66` hộp) |
| `HUY` | Ở vai tác giả `L4` (`88` hộp), xóa hộp có `≥ 20` điểm LiDAR chưa đối chiếu camera dẫn tới **22** lỗi `E5` (`100%` lỗi `T` của `HUY`); đồng thời khi làm K1 trên `L3` bỏ lọt `13` lỗi và gây thêm `1` lỗi `E2` (`#8478`) | Áp dụng `ĐX-01`, `ĐX-02`, `ĐX-04` (`guideline_v1.md`): không xóa hộp `≤ 30 m` có `≥ 20` điểm khi chưa đối chiếu camera, giữ hộp thẳng đứng `rx=ry=0` và ghi cổng QC `qc_gate_r2.csv` trước khi xuất `r2_L4_T` | Lỗi `E5` tác giả (`T`) trên `L4`: **`2,50` lỗi / 10 hộp** (`22/88` hộp) | **`≤ 0,50` lỗi / 10 hộp** (giảm `≥ 80%`) |
| `XANH` | Khi làm K1 trên `L4` (`114` hộp), thêm hộp chưa xác minh camera dẫn tới **15** ca `E6` gây thêm (`15/18 = 83,3%` tổng lỗi K1 gây thêm của cả nhóm) | Khi làm K1 vòng 2 (chuyển sang `L3`), chỉ thêm hoặc sửa hộp sau khi đối chiếu đồng thời ảnh camera và 4 view LiDAR theo `ĐX-01` & `ĐX-03`, chạy cổng QC trước khi xuất `r2_L3_K1` | Lỗi K1 gây thêm (`luot=3, nguon_loi=K1`) trên phần K1 kiểm: **`1,32` lỗi / 10 hộp** (`15/114` hộp trên `L4`) | **`≤ 0,20` lỗi / 10 hộp** (`≤ 1` ca gây thêm) |

---

## Lỗi lặp lại cả nhóm → Đề xuất đổi quy tắc đã gửi (`ket-qua/cr_form.csv`)

Trong vòng 1, hai lỗi quyết định *"có hay không có vật"* là `E6` (`43` dòng, `38,1%`) và `E5` (`31` dòng, `27,4%`) chiếm tới **`74 / 113 (65,5%)`** tổng số lỗi; ngoài ra xuất hiện hộp ngoài `50 m` và hộp bị nghiêng trục ngang. Nhóm đã gửi **4 đề xuất đổi quy tắc** (`ĐX-01` đến `ĐX-04`, đều đã được duyệt áp dụng vào `guideline_v1.md`):

| Mã lỗi / Vấn đề lặp lại | Số lần (vòng 1) | Quy tắc liên quan | Mã đề xuất (`cr_form.csv`) | Trạng thái |
| --- | ---: | --- | :---: | :---: |
| `E5` / `E6` (xóa nhầm hộp `≥ 20` điểm & tranh chấp K1/K2) | `31` `E5` (`22` ở `L4`) + `15` ca tranh chấp `E6` | `R-N044-02` | `ĐX-01` | `da_duyet` |
| Hộp ngoài bán kính `50 m` & giữ kích thước mặc định tool | `12` hộp `> 50 m` trong `r1_L4_K2` (`50,3–61,7 m`) | `R-N044-07` *(mới)* | `ĐX-02` | `da_duyet` |
| `E4` / `E5` (xóa cả 2 hộp `Pedestrian` và `Cyclist` chồng nhau) | `8` `E4` + ca `s01f35 #5689/#5696` (`484` điểm) | `R-N044-05` | `ĐX-03` | `da_duyet` |
| Cuboid bị nghiêng (`rx, ry ≠ 0`) làm dừng `export_snapshot.py` | `41` hộp nghiêng `0,2°–2,4°` trên `L4` | `R-N044-08` *(mới)* | `ĐX-04` | `da_duyet` |

---

## Lưu ý
Báo cáo này là phản hồi nghề nghiệp nhằm xác định thao tác cần điều chỉnh và quy tắc cần làm rõ cho vòng 2, tuyệt đối không dùng để xếp hạng thành viên.
