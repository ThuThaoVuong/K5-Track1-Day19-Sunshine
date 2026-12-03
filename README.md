# K5-Track1-Day19-Sunshine

Lab ngày 19: ba micro-prototype A/B/C và kiểm thử với người dùng. Chi tiết thiết kế: [three-option-design-sheet.md](three-option-design-sheet.md).

---

## 1. Case của nhóm

**Case 5 — Ghi chú: Gom việc từ ghi chú** (giữ nguyên từ ngày 17, repo [K5-Track1-Day17-Sunshine](https://github.com/ThuThaoVuong/K5-Track1-Day17-Sunshine)).

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để tìm câu có dạng việc cần làm, đoán hạn chót nếu có nhắc ngày giờ, gom thành danh sách xếp theo hạn và đặt nhắc cho từng mục.

Danh sách thành viên: [TEAM.md](TEAM.md).

---

## 2. Hypothesis Problem

> **Khi** đang bận học hoặc làm mà nhận được hay chợt nghĩ ra một việc phải làm sau *(Situation)*, **người đi học, đi làm ghi vội việc trên điện thoại** *(User)* **gặp khó khi** bắt đầu làm việc đó đúng lúc *(Job)*, **bởi vì** họ hiếm khi xem lại ghi chú, ngày giờ thường ghi mơ hồ hoặc không ghi, và công cụ (nếu có) chỉ nhắc vào đúng ngày hạn chót *(Barrier)*, **dẫn đến** việc nhiều ngày bị phát hiện sát hạn, làm trễ hoặc bỏ sót *(Consequence)*.

**Bằng chứng từ Insight Summary ngày 17:**
- P1: "nó sẽ chỉ hiển thị đúng cái đầu việc đấy vào đúng cái ngày hạn chót thôi… vắt chân lên cổ mà chạy thì không kịp nữa rồi." *(Insight 3 — điểm tựa)*
- P2: "Mình thường ghi lại để lát làm, nhưng sau đó bị cuốn vào việc khác rồi quên mất." *(Insight 1)*
- P2 hay ghi "tối nay", "mai", "thứ 6", "trước buổi họp", ít khi ghi đủ ngày giờ.

**Ẩn số buổi thử cần trả lời:** khi AI phải đoán hạn từ chữ ghi mơ hồ, người dùng chấp nhận mức tự trị nào: tự làm hết, duyệt từng việc, hay để AI tự đặt nhắc rồi giám sát? Họ có kiểm tra phần AI đoán không?

**Chưa chứng minh:** đây vẫn là giả thuyết từ 2 cuộc phỏng vấn. Mức hậu quả thật chưa có lần cụ thể; việc bị sót ngay từ bước ghi (P1) nằm ngoài phạm vi cả 3 phương án.

---

## 3. Three Solution Options

Cả 3 phương án dùng chung người dùng, bối cảnh (21:30 tối Thứ Hai 7/12), **7 ghi chú mẫu**, nhiệm vụ và màn kết quả. Chỉ phần tương tác then chốt khác nhau. Ba phương án lấy từ Solution Parking Lot ngày 17 và trải đều trên trục tự trị Người – AI.

| Option | Cơ chế | Người dùng làm gì | AI làm gì | Prototype |
|---|---|---|---|---|
| **A — Tự xem lại cuối ngày** *(tự trị thấp, không AI)* | Checklist xem lại 7 ghi chú, chọn bằng công tắc và chip 1 chạm | Tự chọn việc, chọn hạn, chọn nhắc trước 0–3 ngày | Không gì | [Mở Option A](https://claude.ai/artifact/A1dniHPGhbsLjrscoLDeNi) |
| **B — AI soạn nháp, bạn duyệt** *(tự trị trung bình)* | AI trích việc và đoán hạn thành bản nháp; chưa có nhắc nào cho tới khi người dùng bấm Lưu | Giữ / Sửa / Bỏ từng việc, thêm lại ghi chú AI bỏ qua | Trích việc, đoán hạn, ghi độ chắc, trích ghi chú gốc | [Mở Option B](https://claude.ai/artifact/JMWKXFANT1YX37FXqqXxvq) |
| **C — AI tự đặt nhắc, bạn giám sát** *(tự trị cao)* | 21:30 AI tự chạy, tự đặt nhắc cho việc khá chắc, gửi một thông báo; việc mơ hồ vào "Cần bạn xem" | Xử lý việc mơ hồ, Đổi ngày / Hoàn tác khi AI sai | Như B và tự đặt nhắc | [Mở Option C](https://claude.ai/artifact/5WheftuE3tKAkHqxi1Jw1a) |

- **Ở cả B và C, AI không bao giờ tự chuyển tiền** (Don't Act): việc "chuyển tiền cọc" chỉ được nhắc.
- **Bản gộp dùng khi test** (đi liền A → B → C, đổi được thứ tự luân phiên): https://claude.ai/artifact/RaPNn47PnRSMauQfeaP8wv
- **Cách chạy:** mở link hoặc mở file trong [`prototype/`](prototype/) bằng trình duyệt. Kết quả AI là dựng sẵn, không gọi API. Bấm **Shift+F** để mở ghi chú cho người điều phối; **↺ Làm lại từ đầu** để reset cho tester tiếp theo.

**Distance Check:**
- A khác B: A không có suy luận nào; B để AI trích và đoán, người dùng chỉ duyệt.
- B khác C: B hỏi trước rồi mới đặt nhắc (Ask); C đặt trước rồi cho sửa hoặc hoàn tác (Act + Undo).
- A khác C: hai đầu trục tự trị — người dùng quyết mọi việc so với AI quyết phần lớn, người dùng giám sát.

Human–AI Decision Table đầy đủ: [design sheet §3](three-option-design-sheet.md#3-chặng-3--humanai-design-pass).

---

## 4. Đóng góp của từng thành viên

> Mỗi người **tự viết** đoạn của mình (quy tắc lab: không dùng AI viết thay phần đóng góp cá nhân). Đề tính cho nhóm 3 người; Sunshine có 2 người nên mỗi người phụ trách thêm một phần của option thứ ba — ghi rõ ở đây.

**Bảng phân công** (Option C chia đôi theo hai nửa của cơ chế: *AI tự đặt nhắc* và *người dùng giám sát*):

| Hạng mục | Nguyễn Ánh Dương | Vương Thu Thảo |
|---|---|---|
| Option chính | **A — Tự xem lại cuối ngày** | **B — AI soạn nháp, bạn duyệt** |
| Nửa Option C | Phần **AI tự làm**: 21:30 tự chạy, tự đặt nhắc cho việc khá chắc, thông báo tóm tắt, nút **Hoàn tác** / **Đổi ngày** | Phần **người giám sát**: hàng đợi "Cần bạn xem" cho việc mơ hồ, hiển thị độ chắc + trích ghi chú gốc, luồng xử lý từng việc |
| Human–AI Decision Table | Trụ cột 1 — Expectation · Trụ cột 4 — Control & Recovery (cho cả A/B/C) | Trụ cột 2 — Role & Agency · Trụ cột 3 — Evidence & Uncertainty (cho cả A/B/C) |
| Chung cho cả nhóm | 7 ghi chú mẫu (fixture), panel Shift+F, nút reset, bản gộp A → B → C | Canned AI output (câu "Vì sao", độ chắc), kịch bản test §5, câu hỏi so sánh |
| Kiểm thử | Dẫn Phiên 1 với P1 (A → B → C), viết Feedback Note của mình | Dẫn Phiên 2 với P2 (B → C → A), viết Feedback Note của mình |
| Bấm thử chéo | Option B + nửa C của Thảo | Option A + nửa C của Dương |
| Tổng hợp | README mục 3, đối chiếu Quality Gates | README mục 5.2–5.3 (pattern, Next Change, Still Unproven) |

### Nguyễn Ánh Dương — 2A202604087
- **Option phụ trách:** Option A; nửa "AI tự đặt nhắc + Hoàn tác / Đổi ngày" của Option C
- **Đóng góp vào Human–AI Decision Table:** Trụ cột 1 (Expectation) và Trụ cột 4 (Control & Recovery) — thêm dòng "AI chỉ nhắc, không tự chuyển tiền" cho Option C; thêm nút **Khôi phục tất cả** đi kèm Hoàn tác tất cả
- **Phần việc khác:** fixture 7 ghi chú, panel Shift+F, reset, bản gộp; dẫn Phiên 1 với P1 — …
- **Hỗ trợ đồng đội:** bấm thử chéo Option B và nửa C của Thảo 

### Vương Thu Thảo — 2A202603966
- **Option phụ trách:** Option B; nửa "Cần bạn xem + độ chắc / ghi chú gốc" của Option C
- **Đóng góp vào Human–AI Decision Table:** Trụ cột 2 (Role & Agency) và Trụ cột 3 (Evidence & Uncertainty) — việc có độ chắc Thấp thì Option C phải hỏi (đưa vào "Cần bạn xem"), không tự đặt nhắc
- **Phần việc khác:** canned AI output, kịch bản test; dẫn Phiên 2 với P2 — …
- **Hỗ trợ đồng đội:** bấm thử chéo Option A và nửa C của Dương 

---

## 5. Dữ liệu kiểm thử & Bài học

> Chỉ điền bằng **quan sát thật**. Nguyên văn lời tester để trong ngoặc kép; suy đoán của nhóm để ở dòng Interpreted. Feedback Note đầy đủ nằm trong [`feedback/`](feedback/).

### 5.1 Phiên do từng người dẫn

**Phiên 1 — Dương dẫn · Tester: P1 · Thứ tự: A → B → C** · 
- **Câu xác thực bối cảnh, tester trả lời:** …
- **Observed:** …
- **Interpreted:** …
- **Option chọn và đánh đổi:** …
- **Counter-evidence:** …

**Phiên 2 — Thảo dẫn · Tester: P2 (2A202603772) · Thứ tự: B → C → A**
- **Câu xác thực bối cảnh, tester trả lời:** Tester đã xem và đọc qua cả ba phương án trước khi đưa ra lựa chọn. Tester mong muốn AI có thể tự động gom công việc và thiết lập nhắc nhở để tiết kiệm thời gian, đồng thời vẫn cung cấp nguồn ghi chú để kiểm tra đề xuất.
- **Observed:** Tester mở mục "Vì sao?" ở các phương án B và C để xem AI dựa vào ghi chú nào khi đề xuất công việc. Tester nhận thấy phương án B vẫn cần người dùng xem xét và xác nhận trước khi lưu, trong khi phương án C tự động thiết lập nhắc nhở. Tester góp ý khung giờ nhắc việc không nên cố định mà cần cho phép tự chọn thời gian cụ thể.
- **Interpreted:** Tester ưu tiên sự tiện lợi và giảm thao tác thủ công. Tuy nhiên, việc AI tự động xử lý không đồng nghĩa với việc người dùng muốn AI hoạt động thiếu minh bạch. Tester vẫn cần biết nguồn dữ liệu và lý do AI đưa ra đề xuất để có thể kiểm tra, điều chỉnh khi cần.
- **Option chọn và đánh đổi:** Tester chọn **Option C** vì AI có thể tự động gom công việc và thiết lập nhắc nhở, giúp tiết kiệm thời gian hơn so với việc phải tự thực hiện từng bước ở Option A hoặc xác nhận từng đề xuất ở Option B. Đổi lại, tester mong muốn có thêm nguồn ghi chú, giải thích và quyền tùy chỉnh thời gian nhắc việc để kiểm soát kết quả.
- **Counter-evidence:** Dù nhóm có thể giả định người dùng sẽ ưu tiên Option B để giữ quyền xác nhận trước khi lưu, tester lại chọn Option C vì sự tiện lợi và tự động hóa. Tuy nhiên, tester vẫn yêu cầu hiển thị nguồn ghi chú và cho phép tùy chỉnh giờ nhắc. Đây là bằng chứng cho thấy nhu cầu tự động hóa và nhu cầu kiểm soát vẫn có thể tồn tại đồng thời. Kết quả mới ghi nhận từ một tester nên chưa thể đại diện cho đa số người dùng.


### 5.2 Bảng tổng hợp các phiên

| Nội dung | Phiên 1 (Dương) | Phiên 2 (Thảo) | Pattern / Điểm đối lập |
|---|---|---|---|
| First Action | | Đọc và xem qua cả 3 phương án B, C, A trước khi tương tác. | Tester chủ động tìm hiểu các phương án trước khi lựa chọn. |
| Major Breakdown | | Không hài lòng với khung giờ nhắc việc cố định, muốn tự chọn thời gian cụ thể. | Cá nhân hóa thời gian nhắc việc là điểm cần cải thiện. |
| Evidence đọc hay bỏ qua | | Mở mục "Vì sao?" ở phương án B và C để kiểm tra ghi chú nguồn và lý do AI đề xuất. | Tester quan tâm đến bằng chứng và nguồn dữ liệu AI sử dụng, không chỉ kết quả đề xuất. |
| Control Taken | | Kiểm tra nguồn ghi chú qua mục "Vì sao?", đồng thời mong muốn được chỉnh sửa thời gian nhắc việc. | Người dùng muốn có khả năng kiểm tra và điều chỉnh kết quả AI. |
| Selected Option | Option … | **Option C** | |
| Key Trade-off | | Chấp nhận AI tự động gom việc và đặt nhắc để tiết kiệm thời gian, đổi lại vẫn cần nguồn ghi chú minh bạch và quyền tùy chỉnh. | Ưu tiên tự động hóa nhưng không muốn mất quyền kiểm soát. |

### 5.3 Quyết định

- **Next Change duy nhất cho vòng sau:** …
- **Dữ kiện từ buổi test dẫn tới quyết định này:** …
- **Still Unproven:** …

> Không kết luận kiểu "2/2 người chọn B". Ghi lý do hành vi đằng sau lựa chọn và điều cần thử tiếp.

---

## 6. AI Support Log

Bản đầy đủ: [ai-support-log.md](ai-support-log.md) (Công cụ · Mục đích · Kết quả AI tạo ra · Phần nhóm đã sửa hoặc bác bỏ).

| Công cụ | Ai dùng | AI hỗ trợ hiệu quả ở khâu nào | Sai sót của AI nhóm đã tự sửa |
|---|---|---|---|
| Claude | Nguyễn Ánh Dương | Rà soát repo Day 17: chỉ ra Problem Hypothesis chưa cập nhật sang Pain B, lỗi đặt tên P1/P2/P01, ghi nhầm mã người phỏng vấn | … |
| Claude | Nguyễn Ánh Dương | Gợi ý 3 cơ chế Người – AI từ Parking Lot; soạn nháp design sheet Chặng 1–3, 5 | … *(câu chữ, quyết định Act/Ask nhóm đã đổi)* |
| Claude | Nguyễn Ánh Dương | Sinh 7 ghi chú mẫu và canned AI output ("Vì sao", độ chắc) | … |
| Claude | Nguyễn Ánh Dương | Viết HTML/CSS/JS cho prototype A, C và chạy kiểm thử tự động các luồng | Bản đầu có lỗi: Option A hiện giờ do AI đoán dù A "không có AI"; C chỉ Hoàn tác được, chưa Đổi ngày. Đã phát hiện khi rà luồng và sửa. |
| ChatGPT | Vương Thu Thảo | Dựng khung repo | Dựng chưa đúng các yêu cầu đề bài, nhóm phải tự sửa theo đúng khung mẫu đề bài cho|
| Claude | Vương Thu Thảo | Viết HTML/CSS/JS cho prototype B, C và chạy kiểm thử tự động các luồng | Option B bị lỗi khi thêm ghi chú bị bỏ qua |

---

## Đối chiếu 5 Quality Gates

| Cổng | Bằng chứng trong repo | Trạng thái |
|---|---|---|
| 1 — Evidence Continuity | Mục 2: Problem đủ 5 thành tố, 3 trích dẫn từ ngày 17, ẩn số cho buổi thử, nói rõ vẫn là giả thuyết | ✅ |
| 2 — Meaningful Options | Mục 3: cùng user/task/fixture, 3 mức tự trị khác nhau, Distance Check không nhắc tới giao diện | ✅ |
| 3 — Human Control | Design sheet §3: 4 trụ cột cho cả A/B/C, Don't Act với tiền, mọi option đều có đường sửa/hoàn tác/quay lại | ✅ |
| 4 — Test-ready | 3 option dùng chung giao diện và thành phần; có reset; cần một người ngoài nhóm tự bấm hết A/B/C không cần giải thích | ⬜ Kiểm tra chéo trước buổi test |
| 5 — Learning, Not Praise | Mục 5 và `feedback/`: Feedback Notes độc lập, pattern, 1 Next Change, Still Unproven | ⬜ Sau buổi test · ⚠️ Đề yêu cầu 3 Feedback Notes, nhóm có 2 người — hỏi giảng viên có cần thêm tester thứ ba |
