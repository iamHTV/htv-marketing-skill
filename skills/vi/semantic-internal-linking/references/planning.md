# Lập bản đồ internal link

## 1. Chuẩn hóa inventory

Mỗi trang cần:

`Page ID | URL | Title/H1 | Primary keyword | Supporting/entity phrases | Keyword source | Role | Primary intent | Parent | Owns | Excludes | URL state`

Nếu ownership chưa rõ, không dùng internal link để che vấn đề; chuyển về `topic-cluster-architecture`.

## 2. Xác định quan hệ

- Mỗi spoke cần ít nhất một đường `UP` về parent.
- Hub/pillar cần link `DOWN` tới spoke tại section thực sự liên quan.
- Nếu hub thiếu vị trí, ghi `BLOCKED_HUB_PLACEMENT`; không giả vờ cluster đã hoàn chỉnh.
- `LATERAL` phải giúp người đọc so sánh, thực hiện hoặc quyết định bước kế tiếp.
- `CONVERSION` chỉ dùng tại pain point, rủi ro, giới hạn hoặc nhu cầu phù hợp với offer.
- `BRIDGE` chỉ dùng tại overlap cụ thể; tránh hub-to-hub chung chung.

## 3. Trạng thái plan

- `READY`: target là direct 200, canonical và được phép index.
- `PLANNED_BLOCKED`: target dự kiến/chưa live.
- `BLOCKED_REDIRECT`: target tạo redirect hop.
- `BLOCKED_NONCANONICAL`: URL không phải canonical owner.
- `BLOCKED_CONTEXT`: chưa có placement ngữ nghĩa.
- `BLOCKED_OWNERSHIP`: target/intent còn tranh chấp.

## 4. Ưu tiên

Ưu tiên theo dependency và giá trị:

1. orphan hoặc spoke thiếu đường về parent;
2. hub thiếu downlink quan trọng;
3. trang mới cần inlink từ trang đã có authority;
4. đường dẫn quyết định/chuyển đổi hữu ích;
5. bridge giữa các cluster có overlap thật;
6. tối ưu anchor và dọn link trùng.

Plan phải ghi cả inbound và outbound. Một bài mới chỉ link ra ngoài chưa được tích hợp vào cluster.
