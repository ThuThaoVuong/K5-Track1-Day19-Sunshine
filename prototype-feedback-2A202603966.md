# Prototype Testing — Feedback Note

## 1. Thiết lập Kịch bản Dẫn nhập và Nhiệm vụ Thử nghiệm

### 1.1. Relevant Context Question (Câu hỏi xác thực bối cảnh người dùng — tối đa 2 phút đầu)

Trước khi đưa prototype, hãy đặt duy nhất một câu hỏi mở để kiểm tra xem người dùng đã từng trải qua hoàn cảnh tương tự trong thực tế chưa.

**Câu hỏi:**

> Gần đây bạn có từng gặp khó khăn khi ghi chú nhiều công việc rải rác trong ngày nhưng đến cuối ngày lại khó tổng hợp, xác định việc cần làm và dễ bỏ sót thời hạn hoặc lịch nhắc không?

**Ghi nhận câu trả lời của Tester:**

- Đã từng trải qua tình huống tương tự: Có
- Chia sẻ hoặc trải nghiệm thực tế: Tôi thường ghi chú công việc rải rác trong ngày, chẳng hạn như bài tập cần nộp, công việc nhóm hoặc những việc cá nhân cần giải quyết. Tuy nhiên, khi có quá nhiều ghi chú, tôi đôi khi quên xem lại, khó xác định việc nào cần ưu tiên và dễ bỏ sót thời hạn hoặc lịch nhắc.

*Lưu ý: Nếu người dùng chưa từng trải qua bối cảnh này, vẫn có thể nhờ họ trải nghiệm để kiểm tra các điểm gãy trong tương tác (interaction breakdown), nhưng tuyệt đối không dùng phản hồi của họ để khẳng định sản phẩm có giá trị thị trường lớn.*

### 1.2. Outcome Task (Nhiệm vụ hướng đích — nói rõ đích đến, không chỉ tay vào nút bấm)

Không hướng dẫn người dùng theo kiểu cầm tay chỉ việc như: "Bạn bấm vào nút màu xanh này rồi gõ chữ vào đây nhé".

Thay vào đó, hãy trao cho người dùng một nhiệm vụ hướng đến kết quả cuối cùng.

**Nhiệm vụ thử nghiệm:**

> Trong tình huống này, bạn có 7 ghi chú công việc được tạo trong ngày hôm nay, hãy thử sử dụng từng phương án thiết kế để đảm bảo ngày mai và cả tuần tới không bỏ lỡ công việc nào, đồng thời xác định những việc cần bắt đầu từ ngày mai và thiết lập thời hạn, lịch nhắc phù hợp.
>
> Trong lúc dùng, bạn cứ **nói to** những gì đang nghĩ: bạn đang tìm gì, định bấm gì, thấy chỗ nào lạ. Mình sẽ chủ yếu ngồi quan sát và ghi chép, nên có thể mình sẽ không trả lời ngay khi bạn hỏi. Không có cách dùng nào là đúng hay sai cả."

*Lưu ý: Áp dụng cùng một nhiệm vụ cho cả ba phương án A/B/C. Không hướng dẫn thao tác cụ thể để đảm bảo người dùng tự khám phá giao diện.*

---

## 2. Phiếu Ghi Nhận Phản Hồi Cá Nhân (Prototype Feedback Note)

*Mỗi thành viên trong nhóm bắt buộc phải tự tay hoàn thành một phiếu cho phiên kiểm thử do chính mình điều phối.*

**Họ tên người phỏng vấn:** Vương Thu Thảo · **Tester / Bối cảnh:** Hiếu (Mã: 2A202603772)

### 2.1. Ghi nhận hành vi thực tế (Observation)

