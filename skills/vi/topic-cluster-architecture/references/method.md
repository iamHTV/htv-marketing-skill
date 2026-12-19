# Phương pháp Topic Cluster

## 1. Inventory

Tạo một dòng cho mỗi trang hiện có hoặc được đề xuất:

`Page ID | URL | Title/H1 | Entity | Primary question | Primary intent | Role | Parent | URL state | Evidence state | Performance state`

Phân biệt `LIVE_200`, `REDIRECT`, `DRAFT`, `PLANNED`, `MISSING`, `NON_CANONICAL`, `UNKNOWN`. Không gắn hyperlink cho `PLANNED`.

## 2. Topic universe

Lập bốn lớp:

- entity: người, tổ chức, sản phẩm, địa điểm, khái niệm;
- question: người đọc thực sự hỏi gì;
- intent: informational, comparison, commercial, transactional, navigational hoặc intent cụ thể hơn của ngành;
- decision: người đọc cần biết/chọn/làm gì tiếp theo.

Nguồn có thể gồm dữ liệu khách hàng, site search, GSC, SERP, tài liệu bán hàng, đối thủ và chuyên gia. Ghi nguồn/ngày cho dữ liệu biến động.

## 3. Ownership và vai trò

Vai trò thường dùng:

- **Hub/Pillar:** bao quát một chủ đề lớn và điều hướng xuống các câu hỏi sâu.
- **Spoke/Core:** giải quyết sâu một quyết định hoặc câu hỏi.
- **Product/Service landing:** sở hữu nhu cầu thương mại cụ thể.
- **Comparison/Decision:** tổng hợp tiêu chí và trade-off.
- **Supporting/Update:** ngữ cảnh, sự kiện hoặc delta; phải trỏ về evergreen owner.
- **Bridge:** điểm giao thật giữa hai cluster.
- **Utility/Case study:** công cụ hoặc bằng chứng hỗ trợ một job rõ ràng.

Mỗi trang có một primary owner. Secondary intent chỉ hỗ trợ, không được lấn át owner khác.

## 4. Depth contract

Với mỗi trang, ghi:

- `owns`: câu hỏi và kết luận trang phải giải quyết;
- `excludes`: nội dung thuộc trang khác;
- `information gain`: dữ liệu, phép tính, trải nghiệm hoặc tổng hợp riêng có thể mang lại;
- `depth boundary`: mức chi tiết tối đa trước khi link sang owner sâu hơn;
- `next decision`: bước người đọc hợp lý tiếp theo.

## 5. Disposition và URL

Mọi topic/page phải có một disposition và lý do:

- `KEEP`: owner hiện tại đúng và đủ.
- `REWORK`: đúng URL nhưng sai intent/depth/chất lượng.
- `MERGE`: nhiều trang tranh cùng owner.
- `REDIRECT`: URL cũ cần chuyển sau khi có kế hoạch migration.
- `CREATE`: có demand/job và bằng chứng đủ để tạo trang mới.
- `HOLD`: chưa đủ bằng chứng, năng lực hoặc thời điểm.
- `NOT_APPLICABLE`: không phù hợp site/đối tượng.

## 6. QA kiến trúc

Kiểm tra:

- không có hai primary owner cho cùng intent;
- không có spoke thiếu parent;
- hub đủ rộng nhưng không nuốt chiều sâu của spoke;
- planned URL không bị coi là live;
- trang mới có information gain và maintenance owner;
- merge/redirect có đích canonical và kế hoạch bảo toàn tín hiệu;
- publishing sequence tôn trọng dependency và evidence readiness.

Những thay đổi URL, merge, redirect hoặc loại bỏ trang là quyết định ảnh hưởng lớn; trình bày phương án và trade-off để người dùng duyệt trước khi thực thi.
