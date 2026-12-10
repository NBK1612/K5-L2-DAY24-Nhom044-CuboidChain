# Quyết định Nghiệm thu QC 5 · Nhom044

## 1. Lô đã khóa và phạm vi kiểm tra

- **Mã lô và nhóm:** `LOT-DAY24-NHOM044-V1` · Nhóm `Nhom044` (Lớp `K5-L2`)
- **Task/job và nguồn manifest:** 5 phần việc `L1`–`L5` (`ket-qua/schedule_r2.csv`, seed `20261210`, SHA256 `frames.txt`: `354ffe143e2880d4f1163c5e770a9dea425a1ab77ae4144dc04f790f621ec967`)
- **Bộ snapshot v1 đã khóa:** `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`, `r2_L4_K2.csv`, `r2_L5_K2.csv`
- **Mã băm SHA256 gộp 5 snapshot v1:** `976c54cf1af98f9b203d2e1460baef558b6770d098432aa9f5798e9ef94ae988`
- **Phiên bản guideline:** `guideline_v1.md`
- **Người ký (QA Lead) và thời điểm:** `XANH` (Nguyễn Xuân Anh) · `2026-12-10`
- **Tổng số frame trong lô:** `30` frame (`6` frame × `5` phần việc)
- **Đã đối chiếu đúng phiên bản và phạm vi:** `Có` (`yes`)

### Kiểm tra phạm vi ≤ 50 m trên bản v1 (phát hiện 23 hộp ngoài 50 m — vi phạm `[R-N044-07]` / ĐX-02)

Toàn lô v1 có **`403` hộp**, gồm **`380` hộp trong phạm vi ≤ 50 m** và **`23` hộp nằm ngoài bán kính 50 m**:

| Phần việc | Tổng hộp bản v1 | Hộp trong ≤ 50 m | Hộp ngoài > 50 m | Ghi chú phạm vi |
| :---: | ---: | ---: | ---: | :--- |
| `L1` | `78` | `78` | `0` | Đúng phạm vi |
| `L2` | `77` | `62` | **`15`** | Còn 15 hộp > 50 m (đã loại khỏi mẫu QC 5, cần lọc khi rework) |
| `L3` | `66` | `65` | **`1`** | Còn 1 hộp > 50 m (đã loại khỏi mẫu QC 5, cần lọc khi rework) |
| `L4` | `85` | `85` | `0` | Đúng phạm vi |
| `L5` | `97` | `90` | **`7`** | Còn 7 hộp > 50 m (đã loại khỏi mẫu QC 5, cần lọc khi rework) |
| **Tổng** | **`403`** | **`380`** | **`23`** | Mẫu QC 5 chỉ rút trong `380` hộp ≤ 50 m |

---

## 2. Kết quả kiểm mẫu cuboid (`ket-qua/qc5.csv`)

- **Seed bốc mẫu ngẫu nhiên phân tầng:** `20261210`
- **Số cuboid duy nhất đã kiểm (≤ 50 m):** **`60`** (`L1: 12`, `L2: 12`, `L3: 12`, `L4: 12`, `L5: 12`; phần việc ít mẫu nhất = `12 ≥ 10`)
- **Độ phủ hạn ngạch:**
  - Số cuboid trong các frame đông/khó (`s01f01`, `s02f07`, `s03f09`, `s05f43`, `s05f12`): **`28`** (`≥ 6`)
  - Số cuboid `Truck/Bus` trong mẫu: **`8`** (`≥ 1`)
  - Số cuboid trong dải `30–50 m`: **`31`** (`Đủ`)
- **Thống kê lỗi trong mẫu 60 cuboid:**
  - **Lỗi nặng (`severeBoxes`):** `0`
  - **Lỗi chính (`majorBoxes`):** **`4 / 60`** (**`6,67%`**, khoảng tin cậy Wilson 95%: **`2,6%–16,0%`**) — **vượt ngưỡng `≤ 5%` (`3/60`)**
  - **Lỗi nhẹ (`minorBoxes`):** `0`
  - **Cuboid chờ phân xử (`pendingBoxes`):** `0`

### Chi tiết 4 lỗi chính trong mẫu 60 cuboid

| QC ID | Phần | Frame | Box ID | Lớp | Khoảng cách | Mã lỗi | Mức | Rule ID | Bằng chứng đo trên LiDAR |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `QC-08` | `L1` | `s01f53` | `2882` | `Cyclist` | `35,7 m` | `E2` | `chinh` | `R-N044-04` | Đáy lơ lửng `+0,34 m` (> 0,30 m), `18` điểm LiDAR |
| `QC-12` | `L1` | `s05f18` | `3804` | `Car` | `16,5 m` | `E2` | `chinh` | `R-N044-04` | Đáy chìm `-0,68 m` (> 0,30 m), `267` điểm LiDAR |
| `QC-29` | `L3` | `s03f09` | `8492` | `Truck` | `19,6 m` | `E2` | `chinh` | `R-N044-04` | Đáy chìm `-0,72 m` (> 0,30 m), `346` điểm LiDAR |
| `QC-43` | `L4` | `s04f56` | `5618` | `Car` | `6,2 m` | `E3` | `chinh` | `R-N044-06` | Kích thước `4,58 × 2,44 × 1,75 m` (`w = 2,44 m > 2,415 m`), `4148` điểm |

