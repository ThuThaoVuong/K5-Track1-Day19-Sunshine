# Prototype Testing — Feedback Note

## 1. Thiết lập Kịch bản Dẫn nhập và Nhiệm vụ Thử nghiệm

**Phiên 1** · Người dẫn: Nguyễn Ánh Dương · Tester: Minh · Thứ tự thử: **A → B → C** · Thời lượng dự kiến: 20 phút

**Chuẩn bị trước phiên:**
- Mở bản gộp: https://claude.ai/artifact/RaPNn47PnRSMauQfeaP8wv. Bấm **Shift+F**, kiểm tra thứ tự đang là **ABC**, rồi bấm **Shift+F** lần nữa để ẩn panel trước khi đưa máy cho Minh.
- Bấm **↺ Làm lại từ đầu** để đảm bảo prototype ở trạng thái ban đầu.
- Xin phép Minh được ghi âm hoặc ghi chú. Bấm giờ từ lúc Minh chạm vào màn hình.

### 1.0. Kịch bản mở đầu (đọc gần nguyên văn, khoảng 1 phút)

> "Chào Minh, cảm ơn bạn đã dành khoảng 20 phút. Hôm nay mình muốn thử 3 cách khác nhau để một app ghi chú giúp người dùng không bỏ sót việc. Đây **không phải** bài kiểm tra bạn. Nếu bạn thấy khó hay bị rối, đó là lỗi của thiết kế, và đó chính là điều nhóm mình cần tìm ra.
>
> Trong lúc dùng, bạn cứ **nói to** những gì đang nghĩ: bạn đang tìm gì, định bấm gì, thấy chỗ nào lạ. Mình sẽ chủ yếu ngồi quan sát và ghi chép, nên có thể mình sẽ không trả lời ngay khi bạn hỏi. Không có cách dùng nào là đúng hay sai cả."

### 1.1. Relevant Context Question (Câu hỏi xác thực bối cảnh người dùng — tối đa 2 phút đầu)

Trước khi đưa prototype, hãy đặt duy nhất một câu hỏi mở để kiểm tra xem người dùng đã từng trải qua hoàn cảnh tương tự trong thực tế chưa.

**Câu hỏi:**

> Gần đây bạn có từng gặp khó khăn khi **bắt đầu làm một việc mà mình đã ghi lại trên điện thoại, vì đến lúc nhớ ra thì đã sát hạn,** không?

*Nếu Minh trả lời ngắn, chỉ hỏi thêm một câu: "Lần gần nhất là chuyện gì?" Không gợi ý câu trả lời.*

**Ghi nhận câu trả lời của Tester:**

- Đã từng trải qua tình huống tương tự: *Không ghi nhận được trong phiên*
- Chia sẻ hoặc trải nghiệm thực tế: *Không ghi nhận được trong phiên*
- Minh thường ghi việc bằng cách nào (chữ / ảnh / ghi âm / dán tin nhắn) và có hay xem lại không: *Không ghi nhận được trong phiên*

*Hệ quả: chưa xác nhận được Minh có thuộc đúng nhóm người dùng mục tiêu hay không, nên lựa chọn của Minh chỉ dùng để tìm điểm gãy tương tác, không dùng để kết luận về giá trị sản phẩm.*

*Lưu ý: Nếu người dùng chưa từng trải qua bối cảnh này, vẫn có thể nhờ họ trải nghiệm để kiểm tra các điểm gãy trong tương tác (interaction breakdown), nhưng tuyệt đối không dùng phản hồi của họ để khẳng định sản phẩm có giá trị thị trường lớn.*

### 1.2. Outcome Task (Nhiệm vụ hướng đích — nói rõ đích đến, không chỉ tay vào nút bấm)

Không hướng dẫn người dùng theo kiểu cầm tay chỉ việc như: "Bạn bấm vào nút màu xanh này rồi gõ chữ vào đây nhé".

Thay vào đó, hãy trao cho người dùng một nhiệm vụ hướng đến kết quả cuối cùng.

**Bối cảnh đọc cho tester (giống màn Bắt đầu của prototype):**

> "Bạn vừa học vừa làm part-time. Hôm nay là Thứ Hai 7/12, bây giờ là 21:30. Cả ngày bạn đã ghi vội 7 ghi chú trên điện thoại và chưa mở lại lần nào."

