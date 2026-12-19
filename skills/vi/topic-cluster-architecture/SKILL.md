---
name: topic-cluster-architecture
description: "Thiết kế hoặc audit kiến trúc topic cluster cho nhiều ngành và website: inventory, topic/entity map, page ownership, hub–pillar–spoke, intent, depth, URL decision, cannibalization và publishing sequence. Dùng trước khi viết hàng loạt hoặc làm internal link; không dùng để viết bài hoàn chỉnh."
---

# Topic Cluster Architecture

Quyết định **nội dung nào nên tồn tại, trang nào sở hữu câu hỏi nào và các trang liên hệ với nhau ra sao** trước khi viết hoặc chèn liên kết.

## Phạm vi

- Dùng cho thiết kế cụm mới, audit cụm hiện có, mở rộng cụm hoặc xử lý cannibalization.
- Không viết bài hoàn chỉnh và không chèn internal link vào nội dung.
- Không xem WordPress category, tag hoặc sự trùng từ khóa là bằng chứng đủ để gom cùng một cluster.
- Chỉ đọc [references/real-estate.md](references/real-estate.md) khi chủ đề là bất động sản.

## Đầu vào tối thiểu

Thu thập hoặc đánh dấu trạng thái chưa biết cho:

- mục tiêu kinh doanh và mục tiêu tìm kiếm;
- audience, hành trình quyết định và CTA;
- inventory gồm URL, title, H1, slug, canonical, trạng thái xuất bản/index và hiệu suất nếu có;
- topic, entity, câu hỏi, intent và bằng chứng hiện có;
- năng lực sản xuất, cập nhật và người sở hữu nội dung.

Không bịa search volume, traffic, URL, trạng thái index hoặc bằng chứng. Dùng `UNKNOWN`, `VOLUME_UNKNOWN` hoặc `HOLD_EVIDENCE` khi chưa xác minh.

## Nguyên tắc kiến trúc

1. Gom theo cùng user job, entity và intent; không chỉ theo từ giống nhau.
2. Một canonical URL sở hữu một câu hỏi/intent chính. Mỗi trang có `owns` và `excludes` rõ ràng.
3. Hub/pillar bao quát; spoke giải quyết một câu hỏi hẹp hơn; bridge chỉ nối hai cụm ở điểm giao thực sự.
4. Pillar có thể giàu bảng, card và component. Ranh giới nằm ở quyền sở hữu phân tích, không phải độ dài.
5. Trang hẹp không được ép làm hub chỉ vì đang có sẵn.
6. URL đang live không đổi slug chỉ vì thẩm mỹ; phải xét index, traffic, backlink, canonical và kế hoạch redirect.
7. Topic thiếu bằng chứng có thể được giữ ở `HOLD`; không biến khoảng trống dữ liệu thành bài mỏng.

## Quy trình

Đọc và áp dụng [references/method.md](references/method.md).

Tóm tắt:

1. Chuẩn hóa inventory và URL state.
2. Lập topic/entity/question/intent universe.
3. Gom cluster và chọn hub/pillar theo độ rộng intent.
4. Gán page ownership, vai trò, parent, `owns`, `excludes` và depth boundary.
5. Chọn disposition: `KEEP / REWORK / MERGE / REDIRECT / CREATE / HOLD / NOT_APPLICABLE`.
6. Kiểm tra orphan, overlap, cannibalization và khoảng trống bằng chứng.
7. Xếp thứ tự xuất bản theo dependency, giá trị và readiness.
8. Chốt các quyết định cấu trúc có ảnh hưởng lớn trước khi chuyển sang brief/content/linking.

## Đầu ra

Tùy quy mô, tạo các bảng hoặc file tương đương:

- inventory và URL decisions;
- topic coverage, entity/question/intent map;
- page ownership và depth contract;
- cluster map hub–pillar–spoke–bridge;
- cannibalization/orphan/gap report;
- publishing sequence;
- danh sách quyết định cần người dùng duyệt.

Mỗi page row tối thiểu có:

`Page ID | Current/Planned URL | Role | Primary question | Primary intent | Parent | Owns | Excludes | Evidence state | URL state | Disposition | Reason | Next action`

## Bàn giao

- Sang `content-geo`: page contract, câu hỏi chính, audience, intent, owns/excludes, depth, evidence state và internal-link targets dự kiến.
- Sang `semantic-internal-linking`: inventory, canonical URL state, role, parent, ownership, keyword/entity và cluster map.

Không tuyên bố kiến trúc hoàn tất khi còn duplicate owner, topic chưa disposition hoặc URL dự kiến bị coi như URL live.