| **Tiêu điểm quan sát hành vi** | **Ghi chép chi tiết hành vi thực tế (Fact-First)** |
| --- | --- |
| **First Action (Hành động đầu tiên):** Tester nhìn vào đâu và thao tác đầu tiên là gì? | Ở cả ba phương án A, B và C, tester đều dành thời gian đọc và tìm hiểu nội dung ngữ cảnh trước khi thực hiện thao tác. Tester cần hiểu cách mỗi phương án hoạt động và vai trò của mình trong quá trình quản lý công việc. |
| **Hesitation (Điểm do dự):** Tester dừng lại, lúng túng hoặc mất hơn 3 giây ở bước nào? | Ở cả ba phương án, tester nhận thấy thời gian nhắc việc đang được thiết lập cố định và mong muốn có thể tùy chỉnh giờ nhắc cụ thể hơn để phù hợp với lịch sinh hoạt và thời gian thực hiện công việc.|
| **Evidence Checking (Kiểm chứng minh chứng):** Tester có mở nguồn trích dẫn, đọc cảnh báo hoặc kiểm tra độ tin cậy của AI không? | Ở phương án A không có AI nên tester không cần kiểm tra nguồn đề xuất. Với phương án B và C, tester chủ động mở mục “Vì sao?” để tìm hiểu lý do AI đề xuất công việc, kiểm tra ghi chú nguồn và căn cứ cho các đề xuất. Điều này cho thấy tester quan tâm đến tính minh bạch của kết quả AI.|
| **Misunderstanding (Hiểu sai):** Tester có hiểu nhầm chức năng hoặc kỳ vọng khác với cách hệ thống thực sự hoạt động không? | Tester nhận thấy phương án B chỉ dừng ở việc AI gợi ý và tạo bản nháp, người dùng vẫn phải kiểm tra, xác nhận trước khi lưu. Trong khi đó, tester kỳ vọng AI có thể chủ động xử lý và thiết lập nhắc việc nhiều hơn. Ngoài ra, tester mong muốn được tùy chỉnh giờ nhắc thay vì sử dụng thời gian mặc định. |
| **Help Needed (Nhu cầu trợ giúp):** Tester hỏi người điều phối bao nhiêu lần? Nội dung câu hỏi là gì? | Không ghi nhận số lần tester cần trợ giúp cụ thể. Tuy nhiên, tester có thể tự đọc và tìm hiểu cách hoạt động của cả ba phương án. Vấn đề được tester chủ động nêu ra là mong muốn tùy chỉnh thời gian nhắc việc chi tiết hơn. |
| **Control & Recovery (Kiểm soát và khôi phục):** Khi kết quả không như ý, tester đã tìm cách chỉnh sửa, hoàn tác hoặc xử lý như thế nào? |Tester quan tâm đến khả năng kiểm soát kết quả AI, đặc biệt ở phương án B, C thông qua việc xem giải thích trong mục “Vì sao?”. Tester cũng đưa ra yêu cầu bổ sung nguồn để có thêm căn cứ kiểm tra các công việc AI tự động đề xuất. |
| **Selected Option (Phương án lựa chọn):** Tester lựa chọn phương án nào sau khi trải nghiệm cả ba? | Option C – AI tự đặt nhắc, người dùng giám sát. Tester lựa chọn phương án này và yêu cầu bổ sung nguồn để có thể kiểm tra căn cứ cho các công việc AI tự động thiết lập. |
| **Trade-offs (Lý do và sự đánh đổi):** Tester chấp nhận hy sinh điều gì để lựa chọn phương án này? | Tester ưu tiên sự tiện lợi và khả năng tự động hóa. Phương án A yêu cầu người dùng tự tổng hợp và thiết lập công việc nên khá thủ công. Phương án B có AI hỗ trợ gợi ý nhưng người dùng vẫn phải chủ động xem xét và xác nhận từng đề xuất. Phương án C giúp giảm thao tác thủ công nhờ AI tự động thiết lập nhắc việc, đổi lại tester cần tin tưởng vào kết quả AI và mong muốn có nguồn minh chứng để kiểm tra khi cần.|
| **Counter-evidence (Dữ kiện trái chiều):** Phát hiện nào đi ngược lại giả định hoặc kỳ vọng ban đầu của nhóm? | Mặc dù nhóm có kỳ vọng người dùng sẽ ưu tiên phương án có mức độ kiểm soát cao hơn như B, tester lại lựa chọn phương án C vì ưu tiên tính tự động và tiết kiệm thời gian. Tuy nhiên, việc tester yêu cầu bổ sung nguồn cho thấy tự động hóa không đồng nghĩa với việc người dùng muốn AI hoạt động hoàn toàn thiếu minh bạch. Bên cạnh đó, hạn chế về giờ nhắc cố định xuất hiện ở cả ba phương án, cho thấy đây là nhu cầu cần được giải quyết với mức độ tự động hóa. |

