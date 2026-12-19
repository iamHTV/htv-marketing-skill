---
name: content-geo
description: Lập kế hoạch, viết, biên tập, kiểm tra và đóng gói bài Content GEO/AEO dựa trên nguồn cho nhiều ngành và website. Dùng khi cần content brief, bài hoàn chỉnh, audit, metadata xuất bản, hoặc tạo riêng AI Summary Box và Key Takeaways. Không dùng cho caption mạng xã hội hoặc nội dung không cần cấu trúc tìm kiếm.
---

# Content GEO

Tạo nội dung hữu ích cho người đọc trước, đồng thời giúp công cụ tìm kiếm và hệ thống AI nhận diện câu trả lời, thực thể, bằng chứng và phạm vi áp dụng.

## Ranh giới cấu trúc

Phân biệt hai lớp đầu ra:

1. **Bài content chính:** H1, Direct Answer, phần thân theo câu hỏi, kết luận và FAQ khi cần.
2. **Khối bổ trợ:** AI Summary Box và Key Takeaways. Đây là phần trình bày thêm, không phải các chương hoặc phần bắt buộc của bài.

Không đánh số AI Summary Box hoặc Key Takeaways trong dàn ý bài. Không dùng chúng để thay thế phần giải thích, bằng chứng hoặc lập luận trong nội dung chính.

Skill này sở hữu chất lượng của **một trang/bài**. Khi yêu cầu là xác định toàn bộ cụm chủ đề, page ownership, trang cần tạo/gộp hoặc ranh giới chống cannibalization, dùng `topic-cluster-architecture` trước. Khi yêu cầu là lập sơ đồ, placement, anchor hoặc triển khai liên kết trên nhiều trang, dùng `semantic-internal-linking` sau khi ownership và URL state đã rõ.

## Chọn chế độ

- **Lập content brief hoặc outline:** đọc [references/planning.md](references/planning.md) và [references/content-types.md](references/content-types.md).
- **Viết hoặc biên tập bài:** đọc [references/core-article.md](references/core-article.md), rồi rà câu chữ theo [references/van-phong.md](references/van-phong.md).
- **Chỉ tạo AI Summary Box hoặc Key Takeaways:** đọc [references/optional-blocks.md](references/optional-blocks.md). Phải có bài hoặc nguồn làm căn cứ.
- **Chọn dạng nội dung:** đọc [references/content-types.md](references/content-types.md).
- **Audit bài đã có:** đọc [references/geo-review.md](references/geo-review.md).
- **Chủ đề bất động sản:** chỉ khi yêu cầu thực sự liên quan bất động sản hoặc người dùng yêu cầu áp dụng bộ quy tắc BĐS, đọc thêm [references/real-estate.md](references/real-estate.md). Không đọc hoặc áp dụng reference này cho ngành khác.

Lõi của skill trung lập ngành. Không đưa thuật ngữ, module, tiêu chí hoặc giả định của bất động sản vào brief, bài viết hay audit cho ngành khác. Chỉ đọc các reference cần cho yêu cầu hiện tại. Với yêu cầu trọn quy trình, đọc `planning.md`, `content-types.md`, `core-article.md`, `van-phong.md`, reference theo ngành nếu yêu cầu khớp, rồi `geo-review.md`. `van-phong.md` trung lập ngành; từ sáo riêng của ngành nằm trong reference ngành. Chỉ đọc `optional-blocks.md` nếu người dùng yêu cầu khối bổ trợ.

## Dữ liệu đầu vào

Xác định các thông tin có ảnh hưởng thực sự đến bài:

- câu hỏi chính hoặc chủ đề;
- người đọc và hoàn cảnh sử dụng;
- thực thể cần gọi đúng tên: thương hiệu, dự án, sản phẩm, model, người hoặc địa điểm;
- mục đích tìm kiếm và giai đoạn quyết định;
- nguồn, dữ liệu riêng, trải nghiệm hoặc bằng chứng được phép sử dụng;
- giới hạn độ dài, giọng văn và hành động mong muốn.

Không bịa dữ liệu, trải nghiệm, chuyên gia, đánh giá, giá, địa chỉ hoặc kết quả thử nghiệm. **Nguồn mặc định là file thông tin người dùng cung cấp** (hồ sơ dự án / sản phẩm; vị trí ghi trong `AGENTS.md` của nơi đang làm). Đọc file trước, có trong file là đủ căn cứ, không đòi thêm nguồn. File không có, mâu thuẫn hoặc có vẻ đã cũ thì **hỏi người dùng**, gom câu hỏi lại hỏi một lần trước khi viết; không tự chặn bài, không tự điền.

## Nguyên tắc chung

- Trả lời đúng câu hỏi trước khi dẫn dắt hoặc quảng bá.
- Mỗi claim quan trọng phải truy được về nguồn, dữ liệu hoặc trải nghiệm đã cung cấp.
- Gọi tên thực thể ở đầu đoạn mới; hạn chế mở đoạn bằng đại từ thiếu ngữ cảnh.
- Mỗi đoạn xử lý một ý. Đặt kết luận ở câu đầu, sau đó mới giải thích, đưa số liệu hoặc ví dụ.
- Dùng H2 dạng câu hỏi khi chúng phản ánh câu hỏi thật của người đọc; không ép mọi heading điều hướng thành câu hỏi.
- Nêu điều kiện, ngoại lệ, thời điểm và phạm vi khi câu trả lời không tuyệt đối.
- Không nhồi từ khóa, lặp câu trả lời hoặc kéo dài bài chỉ để tăng số chữ.
- Không hứa hẹn thứ hạng, citation hoặc khả năng xuất hiện trong AI Overview.
- Schema chỉ được đề xuất khi khớp nội dung hiển thị. Không xem schema là điều kiện bảo đảm được AI trích dẫn.

## Bàn giao

Mọi bản nháp hoặc bài hoàn chỉnh mở đầu bằng dòng `TRẠNG THÁI: READY | NEEDS INPUT` theo `core-article.md`. Bài sắp đăng hoặc thuộc chủ đề rủi ro cao được kiểm tra độc lập theo `geo-review.md` trước khi giao.

Theo yêu cầu, trả về một hoặc nhiều mục sau:

- dàn ý và dạng bài được chọn;
- content brief và kế hoạch bằng chứng;
- bài content chính;
- danh sách claim cần nguồn hoặc thông tin còn thiếu;
- các khối bổ trợ đặt riêng sau bài chính;
- kết quả audit theo mức ưu tiên sửa.
- gói xuất bản gồm SEO title, meta, slug, liên kết, hình ảnh và nhịp cập nhật khi được yêu cầu.

Đề xuất internal link trong gói xuất bản chỉ là đề xuất ở cấp bài. Không tự quyết page ownership hoặc coi URL dự kiến là liên kết có thể chèn. Với audit/triển khai toàn cụm, bàn giao cho `semantic-internal-linking`.

Nếu người dùng yêu cầu cả bài và khối bổ trợ, hoàn thiện bài chính trước rồi mới rút AI Summary Box và Key Takeaways từ phiên bản cuối.