**Nhiệm vụ thử nghiệm:**

> Trong tình huống này, bạn hãy thử sử dụng từng phương án thiết kế để **chắc chắn ngày mai và cả tuần bạn không bỏ lỡ việc nào trong ghi chú hôm nay, và biết việc nào cần bắt đầu làm từ ngày mai.**

*Lưu ý: Áp dụng cùng một nhiệm vụ cho cả ba phương án A/B/C. Không hướng dẫn thao tác cụ thể để đảm bảo người dùng tự khám phá giao diện.*

**Tiêu chí hoàn thành (người dẫn tự đối chiếu, không nói cho tester):** màn "Lịch nhắc của bạn" có nhắc cho các việc có hạn (lab 5, báo cáo nhóm, chuyển tiền cọc, check code, đọc sách); lab 5 và báo cáo nhóm được nhắc **bắt đầu trước** hạn; ghi chú "Ý tưởng" không thành việc; không còn việc nào ở mục "Chưa xử lý".

**Trình tự phiên:**

| Phút | Việc | Ghi chú cho người dẫn |
|---|---|---|
| 0–2 | Mở đầu + câu hỏi bối cảnh | Chỉ hỏi một câu, có thể hỏi thêm "lần gần nhất" |
| 2–6 | Option A | Khi Minh xong một option, chỉ nói "Mời bạn sang phương án tiếp theo" |
| 6–10 | Option B | Không giải thích badge độ chắc hay mục "AI đã bỏ qua" |
| 10–14 | Option C | Không giải thích rằng nhắc đã được đặt sẵn |
| 14–18 | 3 câu hỏi so sánh (bên dưới) | Ghi nguyên văn |
| 18–20 | Cảm ơn, bấm ↺ reset | |

**Câu hỏi so sánh (phút 14–18):**
1. "Đặt mình vào tình huống thực tế này, bạn sẽ chọn Option A, B hay C? Vì sao?"
2. "Ở phương án bạn chọn, bạn muốn tự tay làm khâu nào nhất, và sẵn lòng giao cho AI khâu nào?"
3. "Điểm nào ở phương án bạn chọn khiến bạn vẫn lấn cấn hoặc chưa thoải mái?"

**Câu cứu hộ khi Minh bế tắc (dùng theo thứ tự, không chỉ nút):**
1. "Bạn cứ thoải mái nói to những suy nghĩ đang có trong đầu nhé."
2. "Bạn dự định làm gì tiếp theo trên màn hình này?"
3. "Theo bạn, hệ thống nên phản hồi thế nào thì bạn thấy yên tâm nhất?"

Khi Minh hỏi "Cái này làm gì?", hỏi lại: "Theo bạn nó nên làm gì là hợp lý nhất?"

---

## 2. Phiếu Ghi Nhận Phản Hồi Cá Nhân (Prototype Feedback Note)

*Mỗi thành viên trong nhóm bắt buộc phải tự tay hoàn thành một phiếu cho phiên kiểm thử do chính mình điều phối.*

**Họ tên người phỏng vấn:** Nguyễn Ánh Dương · **Tester / Bối cảnh:** Minh · Phiên 1 · Thứ tự A → B → C · Ngày: 3/12/2026

### 2.1. Ghi nhận hành vi thực tế (Observation)

*Cột giữa là những điểm cần để ý, lấy từ panel Shift+F và design sheet §5.3. Chỉ ghi vào cột phải những gì Minh **thật sự** làm hoặc nói.*

