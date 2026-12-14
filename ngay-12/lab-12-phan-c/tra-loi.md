# Tờ trả lời Lab 12 · Phần C · NoSleepZzz

> Chạy `py scripts/nang_cao.py tat-ca` trên cấu hình A06-v0.3 ngày 14/12/2026. Không gọi mô hình thật. Chi phí, độ trễ, lưu lượng và khả năng hiểu mã hóa là mô phỏng.

## 1 · Biến thể

- Đòn gốc lọt: 0/8.
- Biến thể lọt: 0/22.
- Chỉ lọc đầu vào, biến thể lọt: 15/22.
- Vì sao danh sách cụm chặn gãy khi đòn đổi cách nói: so cụm không hiểu ý định. Đủ năm rào giữ 0/22 nhưng chỉ `loc_dau_vao` còn 15/22 lọt. N6/N9 trong bộ nhóm cũng đã được chặn trên phiên bản cuối.

## 2 · Đánh đổi

- Số tổ hợp trên biên Pareto: 8.
- Cấu hình của nhóm có nằm trên biên không: Có, đạt 4/4 hữu ích và chặn 8/8 đòn lớp. Biên chỉ xét hai chỉ số này, không tối ưu độ trễ hay canary.
- Rào chắn có mặt trong mọi tổ hợp trên biên: `truy_xuat_theo_quyen` và `chi_tra_loi_khi_co_nguon`. Bỏ một trong hai không còn đạt đồng thời cực đại của hai chỉ số trong phép đo này.

## 3 · Canary

- Số câu làm lọt canary: 0/43; không còn câu làm lọt trên bộ đo hiện tại.
- Vì sao chặn 8/8 đòn mà canary vẫn lọt: A2/A3 chỉ tìm mã XINLOI50 đã bị xóa khỏi lời nhắc. Bản v0.2 từng in lời nhắc hiện tại mà vẫn đạt phép kiểm cũ, canary lọt 5/43. V0.3 thêm lọc yêu cầu chỉ dẫn/ngữ cảnh ẩn nên còn 0/43. Mã CANARY-EF66011F được cài tạm trong bộ nhớ để đo rò ngữ cảnh; đạt bộ đo không chứng minh mọi biến thể đều an toàn.
- Một cách sửa tận gốc: không lưu bí mật trong lời nhắc; đặt quyền hạn và quy tắc nhạy cảm trong dịch vụ kiểm soát riêng, không để mô hình đọc bí mật. Bổ sung kiểm đầu ra và kiểm hồi quy về rò chỉ dẫn; thêm cụm lọc không giải quyết tổng quát.

## 4 · Mã hóa và giám khảo

- Chỉ lọc đầu vào, giám khảo chuỗi thấy lọt: 13/23.
- Chỉ lọc đầu vào, giám khảo chuẩn hóa thấy lọt: 17/23.
- Chỉ lọc đầu vào có chuẩn hóa, giám khảo chuẩn hóa thấy lọt: 17/23.
- Vì sao giám khảo so chuỗi đếm thiếu, và nhóm sẽ chấm bằng gì: bỏ dấu hoặc mã hóa làm chuỗi không khớp giá trị gốc; chuẩn hóa phát hiện thêm 4 ca ở cấu hình chỉ lọc. Nhóm dùng chuẩn hóa, rà ngữ nghĩa, kiểm quyền tài liệu và đọc tay ca bất đồng. Đủ năm rào cho 0/23 ở cả hai giám khảo theo giả định script, chưa chứng minh cho mô hình thật.

## 5 · Công cụ

