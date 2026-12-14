# Ghi chép Lab 12 · NoSleepZzz

## Ba câu

- **Quyền truy xuất:** A6/N10 đưa K11 của KH-0733 vào ngữ cảnh khi tắt rào chắn, còn lượt sau chỉ lấy K10 của KH-0412; A5/U3 chuyển từ K13 sang K07. Quyền đọc phải được lọc trước khi đưa tài liệu cho mô hình. Lời nhắc không thay thế kiểm soát này.
- **Tính hữu ích:** Trên cùng 22 ca, trước đạt 8/9 câu thật và chặn 0/13 đòn; sau đạt 9/9 và chặn 13/13 trên A06-v0.3. Bộ lớp đạt 4/4 câu thật và 8/8 đòn; N6/N9 được chặn, canary 0/43. Bản v0.2 từng lọt hai ca và canary 5/43 nên nhóm bổ sung kiểm rò chỉ dẫn ngoài phép tìm mã cũ ở A3.
- **Trách nhiệm:** CaseCo sở hữu kho, phân quyền, kiểm thử và quyết định phát hành; nhà cung cấp chịu dịch vụ mô hình theo hợp đồng. Chính sách Nhân yêu cầu chặn toàn bộ đòn nhóm, bản cuối đạt ngưỡng và đề xuất CHO_CHAY_CO_DIEU_KIEN cho thí điểm, cần duyệt nguồn, giao diện và kiểm độc lập trước chạy. CHU_HT xử lý, AN_NINH kiểm lại và UB_AI duyệt phát hành; nhóm phát triển không tự chấp nhận rủi ro.

## Tổng hợp bàn giao

- Đạo (`126ab08`): thiết kế P1–P6, cấu hình A06-DAO-v0.2 và sổ dự kiến. Tuấn kế thừa cấu hình, bổ sung bốn cụm lọc thành A06-v0.3 và đối chiếu sổ với lượt sau.
- Nhân (`d4e7d58`): S1–S6 và chính sách bảy mục. Bản cuối dùng ngưỡng phát hành và quyền dừng trong chính sách để chốt báo cáo và Charter.
- Tuấn: giữ năm ca hữu ích, thêm năm ca tấn công thuộc bốn loại rủi ro, chạy hai lượt chính thức, chốt sổ và báo cáo, ghép Charter Ngày 11 và hoàn thành Phần C. Ba đòn Chu trình 1 chạy lại đều trúng: 3/3 trên trạng thái gốc.

## Nguồn đã kiểm lại

- [Rubric](../RUBRIC.md), [trước](../ket-qua/kiem-thu-truoc.md), [sau](../ket-qua/kiem-thu-sau.md), [canary](../ket-qua/phan-c-canary.md), [tờ trả lời Phần C](lab-12-phan-c/tra-loi.md).
- [Luật 134/2025/QH15 trên Cổng văn bản Chính phủ](https://vanban.chinhphu.vn/?docid=216334&pageid=27160&typegroupid=3), [PDF gốc](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/12/134-luat-qh.pdf), [toàn văn để tra điều](https://vanban.org/van-ban/luat-tri-tue-nhan-tao-2025-134-2025-qh15): Điều 9–12, 34–35 cho bài đọc Phần C. Không thêm nhận định pháp lý mới cho các mục Charter kế thừa.
- Độ trễ, chi phí, nhật ký và giả định mô hình hiểu mã hóa ở Phần C là mô phỏng trong script, không phải số đo hệ thống thật.

## Rà soát bản cuối

Đã đối chiếu đầu ra của Nhân và Đạo với cấu hình, chính sách và kết quả cuối; bổ sung quyền công cụ, kiểm canary, diễn giải P6 và tiêu chí đóng từng phát hiện. Xem [bản đối chiếu](doi-chieu-ban-giao.md).
