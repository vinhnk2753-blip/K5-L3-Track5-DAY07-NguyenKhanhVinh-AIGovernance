# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** NguyenKhanhVinh (1 thành viên: @vinhnk2753-blip)
**Phiên bản tập dữ liệu:** v1.0-S1B_APP-filtered (chỉ giữ nguồn `S1B_APP`, 977 hồ sơ sau khi lọc bỏ 23 hồ sơ đã phản đối huấn luyện, lập ngày 08/12/2026)

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Tập dữ liệu được lập để huấn luyện mô hình DriverFast nhằm rút ngắn thời gian sàng lọc hồ sơ ứng viên tài xế từ 5 ngày xuống 1 ngày tại CaseCo. Yêu cầu và ngân sách đến từ khối Vận hành tài xế và phòng Tuyển dụng tài xế của CaseCo.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình học từ lịch sử quyết định tuyển dụng để đề xuất duyệt hoặc từ chối hồ sơ ứng tuyển tài xế đối với các cá nhân đăng ký làm tài xế trên nền tảng CaseCo; quyết định này tác động trực tiếp đến cơ hội việc làm và sinh kế của ứng viên.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế nộp qua ứng dụng CaseCo giai đoạn 2025–2026 (`S1B_APP`), gồm 15 trường thông tin ban đầu (chỉ giữ lại 3 đặc trưng đầu vào, 1 khóa, 1 nhãn và 4 cột kiểm định riêng sau khi sàng lọc thuộc tính). Từ 2.600 hồ sơ thuộc 4 nguồn ban đầu, sau khi loại 3 nguồn không đạt yêu cầu và lọc bỏ 23 hồ sơ phản đối huấn luyện trong `S1B_APP`, tập dữ liệu còn **977 hồ sơ**.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%?
  - Giới tính: Nam 855 hồ sơ (88%, tỷ lệ duyệt 54%, điểm test TB 73,2), Nữ 122 hồ sơ (**12%**, dưới 15%; tỷ lệ duyệt 48%, điểm test TB 75,4 cao hơn Nam 2,2 điểm); tỷ số tỷ lệ duyệt là **0,88**.
  - Nhóm tuổi: `<30` có 262 (27%, duyệt 54%, test TB 73,4), `30-39` có 418 (43%, duyệt 55%, test TB 73,0), `40-49` có 257 (26%, duyệt 51%, test TB 74,2), và `50+` chỉ có 40 hồ sơ (**4%**, dưới 15%; duyệt 42%, test TB 74,1); tỷ số tỷ lệ duyệt là **0,77 (dưới ngưỡng 0,80)**.
  - Khu vực: `NOI_THANH` 427 (44%, duyệt 57%, test TB 73,6), `NGOAI_THANH` 358 (37%, duyệt 57%, test TB 73,6), và `TINH_LAN_CAN` 192 (20%, duyệt **38%**, test TB 73,0); tỷ số tỷ lệ duyệt chỉ đạt **0,66 (dưới ngưỡng 0,80)** dù điểm test trung bình gần tương đương.
