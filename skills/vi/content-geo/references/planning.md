# Lập content brief

Chế độ này tạo kế hoạch và dàn ý, không viết toàn bộ bài trừ khi người dùng mở rộng yêu cầu.

## Quy trình

1. Xác định câu hỏi chính, intent, người đọc và quyết định họ cần đưa ra.
2. Chọn một dạng nội dung chính từ `content-types.md`.
3. Lập bản đồ câu hỏi gồm câu hỏi chính, câu hỏi con và phản đối thường gặp.
4. Lập bản đồ thực thể gồm thực thể chính, thực thể hỗ trợ, quan hệ và nguồn xác nhận cần thiết.
5. Xác định phạm vi ngữ nghĩa cần phủ; không lập danh sách biến thể từ khóa để chèn máy móc.
6. Lập kế hoạch bằng chứng cho từng claim quan trọng.
7. Xác định cơ hội information gain có thật.
8. Lập outline theo hành trình ra quyết định của người đọc.
9. Nêu các đầu vào còn thiếu phải nghiên cứu trước khi viết.

Nếu bài thuộc topic cluster đã có, ghi thêm page owner, parent, `owns`, `excludes`, depth boundary và URL state từ kiến trúc đã duyệt. Nếu chưa có page ownership hoặc nhiều trang cùng trả lời một intent, dừng quyết định cấu trúc bài tại mức đề xuất và chuyển việc kiến trúc sang `topic-cluster-architecture`.

## Mẫu đầu ra

### Câu hỏi chính

### Intent và người đọc

### Quyết định người đọc cần đưa ra

### Dạng nội dung chính

### Thực thể chính và thực thể hỗ trợ

### Bản đồ câu hỏi và phản đối

### Kế hoạch bằng chứng

| Phần dự kiến | Claim cần chứng minh | Bằng chứng cần có | Nguồn ưu tiên | Bậc nguồn tối thiểu | Yêu cầu thời điểm |
| --- | --- | --- | --- | --- | --- |

Bậc nguồn T1–T4 theo `core-article.md`.

### Cơ hội information gain

| Thành phần | Câu hỏi | Trả lời |
| --- | --- | --- |
| Đã có | Các kết quả đứng đầu đã nói gì? | |
| Còn thiếu | Điều gì vắng hoặc yếu ở các kết quả đó? | |
| Góc nhìn riêng | Góc nào chỉ website / tác giả này nói được? | |
| Đóng góp mới | Bài thêm được gì mới (dữ liệu, phép tính, bảng so sánh, quy trình, chi tiết địa phương, thử nghiệm)? | |
| Bằng chứng | Điều gì chứng minh phần đóng góp đó (nguồn T1/T2, dữ liệu riêng, quan sát)? | |

Không biến việc diễn đạt lại nguồn thứ cấp thành information gain.

Nếu ô **Đóng góp mới** không có bằng chứng thật, gắn cờ `LOW INFO GAIN` và đề xuất cách bổ sung rẻ nhất. Khi người dùng ít dữ liệu riêng, ưu tiên những thứ làm được từ tài liệu sẵn có, không cần case khách:

- bảng so sánh tự lập từ tài liệu chính thức, cùng tiêu chí và cùng thời điểm;
- phép tính minh bạch từ số liệu đã có nguồn (tổng chi phí, lịch thanh toán, quy đổi đơn vị), ghi rõ giả định;
- checklist hoặc quy trình mà đơn vị thực sự dùng khi làm việc;
- quan sát hoặc ảnh tự chụp có ngày;
- danh sách câu hỏi khách hay hỏi (không cần nêu tên khách).

### Vai trò từng mục

Gắn cho mỗi H2 một vai trò: **Bắt buộc** (thiếu thì không thỏa intent), **Hỗ trợ** (bối cảnh, độ sâu), **Khác biệt** (nơi đưa phần information gain) hoặc **Chuyển đổi** (nơi đặt CTA / sản phẩm, tối đa 2). Cắt mục Hỗ trợ không đem lại gì người đọc cần. Bài dài hoặc chủ đề rủi ro cao cần ít nhất một mục Khác biệt.

### Outline đề xuất

Bao gồm H1, Direct Answer, H2/H3 kèm vai trò, vị trí dữ liệu/bảng/case khi có căn cứ, kết luận và FAQ nếu còn câu hỏi phụ. AI Summary Box và Key Takeaways không nằm trong outline chính; chỉ ghi ở mục khối bổ trợ nếu người dùng yêu cầu.

### Dữ liệu còn thiếu

Liệt kê thông tin còn thiếu và lý do nó ảnh hưởng đến kết luận.
