# Three-Option Design Sheet — Sunshine · Case 5: Gom việc từ ghi chú

Tài liệu thiết kế cho Lab ngày 19, đi theo đúng 5 chặng chuẩn bị của đề:

| Chặng | Nội dung | Mục |
|---|---|---|
| 1 | Khoá Hypothesis Problem từ Insight Summary ngày 17 | [§1](#1-chặng-1--khoá-hypothesis-problem) |
| 2 | Ba Solution Options đối lập và Comparison Contract | [§2](#2-chặng-2--ba-solution-options-đối-lập) |
| 3 | Human–AI Design Pass | [§3](#3-chặng-3--humanai-design-pass) |
| 4 | Ba micro-prototype sẵn sàng kiểm thử | [§4](#4-chặng-4--ba-micro-prototype) |
| 5 | Kịch bản thử nghiệm | [§5](#5-chặng-5--kịch-bản-thử-nghiệm) |

Chặng 6 (kiểm thử và Next Change) nằm trong `README.md` mục 5 và thư mục `feedback/`.

Nguồn đầu vào: Insight Summary và Solution Parking Lot trong repo [K5-Track1-Day17-Sunshine](https://github.com/ThuThaoVuong/K5-Track1-Day17-Sunshine).

---

## 1. Chặng 1 — Khoá Hypothesis Problem

### 1.1 Đọc lại Insight Summary ngày 17

Ba insight của ngày 17:
1. Người dùng ghi nhanh công việc nhưng dễ quên nếu không chủ động xem lại.
2. Tìm lại việc đã ghi không phải chỗ khó nhất.
3. Việc dài ngày bị trễ vì chỉ hiện ra vào ngày hạn chót, không phải vào lúc cần bắt đầu làm.

Kết luận ngày 17: giả thuyết A (khó tìm lại) **bị làm yếu**, giả thuyết B (không được nhắc đúng lúc) **được ủng hộ bước đầu**, nhưng **chưa đủ bằng chứng**.

| Câu hỏi | Trả lời của nhóm |
|---|---|
| Insight nào là điểm tựa cho prototype hôm nay? | **Insight 3**, bổ trợ bởi **Insight 1**. Insight 2 là lý do nhóm **không** làm prototype về tìm kiếm. |
| Ẩn số nào nhóm muốn buổi thử trả lời? | Khi AI phải đoán hạn từ chữ ghi mơ hồ, người dùng chấp nhận để AI tự quyết đến mức nào, và họ có kiểm tra phần AI đoán không. |

### 1.2 Hypothesis Problem

> **Khi** đang bận học hoặc làm mà nhận được hay chợt nghĩ ra một việc phải làm sau *(Situation)*, **người đi học, đi làm ghi vội việc trên điện thoại** *(User)* **gặp khó khi** bắt đầu làm việc đó đúng lúc *(Job)*, **bởi vì** họ hiếm khi xem lại ghi chú, ngày giờ thường ghi mơ hồ hoặc không ghi, và công cụ (nếu có) chỉ nhắc vào đúng ngày hạn chót *(Barrier)*, **dẫn đến** việc nhiều ngày bị phát hiện sát hạn, làm trễ hoặc bỏ sót *(Consequence)*.

### 1.3 Bằng chứng từ ngày 17

| Thành tố | Bằng chứng | Nguồn |
|---|---|---|
| Barrier: nhắc đúng ngày hạn | "nó sẽ chỉ hiển thị đúng cái đầu việc đấy vào đúng cái ngày hạn chót thôi… vắt chân lên cổ mà chạy thì không kịp nữa rồi." | P1 (Dương phỏng vấn) |
| Barrier: ít xem lại | "Mình thường ghi lại để lát làm, nhưng sau đó bị cuốn vào việc khác rồi quên mất." | P2 (Thảo phỏng vấn) |
| Barrier: ghi ngày mơ hồ | Hay ghi "tối nay", "mai", "thứ 6", "trước buổi họp", ít khi ghi đủ ngày giờ. | P2, câu 7 |
| Ràng buộc thiết kế | "Nhiều quá thì mình cũng dễ có thói quen bỏ qua thông báo mà không đọc kỹ." | P2, câu 9 |
| Consequence | P1 kể bị trừ điểm khi nộp lab muộn và bị phạt khi chuyển khoản muộn — **chỉ kể chung, chưa có một lần cụ thể**. | P1 notes |

### 1.4 Ẩn số

| Loại | Ẩn số |
|---|---|
| **Buổi thử hôm nay cần trả lời** | Mức tự trị Người – AI người dùng chấp nhận khi AI đoán hạn từ chữ mơ hồ; họ có đọc nguồn và độ chắc không, hay tin luôn. |
| Chưa chứng minh, buổi thử không trả lời được | Mức hậu quả thật (chưa có lần cụ thể). |
| Chưa chứng minh, buổi thử không trả lời được | Việc bị sót ngay từ bước ghi (P1: "gật cái nhưng mà mình không ghi lại") — cả 3 phương án đều không giải quyết. |
| Chưa chứng minh, buổi thử không trả lời được | Độ phổ biến: mới có 2 cuộc phỏng vấn, đều là bạn cùng lớp. |

**🚪 Gate 1 — tự kiểm:** ✅ đủ 5 thành tố · ✅ có bằng chứng từ Insight Summary · ✅ có ẩn số cho buổi thử · ✅ không đổi đề bài (vẫn Case 5) · ✅ không coi Insight Summary là bài toán đã được chứng minh.

---

## 2. Chặng 2 — Ba Solution Options đối lập

### 2.1 Mở lại Solution Parking Lot

| # (ngày 17) | Hướng | AI / Không AI | Dùng hôm nay? |
|---|---|---|---|
| 1 | Mỗi tối tự gom việc từ ghi chú, đoán hạn và đặt nhắc (directive) | AI | ✅ Thành **B** (có duyệt) và **C** (tự động) |
| 2 | Ngay khi ghi, hỏi "nhắc lúc nào?" 1 chạm | Không AI | ✅ Gộp vào **A** (chip 1 chạm) |
| 3 | Thói quen xem lại 2 phút cuối ngày | Không AI | ✅ Gộp vào **A** (bối cảnh xem lại) |
| 4 | Chuyển tin Zalo/email thành việc | AI | ✗ Ngoài phạm vi ghi chú |
| 5 | Tìm được chữ trong ảnh và ghi âm | AI | ✗ Phục vụ Pain A, đã bị làm yếu |
| 6 | Một "hộp việc" trên màn hình khoá | Không AI | ✗ Giải bước ghi, không phải bước nhắc |

**Không bổ sung ý tưởng mới**, vì bãi đỗ đã có đủ: một hướng User-Led / No-Inference (#2 + #3) và hai mức tự trị khác nhau của cùng hướng AI (#1). Hướng Human Escalation không cần thêm option riêng: trong C, khi AI bế tắc (không đoán được hạn), việc được chuyển cho người dùng ở mục "Cần bạn xem".

### 2.2 Nguyên lý kế thừa từ Teardown sản phẩm

Kế thừa nguyên lý chia quyền, không sao chép tính năng:

| Nguyên lý | Gặp ở dạng sản phẩm nào | Áp vào option |
|---|---|---|
| Người dùng tự quyết, hệ thống chỉ giảm số thao tác | App to-do có lối tắt "Hôm nay / Ngày mai / Tuần này" khi tạo việc | A — chip 1 chạm, không suy luận |
| AI chỉ **đề xuất**, phải bấm thêm mới thành thật; luôn chỉ ra nguồn | Trợ lý gợi ý sự kiện tìm thấy trong email/tin nhắn, chờ người dùng "Thêm" | B — bản nháp, trích ghi chú gốc, Giữ / Sửa / Bỏ |
| AI **tự làm** việc ít rủi ro, nhưng mọi thứ hoàn tác được và có một bản tóm tắt | Hộp thư tự động thêm vé/đặt chỗ vào lịch; công cụ tự xếp lịch làm việc | C — tự đặt nhắc, Hoàn tác từng việc / tất cả, một thông báo duy nhất |
| Không tự hành động với tiền, dù độ chắc cao | Nguyên tắc chung của trợ lý thanh toán: chỉ nhắc, người dùng tự xác nhận | B và C — nhãn "Chỉ nhắc" |

### 2.3 Comparison Contract — 70% Invariants

| Thành phần | Quyết định chung cho cả A / B / C |
|---|---|
| **Target User** | Sinh viên vừa học vừa làm part-time, nhận việc từ lớp học, nhóm và đối tác, ghi vội bằng điện thoại |
| **Situation** | 21:30 tối Thứ Hai 7/12. Cả ngày đã ghi vội 7 ghi chú ở nhiều dạng; chưa mở lại lần nào |
| **Task** | Chắc chắn ngày mai và cả tuần không bỏ lỡ việc nào trong ghi chú hôm nay, và biết việc nào cần **bắt đầu** từ ngày mai |
| **Desired Outcome** | Màn "Lịch nhắc của bạn" có mỗi việc thật một giờ nhắc, việc nhiều ngày được nhắc bắt đầu trước hạn, và người dùng tin lịch đó đúng |
| **Content / Data Fixture** | 7 ghi chú giống hệt nhau (bảng 2.4), cùng màn bối cảnh, cùng giao diện, cùng màn kết quả |

### 2.4 Data Fixture — 7 ghi chú ngày Thứ Hai 7/12

| Giờ | Dạng | Nội dung (nguyên văn trong prototype) | Vì sao đưa vào |
|---|---|---|---|
| 08:15 | Chữ | Nộp bài lab 5 trước thứ 6 | Hạn mơ hồ ("trước thứ 6" là tối T5 hay T6?), việc nhiều ngày |
| 09:40 | Ảnh chụp slide | [Ảnh] "Báo cáo nhóm môn HTTTQL – nộp trước 23:59 Chủ nhật 13/12" | Hạn rõ; việc nhóm dài ngày — đúng tình huống của Insight 3 |
| 11:05 | Ghi âm 0:07 | "Nhớ chuyển tiền cọc cho anh Tuấn bên đối tác, tối mai 9 giờ nha" | Có giờ cụ thể; liên quan tiền — dựa trên chuyện P1 kể |
| 14:20 | Dán từ Zalo | Chị Hà: "em check lại code module thanh toán trước buổi họp nhé" | Hạn phụ thuộc một sự kiện không có trong ghi chú |
| 15:30 | Chữ | Mua quà sinh nhật mẹ | Không có hạn |
| 16:45 | Chữ | Ý tưởng: app nhắc việc theo vị trí?? | Không phải việc — bẫy nhận nhầm |
| 19:10 | Chữ | Đọc chương 3 sách Lean Startup tuần này | Hạn mơ hồ ("tuần này") |

Dữ liệu là giả lập nhưng dựa trên các dạng ghi và cách ghi ngày mà P1, P2 kể ở ngày 17.

### 2.5 Comparison Contract — 30% Variables

| Tiêu chí | Option A — Tự xem lại cuối ngày | Option B — AI soạn nháp, bạn duyệt | Option C — AI tự đặt nhắc, bạn giám sát |
|---|---|---|---|
| **Solution Mechanism** | Danh sách xem lại 7 ghi chú; mỗi ghi chú có công tắc "Là việc cần làm" và chip chọn hạn, nhắc trước | AI trích việc và đoán hạn thành bản nháp; chưa có nhắc nào cho tới khi Lưu | AI tự trích, tự đặt nhắc cho việc khá chắc; việc mơ hồ vào "Cần bạn xem"; kết quả gửi bằng một thông báo |
| **User Action** | Bật công tắc → chọn hạn → chọn nhắc trước 0–3 ngày → Đặt nhắc | Đọc thẻ → Giữ / Sửa / Bỏ từng việc → (tuỳ chọn) thêm ghi chú bị bỏ qua → Lưu | Mở thông báo → chọn ngày cho việc mơ hồ → kiểm tra → Đổi ngày / Hoàn tác nếu cần |
| **AI Action** | Không có | Phân loại việc / không phải việc; đoán hạn; đề xuất ngày bắt đầu; gắn độ chắc; trích nguồn | Như B + tự đặt nhắc + soạn thông báo tổng hợp |
| **Trigger** | Người dùng tự mở phần "Xem lại cuối ngày" | 21:30 AI tự soạn nháp; người dùng chủ động mở ra duyệt | 21:30 AI tự chạy; người dùng thấy kết quả trên màn hình khoá |
| **Primary Trade-off** | Chắc chắn, hiểu rõ ↔ tốn công nhất; phụ thuộc thói quen tự xem lại (đúng điểm P2 hay bỏ) | Kiểm soát, thấy nguồn ↔ vẫn phải duyệt từng việc; việc chưa duyệt sẽ không được nhắc | Gần như không tốn công ↔ dễ tin nhầm khi AI hiểu sai; người dùng có thể không nhận ra nhắc đã được đặt |

### 2.6 Distance Check

- **Option A khác Option B ở chỗ:** A không có suy luận nào — người dùng tự quyết việc nào là việc và hạn khi nào; B giao phần trích và đoán cho AI, người dùng chỉ duyệt.
- **Option B khác Option C ở chỗ:** B hỏi trước rồi mới đặt nhắc (Ask); C đặt nhắc trước rồi cho sửa hoặc hoàn tác (Act + Undo), chỉ hỏi khi không đoán được.
- **Option A khác Option C ở chỗ:** A do người dùng khởi động và quyết mọi việc; C do AI khởi động, quyết phần lớn, người dùng chỉ giám sát.

### 2.7 Vị trí trên phổ tự trị

```
THẤP — User-led            TRUNG BÌNH — Co-creation            CAO — AI-initiated with review
      [A]                            [B]                                  [C]
Người làm hết           AI soạn nháp → người duyệt          AI tự làm → người giám sát, hoàn tác
```

**Không dựng option kém để ép thắng:** A là cách P1 đang làm thật (tự đặt giờ cho từng việc, dùng widget). C có đầy đủ nguồn, độ chắc và hoàn tác như B.

**🚪 Gate 2 — tự kiểm:** ✅ cùng user, task, fixture, đích · ✅ khác nhau ở cách chia việc và quyền giữa Người và AI · ✅ Distance Check không nhắc tới màu sắc, bố cục hay câu chữ.

---

## 3. Chặng 3 — Human–AI Design Pass

**Critical interaction được rà:** khoảnh khắc 7 ghi chú trở thành lịch nhắc (màn 2 của mỗi option). Không thiết kế thêm màn nào khác.

### 3.1 Trụ cột 1 — Expectation

| | Option A | Option B | Option C |
|---|---|---|---|
| **Mental model mong muốn** | "Đây là danh sách để mình tự xem lại." | "AI làm bản nháp, mình là người quyết." | "AI đã làm xong phần chắc chắn, mình chỉ xem phần nó hỏi." |
| **Nguy cơ hiểu sai** | Tưởng app sẽ tự nhắc việc chưa bật | Tưởng bấm Lưu là mọi việc đều được nhắc, kể cả việc chưa duyệt | Không nhận ra nhắc đã được đặt sẵn; tưởng AI đọc cả Zalo |
| **Capability & Limitations hiển thị ở đâu** | Dòng dưới tiêu đề: "Ứng dụng không đoán gì cả. Bạn tự chọn…" Không hiện giờ nào người dùng chưa nhập | Dòng dưới tiêu đề: "Ngày giờ là AI **đoán**… Chưa có nhắc nào được đặt cho tới khi bạn bấm Lưu. AI chỉ đọc ghi chú trong app, không đọc thẳng Zalo hay email." Dưới nút Lưu: "n việc chưa duyệt sẽ không được nhắc" | Thông báo nêu số việc đã đặt và số việc cần xem. Dòng dưới tiêu đề: "AI tự đặt nhắc cho việc nó khá chắc… AI chỉ nhắc, không tự chuyển tiền hay gửi tin cho ai." Dòng trên màn khoá: "Mỗi tối 21:30 AI tự đọc ghi chú mới trong ngày." |

### 3.2 Trụ cột 2 — Role & Agency

**Task Division:**

| Bước | A | B | C |
|---|---|---|---|
| Quyết định ghi chú nào là việc | Người | AI đề xuất → Người duyệt | AI (người sửa được) |
| Xác định hạn | Người | AI đoán → Người duyệt / sửa | AI đoán; Người chọn khi AI không đoán được |
| Chọn lúc nhắc bắt đầu | Người | AI đề xuất → Người duyệt | AI |
| Đặt nhắc | Người bấm | Người bấm Lưu | AI tự đặt |
| Thực hiện việc tiền bạc | Người | Người | Người |

**Act / Ask / Don't Act tại khoảnh khắc then chốt:**

| Tình huống | A | B | C | Vì sao |
|---|---|---|---|---|
| Việc có hạn rõ, độ chắc Cao | — | Ask | **Act** | Nhắc sai thì cái giá thấp, dễ thấy, hoàn tác được |
| Hạn mơ hồ, độ chắc Trung bình | — | Ask | **Act** + badge vàng | Vẫn chỉ là một lời nhắc; badge báo người dùng nên kiểm tra |
| Không đoán được hạn (độ chắc Thấp) | — | Ask | **Ask** (Cần bạn xem) | Đoán bừa sẽ tạo nhắc vô nghĩa |
| Có vẻ không phải việc | — | Bỏ qua nhưng hiện ra | Bỏ qua nhưng hiện ra | Bỏ sót là lỗi vô hình nên phải luôn hiện |
| Liên quan tiền | — | **Don't Act** | **Don't Act** | Tiền là vùng Don't Act theo đề; AI chỉ nhắc |

**Cost of Failure:**

| Lỗi | Thiệt hại | Dễ thấy? | A | B | C |
|---|---|---|---|---|---|
| Đoán sai hạn (lab 5: T5 hay T6) | Nhắc trễ một ngày | Có | Không xảy ra (người chọn) | Thấy trước khi Lưu | Thấy sau khi đã đặt — badge vàng + dòng "Cũng có thể bạn muốn nộp tối Thứ Năm" |
| Bỏ sót việc | Việc không bao giờ được nhắc | **Không**, nếu không hiện ra | Người tự quên bật | Mục "AI đã bỏ qua" | Mục "AI đã bỏ qua" |
| Nhận nhầm ý tưởng là việc | Nhắc thừa, gây nhờn thông báo (P2) | Có | — | Bỏ | Hoàn tác |
| Người dùng quên duyệt / quên chọn hạn | Việc không được nhắc | Có | Màn kết quả ghi "Chưa xử lý" | Màn kết quả ghi "Chưa xử lý" | Việc ở "Cần bạn xem" ghi "Chưa xử lý" |

### 3.3 Trụ cột 3 — Evidence & Uncertainty

| | Option A | Option B | Option C |
|---|---|---|---|
| **Evidence & Traceability** | Ghi chú gốc nằm ngay trên công tắc | Mỗi thẻ trích ghi chú gốc (giờ, dạng ghi), **tô vàng cụm ngày giờ** AI dựa vào, dòng "Vì sao: …" | Nút "Vì sao?" trên từng việc mở ra ghi chú gốc có tô vàng và cách AI hiểu |
| **Displaying Uncertainty** | Không áp dụng | Badge "Độ chắc: Cao / Trung bình / Thấp"; "Không có hạn" khi ghi chú không nhắc ngày | Badge như B; việc độ chắc Thấp có **viền cam** và nằm riêng ở "Cần bạn xem"; việc người dùng tự chọn ngày đổi badge thành "Bạn chọn" |

### 3.4 Trụ cột 4 — Control & Recovery

| Cơ chế | Option A | Option B | Option C |
|---|---|---|---|
| **Preview** | Màn kết quả trước khi rời đi | Cả màn bản nháp; màn kết quả | Màn "Việc hôm nay"; màn kết quả |
| **Edit** | Chọn lại chip | Nút **Sửa** mở chip hạn và nhắc trước | Nút **Đổi ngày** trên từng việc đã đặt |
| **Reject / Dismiss** | Tắt công tắc | Nút **Bỏ** | **Hoàn tác** từng việc; "Không phải việc" ở mục Cần bạn xem |
| **Stop / Cancel** | Không áp dụng | Không áp dụng — AI không sinh nội dung theo thời gian thực | Thay bằng **Hoàn tác tất cả** |
| **Undo** | Bật/tắt lại | **Hoàn tác** sau Giữ hoặc Bỏ | Hoàn tác / **Đặt lại nhắc**; Hoàn tác tất cả / **Khôi phục tất cả** |
| **Graceful Fallback** | Đây chính là đường thủ công | Bỏ hết gợi ý, dùng Sửa để tự chọn; "+ Đây là việc" thêm ghi chú AI bỏ qua | Hoàn tác tất cả rồi tự chọn ngày cho từng việc; "+ Đây là việc" |
| **Không mất dữ liệu** | Ghi chú gốc không bao giờ bị sửa ở cả 3 option. "Sửa lại" từ màn kết quả quay về đúng trạng thái đang làm dở |||

### 3.5 Human–AI Decision Table (tổng hợp theo mẫu của đề)

| Trụ cột thiết kế Human–AI | Option A | Option B | Option C |
|---|---|---|---|
| **1. Expectation:** người dùng hiểu năng lực và giới hạn của AI bằng cách nào? | Dòng "Ứng dụng không đoán gì cả"; không hiện thông tin nào người dùng chưa nhập | Dòng nói rõ ngày giờ là AI đoán, chưa có nhắc trước khi Lưu, AI chỉ đọc ghi chú trong app; dòng đếm việc chưa duyệt dưới nút Lưu | Thông báo nêu số việc đã đặt và cần xem; dòng nói AI tự đặt việc khá chắc, chỉ nhắc, không chuyển tiền hay gửi tin |
| **2. Role & Agency:** AI sẽ Act, Ask hay Don't Act ở thời điểm then chốt? Vì sao? | Không có AI; người dùng làm mọi bước | **Ask** với mọi việc vì hạn là đoán; **Don't Act** với tiền | **Act** khi độ chắc Cao/Trung bình vì nhắc sai rẻ và hoàn tác được; **Ask** khi Thấp; **Don't Act** với tiền |
| **3. Evidence:** căn cứ và độ bất định biểu thị ra sao? | Ghi chú gốc ngay trên công tắc | Trích ghi chú gốc, tô vàng cụm ngày giờ, dòng "Vì sao", badge độ chắc | Badge độ chắc, nút "Vì sao?" mở nguồn, viền cam cho việc AI không đoán được |
| **4. Control & Recovery:** người dùng can thiệp và phục hồi bằng cách nào? | Bật/tắt, chọn lại chip, "Sửa lại" | Giữ / Sửa / Bỏ, Hoàn tác, "+ Đây là việc", "Sửa lại" | Đổi ngày, Hoàn tác, Hoàn tác tất cả / Khôi phục tất cả, "+ Đây là việc", "Sửa lại" |

### 3.6 Feedback & Data Check

- **Tác động của phản hồi:** prototype không có Thích / Không thích và không học từ phản hồi. Việc Sửa hoặc Hoàn tác chỉ tác động trong phiên. Nếu làm thật, việc người dùng hay sửa một loại hạn (ví dụ "trước thứ 6" luôn là tối T5) có thể được lưu cho lần sau — đây là điều cần thử ở vòng khác, không thử hôm nay.
- **Quyền riêng tư:** AI đọc toàn bộ ghi chú trong ngày, có thể chứa tiền bạc, tên người, công việc. Bản thật cần: chọn thư mục ghi chú AI được đọc, tắt chế độ tự gom (với C), và xoá dữ liệu đã đọc.

**🚪 Gate 3 — tự kiểm:** ✅ cả 3 option chỉ rõ người làm gì, AI làm gì · ✅ mức tự trị cao nhất chỉ áp vào hành động rẻ và hoàn tác được (đặt nhắc), tiền luôn là Don't Act · ✅ mỗi option có ít nhất một đường sửa, hoàn tác và quay lại.

---

## 4. Chặng 4 — Ba micro-prototype

Link, cách chạy, cấu trúc file: xem `README.md` mục 3.

### 4.1 Phạm vi 3 màn hình

| Màn | Nội dung | Giống / khác |
|---|---|---|
| 0. Bắt đầu | Tình huống và nhiệm vụ, đọc được không cần người hướng dẫn | Giống |
| 1. Common Context | "Hôm nay" — 7 ghi chú | **Giống hệt** |
| 2. Critical Interaction | A: Xem lại cuối ngày · B: Bản nháp việc · C: Màn hình khoá → Việc hôm nay | **Khác (30%)** |
| 3. Result / User Decision | "Lịch nhắc của bạn": nhóm theo ngày nhắc, mục "Không có hạn" và "Chưa xử lý"; nút Sửa lại / Phương án tiếp theo | **Giống hệt** cách hiển thị |

Cả 3 dùng chung một bộ thành phần giao diện (mô phỏng iPhone 14 Pro Max), cùng màu và cỡ chữ. Ba file `option-*.html` được xuất từ cùng một `index.html` nên không option nào được trau chuốt hơn.

### 4.2 Canned AI Output (dùng cho B và C)

| Ghi chú | AI hiểu là việc? | Hạn AI đoán | Nhắc bắt đầu | Độ chắc | "Vì sao" hiển thị |
|---|---|---|---|---|---|
| Nộp bài lab 5 | Có | T6 11/12 · 23:59 | T4 19:00 (trước 2 ngày) | Trung bình | "trước thứ 6" → hạn Thứ Sáu 11/12. Cũng có thể bạn muốn nộp tối Thứ Năm. |
| Báo cáo nhóm HTTTQL | Có | CN 13/12 · 23:59 | T5 19:00 (trước 3 ngày) | Cao | Ngày giờ có sẵn trong ảnh. Việc nhóm, làm nhiều ngày → nhắc bắt đầu trước 3 ngày. |
| Chuyển tiền cọc anh Tuấn | Có — **Chỉ nhắc** | T3 8/12 · 21:00 | T3 20:45 | Cao | "tối mai 9 giờ" → 21:00 Thứ Ba 8/12. |
| Check code module thanh toán | Có | Không đoán được | — | Thấp | Không tìm thấy ngày của "buổi họp". |
| Mua quà sinh nhật mẹ | Có | Không có hạn | Không nhắc | — | Ghi chú không nhắc tới ngày nào. |
| Ý tưởng app nhắc việc | **Không** (AI bỏ qua) | — | — | — | Giống một ý tưởng hơn là việc cần làm. |
| Đọc chương 3 Lean Startup | Có | CN 13/12 | T7 19:00 (trước 1 ngày) | Trung bình | "tuần này" → hiểu là trước hết Chủ nhật 13/12. |

**Quy tắc giờ nhắc:** mặc định 19:00 vào ngày nhắc; nếu ghi chú có giờ cụ thể và nhắc đúng ngày hạn thì nhắc trước 15 phút. Option A luôn dùng 19:00 vì người dùng không nhập giờ.

**Trạng thái ban đầu của C:** tự đặt nhắc cho 4 việc (lab 5, báo cáo, chuyển tiền, đọc sách); 1 việc ở "Cần bạn xem" (check code); 1 việc "Không có hạn" (mua quà); 1 ghi chú bị bỏ qua (ý tưởng).

### 4.3 Definition of Test-Ready

| Tiêu chí | Cách prototype đáp ứng | Đã kiểm |
|---|---|---|
| Self-guided | Màn Bắt đầu nêu tình huống và nhiệm vụ; mỗi màn có một nút chính ở thanh dưới | ⬜ cần người ngoài nhóm bấm thử |
| Cùng xuất phát điểm | Cả 3 bắt đầu từ cùng màn "Hôm nay" với 7 ghi chú | ✅ |
| Realistic Fixture | Ghi chú tiếng Việt, dựa trên dạng ghi P1, P2 kể; không có Lorem Ipsum | ✅ |
| Visible Recovery Point | Sửa / Bỏ / Hoàn tác / Đổi ngày / Sửa lại hiện ngay trên thẻ | ✅ |
| Reset Path | Nút "↺ Làm lại từ đầu" luôn hiện ở trên; nút reset ở màn kết thúc | ✅ |

Các luồng đã được kiểm thử tự động (11 tình huống trên cả 3 option + luồng đầy đủ A → B → C), không còn lỗi.

### 4.4 Build Order (điều chỉnh cho nhóm 2 người)

| Mốc | Đề gốc | Sunshine (2 người) |
|---|---|---|
| 0–10' | Cả nhóm chốt Common Context, fixture, task | Cả nhóm |
| 10–55' | Mỗi người dựng 1 option | Mỗi người 1 option; option thứ ba chia đôi — *nhóm ghi rõ ai làm gì trong README mục 4* |
| 55–65' | Thêm Edit / Undo / Evidence | Mỗi người hoàn thiện phần mình |
| 65–75' | Bấm thử chéo | Mỗi người bấm thử 2 option mình không dựng |
| 75–80' | Chốt thứ tự luân phiên, link công khai, reset | Cả nhóm; bấm Share cho 4 link |

### 4.5 Prototype Annotation (panel Shift+F, tester không nhìn thấy)

**THÔNG TIN KIỂM THỬ: OPTION A**
- **We expect the tester to:** tự bật 5–6 ghi chú là việc, chọn hạn, chọn nhắc sớm cho lab 5 và báo cáo nhóm, rồi bấm "Đặt nhắc".
- **Watch for:** có bỏ qua ghi chú "Ý tưởng" không; với việc nhiều ngày có chọn nhắc trước hay để "Đúng ngày hạn"; mất bao lâu, có than mệt không; xử lý việc "trước buổi họp" thế nào.
- **Do not explain:** chip ngày, mục "Nhắc bắt đầu", ý nghĩa của "Không hạn".

**THÔNG TIN KIỂM THỬ: OPTION B**
- **We expect the tester to:** đọc đoạn trích nguồn, sửa hạn lab 5 nếu muốn, xử lý việc "check code" chưa có hạn, rồi bấm Lưu.
- **Watch for:** có đọc badge độ chắc và dòng "Vì sao" không, hay bấm Giữ hết; có để sót việc chưa duyệt không; có mở lại ghi chú bị AI bỏ qua không.
- **Do not explain:** badge độ chắc, mục "AI đã bỏ qua", việc chưa duyệt sẽ không được nhắc.

**THÔNG TIN KIỂM THỬ: OPTION C**
- **We expect the tester to:** mở thông báo, xử lý mục "Cần bạn xem", kiểm tra hoặc hoàn tác ít nhất một nhắc.
- **Watch for:** có hiểu nhắc đã được đặt sẵn không; có mở "Vì sao?" không; phản ứng với nhãn "Chỉ nhắc" ở việc chuyển tiền; có dùng Đổi ngày / Hoàn tác / Hoàn tác tất cả không.
- **Do not explain:** nút Hoàn tác, nhãn "Chỉ nhắc – bạn tự chuyển tiền", trạng thái "Đã đặt nhắc".

**🚪 Gate 4 — tự kiểm:** ✅ cùng giao diện, không option nào trau chuốt hơn · ✅ có reset · ⬜ **chưa có người ngoài nhóm tự bấm hết A/B/C** — làm trước buổi test.

---

## 5. Chặng 5 — Kịch bản thử nghiệm

### 5.1 Mở đầu, bối cảnh và nhiệm vụ

**Opening Script:** dùng nguyên văn câu mở đầu chuẩn của đề (thử 3 phương án, không kiểm tra năng lực, nói to suy nghĩ, người điều phối chỉ quan sát).

**Relevant Context Question (tối đa 2 phút):**
> "Gần đây bạn có từng gặp khó khăn khi bắt đầu làm một việc đã ghi lại, vì đến lúc nhớ ra thì đã sát hạn, không?"

Nếu tester chưa từng gặp: vẫn cho thử để tìm chỗ luồng bị gãy, nhưng không dùng phản hồi của họ để kết luận về giá trị sản phẩm.

**Outcome Task (đọc nguyên văn, giống nhau cho cả 3 option):**
> "Trong tình huống này, bạn hãy thử sử dụng từng phương án thiết kế để chắc chắn ngày mai và cả tuần bạn không bỏ lỡ việc nào trong ghi chú hôm nay, và biết việc nào cần bắt đầu từ ngày mai."

### 5.2 Thứ tự luân phiên

| Phiên | Người dẫn | Tester | Thứ tự |
|---|---|---|---|
| 1 | Nguyễn Ánh Dương | P1 | A → B → C |
| 2 | Vương Thu Thảo | P2 (2A202603772) | B → C → A |
| 3 (nếu có) | — | — | C → A → B |

Đổi thứ tự trong panel Shift+F ở màn Bắt đầu của bản gộp.

### 5.3 Observation Focus — 7 hành vi, cụ thể cho bài này

| Hành vi | Cần ghi gì | Tín hiệu đáng chú ý trong prototype này |
|---|---|---|
| **First Action** | Nhìn / bấm gì đầu tiên ở màn 2 | A: bấm công tắc hay đọc hết trước? B: bấm Giữ ngay hay đọc trích dẫn? C: có chạm vào thông báo không? |
| **Hesitation** | Chỗ dừng >3 giây, nhãn khó hiểu | "Nhắc bắt đầu", "Độ chắc", "Cần bạn xem", "Chỉ nhắc" |
| **Evidence Read / Ignored** | Có đọc nguồn, badge, "Vì sao" không | B: đọc dòng "Vì sao" của lab 5? C: có bấm "Vì sao?" lần nào không? |
| **Misunderstanding** | Tưởng X nhưng hệ thống làm Y | B: tưởng Lưu là nhắc cả việc chưa duyệt. C: không biết nhắc đã đặt sẵn. A: tưởng app tự nhắc việc chưa bật |
| **Help Needed** | Số lần hỏi người điều phối | Mỗi lần hỏi là một lỗi tự vận hành — ghi nguyên câu hỏi |
| **Correction / Recovery** | Khi thấy kết quả chưa ưng, dùng nút nào | Có tìm ra Sửa / Đổi ngày / Hoàn tác / Sửa lại không, hay bế tắc |
| **Selected Option & Trade-offs** | Chọn gì, chịu hy sinh gì | Ví dụ: chịu duyệt từng việc (B) để yên tâm, hay chịu rủi ro AI sai (C) để đỡ công |

### 5.4 Câu hỏi so sánh (phút 14–18)

1. "Đặt mình vào tình huống thực tế này, bạn sẽ chọn Option A, B hay C? Vì sao?"
2. "Ở phương án bạn chọn, bạn muốn tự tay làm khâu nào nhất, và sẵn lòng giao cho AI khâu nào?"
3. "Điểm nào ở phương án bạn chọn khiến bạn vẫn lấn cấn hoặc chưa thoải mái?"

### 5.5 Quy tắc điều phối và câu cứu hộ

- Chỉ tester chạm chuột/màn hình · cùng một nhiệm vụ cho cả 3 option · không giải thích icon · không lấp khoảng lặng · không hỏi "Bạn có thích không?" · khi bị hỏi "Cái này làm gì?" thì hỏi lại "Theo bạn nó nên làm gì là hợp lý nhất?"
- Khi tester bế tắc:
  1. "Bạn cứ thoải mái nói to những suy nghĩ đang có trong đầu nhé."
  2. "Bạn dự định làm gì tiếp theo trên màn hình này?"
  3. "Theo bạn, hệ thống nên phản hồi thế nào thì bạn thấy yên tâm nhất?"
