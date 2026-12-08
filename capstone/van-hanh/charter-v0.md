# Charter quản trị dữ liệu CaseCo · v0 · Nhóm NguyenKhanhVinh

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- **Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao:** Danh mục [`capstone/khung-ai/danh-muc-ai.csv`](../khung-ai/danh-muc-ai.csv) ghi nhận **11 hệ thống AI** (7 hệ thống chính thức `A01, A03, A05, A06, A08, A10, A11` và 4 công cụ shadow AI `A12–A15`), kèm 4 quy tắc cố định viết tay (`A02, A04, A07, A09`) để theo dõi chống phân biệt đối xử. Trong 11 hệ thống AI có **8 hệ thống tác động nội bộ `CAO`** (`A05, A08, A10, A11` và 4 công cụ shadow `A12–A15`); theo Luật 134/2025, NĐ 142/2026 và Danh mục QĐ 33/2026 hiện có `0` hệ thống `CAO`, `2` hệ thống `TRUNG_BINH` (`A06, A13`) và `9` hệ thống `THAP`. Ba trọng tâm ưu tiên xử lý ngay theo sổ rủi ro [`ngay-07/risk-register.csv`](../../ngay-07/risk-register.csv) là: (1) công cụ shadow AI `A12` (Trợ lý lập trình trình duyệt, rủi ro cao nhất **25/25** do nguy cơ lộ mã nguồn và chuỗi kết nối CSDL sản xuất); (2) shadow AI `A13` (ChatMau bản web miễn phí, **20/25** do lộ tên, SĐT khách hàng và sinh quảng cáo không gắn nhãn AI); và (3) hệ thống chính thức `A10` DriverFast (**20/25**) phải giữ trạng thái `CHUA_DUNG_DUOC` cho tới khi khắc phục thiên lệch nhãn lịch sử và thiếu đại diện nhóm thiểu số.
- **Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở từng giai đoạn vòng đời AI:** Theo bản đồ [`ngay-07/vong-doi.csv`](../../ngay-07/vong-doi.csv), CaseCo dùng lại 8 kiểm soát nền tảng tại 5/7 giai đoạn: `K6` (cơ sở pháp lý, sự đồng ý theo mục đích) và `K7` (DPIA) tại `DINH_HINH`; `K1` (catalog/lineage), `K2` (chất lượng dữ liệu), `K3` (phân loại trường), `K4` (ma trận truy cập), `K6` và `K8` (quyền xóa/phản đối) tại `DU_LIEU`; `K1, K3` tại `XAY_DUNG`; `K4` tại `TRIEN_KHAI`; và `K5` (lịch lưu giữ/tiêu hủy có bằng chứng), `K8` tại `THU_HOI`.
- **Kiểm soát mới riêng cho AI và giai đoạn áp dụng:** Để lấp hai giai đoạn còn trống và tăng cường giám sát vận hành (`ngay-07/vong-doi.csv`), CaseCo bổ sung 3 kiểm soát bắt buộc: `M1` Kiểm định trước phát hành (độ chính xác, tỷ số công bằng theo nhóm, Cramér's V biến đại diện và kiểm thử tình huống biên) tại giai đoạn `KIEM_DINH`; `M2` Giám sát vận hành liên tục (trôi dạt dữ liệu PSI, suy giảm F1-score, tỷ lệ khiếu nại và cơ chế dừng khẩn cấp chuyển về duyệt thủ công) tại giai đoạn `GIAM_SAT`; và `M3` Quy trình con người rà soát, giải thích lý do và đảo quyết định (Human-in-the-loop) tại giai đoạn `TRIEN_KHAI`.
- **Quy tắc bắt buộc datasheet trước khi huấn luyện và người phê duyệt:** Mọi tập dữ liệu dự kiến đưa vào huấn luyện hoặc tái huấn luyện mô hình AI phải lập Datasheet đủ 7 mục theo chuẩn Gebru và cộng sự (2021) kèm số liệu định lượng xác thực (mẫu chuẩn tại [`ngay-07/datasheet.md`](../../ngay-07/datasheet.md) và [`ket-qua/so-lieu-datasheet.md`](../../ket-qua/so-lieu-datasheet.md)), chứng minh đủ sự đồng ý riêng cho mục đích huấn luyện theo Luật 91/2025 Điều 9 và đã lọc bỏ 100% hồ sơ phản đối. Datasheet chỉ được phê duyệt khi có chữ ký đồng thuận của **Owner nghiệp vụ của tập dữ liệu** (ví dụ: Trưởng phòng Tuyển dụng tài xế đối với DriverFast) và **Nhân sự bảo vệ dữ liệu cá nhân (DPO)**; mọi tập dữ liệu có kết luận `CHUA_DUNG_DUOC` bị chặn hoàn toàn ở cổng huấn luyện.
- **Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình:** Theo [`ngay-07/quyet-dinh-thuoc-tinh.csv`](../../ngay-07/quyet-dinh-thuoc-tinh.csv), các thuộc tính được bảo vệ theo Bộ luật Lao động 2019 khoản 8 Điều 3 (`gioi_tinh`, `tuoi`, `hon_nhan`) và chiều kiểm soát thiên lệch vùng miền (`khu_vuc`) tuyệt đối không đưa vào làm đặc trưng đầu vào (`DAC_TRUNG`), mà tách riêng vào bảng `KIEM_DINH` có kiểm soát truy cập chặt (liên kết qua khóa `ma_ho_so`) để phục vụ kiểm định công bằng định kỳ và Ngày 10. Đồng thời loại bỏ toàn bộ định danh trực tiếp và biến đại diện có Cramér's V ≥ 0,20 (`ho_ten`/`ten_dem` V = 1,00, `thiet_bi` V = 0,33, `nam_kinh_nghiem` thiếu lệch theo giới V = 0,30).
- **Bốn yêu cầu kiểm được cốt lõi rút từ nguyên tắc AI của OECD (kèm điều kiện cổng datasheet Y5, Y6):** Chi tiết tại [`ngay-07/yeu-cau-kiem-duoc.csv`](../../ngay-07/yeu-cau-kiem-duoc.csv):
  - `Y1` (`QUYEN_CON_NGUOI`): Tỷ số tỷ lệ đề xuất duyệt (nhóm thấp nhất / cao nhất) ≥ 0,80 ở cả 3 chiều giới tính, nhóm tuổi và khu vực · Owner: Trưởng phòng Tuyển dụng tài xế · Nhịp kiểm: `MOI_PHIEN_BAN`.
  - `Y2` (`MINH_BACH`): 100% thông báo từ chối có ghi rõ dùng AI, nêu ≥ 2 lý do chính và hướng dẫn khiếu nại; phản hồi yêu cầu xem lại ≤ 3 ngày làm việc · Owner: Trưởng phòng Tuyển dụng tài xế · Nhịp kiểm: `HANG_THANG`.
  - `Y3` (`AN_TOAN`): Chỉ số lệch phân phối đầu vào PSI < 0,20 và F1-score giảm ≤ 5 điểm phần trăm so với mốc kiểm định phát hành (vượt ngưỡng tự chuyển duyệt thủ công) · Owner: Trưởng khối Vận hành tài xế · Nhịp kiểm: `HANG_THANG`.
  - `Y4` (`TRACH_NHIEM`): 100% khiếu nại được nhân sự có thẩm quyền xem lại trong ≤ 5 ngày làm việc và 100% sự cố AI mức cao được khoanh vùng trong ≤ 24 giờ · Owner: Trưởng phòng Tuyển dụng tài xế · Nhịp kiểm: `HANG_THANG`.
  - Bổ sung hai điều kiện từ datasheet trước khi tái huấn luyện DriverFast: `Y5` (`TANG_TRUONG_BAO_TRUM` — nhóm Nữ và `50+` đạt ≥ 15% tổng mẫu hoặc ≥ 200 hồ sơ/nhóm và tỷ số duyệt nhãn đã chuẩn hóa ≥ 0,80 ở cả 3 chiều · Trưởng phòng Tuyển dụng tài xế · `MOI_PHIEN_BAN`) và `Y6` (`QUYEN_CON_NGUOI` — 0% hồ sơ phản đối bị lọt, Cramér's V < 0,20 cho mọi đặc trưng, chênh lệch thiếu `nam_kinh_nghiem` giữa Nam và Nữ ≤ 5 điểm phần trăm · Nhân sự bảo vệ dữ liệu cá nhân (DPO) · `MOI_PHIEN_BAN`).

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>