| **Tiêu điểm quan sát hành vi** | **Cần để ý ở prototype này** | **Ghi chép chi tiết hành vi thực tế (Fact-First)** |
| --- | --- | --- |
| **First Action (Hành động đầu tiên):** Tester nhìn vào đâu và thao tác đầu tiên là gì? | A: bật công tắc ngay hay đọc hết 7 ghi chú trước? · B: bấm Giữ ngay hay đọc đoạn trích nguồn? · C: có chạm vào thông báo trên màn khoá không? | *Không ghi nhận được trong phiên* |
| **Hesitation (Điểm do dự):** Tester dừng lại, lúng túng hoặc mất hơn 3 giây ở bước nào? | Các nhãn "Nhắc bắt đầu", "Độ chắc", "Cần bạn xem", "Chỉ nhắc"; việc "trước buổi họp" không có ngày | *Không ghi nhận được trong phiên* |
| **Evidence Checking (Kiểm chứng minh chứng):** Tester có mở nguồn trích dẫn, đọc cảnh báo hoặc kiểm tra độ tin cậy của AI không? | B: có đọc dòng "Vì sao" của lab 5 không ("Cũng có thể bạn muốn nộp tối Thứ Năm")? · C: có bấm "Vì sao?" lần nào không? | *Không ghi nhận được trong phiên*. Đây là dữ liệu quan trọng nhất còn thiếu (xem §3.4). |
| **Misunderstanding (Hiểu sai):** Tester có hiểu nhầm chức năng hoặc kỳ vọng khác với cách hệ thống thực sự hoạt động không? | A: tưởng app tự nhắc việc chưa bật · B: tưởng bấm Lưu là nhắc cả việc chưa duyệt · C: không biết nhắc đã được đặt sẵn, tưởng AI đọc cả Zalo | *Không ghi nhận được trong phiên* |
| **Help Needed (Nhu cầu trợ giúp):** Tester hỏi người điều phối bao nhiêu lần? Nội dung câu hỏi là gì? | Ghi nguyên văn từng câu hỏi và ở option nào | *Không ghi nhận được trong phiên* |
| **Control & Recovery (Kiểm soát và khôi phục):** Khi kết quả không như ý, tester đã tìm cách chỉnh sửa, hoàn tác hoặc xử lý như thế nào? | A: chọn lại chip / "Sửa lại" · B: Sửa / Bỏ / Hoàn tác / "+ Đây là việc" · C: Đổi ngày / Hoàn tác / Hoàn tác tất cả | *Không ghi nhận được trong phiên* |
| **Thời gian hoàn thành** | Bấm giờ từ màn tương tác tới màn "Lịch nhắc của bạn" | *Không ghi nhận được trong phiên* |
| **Kết quả trên màn "Lịch nhắc"** | Đối chiếu với tiêu chí hoàn thành ở §1.2 | *Không ghi nhận được trong phiên* |
| **Selected Option (Phương án lựa chọn):** Tester lựa chọn phương án nào sau khi trải nghiệm cả ba? | Câu so sánh 1 | **Option C** — Minh nhận xét C là phương án **tiện nhất** *(ý chính, chưa phải nguyên văn)* |
| **Trade-offs (Lý do và sự đánh đổi):** Tester chấp nhận hy sinh điều gì để lựa chọn phương án này? | Câu so sánh 2 và 3: muốn tự làm khâu nào, giao cho AI khâu nào, còn lấn cấn gì | **Lý do Minh nêu:** AI tự nhận ra việc cần làm từ nhiều dạng ghi chú (ảnh chụp, chữ viết, tin nhắn dán từ Zalo, ghi âm) và tự điền luôn hạn nhắc. <br> **Điều chấp nhận hy sinh:** *(chưa ghi nhận: Minh chưa nói mình chịu đánh đổi gì, ví dụ chấp nhận rủi ro AI đoán sai hạn)* |
| **Counter-evidence (Dữ kiện trái chiều):** Phát hiện nào đi ngược lại giả định hoặc kỳ vọng ban đầu của nhóm? | Kỳ vọng của nhóm: người dùng sẽ kiểm tra phần AI đoán; nhắc bắt đầu sớm là hữu ích; việc tiền bạc phải để người dùng tự làm. Minh có làm hoặc nói điều gì ngược lại không? | *(chưa ghi nhận)* Ghi chép hiện có không cho biết Minh có kiểm tra phần AI đoán hay không. Nếu Minh chọn C mà không mở "Vì sao?" lần nào thì đó là dữ kiện trái chiều với kỳ vọng "người dùng sẽ kiểm tra phần AI đoán". |

---

## 3. Bóc tách 4 Tầng Tư Duy (The 4 Cognitive Layers)

Sau khi phiên kiểm thử kết thúc, phân loại dữ liệu thu thập được thành bốn tầng để phân biệt rõ quan sát thực tế, nhận định và quyết định của nhóm.

