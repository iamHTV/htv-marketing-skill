---
name: semantic-internal-linking
description: Thiết kế, audit, viết placement và triển khai contextual internal links cho nhiều ngành và website dựa trên page ownership, ngữ cảnh, anchor, canonical URL và hành trình người đọc. Dùng cho hub–pillar–spoke, orphan, money-page links, bridge links hoặc dọn “xem thêm”; không dùng để quyết định kiến trúc trang từ đầu.
---

# Semantic Internal Linking

Internal link chỉ hợp lệ khi **ngữ cảnh tạo ra lý do thật để đi tới trang đích**, anchor nhận diện đúng topic/entity của đích và URL an toàn để dùng.

## Ranh giới

- Nếu chưa biết trang nào sở hữu intent hoặc có nhiều trang tranh cùng câu hỏi, dùng `topic-cluster-architecture` trước.
- Skill này có thể lập plan cho URL chưa live nhưng phải đánh dấu `PLANNED_BLOCKED`; không tạo hyperlink giả định.
- Không dùng số link/1.000 từ làm KPI cứng.
- Không biến mọi lần nhắc thực thể thành link và không đưa mọi bài về money page.
- Chỉ đọc [references/real-estate.md](references/real-estate.md) khi website liên quan bất động sản.

## Đầu vào

Thu thập hoặc suy luận có nhãn:

- inventory: page ID, title/H1, URL/canonical, trạng thái xuất bản;
- page role, parent, primary question/intent, `owns` và `excludes`;
- primary keyword, supporting phrases và entities;
- draft/nội dung nguồn cần chèn link;
- priority kinh doanh và hành trình chuyển đổi;
- URL state: `LIVE_200 / REDIRECT / DRAFT / PLANNED / NON_CANONICAL / UNKNOWN`.

Keyword suy luận từ title, H1, slug, meta và entity phải ghi `INFERRED`; không giả vờ là keyword đã được người dùng xác nhận hoặc có volume.

## Chế độ

- **Lập bản đồ/plan:** đọc [references/planning.md](references/planning.md).
- **Viết placement và anchor:** đọc [references/placement.md](references/placement.md).
- **Audit hoặc triển khai:** đọc [references/audit-and-implementation.md](references/audit-and-implementation.md).
- **Cần mẫu nhiều ngành:** đọc [references/examples.md](references/examples.md).

Với workflow đầy đủ, đọc ba reference đầu theo thứ tự. Chỉ đọc reference ví dụ khi cần làm rõ pattern.

## Hai lớp bắt buộc

1. **Semantic context:** đoạn nguồn thực sự nói về entity, vấn đề hoặc bước tiếp theo mà trang đích giải quyết.
2. **Anchor identity:** anchor chứa keyword/entity của trang đích dưới dạng exact, partial hoặc long-tail tự nhiên.

Layer 1 trượt thì không link. Layer 1 đạt nhưng Layer 2 trượt thì có thể viết lại câu gần đó, miễn giữ nguyên nghĩa và không nhồi từ khóa.

## Loại quan hệ

- `UP`: spoke → parent hub/pillar.
- `DOWN`: hub/pillar → spoke.
- `LATERAL`: hai trang cùng cấp có bước quyết định liên quan.
- `CONVERSION`: trang thông tin → service/product/action khi pain point thương mại thực sự xuất hiện.
- `BRIDGE`: nối hai cluster tại điểm giao entity/intent cụ thể.

## Đầu ra tối thiểu

`Priority | Source | Target | Relation | Semantic pass | Anchor pass | Section | Existing snippet | Insert mode | Complete insertion sentence | Anchor | Target URL state | Status | Reason`

Kèm blocked links, orphan pages, cannibalization/ownership warnings và checklist xác minh.

Không tuyên bố hoàn tất nếu spoke chưa có parent/inlink phù hợp, target không canonical/live nhưng đã được chèn, hoặc placement không thể định vị trong bài.