---

## 3. Bóc tách 4 Tầng Tư Duy (The 4 Cognitive Layers)

Sau khi phiên kiểm thử kết thúc, phân loại dữ liệu thu thập được thành bốn tầng để phân biệt rõ quan sát thực tế, nhận định và quyết định của nhóm.

### 3.1. OBSERVED — Quan sát khách quan thuần túy

Người dùng thực sự nói câu gì (nguyên văn) hoặc đã thực hiện thao tác nào trên màn hình?

- **Câu nói nguyên văn của Tester:**
  > “Mình muốn AI tự động gom các công việc và đặt nhắc luôn cho mình, chứ nếu phải tự làm từng bước thì hơi mất thời gian. Nhưng mình vẫn muốn biết AI dựa vào ghi chú nào để đưa ra đề xuất, có thêm nguồn để mình kiểm tra thì tốt hơn.”
  >
  > “Phần giờ nhắc nên cho mình tự chọn giờ cụ thể, chứ không nên cố định một khung giờ như vậy.”

- **Hành vi / thao tác thực tế:** Tester dành thời gian đọc nội dung ngữ cảnh ở cả ba phương án. Với Option B và C, tester mở mục "Vì sao?" để xem lý do AI đề xuất công việc. Sau khi trải nghiệm cả ba phương án, tester lựa chọn Option C và yêu cầu bổ sung nguồn.
- **Bằng chứng quan sát được:** Tester đã trải nghiệm ba prototype, mở phần giải thích AI ở Option B và C, phản hồi về thời gian nhắc việc cố định và lựa chọn Option C.


### 3.2. INTERPRETED — Diễn giải nhận định của người làm sản phẩm

Nhóm suy đoán hành vi hoặc câu nói đó có thể bắt nguồn từ nguyên nhân tâm lý, rào cản nhận thức hay kỳ vọng nào?

- **Hành vi / dữ kiện cần giải thích:** Tester lựa chọn Option C vì AI có thể tự động thiết lập nhắc việc, nhưng vẫn yêu cầu bổ sung nguồn để kiểm tra các đề xuất.
- **Nguyên nhân hoặc rào cản có thể có:** Tester muốn tiết kiệm thời gian và giảm thao tác thủ công khi tổng hợp nhiều ghi chú. Tuy nhiên, người dùng vẫn có thể lo ngại AI nhận diện sai công việc hoặc dự đoán không đúng thời hạn nếu không có căn cứ để kiểm tra.
- **Kỳ vọng của Tester đối với sản phẩm:** AI có thể tự động nhận diện công việc, dự đoán thời hạn và thiết lập nhắc việc. Đồng thời, người dùng có thể xem nguồn ghi chú, hiểu lý do AI đề xuất và tự điều chỉnh ngày giờ nhắc khi cần.

### 3.3. DECIDED — NEXT CHANGE — Quyết định hành động cụ thể cho vòng sau

Từ phát hiện trên, nhóm quyết định sẽ sửa đổi nút bấm nào, kết hợp cơ chế nào, loại bỏ option nào hay cần thử nghiệm thêm điều gì ở phiên bản tiếp theo?

- **Vấn đề cần giải quyết:**
  - Giờ nhắc việc đang cố định, chưa đáp ứng nhu cầu cá nhân hóa.
  - Người dùng chưa có đủ nguồn thông tin để kiểm tra các đề xuất do AI tự động tạo ra.
- **Thay đổi cụ thể đề xuất:**
  - Bổ sung chức năng tùy chỉnh ngày và giờ nhắc việc.
  - Hiển thị ghi chú gốc làm nguồn tham chiếu cho từng công việc AI nhận diện.
  - Giữ chức năng "Vì sao?" để giải thích căn cứ AI đưa ra đề xuất.
  - Duy trì các thao tác chỉnh sửa và hoàn tác để người dùng kiểm soát kết quả.
