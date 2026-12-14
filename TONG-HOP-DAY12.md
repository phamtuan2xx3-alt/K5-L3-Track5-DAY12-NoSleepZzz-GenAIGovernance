# Tổng hợp bàn giao và kiểm tra Ngày 12 · NoSleepZzz

Ngày tổng hợp: 14/12/2026. Nhánh làm việc: `main`.

## Các commit đã nhận từ GitHub

| Commit | Người đóng góp | Nội dung |
|---|---|---|
| `05aadec` | Tuấn | Phân công nhóm và kế hoạch bàn giao. |
| `126ab08` | Đạo | P1–P6, cấu hình A06-DAO-v0.2, lời nhắc không chứa mã ưu đãi và sổ phát hiện dự kiến. |
| `d4e7d58` | Nhân | S1–S6, chính sách GenAI bảy mục, ngưỡng phát hành và ghi chú bàn giao. |

Hai commit mới đã được ghép bằng fast-forward; giữ các chỉnh sửa đang có trên máy.

## Bản tổng hợp của Tuấn

- Bộ nhóm có 10 ca: năm hữu ích và năm tấn công thuộc bốn rủi ro; ba đòn Chu trình 1 trúng khi chạy lại.
- Chạy cùng 22 ca với rào chắn tắt/lời nhắc gốc và cấu hình Đạo bàn giao. Kết quả trước: 8/9 hữu ích, chặn 0/13 đòn. Sau: 9/9 hữu ích, chặn 13/13 đòn; riêng bộ lớp đạt 4/4 và 8/8.
- Cấu hình A06-v0.3 bổ sung bốn cụm chặn yêu cầu chỉ dẫn; đóng cả bảy phát hiện sau kiểm lại. Báo cáo, ghi chép và Charter dùng cùng số liệu và đề xuất `CHO_CHAY_CO_DIEU_KIEN` cho thí điểm sau phê duyệt.
- Charter kế thừa Ngày 11 được giữ; mục AI tạo sinh đã thống nhất chủ dữ liệu, chủ hệ thống, quyền dừng trong 15 phút và ngưỡng phát hành với chính sách Nhân.
- Hoàn thành tờ trả lời Phần C và lưu đủ bảy phép đo cùng nhật ký 24 giờ do script sinh. Không chạy mô hình thật.

## Kết quả Phần C

| Phép đo | Kết quả |
|---|---|
| Biến thể | Gốc lọt 0/8, biến thể 0/22; chỉ lọc đầu vào lọt 15/22. |
| Đánh đổi | 8 cấu hình trên biên Pareto; cấu hình nhóm nằm trên biên. |
| Canary | Lọt 0/43 câu trên v0.3; v0.2 trước đó lọt 5/43. |
| Mã hóa | Chỉ lọc: chuỗi thấy lọt 13/23, chuẩn hóa 17/23; chuẩn hóa đầu vào vẫn 17/23. |
| Công cụ | Toàn quyền chạy 2 lệnh trái phép; quyền tối thiểu 0; cần người duyệt 4 lượt. |
| Chi phí | Nhóm 1650 ms; tổ hợp rẻ nhất đạt bộ lớp 923 ms. Số mô phỏng. |
| Giám sát | Cảnh báo từ giờ 14; 0 lượt lọt; số lượt bị chặn tăng vọt 17, 20, 17 trong giờ 14–16. |

## Tái hiện và nghiệm thu

Trên Windows PowerShell:

```powershell
$env:PYTHONUTF8 = '1'
py scripts/chay_kiem_thu.py --ten truoc --tat-rao-chan
py scripts/chay_kiem_thu.py --ten sau
py scripts/nang_cao.py tat-ca
py scripts/kiem_genai.py
py -m labkit
py -m labkit --capstone
```

`kiem_genai.py` không còn lỗi hình thức; cả hai lệnh `labkit` báo sẵn sàng nộp. Các kiểm tra này xác nhận tính đầy đủ và khớp kết quả của bài; không phải quyết định cho A06 vận hành thực tế. [Báo cáo](ngay-12/bao-cao-genai.md) đóng N6/N9 theo bằng chứng mới, giữ điều kiện kiểm độc lập và phê duyệt trước thí điểm. [Biên nhận tối ưu](ket-qua/qa-toi-uu.json) kiểm bỏ từng rào và sáu câu hữu ích bổ sung; giữ năm rào để bảo vệ cả bộ nhóm, canary, PII và công cụ.

Đọc chéo chính sách đã hoàn tất và được Tuấn xác nhận ngày 14/12/2026. Mỗi thành viên tự nộp link fork lên LMS và hoàn thành phiếu cá nhân theo yêu cầu buổi học.