*(Toàn lô `380` hộp ≤ 50 m có `10/380` = `2,63%` hộp vi phạm `E2`/`E3`: `L1` có `3` `E2`, `L3` có `2` `E2`, `L4` có `5` `E3`; riêng `L2` và `L5` đạt `0` lỗi hình học.)*

---

## 3. Kết quả quét frame tìm thiếu vật E5 (`ket-qua/qc5-frames.csv`)

- **Số frame trong danh sách quét (`planned`):** `5` (`≥ 1` frame mỗi phần việc: `L1: s03f33`, `L2: s02f59`, `L3: s05f35`, `L4: s01f35`, `L5: s05f50`)
- **Số frame đã quét (`scanned`):** `5 / 5`
- **Số frame có E5 đã xác minh (`e5Frames`):** **`1 / 5`** (`20%`)
- **Phát hiện E5 nặng (≤ 30 m):** **`1`** · **E5 chính (30–50 m):** `0` · **Chờ phân xử:** `0`
- **Chi tiết ca E5 nặng đã xác minh (`F-04`):**
  - **Vị trí:** Phần `L4`, frame `s01f35`, tọa độ `x = -6,87 m, y = -6,66 m` (**khoảng cách `9,6 m ≤ 30 m`**).
  - **Bằng chứng LiDAR & Camera:** Cụm **`333` điểm LiDAR** có cột chiều cao `z ∈ [-1,2; 0,0] m` (cao ~`1,65 m`, trống hoàn toàn ở khoảng `z = 0,0..+1,0 m`, chỉ có `15` điểm tán cây ở `z ≈ +2,5 m`); ảnh `cam07` và `cam01` xác nhận có người đứng cạnh hàng xe đạp sau dải cây.
  - **Nguồn gốc lỗi:** Hộp `Pedestrian #5699` đã được K1 (`XANH`) thêm đúng ở vòng 1 (`r1_L4_K1.csv`), nhưng bị xóa mất trước khi khóa bản v1 (`r2_L4_K2.csv`), vi phạm `[R-N044-02]` (ĐX-01: hộp ≤ 30 m có ≥ 20 điểm không xóa khi chưa đối chiếu camera) → **kiểm quá tay làm mất đối tượng thật (lỗi `E5` nặng)**.

---

## 4. Quyết định cuối cùng (khớp `docs/qc5.html`)

> **QUYẾT ĐỊNH: `Rework`**
>
> **Kết quả tính từ `docs/qc5.html`:** `Rework · Đã xác minh lỗi nặng trong phạm vi. Lỗi chính trong mẫu: 4/60 (6,67%) (khoảng tin cậy 95%: 2,6–16,0%). Frame có E5 xác minh: 1/5 frame đã quét.`

**Ba căn cứ đồng thời dẫn đến `Rework`:**
1. **Bước 1 luật QC 5 (ưu tiên cao nhất):** Đã xác minh **`1` lỗi `E5` nặng (`≤ 30 m`)** tại `L4 · s01f35` (`Pedestrian`, `dist = 9,6 m`, `333` điểm LiDAR) → bắt buộc **Rework** dù các hộp khác đạt.
2. **Bước 4 luật QC 5:** Tỷ lệ lỗi chính trong mẫu 60 cuboid là **`4/60` (`6,67%`)**, vượt ngưỡng cho phép `≤ 5%` (`3/60`).
3. **Vấn đề phạm vi dữ liệu:** Bản v1 vẫn còn **`23` hộp ngoài 50 m** (`L2: 15`, `L5: 7`, `L3: 1`) cần làm sạch để thống nhất phạm vi bàn giao.

### Hành động khắc phục trước khi tái nghiệm thu
1. **Phần `L4` (HUY):** Thêm lại hộp `Pedestrian` tại `s01f35` (`x = -6,87, y = -6,66`, `9,6 m`, `333` điểm) và chỉnh kích thước `5` hộp `E3` (`#5504, #5512, #5584, #5618, #5679`).
2. **Phần `L1` (DUNG) & `L3` (KIEN):** Căn lại đáy cho `5` hộp `E2` (`L1`: `#2882, #2928, #3804`; `L3`: `#8492, #8536`).
3. **Phần `L2` (KHANH), `L5` (XANH), `L3` (KIEN):** Lọc/kiểm tra `23` hộp nằm ngoài bán kính `50 m` (`L2: 15`, `L5: 7`, `L3: 1`) rồi chạy lại cổng QC và rút mẫu QC 5 lại.

**Người ký duyệt:** `XANH` (QA Lead · Nhóm `Nhom044`)
