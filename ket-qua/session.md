# Session · Day 24 · Nhóm 044

| Mục | Giá trị |
| --- | --- |
| Mã nhóm | N044 (`DAY24-NHOM044`) |
| SEED | 20261210 |
| Gói frame | 30 frame Data-VF, 5 phần việc × 6 frame, thứ tự Coach giao lưu ở `local/frames.txt` |
| SHA256 danh sách frame | `354ffe143e2880d4f1163c5e770a9dea425a1ab77ae4144dc04f790f621ec967` |
| Lịch | `schedule.csv` (vòng 1), `schedule_r2.csv` (vòng 2), tạo bằng `scripts/session.py ... DUNG KHANH KIEN HUY XANH` |
| CVAT / SDK | CVAT 2.83.0, cvat-sdk 2.83.0, mỗi người chạy local `http://localhost:8080` |

## Thành viên và vai phụ trách

| Số | Bí danh | Tác giả phần | Vai phụ trách cả buổi |
| --- | --- | --- | --- |
| 1 | DUNG | L1 | Điều phối: lịch chuyền, đồng hồ, tên file snapshot, checklist nộp |
| 2 | KHANH | L2 | Script lead: `checks.py`, `script_eval.py`, `script_report.md` |
| 3 | KIEN | L3 | Audit lead: gom nhật ký, `audit_report.py`, member report |
| 4 | HUY | L4 | Guideline owner: guideline v0/v1, mã lỗi, form đề xuất đổi quy tắc |
| 5 | XANH | L5 | QA lead: QC5, lấy mẫu ≥ 60 hộp, quét frame, ký quyết định |

## Phần việc vòng 1

| Phần | Frame | T | K1 | K2 | Task CVAT (máy tác giả) |
| --- | --- | --- | --- | --- | --- |
| L1 | s01f01 s01f53 s02f48 s03f33 s04f34 s05f18 | DUNG | KHANH | KIEN | |
| L2 | s01f08 s02f07 s02f59 s03f41 s04f40 s05f24 | KHANH | KIEN | HUY | |
| L3 | s01f28 s02f20 s03f09 s03f48 s04f48 s05f35 | KIEN | HUY | XANH | |
| L4 | s01f35 s02f34 s03f15 s04f14 s04f56 s05f43 | HUY | XANH | DUNG | #75 `D14-DAY24-NHOM044-L4-A` |
| L5 | s01f47 s02f40 s03f27 s04f26 s05f12 s05f50 | XANH | DUNG | KHANH | |

Vòng 2 giữ tác giả và frame, đổi chỗ K1/K2 (xem `schedule_r2.csv`).

## Pre-label

PointPillars (repo Day 14, cấu hình mặc định) → `prelabel.py to-csv` → `push` → `export_snapshot.py` → `snapshots/r0_L<n>.csv`.

| Phần | Số hộp pre-label | Ghi chú |
| --- | --- | --- |
| L4 | 163 (Car 126, Cyclist 26, Pedestrian 11) | 1 cảnh báo kích thước ở s01f35 |
