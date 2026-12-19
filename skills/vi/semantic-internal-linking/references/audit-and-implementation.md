# Audit và triển khai internal link

## Kiểm tra trước khi chèn

- target là direct `200`, canonical và intended for indexing;
- không dùng staging URL, redirect hop hoặc category path cũ;
- đoạn nguồn đạt semantic test;
- anchor nhận diện đúng target;
- source page chưa có link trùng tới canonical target, trừ ngoại lệ có lý do;
- quan hệ phù hợp page ownership và depth boundary;
- không thêm `nofollow` nội bộ nếu không có lý do riêng.

## Gói triển khai

Tùy quy mô, tạo:

- internal-link plan;
- insertion copy có placement chính xác;
- blocked-links report;
- orphan report;
- cannibalization/ownership warnings;
- changelog hoặc danh sách file/URL đã sửa.

Không tính canonical declaration, mục lục cùng trang, external citation, image-source link hoặc Obsidian wikilink là contextual SEO internal link.

## Kiểm tra sau triển khai

- kiểm tra link resolve đúng URL và không tạo redirect;
- xác nhận anchor/câu vẫn tự nhiên khi đọc trong đoạn;
- kiểm tra cả chiều hub → spoke và spoke → hub;
- xác nhận không còn orphan không giải thích;
- ghi target bị block và hành động cần thiết;
- nếu sửa file, giữ nguyên metadata và nội dung không liên quan.

Các hành động merge/redirect/đổi URL hoặc sửa hàng loạt trang live cần được người dùng duyệt phạm vi trước khi thực hiện. Một bản plan hoàn chỉnh không tự cấp quyền cập nhật production.
