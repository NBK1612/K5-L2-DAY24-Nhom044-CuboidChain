# Báo cáo Đối chiếu Gold Ẩn & Phân tích Bản v1 · Nhom044

- **Phụ trách ghi nhận:** `XANH` (QA Lead · Nhóm `Nhom044` · Lớp `K5-L2`)
- **Bộ snapshot v1 đã khóa để chấm Gold:** `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`, `r2_L4_K2.csv`, `r2_L5_K2.csv` (`30` frame, `380` cuboid trong `≤ 50 m`, `23` hộp ngoài `50 m`, tổng `403` hộp)
- **Mã băm SHA256 gộp 5 snapshot v1:** `976c54cf1af98f9b203d2e1460baef558b6770d098432aa9f5798e9ef94ae988`
- **Trạng thái công bố Gold ẩn từ Coach:** **Chưa mở / Chờ Coach chạy chấm và công bố bảng Gold ẩn trên bộ snapshot v1 đã khóa.** Nhóm tuyệt đối không tự tính hay sử dụng nguồn Gold ngoài buổi theo quy định `RUBRIC.md`.

---

## 1. Bảng số liệu đối chiếu Gold ẩn (Coach chấm từ bộ v1)

| Chỉ số | Kết quả từ bảng Coach chiếu |
| --- | --- |
| F1 `Car` | Chờ Coach công bố |
| F1 `Truck` | Chờ Coach công bố |
| F1 `Bus` | Chờ Coach công bố |
| F1 `Cyclist` | Chờ Coach công bố |
| F1 `Pedestrian` | Chờ Coach công bố |
| **F1 trung bình có trọng số** | **Chờ Coach công bố** |
| Số ca ngược đầu (> 90°) | Chờ Coach công bố |
| Sai số đáy trung bình | Chờ Coach công bố |
| Sai số kích thước trung bình | Chờ Coach công bố |
| Chuyển tiếp `T → K1` / `K1 → K2` (Bắt thật / Gây thêm / Bỏ lọt) | Chờ Coach công bố |

---

## 2. Ba nhận xét có số liệu từ kiểm định nội bộ bản v1 (`checks.py` 6 luật, QC 5 & chuỗi snapshot `r0 → r1 → r2`)

### Nhận xét 1 · Lỗi còn sót sau bản v1 cần ưu tiên khắc phục
- Chạy bộ **`ket-qua/checks.py` (6 luật chính thức)** trên toàn lô `380` cuboid `≤ 50 m` phát hiện còn **`20 / 380` (`5,26%`) hộp bị gắn cờ** (`21` cờ tổng cộng): **`10` cờ `R_NGUOC_DAU` (`E1`)** (`L1: 6`, `L4: 4`), **`5` cờ `R_DAY` (`E2`)** (`L1: 3`, `L3: 2`), **`5` cờ `R_SIZE` (`E3`)** (`L4: 5`) và **`1` cờ `R_MA_NEN` (`E6`)** (`L1: #3804`). Riêng `L2` và `L5` đạt `0` cờ.
- Nghiệm thu **QC 5** trên mẫu ngẫu nhiên phân tầng `60` hộp (`seed = 20261210`) ghi nhận **`4 / 60` (`6,67%`, Wilson 95% CI: `2,6–16,0%`) lỗi chính**, vượt ngưỡng `≤ 5%` (`3/60`).
- Ngoài phạm vi `50 m`, bản v1 vẫn còn **`23` hộp** (`L2: 15`, `L5: 7`, `L3: 1`) vi phạm quy tắc `[R-N044-07]` (ĐX-02).

### Nhận xét 2 · Thao tác kiểm có thể gây thêm lỗi ("kiểm quá tay") và cách phòng tránh
- **Ca mất đối tượng thật (`E5` nặng):** Tại `L4 · s01f35` (`x = -6,87, y = -6,66`, khoảng cách `9,6 m ≤ 30 m`), hộp `Pedestrian #5699` có **`333` điểm LiDAR** (`z ∈ [-1,2; 0,0] m`) và hiện rõ trên `cam07`/`cam01` đã được `K1 (XANH)` thêm đúng ở `r1_L4_K1.csv`, nhưng bị xóa mất trước khi khóa `r2_L4_K2.csv` → tạo ra **`1` lỗi `E5` nặng** khiến toàn lô bị **`Rework`**.
- **Ca chỉnh đáy ngược chiều ở vòng 2:** Tại `L5 · s01f47`, hộp `Car #4727` đã được căn đáy khớp mặt đường ở `r2_L5_T.csv` (`z = +0,529 m`), bị hạ chìm xuống `z = -0,327 m` (lệch `-0,78 m`) ở `r2_L5_K1.csv` trước khi `K2` khôi phục về `z = +0,452 m` (`0` cờ).
- **Cách phòng tránh:** Tuân thủ nghiêm ĐX-01 (`[R-N044-02]`: không xóa hộp `≤ 30 m` có `≥ 20` điểm khi chưa đối chiếu camera và lát cắt `z`) và bắt buộc chạy cổng QC `checks.py` sau mọi lượt `K1`, `K2` trước khi xuất snapshot.

### Nhận xét 3 · Đồng thuận cao giữa các lượt kiểm chưa đồng nghĩa đúng so với Gold
- Trên phần `L5`, có **`70 / 100` (`70%`)** hộp ở cuối vòng 1 (`r1_L5_K2.csv`) được cả 3 lượt `T → K1 → K2` giữ nguyên từ pre-label `r0_L5.csv`.
- Trên toàn lô v1 sau 2 vòng (6 lượt chỉnh sửa/kiểm chéo), vẫn có **`20 / 380` (`5,26%`)** hộp mang cờ `E1`/`E2`/`E3`/`E6` đi lọt qua cả `K1` và `K2` (ví dụ `L1 · s05f18 #3804` đồng thời vi phạm `R_DAY` lệch đáy `-0,68 m` và `R_MA_NEN`; `L3 · s03f09 #8492` lệch đáy `-0,72 m`). Điều này xác nhận rằng tỷ lệ đồng thuận nội bộ cao chỉ phản ánh việc người kiểm giữ giống nhau, không thay thế được cổng kiểm hình học tự động và bước đối chiếu với Gold ẩn của Coach.