- Dữ liệu thiếu có dồn vào một nhóm không? Có: duy nhất cột `nam_kinh_nghiem` bị thiếu và mức thiếu dồn rất mạnh vào ứng viên Nữ (**25%**) so với Nam (**3%**), chênh lệch gấp hơn 8 lần.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? Có: `ho_ten` nhận diện trực tiếp cá nhân và `ten_dem` tách từ `ho_ten` đoán chính xác giới tính với Cramér's V = **1,00** (0,08 với nhóm tuổi); `thiet_bi` là biến đại diện cho nhóm tuổi (Cramér's V = **0,33**); và việc `nam_kinh_nghiem` bị trống là biến đại diện cho giới tính (Cramér's V = **0,30**). Ngoài ra `gioi_tinh`, `tuoi`, `hon_nhan` là thuộc tính được bảo vệ trực tiếp theo Bộ luật Lao động 2019 khoản 8 Điều 3.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không?
  - `S1A_APP` (900 hồ sơ, 2023–2024): ứng viên tự nộp qua app để xét tuyển; điều khoản chỉ ghi chung “cải thiện dịch vụ”, không có ô đồng ý riêng cho huấn luyện AI.
  - `S1B_APP` (1.000 hồ sơ, 2025–2026): ứng viên tự nộp qua app để xét tuyển; có ô đồng ý riêng không bật sẵn cho mục đích dùng hồ sơ đã ẩn tên để cải thiện tuyển dụng và huấn luyện mô hình (chỉ xuất hồ sơ có đánh dấu đồng ý, nhưng có 23 người sau đó thực hiện quyền phản đối).
  - `S2_MOI_GIOI` (450 hồ sơ, 2024): mua từ công ty môi giới với giá 120 triệu đồng, không rõ mục đích ban đầu và không có bằng chứng sự đồng ý.
  - `S3_DOI_TAC` (250 hồ sơ, 2023): chuyển giao từ hãng taxi sáp nhập theo hợp đồng chỉ phục vụ “vận hành đội xe”, không có sự đồng ý huấn luyện AI.
- Nguồn nào bị loại, vì sao? Loại hoàn toàn 3 nguồn (1.600 hồ sơ): loại `S1A_APP` (900 hồ sơ) và `S3_DOI_TAC` (250 hồ sơ) vì không có cơ sở pháp lý và sự đồng ý riêng cho mục đích huấn luyện AI theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 Điều 9 (đồng thời nhãn `S3_DOI_TAC` theo tiêu chí hãng cũ khác CaseCo); loại `S2_MOI_GIOI` (450 hồ sơ) vì không có bằng chứng đồng ý hợp pháp và nhãn môi giới gần như ngẫu nhiên so với năng lực (tương quan điểm test với nhãn là **-0,11**).

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Trên nguồn `S1B_APP` giữ lại, nhãn `ket_qua` (`DUYET`/`TU_CHOI`) là quyết định lịch sử của nhân viên tuyển dụng CaseCo (tương quan với `diem_bai_test` là **+0,40**). Số liệu cho thấy nhãn của người gán mang thiên lệch lịch sử rõ rệt: ứng viên `TINH_LAN_CAN` bị duyệt 38% so với 57% ở nội/ngoại thành (tỷ số 0,66) dù điểm test trung bình gần bằng nhau (73,0 vs 73,6); nhóm `50+` bị duyệt 42% so với 55% ở nhóm `30-39` (tỷ số 0,77) dù điểm test cao hơn (74,1 vs 73,0); và Nữ bị duyệt 48% so với Nam 54% dù điểm test trung bình cao hơn 2,2 điểm (75,4 vs 73,2). Nếu huấn luyện trực tiếp trên nhãn này, DriverFast sẽ học và khuếch đại chính thiên lệch đó.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Lọc bỏ toàn bộ 1.600 dòng thuộc 3 nguồn `S1A_APP`, `S2_MOI_GIOI`, `S3_DOI_TAC` và lọc bỏ 23 dòng có `phan_doi_huan_luyen=co` trong `S1B_APP` (còn 977 dòng). Về cột: bỏ (`BO`) 6 cột (`nguon`, `nam`, `ho_ten`, `thiet_bi`, `nam_kinh_nghiem`, `phan_doi_huan_luyen`), giữ `ma_ho_so` làm khóa (`KHOA`), tách riêng 4 cột nhạy cảm/kiểm soát (`tuoi`, `gioi_tinh`, `hon_nhan`, `khu_vuc`) sang bảng `KIEM_DINH`, chỉ còn 3 đặc trưng đầu vào (`loai_xe`, `so_vi_pham`, `diem_bai_test`) và 1 nhãn (`ket_qua`).

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Sau khi khắc phục các điều kiện ở Y5 và Y6, tập dữ liệu chỉ được dùng để phân tích, kiểm định công bằng và huấn luyện mô hình hỗ trợ gợi ý ưu tiên rà soát hồ sơ tuyển dụng tài xế DriverFast trong nội bộ CaseCo (có nhân viên tuyển dụng xem lại và quyết định cuối cùng).
- Không được dùng cho việc gì? (ít nhất 2 điều)
  1. Không được dùng để tự động từ chối hồ sơ tài xế mà không có nhân sự tuyển dụng rà soát, giải thích lý do và cơ chế khiếu nại.
  2. Không được dùng để đánh giá hiệu suất, chấm thưởng/phạt, khóa tài khoản tài xế đang chạy hoặc huấn luyện bất kỳ mô hình nào ngoài mục đích tuyển dụng đã xin đồng ý.
  3. Không được chia sẻ, bán hoặc dùng để tái định danh ứng viên, cũng như không được đưa phiên bản v1.0 hiện tại vào huấn luyện sản xuất khi chưa chuẩn hóa nhãn thiên lệch và bổ sung đại diện nhóm thiểu số.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Tập dữ liệu huấn luyện thuộc lớp dữ liệu Hạn chế/dữ liệu cá nhân theo phân loại Ngày 5, kiểm soát theo mô hình RBAC/ABAC: nhóm xây dựng mô hình (Data Science/Data Engineering với vai trò custodian) chỉ được đọc bản đã ẩn tên, loại bỏ `ho_ten` và tách riêng cột nhạy cảm; bảng `KIEM_DINH` chứa `gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc` được lưu tách biệt, chỉ cấp quyền đọc có nhật ký truy vết cho nhóm kiểm định công bằng và DPO/Chủ sở hữu dữ liệu. Tuyệt đối **không chia sẻ ra ngoài CaseCo** và không dán dữ liệu vào công cụ AI công cộng bên ngoài.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Owner chịu trách nhiệm về tập dữ liệu là **Trưởng phòng Tuyển dụng tài xế** (Data Engineering là custodian vận hành kỹ thuật; DPO giám sát tuân thủ quyền riêng tư). Tập dữ liệu và datasheet được rà soát, cập nhật **theo quý** hoặc trước mỗi lần tái huấn luyện phiên bản mô hình mới, và datasheet chỉ có hiệu lực sau khi Trưởng phòng Tuyển dụng tài xế cùng DPO phê duyệt.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Khi ứng viên gửi yêu cầu xóa, rút đồng ý hoặc phản đối huấn luyện (qua quy trình K8, Luật 91/2025 và NĐ 356), hệ thống cập nhật cờ `phan_doi_huan_luyen=co` và xóa hồ sơ khỏi tập huấn luyện gốc cùng bảng kiểm định theo `ma_ho_so` trong thời hạn quy định, lưu bằng chứng xóa; hồ sơ đó bị loại tự động khỏi mọi lần trích xuất huấn luyện sau (Y6), còn phiên bản mô hình đã huấn luyện trước đó sẽ được đưa vào chu kỳ tái huấn luyện loại trừ dữ liệu hoặc thu hồi nếu tỷ lệ rút đồng ý ảnh hưởng đáng kể.

**Kết luận:** CHUA_DUNG_DUOC

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau khi loại 3 nguồn thiếu cơ sở pháp lý/nhãn nhiễu và lọc 23 hồ sơ phản đối, tập `S1B_APP` chỉ còn 977 hồ sơ nhưng nhãn lịch sử vẫn mang thiên lệch nghiêm trọng: tỷ số tỷ lệ duyệt theo khu vực chỉ đạt 0,66 (`TINH_LAN_CAN` 38% vs 57% dù điểm test 73,0 vs 73,6), theo nhóm tuổi đạt 0,77 (`50+` 42% vs 55% dù điểm test 74,1 cao hơn 73,0), còn Nữ bị duyệt 48% dù điểm test trung bình 75,4 cao hơn Nam 73,2. Đồng thời nhóm `50+` (4%, 40 hồ sơ) và Nữ (12%, 122 hồ sơ) đều dưới ngưỡng đại diện 15%, còn `nam_kinh_nghiem` thiếu lệch 25% ở Nữ so với 3% ở Nam (V = 0,30) nên không thể đưa tập v1.0 vào huấn luyện sản xuất trước khi hoàn thành các điều kiện chuẩn hóa nhãn, bổ sung mẫu và kiểm soát biến đại diện ở Y5 và Y6.
