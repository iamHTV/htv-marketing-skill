# Audit Content GEO/AEO

Đánh giá theo thứ tự từ nền tảng đến hậu kiểm. Báo bằng chứng quan sát được, không suy đoán kết quả xếp hạng hoặc citation.

## 1. Khả năng truy cập

- Bot tìm kiếm và bot AI liên quan có bị chặn không?
- Nội dung chính có trong HTML và đọc được khi JavaScript thất bại không?
- Trang có thể index, canonical và sitemap có hợp lý không?
- Popup, tốc độ hoặc giao diện có che nội dung chính không?

## 2. Cấu trúc nội dung

- H1 có nêu đúng chủ đề không?
- Direct Answer có trả lời câu hỏi chính ngay đầu bài không?
- H2 có phản ánh câu hỏi hoặc quyết định thật không?
- Mỗi đoạn có một ý và mở bằng thực thể/kết luận rõ ràng không?
- Bảng, danh sách và định nghĩa có được dùng đúng chỗ không?

Thực hiện kiểm tra tách đoạn với ít nhất ba đoạn đại diện: đọc từng đoạn mà không nhìn heading hoặc đoạn trước. Đoạn không cần lặp toàn bộ ngữ cảnh, nhưng phải xác định được đang nói về thực thể nào, kết luận gì và điều kiện quan trọng nào áp dụng. Sửa đại từ mơ hồ hoặc tham chiếu kiểu “như trên” khi chúng làm đoạn mất nghĩa.

AI Summary Box và Key Takeaways là tùy chọn. Không đánh lỗi chỉ vì bài không có hai khối này, trừ khi yêu cầu xuất bản quy định phải có.

## 3. Độ sâu ngữ nghĩa

- Bài có giải quyết các câu hỏi con quan trọng không?
- Thực thể, model, người và địa điểm có rõ ràng, nhất quán không?
- Quan hệ giữa các thực thể có được diễn đạt và có nguồn xác nhận khi cần không?
- Thuật ngữ chính xác và cách gọi đồng nghĩa có xuất hiện tự nhiên không?
- Có tránh lặp ý, nhồi từ khóa và đoạn văn chung chung không?
- Liên kết nội bộ có giúp người đọc đi sâu hơn không?

## 4. Bằng chứng và tính khác biệt

- Claim quan trọng có trong file thông tin người dùng cung cấp, hoặc có nguồn, thời điểm và phạm vi không?
- Nguồn ngoài có gắn bậc T1–T4 không? Có dữ kiện nào chỉ dựa vào nguồn T4 không (là lỗi P1)?
- Bài có mục Khác biệt thật, hay brief đã gắn cờ `LOW INFO GAIN`?
- Có dữ liệu riêng, trải nghiệm thật hoặc chuyên gia có danh tính khi được tuyên bố không?
- Nếu bài tuyên bố có dữ liệu gốc, phương pháp, cỡ mẫu và giới hạn có được nêu đủ để đánh giá không?
- Tác giả, chuyên môn và ngày cập nhật có minh bạch không?
- Schema được đề xuất có khớp nội dung hiển thị không?
- Thông tin thương hiệu có nhất quán trên các nguồn chính thức không?

## Văn phong

- Rà theo checklist cuối `van-phong.md` và danh sách từ sáo của reference ngành nếu có.
- Vi phạm lẻ tẻ là P3. Vi phạm dày đặc khiến bài đọc như văn máy, hoặc từ sáo che mất dữ kiện, là P2.

## Gói xuất bản nếu nằm trong phạm vi audit

- SEO title, H1, slug và meta có mô tả đúng cùng một chủ đề không?
- Từ khóa hoặc tên thực thể chính có thể nhận diện mà không bị lặp máy móc không?
- Alt text có mô tả thông tin của ảnh không?
- Internal link và outbound source có được đặt tại nơi chúng hỗ trợ người đọc hoặc claim không?

## 5. Sau xuất bản

- Kiểm tra index và khả năng đọc trang sau khi đăng.
- Theo dõi prompt mục tiêu, mention/citation và đối thủ theo chu kỳ phù hợp.
- Cập nhật khi dữ liệu hoặc kết luận thay đổi; không đổi ngày chỉ để tạo vẻ mới.
- Phân phối thông điệp nhất quán trên các kênh phù hợp.

## Đầu ra audit

Ưu tiên phát hiện theo bốn mức:

1. **P0 Sửa trước tiên:** nội dung bịa đặt, nguồn giả, kết luận sai, claim pháp lý/tài chính/y tế nguy hiểm hoặc trang không thể truy cập/index theo yêu cầu.
2. **P1 Phải sửa:** không thỏa intent, claim quan trọng thiếu nguồn/thời điểm/phạm vi, thực thể mơ hồ hoặc thông tin biến động đã lỗi thời.
3. **P2 Nên sửa:** độ sâu chưa đủ, cấu trúc khó quét, thiếu liên kết hữu ích hoặc chưa làm rõ điều kiện/ngoại lệ.
4. **P3 Hoàn thiện:** cách trình bày, metadata, khối bổ trợ và tối ưu nhỏ không làm thay đổi kết luận.

Với mỗi phát hiện, nêu vị trí, bằng chứng, tác động và cách sửa cụ thể.

Chỉ chấm điểm khi người dùng yêu cầu. Công khai tiêu chí và trọng số; không coi điểm tổng là đạt nếu còn P0 hoặc P1 chưa xử lý. Sau khi sửa, audit lại trên bản mới thay vì tự nâng điểm theo số lỗi đã đánh dấu.

Kết luận audit quy ra trạng thái bản nháp (`core-article.md`): thiếu thông tin → hỏi người dùng (NEEDS INPUT); P0 / P1 do cách viết → sửa rồi rà lại; chỉ còn P2 / P3 → READY. Không có trạng thái chặn bài. Nếu chỉ được giao audit thì báo lỗi, không tự sửa bài.

## Kiểm tra độc lập

Bên đã viết bài không tự chấm bản cuối khi bài sắp đăng hoặc thuộc chủ đề rủi ro cao (tài chính, pháp lý, sức khỏe, BĐS). Giao cho một bên khác:

- Claude Code: subagent mới (vd `general-purpose`), chỉ đưa brief, bài và checklist, không đưa lịch sử viết bài.
- AI khác hoặc không có subagent: mở phiên chat mới hoặc dùng model khác.

Prompt mẫu:

> Bạn là biên tập viên SEO độc lập, không phải người viết bài này. Dựa vào brief và checklist dưới đây (file này + `van-phong.md` + reference ngành nếu có), báo PASS / FAIL cho từng mục, kèm trích nguyên câu hoặc vị trí làm bằng chứng. Sau đó liệt kê 5 chỗ cần sửa quan trọng nhất theo thứ tự ưu tiên. Không chấm điểm. Không viết lại bài trừ khi được yêu cầu.
> [checklist] · [brief] · [bài]

Bên viết sửa theo kết quả, rồi cập nhật lại trạng thái bản nháp.
