# Guideline v0 · Nhom044 · Day 24

- **Guideline owner:** HUY
- **Phạm vi:** 5 lớp cố định (`Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`), kiểm trong bán kính ngang **≤ 50 m** theo tâm hộp. Mỗi cuboid là `Shape` (không dùng Track).

## 1. Quy tắc gán nhãn đo được (Rule ID `R-N044-01` → `R-N044-06`)

| Rule ID | Chủ đề | Tiêu chí đo được |
| --- | --- | --- |
| `[R-N044-01]` | Che khuất (`occluded`) | Bật `occluded=1` khi vật thể bị che khuất **≥ 15–20%** diện tích quan sát (theo quy tắc Day 13); nếu bị che < 15% thì đặt `occluded=0`. |
| `[R-N044-02]` | Thưa điểm & giữ/xóa hộp | Giữ hoặc thêm hộp khi vật trong bán kính ≤ 50 m có **≥ 5 điểm LiDAR** hoặc nhận diện rõ trên ảnh camera; xóa hộp ma nếu < 5 điểm và không thấy vật thật trên camera hoặc trùng nền/tường/cây/hộp trùng (BEV-IoU > 0,30). |
| `[R-N044-03]` | Hướng đầu xe (`yaw`) | Mũi tên hướng hộp chỉ đúng đầu xe đối chiếu theo ảnh camera (đèn pha phía trước, đèn hậu phía sau); sai lệch hướng **≤ 30°** (lệch > 90° là ngược đầu — mức nặng). |
| `[R-N044-04]` | Đáy chạm mặt đường (`z`) | Đáy hộp (`z - h/2`) chạm hàng điểm mặt đường, độ lệch lơ lửng hoặc chìm **≤ 0,30 m** (khi chỉnh phải hạ nguyên khung ở view Side, không kéo riêng cạnh đáy). |
| `[R-N044-05]` | Ranh giới lớp (Car / Truck / Bus / Cyclist / Pedestrian) | Xe con, SUV, MPV gán `Car`; xe tải, bán tải/van có khoang chở hàng gán `Truck`; xe buýt/xe khách thân dài (> 10 m) gán `Bus`; người đang ngồi hoặc điều khiển xe đạp/xe máy gán 1 hộp `Cyclist`; người đi bộ hoặc dắt xe riêng gán `Pedestrian`. |
| `[R-N044-06]` | Kích thước & tâm hộp | Các chiều dài/rộng/cao ôm sát cụm điểm, nằm trong khoảng Bảng 4.3 ± 15% (sai số mỗi chiều ≤ 15% so với vật); tâm hộp lệch cụm điểm **≤ 0,30 m** (BEV-IoU ≥ 0,70). |

## 2. Bảng mã lỗi chốt (E1–E8)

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
