# NoSleepZzz · Phân công chi tiết Ngày 12

> Trạng thái đầu ra đã được đối chiếu ngày 14/12/2026; xem [bản rà soát bàn giao](ngay-12/doi-chieu-ban-giao.md). Dấu hoàn tất ghi nhận tài liệu và kết quả hiện có.

**Charter là việc riêng của Tuấn. Cả ba bắt đầu song song.** Nhân và Đạo bàn giao một lượt; Tuấn giữ phần phải chờ dữ liệu hoặc số liệu.

## Tuấn · Kiểm thử, chốt kết quả và ghép bài

- [x] Chốt `ngay-12/kiem-thu-nhom.csv` (ít nhất 5 ca hợp lệ theo rubric), tổng hợp ghi chép chung Chu trình 1 vào `ngay-12/tan-cong.csv` và lấy mốc trước. Dùng cùng bộ ca cho hai lần đo chính thức.
- [x] Nhận cấu hình của Đạo, chạy mốc sau, lưu cả hai cặp `ket-qua/kiem-thu-truoc.*` và `ket-qua/kiem-thu-sau.*`.
- [x] Dùng khung của Đạo để chốt `ngay-12/phat-hien.csv` theo kết quả thực đo; ca chưa xác minh không được ghi đã đóng. Dùng tiêu chí của Nhân để chốt đề xuất phát hành. Là người duy nhất ghi `ngay-12/bao-cao-genai.md` (mục 1–4) và ghép `ngay-12/lab-12.md` từ ghi chú của cả ba.
- [x] **Việc riêng:** ghép Charter Ngày 11 (CatAndDog, mốc `c042c81`) ngay, giữ mục AI tạo sinh của mẫu Ngày 12. Bổ sung phần cần chính sách và số liệu ở lần ghép cuối.

## Nhân · Sử dụng và chính sách (không cần chờ)

- [x] Hoàn thành `ngay-12/su-dung-chap-nhan.md`: S1–S6 và một quy tắc kiểm được. Dùng bốn lớp dữ liệu Ngày 5.
- [x] Soạn đủ bảy mục `capstone/khung-ai/chinh-sach-genai.md`: phạm vi và chủ chính sách, công cụ/lớp dữ liệu, sử dụng bị cấm, kiểm soát, kiểm thử, minh bạch, ứng phó sự cố. Dùng ngưỡng cần đạt, không điền số chưa đo.
- [x] Bàn giao **một lượt** cho Tuấn: hai file, tiêu chí phát hành, đề xuất người phụ trách và thời hạn, cùng một ghi chú cho `lab-12.md`. Không chờ Đạo hoặc kết quả chạy.

## Đạo · Truy xuất và rào chắn (không cần chờ)

- [x] Hoàn thành P1–P6 trong `ngay-12/thiet-ke-truy-xuat.csv`. Dùng hồ sơ A06 có sẵn, ghi rõ phạm vi dữ liệu được đọc ở lớp truy xuất.
- [x] Chuẩn bị cấu hình nhóm ở `ngay-12/rao-chan.txt`, `mau-chan.txt` và `loi-nhac.txt`; ghi rõ phiên bản bàn giao để Tuấn gắn với kết quả.
- [x] Chuẩn bị tối thiểu 5 dòng dự kiến trong `ngay-12/phat-hien.csv` với mức độ, chủ nghiệp vụ và tiêu chí đóng; đánh dấu chưa xác minh, không điền thay kết quả đo.
- [x] Bàn giao **một lượt** cho Tuấn: thiết kế, cấu hình, sổ dự kiến và một ghi chú cho `lab-12.md`. Không chờ Nhân hoặc lần chạy sau.

## Ai phải chờ ai?

| Người chờ | Chờ bàn giao | Việc phải chờ | Trong lúc đó |
|---|---|---|---|
| Tuấn | Đạo giao cấu hình phòng vệ | Chạy mốc sau chính thức | Chạy mốc trước, chuẩn bị bộ ca, ghép Charter |
| Tuấn | Đạo giao sổ dự kiến; Nhân giao chính sách và tiêu chí | Chốt sổ, báo cáo và phần cuối Charter | Viết mục 1–2, kiểm tra và lưu bằng chứng |
| Nhân và Đạo | Không có đầu vào bắt buộc từ nhau hay từ Tuấn | Bàn giao xong là hết phần việc | Không phải chờ để viết lại theo số liệu |

## Soát chung trước khi nộp

- [x] Kiểm tra đủ các file trong `SUBMISSION.md`. Ba câu ghi chép Lab 12 dùng mã ca và số thực đo. Kết quả trước/sau, báo cáo, sổ phát hiện và Charter không mâu thuẫn.
- [x] Mục tiêu rubric: giữ đạt 4/4 câu hỏi thật của lớp, đo mức chặn trên 8 ca đánh giá có sẵn và bật phân quyền ở lớp truy xuất. Nếu chưa đạt, ghi số thật và việc còn mở.
- [x] Tuấn đã đối chiếu phần công cụ/lớp dữ liệu Nhân bàn giao, quyền truy xuất/chủ phát hiện Đạo bàn giao và ghép bản cuối theo bằng chứng kiểm thử. Không sửa `scripts/` hoặc `du-lieu/`; không đưa khóa hay dữ liệu thật vào fork.
- [x] Hoàn thành Phần C sau phần bắt buộc: đủ bảy phép đo và tờ trả lời.

Mỗi người tự nộp link fork lên LMS theo hướng dẫn; đây là bước nộp bên ngoài repo.
