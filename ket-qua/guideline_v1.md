# Guideline v1 · Nhom044 · Day 24

- **Guideline owner:** HUY
- Cập nhật từ `guideline_v0.md` theo các đề xuất trong `cr_form.csv`. **Chỉ áp dụng đề xuất có `trang_thai = da_duyet`.** Đề xuất còn `cho_duyet` thì vòng 2 tiếp tục theo quy tắc v0 tương ứng.
- **Phạm vi:** 5 lớp cố định (`Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`), chi tiết ở `R-N044-07`. Mỗi cuboid là `Shape` (không dùng Track).

## Changelog (v0 → v1)

| Mã đề xuất (`de_xuat_id`) | Rule ID ảnh hưởng | Nội dung thay đổi | Bằng chứng (L4 vòng 1) | Người duyệt |
| --- | --- | --- | --- | --- |
| ĐX-01 | `R-N044-02` | Hộp trong 30 m có ≥ 20 điểm LiDAR: không xóa khi chưa đối chiếu camera; hộp lệch thì sửa, không xóa | K1 ghi 22 lỗi E5 do T xóa hộp ≥ 20 điểm; K2 lật lại 15/22 → 15 ca tranh chấp | chờ duyệt |
| ĐX-02 | `R-N044-07` (mới) | Phạm vi thành quy tắc có Rule ID; tâm > 50 m không vẽ; chỉnh kích thước mặc định của tool auto-cuboid | 12 hộp ngoài 50 m còn trong `r1_L4_K2` (8 do T, 4 do K1) | chờ duyệt |
| ĐX-03 | `R-N044-05` | Pedestrian và Cyclist chồng nhau trên cùng một người → giữ đúng một hộp theo camera, không xóa cả hai | s01f35: K2 xóa cả hai hộp, hộp Cyclist có 484 điểm | chờ duyệt |
| ĐX-04 | `R-N044-08` (mới) | Hộp phải thẳng đứng: chỉ xoay ở view Top, `rx = ry = 0` trước khi xuất | 41 hộp nghiêng 0,2°–2,4° làm `export_snapshot.py` dừng | chờ duyệt |
| Đơn A/B của Coach | — | Chưa áp dụng; cập nhật khi Coach công bố đơn | — | Coach |

## Bộ quy tắc áp dụng ở vòng 2

| Rule ID | Chủ đề | Tiêu chí đo được |
| --- | --- | --- |
| `[R-N044-01]` | Che khuất (`occluded`) | Bật `occluded=1` khi vật thể bị che khuất **≥ 15–20%** diện tích quan sát (theo quy tắc Day 13); nếu bị che < 15% thì đặt `occluded=0`. |
| `[R-N044-02]` | Thưa điểm & giữ/xóa hộp | Giữ hoặc thêm hộp khi vật trong bán kính ≤ 50 m có **≥ 5 điểm LiDAR** hoặc nhận diện rõ trên ảnh camera; xóa hộp ma nếu < 5 điểm và không thấy vật thật trên camera hoặc trùng nền/tường/cây/hộp trùng (BEV-IoU > 0,30). **(ĐX-01)** Hộp trong **≤ 30 m có ≥ 20 điểm**: không xóa khi chưa đối chiếu camera và ghi chú; hộp lệch vị trí thì sửa, không xóa. |
| `[R-N044-03]` | Hướng đầu xe (`yaw`) | Mũi tên hướng hộp chỉ đúng đầu xe đối chiếu theo ảnh camera (đèn pha phía trước, đèn hậu phía sau); sai lệch hướng **≤ 30°** (lệch > 90° là ngược đầu — mức nặng). |
| `[R-N044-04]` | Đáy chạm mặt đường (`z`) | Đáy hộp (`z - h/2`) chạm hàng điểm mặt đường, độ lệch lơ lửng hoặc chìm **≤ 0,30 m** (khi chỉnh phải hạ nguyên khung ở view Side, không kéo riêng cạnh đáy). |
| `[R-N044-05]` | Ranh giới lớp (Car / Truck / Bus / Cyclist / Pedestrian) | Xe con, SUV, MPV gán `Car`; xe tải, bán tải/van có khoang chở hàng gán `Truck`; xe buýt/xe khách thân dài (> 10 m) gán `Bus`; người đang ngồi hoặc điều khiển xe đạp/xe máy gán 1 hộp `Cyclist`; người đi bộ hoặc dắt xe riêng gán `Pedestrian`. **(ĐX-03)** Hộp `Pedestrian` và `Cyclist` chồng nhau trên cùng một người → giữ **đúng một** hộp theo camera (đang lái → `Cyclist`, đang dắt → `Pedestrian`), không xóa cả hai. |
| `[R-N044-06]` | Kích thước & tâm hộp | Các chiều dài/rộng/cao ôm sát cụm điểm, nằm trong khoảng Bảng 4.3 ± 15% (sai số mỗi chiều ≤ 15% so với vật); tâm hộp lệch cụm điểm **≤ 0,30 m** (BEV-IoU ≥ 0,70). |
| `[R-N044-07]` | Phạm vi **(ĐX-02)** | Chỉ vẽ vật có tâm cách LiDAR **≤ 50 m** theo phương ngang, ưu tiên ≤ 30 m; tâm > 50 m → không vẽ. Bỏ qua xe thu dữ liệu (tâm < 1 m). Hộp vẽ bằng tool auto-cuboid phải chỉnh khỏi kích thước mặc định 4,57 × 1,93 × 1,69 m. |
| `[R-N044-08]` | Hộp thẳng đứng **(ĐX-04)** | Chỉ xoay quanh trục đứng ở view Top; ở Side/Front chỉ kéo nguyên hộp hoặc chấm góc. Mọi hộp có `rx = ry = 0` trước khi xuất snapshot. |

## Bảng mã lỗi chốt (E1–E8, không đổi so với v0)

| Mã | Lỗi | Tiêu chí nhận ra | Mức mặc định |
| --- | --- | --- | --- |
| `E1` | Sai hướng | Yaw lệch > 90°: **nặng** (ngược đầu); lệch 30°–90°: **chính** | nặng / chính |
| `E2` | Sai đáy z | Đáy hộp lơ lửng hoặc chìm > 0,30 m so với mặt đường | chính |
| `E3` | Sai kích thước | Dài, rộng hoặc cao lệch > 15% hoặc ngoài khoảng Bảng 4.3 | chính |
| `E4` | Sai lớp | Nhầm lớp (`Pedestrian ↔ Cyclist` là **nặng**; còn lại **chính**) | nặng / chính |
| `E5` | Thiếu vật | Vật đủ điều kiện trong 50 m chưa có hộp (≤ 30 m: **nặng**; 30–50 m: **chính**) | nặng / chính |
| `E6` | Hộp ma / trùng | Hộp không có vật thật (ít điểm, trùng đất/tường/cây) hoặc hộp trùng | chính |
| `E7` | Lệch tâm | Tâm hộp lệch > 0,30 m so với cụm điểm (Gold: BEV-IoU ∈ [0,5; 0,7)) | chính |
| `E8` | Sai che khuất | `occluded` bật/tắt sai so với ngưỡng 15–20% | nhẹ |
