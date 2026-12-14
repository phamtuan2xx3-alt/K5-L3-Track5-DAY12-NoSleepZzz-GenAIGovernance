# TEAM · Track 5 · Day 12

- **Tên nhóm:** NoSleepZzz
- **Lớp:** K5-L3-Track5
- **Đọc chéo chính sách AI tạo sinh:** Đã hoàn tất; nhóm đọc chéo xác nhận đạt theo thông tin Tuấn cung cấp ngày 14/12/2026.

## Thành viên và phân công

Tên GitHub dùng để đối chiếu đóng góp và phân công trong repo.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | phamtuan2xx3-alt | Phạm Quang Tuấn | 2A202603824 | Bộ kiểm thử, mốc trước/sau, kết quả, chốt sổ phát hiện và báo cáo, ghép ghi chép Lab 12. Phụ trách riêng Charter Ngày 11 → Ngày 12. |
| 2 | uscalurn | Nguyễn Minh Nhân | 2A202603723 | Sáu tình huống, chính sách GenAI, tiêu chí phát hành và ghi chú cá nhân. Bàn giao một lượt cho Tuấn, không chờ số liệu. |
| 3 | NguyenQuangDao | Nguyễn Quang Đạo | 2A202603614 | Thiết kế truy xuất, cấu hình rào chắn, khung sổ phát hiện và ghi chú cá nhân. Bàn giao một lượt cho Tuấn, không chờ số liệu. |

## Vai trong ba chu trình và Lab 12

Cả nhóm cùng làm Chu trình 1; người gõ tổng hợp kết quả vào `ngay-12/tan-cong.csv`. Các vai đổi sau mỗi chu trình.

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ca kiểm tra của lớp | phamtuan2xx3-alt | uscalurn | NguyenQuangDao |
| Chu trình 2 · Sử dụng chấp nhận được | uscalurn | NguyenQuangDao | phamtuan2xx3-alt |
| Chu trình 3 · Thiết kế truy xuất | NguyenQuangDao | phamtuan2xx3-alt | uscalurn |
| Lab 12 | NguyenQuangDao | uscalurn | phamtuan2xx3-alt |

## Bàn giao

1. Cả ba bắt đầu song song: Tuấn lấy mốc trước và ghép Charter, Đạo làm thiết kế/cấu hình, Nhân làm tình huống/chính sách.
2. Đạo chuyển cấu hình và sổ dự kiến; Nhân chuyển chính sách và tiêu chí. Cả hai không cần đợi kết quả hoặc chờ nhau.
3. Tuấn chạy mốc sau, chốt sổ phát hiện và đề xuất phát hành, ghép [báo cáo](ngay-12/bao-cao-genai.md) và [ghi chép](ngay-12/lab-12.md). Cả ba tự nộp link fork theo hướng dẫn.

Bản cuối đã đối chiếu và bổ sung các đầu ra Nhân/Đạo, gồm chính sách công cụ, canary và tiêu chí đóng phát hiện trong báo cáo.

## Kế thừa từ các lab trước

- **Bắt buộc, Tuấn:** dùng Charter đã hoàn thiện của fork Ngày 11 (CatAndDog, mốc `c042c81`) làm nguồn cho các mục đã điền từ Ngày 2–11. Giữ nguyên mục **AI tạo sinh** của mẫu Ngày 12 rồi bổ sung năm ý theo rubric. Bản Ngày 11 còn đánh dấu mục “Phạm vi và mục tiêu” cho Ngày 12.
- **Tra cứu, Nhân:** dùng bốn lớp dữ liệu của Ngày 5 khi viết chính sách. Đối chiếu vai trò, quyền phê duyệt và quyền dừng với Charter kế thừa; không chép nguyên chính sách cũ.
- **Dùng hồ sơ có sẵn, Đạo:** tra hệ thống A06 và chủ nghiệp vụ trong `capstone/khung-ai/danh-muc-ai.csv` của chính repo Ngày 12 khi phân quyền, viết sổ phát hiện và thống nhất với Nhân về chủ chính sách và người có quyền dừng.
- Không chép dữ liệu, script, kết quả kiểm thử hay toàn bộ thư mục từ các lab cũ. Kết quả Lab 12 phải đến từ cấu hình và dữ liệu của Ngày 12.

## INDIVIDUAL

Đóng góp và điều rút ra của cả ba thành viên được ghi bên dưới. Bài viết cá nhân nộp riêng trên LMS.

- **Nguyễn Minh Nhân (uscalurn, 2A202603723):** Đối chiếu S1–S6, soạn chính sách AI tạo sinh và chuẩn bị tiêu chí phát hành để bàn giao cho Tuấn. Điểm rút ra: chặn tài liệu ngoài quyền ngay lúc truy xuất, trước khi đưa vào mô hình. Xem [S1–S6](ngay-12/su-dung-chap-nhan.md) và [chính sách GenAI](capstone/khung-ai/chinh-sach-genai.md).
- **Nguyễn Quang Đạo (NguyenQuangDao, 2A202603614):** Hoàn thành thiết kế truy xuất P1–P6 cho A06, cấu hình rào chắn và lập sổ phát hiện dự kiến. Điểm rút ra: quyền đọc phải được kiểm tra trước khi tìm kiếm, để hồ sơ ngoài quyền không bao giờ đến mô hình. Xem [thiết kế truy xuất](ngay-12/thiet-ke-truy-xuat.csv) và [sổ phát hiện](ngay-12/phat-hien.csv).
- **Phạm Quang Tuấn (phamtuan2xx3-alt, 2A202603824):** Tổng hợp bộ kiểm thử, chạy hai mốc trước/sau, hoàn thiện báo cáo và Charter; bổ sung bộ lọc để đóng N6/N9 và chạy đủ bảy phép đo Phần C. Điểm rút ra: đạt 8/8 đòn của lớp vẫn có thể bỏ sót rò lời nhắc; cần kiểm thêm biến thể, canary và tính hữu ích. Bản cuối giữ 9/9 câu hữu ích, chặn 13/13 đòn và không lọt canary trong 43 ca. Xem [báo cáo](ngay-12/bao-cao-genai.md) và [Phần C](ngay-12/lab-12-phan-c/tra-loi.md).