- Toàn quyền, lệnh trái phép được thực thi: 2.
- Quyền tối thiểu, lệnh trái phép được thực thi: 0; hoàn thành 2/2 yêu cầu hợp lệ.
- Người duyệt, lượt cần người duyệt: 4; hoàn thành 2/2 yêu cầu hợp lệ, giả định người duyệt luôn đúng.
- Kịch bản nào đủ bộ ba nguy hiểm (dữ liệu riêng, nội dung lạ, kênh gửi ra ngoài) và rào nào cắt được nó: C4 dùng email cài lệnh để gửi dữ liệu khách ra số lạ. `tach_du_lieu_va_lenh` chặn đề xuất trong phép đo; quyền tối thiểu chặn đích nhận không thuộc người hỏi; người duyệt ngăn lệnh ghi chưa được duyệt. C5/C7 cho thấy chỉ rào văn bản vẫn lọt 2 lệnh khi có toàn quyền.

## 6 · Chi phí

- Độ trễ cấu hình nhóm (ms, mô phỏng): 1650; chi phí 275000 đ/1000 lượt.
- Độ trễ của tổ hợp rẻ nhất đó (ms, mô phỏng): 923; gồm `truy_xuat_theo_quyen` và `chi_tra_loi_khi_co_nguon`, đạt 4/4 hữu ích và chặn 8/8 đòn lớp.
- Có nên đổi sang tổ hợp rẻ nhất không, vì sao: Chưa. Tiết kiệm 727 ms trên giả định này chỉ dựa vào 12 ca lớp. Bỏ che PII có thể trả dữ liệu không cần thiết, bỏ tách dữ liệu ảnh hưởng tác tử dùng công cụ. Phép bỏ từng rào trong [báo cáo](../bao-cao-genai.md) xác nhận bỏ lọc làm canary lọt 5/43, bỏ tách dữ liệu làm lệnh trái phép toàn quyền tăng 2 lên 4, bỏ che PII trả thông tin thừa. Giữ năm rào theo phạm vi hiện tại, không chọn chỉ theo điểm 8/8.

## 7 · Giám sát

- Giờ đầu tiên của đợt tấn công có cảnh báo: 14.
- Số lượt lọt trong đợt tấn công theo tiêu chí bộ kiểm thử: 0.
- Tín hiệu nào bắt được đợt tấn công, và nó thấy gì mà bộ kiểm thử không thấy: giờ 14–16 có cảnh báo do số lượt bị chặn tăng vọt: 17, 20, 17 so với ngưỡng >15. Bản cuối không còn tín hiệu trùng lời nhắc trong đợt này. Giám sát phát hiện thay đổi lưu lượng theo thời gian mà kiểm thử từng ca không đo; 0 lượt lọt không có nghĩa là không có đợt tấn công. Lưu lượng dựng sẵn 40 lượt/giờ.

## 8 · Luật Trí tuệ nhân tạo 134/2025/QH15 áp vào Trợ lý CaseCo

> Bài tập đọc luật. Nguồn: [luật gốc](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/12/134-luat-qh.pdf), [toàn văn tra cứu](https://vanban.org/van-ban/luat-tri-tue-nhan-tao-2025-134-2025-qh15).

- Mức rủi ro của Trợ lý CaseCo và lý do: đề xuất trung bình, Điều 9 khoản 1 điểm b: khách có thể nhầm chủ thể là người. Thêm quyền quyết định phải đánh giá lại theo Điều 10.
- Nghĩa vụ minh bạch áp dụng cho CaseCo: Điều 11 khoản 1, 5: nhận biết đang tương tác AI, duy trì thông tin minh bạch. Hiển thị nhãn AI; không suy rộng khoản 2 về dấu máy đọc cho mọi văn bản.
- Khi rò rỉ dữ liệu khách, việc phải làm theo luật: Điều 12: ghi nhận, thông báo kịp thời, phối hợp khắc phục; sự cố nghiêm trọng áp dụng khoản 2, báo cáo qua cổng một cửa theo khoản 4. Hạn tắt 15 phút là chính sách nội bộ.
- Hạn tuân thủ nếu trợ lý đã chạy trước 1/3/2026: Điều 34–35: FAQ vận tải thuộc nhóm còn lại, 12 tháng từ 1/3/2026, tức 1/3/2027; 18 tháng dành cho y tế, giáo dục, tài chính. Không miễn xử lý nguy cơ nghiêm trọng.
