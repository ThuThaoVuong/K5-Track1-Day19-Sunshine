# AI SUPPORT LOG

## Mục đích

Ghi lại toàn bộ quá trình nhóm sử dụng AI trong Lab 19, bao gồm công cụ, người sử dụng, mục đích, kết quả và cách nhóm kiểm chứng.

## Nhật ký sử dụng AI

| Công cụ | Ai dùng | AI hỗ trợ hiệu quả ở khâu nào | Sai sót của AI nhóm đã tự sửa |
|---|---|---|---|
| Claude | Nguyễn Ánh Dương | Gợi ý 3 cơ chế Người – AI từ Parking Lot; soạn nháp design sheet Chặng 1–3, 5 | Khi rà chéo design sheet với prototype, phát hiện bản nháp AI viết có chỗ không đúng thực tế: bảng Cost of Failure (§3.2) nói ở C người dùng sẽ thấy dòng "Cũng có thể bạn muốn nộp tối Thứ Năm", nhưng prototype chỉ hiện dòng này khi bấm "Vì sao?"; §4.1 và README nói có file `option-*.html` trong thư mục `prototype/` nhưng repo không có thư mục này. *Đã phát hiện, chưa sửa.* |
| Claude | Nguyễn Ánh Dương | Sinh 7 ghi chú mẫu và canned AI output ("Vì sao", độ chắc) | Canned output ở design sheet §4.2 ghi việc "check code" là "Không đoán được", nhưng prototype B lại hiện "Không hạn" — hai nghĩa khác nhau, tester có thể tưởng việc không gấp. *Đã phát hiện khi rà chéo, chưa sửa trong prototype.* |
| Claude | Nguyễn Ánh Dương | Viết HTML/CSS/JS cho prototype A, C và chạy kiểm thử tự động các luồng | Bản đầu có lỗi: Option A hiện giờ do AI đoán dù A "không có AI"; C chỉ Hoàn tác được, chưa Đổi ngày. Đã phát hiện khi rà luồng và sửa. Sau đó vẫn còn: panel Shift+F của C thiếu "Đổi ngày" so với design sheet §4.5; design sheet §4.3 ghi "không còn lỗi" dù còn các chỗ lệch này. *Chưa sửa.* |
| Claude | Nguyễn Ánh Dương | Soạn kịch bản dẫn nhập, câu hỏi bối cảnh, nhiệm vụ và khung quan sát cho Feedback Note Phiên 1; viết phụ lục "Đánh giá chuyên gia" (§5 của Feedback Note) | AI không điền thay hành vi và câu trả lời của tester khi được yêu cầu, nên các ô thiếu dữ liệu được ghi "Không ghi nhận được trong phiên". Phụ lục đánh giá chuyên gia được tách riêng và ghi rõ không phải dữ liệu tester. |
| Claude | Nguyễn Ánh Dương | Rà soát độ đồng nhất giữa README, design sheet, prototype và các Feedback Note; soạn nháp group-feedback-synthesis và README mục 5 | Bản nháp synthesis ghi Next Change là "nhóm thống nhất" trong khi đó mới là đề xuất của AI — cần Thảo xác nhận. AI cũng chỉ ra README §5 có câu "Không kết luận kiểu 2/2 người chọn…", nên mục 5.3 ghi việc cả 2 tester chọn C kèm lý do hành vi, không biến thành kết luận. |
| ChatGPT | Vương Thu Thảo | Dựng khung repo | Dựng chưa đúng các yêu cầu đề bài, nhóm phải tự sửa theo đúng khung mẫu đề bài cho|
| Claude | Vương Thu Thảo | Viết HTML/CSS/JS cho prototype B, C và chạy kiểm thử tự động các luồng | Option B bị lỗi khi thêm ghi chú bị bỏ qua |
| ChatGPT| Vương Thu Thảo| Tổng hợp feedback từ các tester, hệ thống hóa những vấn đề được ghi nhận trong quá trình kiểm thử; hỗ trợ soạn kịch bản dẫn dắt buổi kiểm thử prototype| AI đôi khi tổng hợp feedback còn chung chung, chưa phân biệt rõ nhận xét chủ quan và hành vi thực tế của tester. Nhóm phải đối chiếu lại ghi chép, bản ghi phỏng vấn và thao tác quan sát được để đảm bảo tính khách quan|


## Nguyên tắc sử dụng AI

1. AI chỉ đóng vai trò hỗ trợ phân tích, đề xuất và tạo bản nháp.
2. Nhóm tự quyết định giả thuyết, thiết kế và Next Change.
3. Không xem nội dung AI tạo ra là bằng chứng người dùng.
4. Mọi kết luận về người dùng phải dựa trên quan sát hoặc phỏng vấn thực tế.
5. Nhóm cần ghi rõ phần nào được AI hỗ trợ và phần nào do thành viên tự đánh giá.

## Tổng kết

- **Công cụ AI được sử dụng:** Claude
- **Công việc AI hỗ trợ hiệu quả nhất:** Tạo các bản prototype nhanh chóng dựa trên yêu cầu và mô tả của nhóm, giúp hình dung và so sánh ba phương án thiết kế.
- **Hạn chế của AI:** Prototype do AI tạo ra đôi khi chưa bám sát hoàn toàn yêu cầu, còn thiếu hoặc sai một số chi tiết về nội dung, luồng tương tác và hành vi của người dùng. Giao diện cũng có thể chưa nhất quán giữa các màn hình.
- **Cách nhóm kiểm soát chất lượng:** Nhóm kiểm tra lại từng prototype theo yêu cầu và kịch bản thử nghiệm, đối chiếu các luồng tương tác với Three-Option Design Sheet, chạy thử các thao tác thực tế và chỉnh sửa những điểm chưa phù hợp trước khi đưa cho người dùng trải nghiệm.