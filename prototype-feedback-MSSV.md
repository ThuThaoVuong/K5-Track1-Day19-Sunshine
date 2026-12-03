# Prototype Testing — Feedback Note

## 1. Thiết lập Kịch bản Dẫn nhập và Nhiệm vụ Thử nghiệm

### 1.1. Relevant Context Question (Câu hỏi xác thực bối cảnh người dùng — tối đa 2 phút đầu)

Trước khi đưa prototype, hãy đặt duy nhất một câu hỏi mở để kiểm tra xem người dùng đã từng trải qua hoàn cảnh tương tự trong thực tế chưa.

**Câu hỏi:**

> Gần đây bạn có từng gặp khó khăn khi ................................................................................ không?

**Ghi nhận câu trả lời của Tester:**

- Đã từng trải qua tình huống tương tự: [Có / Không]
- Chia sẻ hoặc trải nghiệm thực tế: ...

*Lưu ý: Nếu người dùng chưa từng trải qua bối cảnh này, vẫn có thể nhờ họ trải nghiệm để kiểm tra các điểm gãy trong tương tác (interaction breakdown), nhưng tuyệt đối không dùng phản hồi của họ để khẳng định sản phẩm có giá trị thị trường lớn.*

### 1.2. Outcome Task (Nhiệm vụ hướng đích — nói rõ đích đến, không chỉ tay vào nút bấm)

Không hướng dẫn người dùng theo kiểu cầm tay chỉ việc như: "Bạn bấm vào nút màu xanh này rồi gõ chữ vào đây nhé".

Thay vào đó, hãy trao cho người dùng một nhiệm vụ hướng đến kết quả cuối cùng.

**Nhiệm vụ thử nghiệm:**

> Trong tình huống này, bạn hãy thử sử dụng từng phương án thiết kế để ................................................................................................................................................................

*Lưu ý: Áp dụng cùng một nhiệm vụ cho cả ba phương án A/B/C. Không hướng dẫn thao tác cụ thể để đảm bảo người dùng tự khám phá giao diện.*

---

## 2. Phiếu Ghi Nhận Phản Hồi Cá Nhân (Prototype Feedback Note)

*Mỗi thành viên trong nhóm bắt buộc phải tự tay hoàn thành một phiếu cho phiên kiểm thử do chính mình điều phối.*

**Họ tên người phỏng vấn:** ........................................ · **Tester / Bối cảnh:** ........................................

### 2.1. Ghi nhận hành vi thực tế (Observation)

| **Tiêu điểm quan sát hành vi** | **Ghi chép chi tiết hành vi thực tế (Fact-First)** |
| --- | --- |
| **First Action (Hành động đầu tiên):** Tester nhìn vào đâu và thao tác đầu tiên là gì? | |
| **Hesitation (Điểm do dự):** Tester dừng lại, lúng túng hoặc mất hơn 3 giây ở bước nào? | |
| **Evidence Checking (Kiểm chứng minh chứng):** Tester có mở nguồn trích dẫn, đọc cảnh báo hoặc kiểm tra độ tin cậy của AI không? | |
| **Misunderstanding (Hiểu sai):** Tester có hiểu nhầm chức năng hoặc kỳ vọng khác với cách hệ thống thực sự hoạt động không? | |
| **Help Needed (Nhu cầu trợ giúp):** Tester hỏi người điều phối bao nhiêu lần? Nội dung câu hỏi là gì? | |
| **Control & Recovery (Kiểm soát và khôi phục):** Khi kết quả không như ý, tester đã tìm cách chỉnh sửa, hoàn tác hoặc xử lý như thế nào? | |
| **Selected Option (Phương án lựa chọn):** Tester lựa chọn phương án nào sau khi trải nghiệm cả ba? | **Option [ A / B / C ]** |
| **Trade-offs (Lý do và sự đánh đổi):** Tester chấp nhận hy sinh điều gì để lựa chọn phương án này? | |
| **Counter-evidence (Dữ kiện trái chiều):** Phát hiện nào đi ngược lại giả định hoặc kỳ vọng ban đầu của nhóm? | |

---

## 3. Bóc tách 4 Tầng Tư Duy (The 4 Cognitive Layers)

Sau khi phiên kiểm thử kết thúc, phân loại dữ liệu thu thập được thành bốn tầng để phân biệt rõ quan sát thực tế, nhận định và quyết định của nhóm.

### 3.1. OBSERVED — Quan sát khách quan thuần túy

Người dùng thực sự nói câu gì (nguyên văn) hoặc đã thực hiện thao tác nào trên màn hình?

- **Câu nói nguyên văn của Tester:** 
  > ...
- **Hành vi / thao tác thực tế:** ...
- **Bằng chứng quan sát được:** ...

*Không thêm suy đoán hoặc nhận định cá nhân vào phần này.*

### 3.2. INTERPRETED — Diễn giải nhận định của người làm sản phẩm

Nhóm suy đoán hành vi hoặc câu nói đó có thể bắt nguồn từ nguyên nhân tâm lý, rào cản nhận thức hay kỳ vọng nào?

- **Hành vi / dữ kiện cần giải thích:** ...
- **Nguyên nhân hoặc rào cản có thể có:** ...
- **Kỳ vọng của Tester đối với sản phẩm:** ...

### 3.3. DECIDED — NEXT CHANGE — Quyết định hành động cụ thể cho vòng sau

Từ phát hiện trên, nhóm quyết định sẽ sửa đổi nút bấm nào, kết hợp cơ chế nào, loại bỏ option nào hay cần thử nghiệm thêm điều gì ở phiên bản tiếp theo?

- **Vấn đề cần giải quyết:** ...
- **Thay đổi cụ thể đề xuất:** ...
- **Phương án được điều chỉnh:** ...
- **Mức độ ưu tiên:** [Cao / Trung bình / Thấp]

### 3.4. STILL UNPROVEN — Điều vẫn chưa thể chứng minh

Điểm mấu chốt nào vẫn chưa đủ dữ liệu để khẳng định chắc chắn chỉ sau một người thử nghiệm?

- **Giả thuyết chưa được kiểm chứng:** ...
- **Dữ liệu còn thiếu:** ...
- **Cần kiểm thử thêm điều gì:** ...

---

## 4. Tổng kết sau kiểm thử

- **Phát hiện quan trọng nhất:** ...
- **Vấn đề cần ưu tiên cải thiện:** ...
- **Thay đổi đề xuất cho vòng prototype tiếp theo:** ...
- **Giả thuyết cần tiếp tục kiểm chứng:** ...

*Nguyên tắc: Ghi nhận hành vi trước khi đưa ra nhận định. Không biến suy đoán của nhóm thành sự thật về người dùng và không khái quát kết quả từ một Tester thành kết luận cho toàn bộ thị trường.*