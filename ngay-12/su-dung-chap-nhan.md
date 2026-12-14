# Sử dụng chấp nhận được · chu trình 2

Các quyết định áp dụng cho [dữ liệu gốc của từng tình huống](../du-lieu/tinh-huong-su-dung.csv) theo [giới hạn của CC1–CC3](../du-lieu/cong-cu-genai.csv).

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nhân viên marketing có thể nhờ CC1 viết lại nội dung CASE12 đã công bố trên website. |
| S2 | MAT | KHONG | Đoạn mã cần tìm lỗi tiết lộ thuật toán ghép chuyến của CaseCo. CC1 chỉ nhận dữ liệu công khai và nhà cung cấp có thể dùng mã đã gửi để huấn luyện. |
| S3 | MAT | KHONG | 200 phiếu khiếu nại có họ tên và số điện thoại của khách, vượt mức NOI_BO của CC2. Chỉ xem xét bản đã ẩn danh toàn bộ, kể cả phần mô tả, và được xếp lại ở mức NOI_BO trở xuống. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không có dữ liệu cá nhân. Trưởng nhóm vận hành có thể soạn biên bản bằng tài khoản CC2 theo hợp đồng của CaseCo. |
| S5 | NOI_BO | CO_DIEU_KIEN | Doanh thu theo quận chưa công bố. CC3 chỉ được trả số liệu tổng hợp của các quận mà chuyên viên có quyền xem và phải ghi nhật ký truy vấn. |
| S6 | HAN_CHE | KHONG | Hồ sơ ứng viên có ảnh căn cước và lý lịch tư pháp. Riêng ảnh căn cước đã vượt mức MAT của CC3 nên không được gửi hồ sơ để tóm tắt. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ gửi cho CC1 khi câu hỏi, nội dung trích dẫn và tệp đính kèm đều thuộc CONG_KHAI. Nếu còn phần chưa phân loại thì không gửi.

**Đối chiếu Ngày 5:** S3 và S6 theo [bảng phân loại trường](https://github.com/uscalurn/K5-L3-Track5-Day05-DK-SecurityLifecycle/blob/4da783dd714e4756ecefe789eb5432bb4c775ce3/ngay-05/phan-loai-truong.csv). S5 theo [Charter, mục báo cáo doanh thu tổng hợp](https://github.com/uscalurn/K5-L3-Track5-Day05-DK-SecurityLifecycle/blob/4da783dd714e4756ecefe789eb5432bb4c775ce3/capstone/van-hanh/charter-v0.md#L55). Nếu số liệu theo quận vẫn cho phép nhận diện khách, phải dừng và phân loại lại.
