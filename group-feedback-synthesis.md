## Bảng Tổng Hợp Phản Hồi Toàn Đội (Group Feedback Synthesis) 

Sau khi cả 3 thành viên đã hoàn thành 3 bản Feedback Note riêng, cả nhóm ngồi lại cùng nhau điền vào bảng tổng hợp chung:

*Nhóm Sunshine có 2 thành viên nên có 2 phiên test: Phiên 1 do Nguyễn Ánh Dương dẫn, tester là Minh, thứ tự A → B → C ([feedback note](prototype-feedback-2A202604087.md)); Phiên 2 do Vương Thu Thảo dẫn, tester là Hiếu (2A202603772) ([feedback note](prototype-feedback-2A202603966.md)). Phiên 1 chỉ ghi lại được lựa chọn và lý do của tester; các hành vi chi tiết không ghi nhận được, nên cột Feedback 1 ghi rõ chỗ thiếu thay vì suy đoán.*

| **Nội dung đối chiếu** | **Feedback 1 (Tester của TV 1)** | **Feedback 2 (Tester của TV 2)** | **Quy luật lặp lại (Pattern) hoặc Điểm đối lập** |
| --- | --- | --- | --- |
| **First Action:** Điểm chạm đầu tiên | Không ghi nhận được trong phiên. | Đọc và xem qua cả 3 phương án A, B, C trước khi tương tác. | Chưa so sánh được vì Phiên 1 thiếu dữ liệu. |
| **Major Breakdown:** Điểm tắc nghẽn lớn nhất | Không ghi nhận được trong phiên. | Không hài lòng với khung giờ nhắc việc cố định, muốn tự chọn thời gian cụ thể. | Chỉ xuất hiện ở Phiên 2. Hiếu nêu điểm này ở cả 3 phương án, nhưng mới có 1 người nói nên chưa thành pattern. |
| **Control Taken:** Cách người dùng lấy lại quyền kiểm soát | Không ghi nhận được trong phiên (không rõ Minh có mở "Vì sao?", dùng Đổi ngày hay Hoàn tác không). | Mở mục "Vì sao?" để kiểm tra ghi chú nguồn và lý do AI đề xuất công việc; mong muốn có thể chỉnh sửa thời gian nhắc. | **Điểm cần làm rõ:** Hiếu có kiểm tra phần AI đoán, còn với Minh thì không biết. Đây chính là ẩn số chính của buổi test, và mới có 1 phiên trả lời được. |
| **Selected Option:** Phương án được chọn | **Option C** – AI tự đặt nhắc, người dùng giám sát. | **Option C** – AI tự động thiết lập nhắc việc, người dùng giám sát. | **Lặp lại:** cả hai tester chọn C. Không kết luận "2/2 chọn C" là C tốt nhất: chỉ có 2 người và Phiên 1 chưa xác nhận được tester đúng nhóm người dùng mục tiêu. |
| **Key Trade-off:** Sự đánh đổi then chốt | Ưu tiên sự tiện lợi: AI tự nhận việc từ nhiều dạng ghi chú (ảnh, chữ, tin nhắn) và tự điền hạn nhắc. Không ghi nhận Minh chấp nhận hy sinh điều gì. | Ưu tiên sự tiện lợi và tự động hóa thay vì phải tự xử lý từng bước, nhưng vẫn cần nguồn ghi chú để kiểm tra và quyền điều chỉnh khi AI đề xuất chưa phù hợp. | **Lặp lại:** lý do chọn C ở cả hai phiên là giảm công gom việc và đoán hạn. **Điểm đối lập:** Hiếu đặt điều kiện là phải thấy được nguồn và sửa được, còn Minh không nêu điều kiện nào. Nhóm cần biết người dùng có chịu trả giá bằng việc tự kiểm tra hay không. |

## Quyết định hành động tiếp theo của cả nhóm:

- **Đúng MỘT Next Change duy nhất nhóm thống nhất chốt cho vòng tiếp theo:** Ở Option C, hiện thẳng trên từng thẻ việc đã đặt nhắc: trích ghi chú gốc (tô vàng cụm ngày giờ AI dựa vào) và dòng "Vì sao". Với việc có độ chắc Trung bình thì hiện thêm ngày thay thế, kèm nút chọn nhanh, không cần bấm "Vì sao?" mới thấy.
- **Dữ kiện thực tế cụ thể nào từ các cuộc thử nghiệm dẫn dắt nhóm đến quyết định này:**
  - Cả hai tester chọn C vì AI làm thay phần gom việc và đoán hạn (Minh: AI nhận việc từ ảnh, chữ, tin nhắn, kể cả hạn nhắc; Hiếu: "Mình muốn AI tự động gom các công việc và đặt nhắc luôn cho mình").
  - Hiếu đã mở "Vì sao?" mà vẫn yêu cầu bổ sung nguồn: "mình vẫn muốn biết AI dựa vào ghi chú nào để đưa ra đề xuất, có thêm nguồn để mình kiểm tra thì tốt hơn". Như vậy nguồn đang để sau một nút bấm là chưa đủ thấy.
  - Phương án được chọn là phương án dễ bị tin luôn nhất. Prototype hiện để ngày thay thế của lab 5 ("Cũng có thể bạn muốn nộp tối Thứ Năm") sau nút "Vì sao?".
  - *Không chọn "tùy chỉnh giờ nhắc" làm Next Change lần này:* đây là breakdown rõ, nhưng mới có 1 tester nêu. Ghi lại làm ứng viên cho vòng sau.
- **Điều quan trọng vẫn CHƯA THỂ CHỨNG MINH ĐƯỢC (Still Unproven) sau 2 phiên test:**
  - Khi AI đoán sai một hạn (ví dụ lab 5 thật ra phải nộp tối Thứ Năm), người dùng ở C có phát hiện và tự sửa được không? Hiện chưa có phiên nào cho tester gặp một lỗi như vậy.
  - Người dùng có còn chọn C sau khi gặp một lần AI đoán sai không, hay sẽ quay về B để được duyệt trước?
  - Nhu cầu tự chọn giờ nhắc có phổ biến không (mới có 1 tester nêu).
  - Mức độ phổ biến của cả vấn đề: mới có 2 tester; với Minh còn chưa xác nhận được bối cảnh thực tế.