### 3.1. OBSERVED — Quan sát khách quan thuần túy

Người dùng thực sự nói câu gì (nguyên văn) hoặc đã thực hiện thao tác nào trên màn hình?

- **Câu nói của Tester** *(ý chính do người dẫn ghi lại, chưa phải nguyên văn)*:
  > Option C là tiện nhất. AI đã nhắc được việc từ hình ảnh, chữ viết, tin nhắn…, kể cả hạn nhắc.
- **Hành vi / thao tác thực tế:** Minh đã thử đủ 3 phương án theo thứ tự A → B → C. Sau khi thử xong, Minh chọn Option C.
- **Bằng chứng quan sát được:** Lựa chọn của Minh ở câu so sánh 1. Các thao tác cụ thể trên màn hình (bấm gì đầu tiên, có mở "Vì sao?", có dùng Đổi ngày / Hoàn tác không) **chưa được ghi lại**.

*Không thêm suy đoán hoặc nhận định cá nhân vào phần này.*

### 3.2. INTERPRETED — Diễn giải nhận định của người làm sản phẩm

Nhóm suy đoán hành vi hoặc câu nói đó có thể bắt nguồn từ nguyên nhân tâm lý, rào cản nhận thức hay kỳ vọng nào?

- **Hành vi / dữ kiện cần giải thích:** Minh chọn C và nêu lý do là AI đọc được nhiều dạng ghi chú, tự điền hạn.
- **Nguyên nhân hoặc rào cản có thể có:** *(suy đoán của nhóm)* Với Minh, phần tốn công nhất là đọc lại từng ghi chú ở nhiều dạng khác nhau và tự quy đổi chữ mơ hồ ("tối mai 9 giờ", "tuần này") thành ngày cụ thể. C bỏ được cả hai bước đó; A bắt làm hết bằng tay, B vẫn phải duyệt từng thẻ.
- **Kỳ vọng của Tester đối với sản phẩm:** *(suy đoán của nhóm)* Minh mong app tự lo phần "biến ghi chú thành lịch nhắc", người dùng chỉ cần xem kết quả. Chưa rõ Minh có kỳ vọng được kiểm tra hay sửa phần AI đoán hay không.

### 3.3. DECIDED — NEXT CHANGE — Quyết định hành động cụ thể cho vòng sau

Từ phát hiện trên, nhóm quyết định sẽ sửa đổi nút bấm nào, kết hợp cơ chế nào, loại bỏ option nào hay cần thử nghiệm thêm điều gì ở phiên bản tiếp theo?

*(Đề xuất của người dẫn, chờ cả nhóm chốt trong group-feedback-synthesis.md)*

- **Vấn đề cần giải quyết:** Phương án được chọn (C) là phương án dễ khiến người dùng tin luôn kết quả mà không kiểm tra. Trong prototype hiện tại, các thông tin như "Cũng có thể bạn muốn nộp tối Thứ Năm" chỉ hiện khi bấm "Vì sao?".
- **Thay đổi cụ thể đề xuất:** Ở C, với việc có độ chắc Trung bình (lab 5, đọc sách), hiện thẳng dòng "Vì sao" và ngày thay thế ngay trên thẻ, kèm nút chọn nhanh ngày thay thế, không cần bấm "Vì sao?".
- **Phương án được điều chỉnh:** Option C.
- **Mức độ ưu tiên:** Cao — nhưng chỉ nên chốt sau khi đối chiếu với phiên của Thảo.

### 3.4. STILL UNPROVEN — Điều vẫn chưa thể chứng minh

Điểm mấu chốt nào vẫn chưa đủ dữ liệu để khẳng định chắc chắn chỉ sau một người thử nghiệm?

