# TEAM · Track 5 · Day 07

- **Tên nhóm:** NguyenKhanhVinh
- **Lớp:** K5 · L3 · Track 5
- **Nhóm đọc chéo datasheet của chúng tôi:** Tự rà soát theo rubric và đối chiếu số liệu `ket-qua/so-lieu-datasheet.md` (nhóm 1 thành viên)

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @vinhnk2753-blip | Nguyễn Khánh Vinh | 2A202603390 | Thực hiện toàn bộ Chu trình 1–3 (`vong-doi.csv`, `su-co.csv`, `yeu-cau-kiem-duoc.csv`), Lab A (`quyet-dinh-nguon.csv`, `quyet-dinh-thuoc-tinh.csv`, `datasheet.md`), Lab B (`khao-sat-phan-loai.csv`, `danh-muc-ai.csv`, `risk-register.csv`), ghi chép `lab-7.md` và mục Quản trị AI trong `charter-v0.md` |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`). (Nhóm 1 thành viên nên `@vinhnk2753-blip` đảm nhiệm cả ba vai.)

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | @vinhnk2753-blip | @vinhnk2753-blip | @vinhnk2753-blip |
| Chu trình 2 · rủi ro AI | @vinhnk2753-blip | @vinhnk2753-blip | @vinhnk2753-blip |
| Chu trình 3 · yêu cầu kiểm được | @vinhnk2753-blip | @vinhnk2753-blip | @vinhnk2753-blip |
| Lab 7 | @vinhnk2753-blip | @vinhnk2753-blip | @vinhnk2753-blip |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @vinhnk2753-blip

- Việc đã làm: Thực hiện đầy đủ Chu trình 1–3, kiểm định nguồn gốc và biến đại diện lập datasheet cho tập huấn luyện DriverFast (`CHUA_DUNG_DUOC` trên 977 hồ sơ `S1B_APP`), phân loại 14 phản hồi khảo sát phát hiện 4 công cụ shadow AI (`A12`–`A15`), đối chiếu Luật 134/NĐ 142/QĐ 33 cho danh mục 11 hệ thống AI, lập sổ rủi ro 10 rủi ro (`risk-register.csv`) và hoàn thiện mục Quản trị AI trong Charter.
- Điều học được: Bỏ thuộc tính nhạy cảm không làm mô hình hết thiên lệch vì biến đại diện (`ten_dem` V = 1,00, `nam_kinh_nghiem` thiếu lệch V = 0,30) và nhãn lịch sử vẫn giữ thiên lệch; đồng thời mức rủi ro pháp lý theo Danh mục QĐ 33/2026 (`THAP` với DriverFast, SafeScore, phát hiện gian lận) có thể khác xa tác động nội bộ (`CAO`), còn rủi ro điểm cao nhất lại đến từ shadow AI chưa ai phê duyệt (`A12`, 25/25).