- **Phương án được điều chỉnh:** Tiếp tục phát triển Option C, kết hợp tự động hóa với khả năng kiểm tra nguồn, chỉnh sửa và hoàn tác.
- **Mức độ ưu tiên:** **Cao** – Vì các thay đổi này ảnh hưởng trực tiếp đến tính tiện lợi và khả năng kiểm soát của người dùng.

### 3.4. STILL UNPROVEN — Điều vẫn chưa thể chứng minh

Điểm mấu chốt nào vẫn chưa đủ dữ liệu để khẳng định chắc chắn chỉ sau một người thử nghiệm?

- **Giả thuyết chưa được kiểm chứng:** Phần lớn người dùng có thực sự ưu tiên AI tự động thiết lập nhắc việc như Option C thay vì phương án AI chỉ tạo gợi ý như Option B hay không. Việc bổ sung nguồn ghi chú có thực sự giúp người dùng tin tưởng AI hơn hay không cũng chưa thể kết luận.
- **Dữ liệu còn thiếu:**
  - Phản hồi từ nhiều người dùng có thói quen ghi chú và quản lý công việc khác nhau.
  - Mức độ chấp nhận việc AI tự động dự đoán thời hạn và thiết lập nhắc việc.
  - Nhu cầu thực tế về tùy chỉnh ngày, giờ nhắc.
  - Mức độ tin tưởng của người dùng khi có hoặc không có nguồn giải thích.
- **Cần kiểm thử thêm điều gì:**
  - Cho nhiều tester trải nghiệm cả ba phương án và so sánh lựa chọn.
  - Kiểm tra khả năng phát hiện, chỉnh sửa công việc hoặc thời hạn AI nhận diện sai.
  - Thử nghiệm chức năng bổ sung nguồn ghi chú và tùy chỉnh giờ nhắc.
  - Quan sát xem người dùng có sẵn sàng để AI tự động thiết lập nhắc việc hay vẫn muốn xác nhận từng công việc trước khi lưu.

**Kết luận insight:** Người dùng muốn AI chủ động xử lý các công việc từ ghi chú để tiết kiệm thời gian, nhưng không muốn mất quyền kiểm soát. Vì vậy, hướng phát triển phù hợp là **AI tự động thực hiện, người dùng có thể kiểm tra nguồn, chỉnh sửa và hoàn tác khi cần.**

---

## 4. Tổng kết sau kiểm thử

- **Phát hiện quan trọng nhất:** Tester lựa chọn Option C – AI tự động thiết lập nhắc việc, người dùng giám sát. Điều này cho thấy tester ưu tiên sự tiện lợi, tiết kiệm thời gian và giảm thao tác thủ công. Tuy nhiên, tester vẫn yêu cầu AI cung cấp nguồn ghi chú và giải thích lý do đề xuất để có thể kiểm tra kết quả.

- **Vấn đề cần ưu tiên cải thiện:** Thời gian nhắc việc đang được thiết lập cố định, chưa đáp ứng nhu cầu cá nhân hóa. Bên cạnh đó, cần tăng tính minh bạch của AI bằng cách cung cấp nguồn ghi chú gốc để người dùng kiểm chứng các công việc được tự động nhận diện.

- **Thay đổi đề xuất cho vòng prototype tiếp theo:** Tiếp tục phát triển Option C, bổ sung chức năng tùy chỉnh ngày giờ nhắc, hiển thị ghi chú nguồn cho từng công việc và duy trì mục giải thích "Vì sao?". Đồng thời, cần có các thao tác chỉnh sửa và hoàn tác để người dùng có thể can thiệp khi AI đưa ra đề xuất chưa chính xác.

- **Giả thuyết cần tiếp tục kiểm chứng:** Liệu đa số người dùng có thực sự ưu tiên AI tự động thiết lập nhắc việc thay vì chỉ đưa ra gợi ý như Option B? Việc cung cấp nguồn ghi chú và quyền chỉnh sửa có giúp người dùng tin tưởng hơn vào kết quả AI hay không? Nhóm cần kiểm thử thêm với nhiều người dùng có thói quen ghi chú khác nhau trước khi kết luận.

*Nguyên tắc: Ghi nhận hành vi trước khi đưa ra nhận định. Không biến suy đoán của nhóm thành sự thật về người dùng và không khái quát kết quả từ một Tester thành kết luận cho toàn bộ thị trường.*