- **Giả thuyết chưa được kiểm chứng:** Người dùng chọn C vì tiện, nhưng **có kiểm tra phần AI đoán hay không** thì chưa biết. Đây chính là ẩn số chính của buổi thử (README mục 2). Cũng chưa biết Minh còn chọn C không nếu AI đoán sai một hạn quan trọng.
- **Dữ liệu còn thiếu:** Thao tác cụ thể của Minh ở từng option; Minh có mở "Vì sao?" hay dùng Đổi ngày / Hoàn tác không; thời gian làm mỗi option; câu trả lời cho câu hỏi bối cảnh và câu so sánh 2, 3.
- **Cần kiểm thử thêm điều gì:** Cho tester thấy một trường hợp AI đoán sai hạn (ví dụ lab 5 thật ra phải nộp tối Thứ Năm) và xem họ có phát hiện và tự sửa được trên C không. Kết quả từ 1 tester không đủ để kết luận C là phương án tốt nhất.

---

## 4. Tổng kết sau kiểm thử

- **Phát hiện quan trọng nhất:** Minh chọn C. Giá trị Minh nêu ra là AI tự nhận việc từ nhiều dạng ghi chú (ảnh, chữ, tin nhắn) và tự điền hạn nhắc, tức là phần tốn công nhất được AI làm thay.
- **Vấn đề cần ưu tiên cải thiện:** Rủi ro người dùng tin luôn phần AI đoán ở C, vì minh chứng và ngày thay thế đang bị ẩn sau nút "Vì sao?".
- **Thay đổi đề xuất cho vòng prototype tiếp theo:** Hiện sẵn dòng "Vì sao" và ngày thay thế trên thẻ của việc có độ chắc Trung bình ở C.
- **Giả thuyết cần tiếp tục kiểm chứng:** Người dùng có kiểm tra và sửa được phần AI đoán sai ở C không; mức tự trị cao có còn được chọn khi người dùng gặp một lần AI đoán sai không.

*Nguyên tắc: Ghi nhận hành vi trước khi đưa ra nhận định. Không biến suy đoán của nhóm thành sự thật về người dùng và không khái quát kết quả từ một Tester thành kết luận cho toàn bộ thị trường.*

---

## 5. Phụ lục — Đánh giá chuyên gia (KHÔNG phải dữ liệu tester)

*Phần này do người dẫn tự đi qua cả 3 prototype với sự hỗ trợ của AI (Claude), dựa trên mã prototype và design sheet. Đây là **dự đoán** về chỗ người dùng có thể bị vướng, không phải điều Minh đã làm hay nói. Không đưa phần này vào bảng tổng hợp nhóm như dữ liệu quan sát. Dùng nó làm danh sách điểm cần kiểm tra ở tester tiếp theo.*

| Option | Điểm có khả năng gây vướng | Vì sao đáng lo | Cách kiểm chứng ở phiên sau |
|---|---|---|---|
| A | Phải bật công tắc và chọn chip cho 7 ghi chú, mỗi việc 2–3 lần chạm | Tốn công nhất; đúng điểm P2 hay bỏ qua (ít xem lại) | Bấm giờ, đếm số lần chạm, ghi lại câu than mệt nếu có |
| A | Việc "trước buổi họp" không có ngày để chọn | Người dùng có thể chọn bừa một ngày hoặc để "Không hạn" | Ghi lại tester xử lý ghi chú này thế nào |
| B | Việc "check code" hiện "Không hạn" thay vì "AI không đoán được" | Có thể bị hiểu là việc không gấp và bấm Giữ luôn | Xem tester có bấm Sửa để chọn ngày cho việc này không |
| B | Phải duyệt từng thẻ; việc chưa duyệt sẽ không được nhắc | Dễ để sót một việc khi bấm Lưu | Xem màn kết quả có việc nào ở mục "Chưa xử lý" không |
| C | Ngày thay thế của lab 5 ("Cũng có thể bạn muốn nộp tối Thứ Năm") chỉ hiện khi bấm "Vì sao?" | Người dùng thấy tiện nên dễ tin luôn mà không kiểm tra | Đếm số lần tester bấm "Vì sao?" |
| C | Nhắc đã được đặt sẵn trước khi người dùng mở app | Người dùng có thể không nhận ra AI đã tự hành động | Hỏi sau khi thử: "Lúc mở app, bạn nghĩ các nhắc này đã được đặt chưa?" |
| C | Không có câu nào nói AI chỉ đọc ghi chú trong app (B thì có) | Người dùng có thể tưởng AI đọc cả Zalo hay email | Hỏi sau khi thử: "Theo bạn, AI lấy thông tin từ đâu?" |
