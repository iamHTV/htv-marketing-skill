# CTA Reference: <TÊN_KÊNH>

> File mẫu, không phải kênh thật. Sao chép thành `channels/<channel-id>-cta.md`, thay mọi `<...>` và xóa ghi chú này. `[...]` là chỗ skill điền theo từng video, giữ nguyên.

channel_id: `<channel-id>`

File này là nguồn CTA chính cho channel `<channel-id>`. Không dùng cho kênh khác.

## First Comment

First comment gồm:

1. 1 câu hook ngắn, tối đa khoảng 25 từ.
2. Link dự án/sản phẩm nếu có link được phép.
3. Link video liên quan nếu user cung cấp sheet/context.
4. Timestamp chỉ khi video dài và có nội dung để chia mốc.

### Pattern FOMO

Chỉ dùng khi số lượng hoặc thời hạn có trong nguồn.

```text
Chỉ còn [X] căn [loại] — và đây là lý do chúng được quan tâm.
Xem chi tiết: [LINK_DỰ_ÁN]
Video liên quan: [LINK_VIDEO]
[Xem tại 0:XX] — chỉ khi video dài
```

### Pattern Insight

```text
Điều đáng xem không chỉ là giá, mà là [yếu tố 1], [yếu tố 2] và [yếu tố 3].
Xem thêm: [LINK_DỰ_ÁN]
Video liên quan: [LINK_VIDEO]
[Xem tại 0:XX] — chỉ khi video dài
```

### Pattern Direct

```text
[Ngân sách] ở [khu vực] nên nhìn vào yếu tố nào trước khi quyết định?
Xem thêm: [LINK_DỰ_ÁN]
Video liên quan: [LINK_VIDEO]
[Xem tại 0:XX] — chỉ khi video dài
```

### Pattern Curiosity

```text
Hé lộ [điều đặc biệt] — và đây là những gì bạn cần biết trước khi quyết định.
Xem chi tiết: [LINK_DỰ_ÁN]
Video liên quan: [LINK_VIDEO]
[Xem tại 0:XX] — chỉ khi video dài
```

## Thứ Tự Lấy Link

1. Link user cung cấp trong input.
2. Dữ liệu dự án từ `$YOUTUBE_OPTIMIZE_PROJECT_INVENTORY` hoặc `Project-Inventory/`, nếu link thuộc kênh này.
3. Mục `Link Được Phép` trong `channels/<channel-id>.md`.

Nếu không có link phù hợp, viết CTA liên hệ thay vì bịa link.

## CTA Description

### CTA Link

```text
🌐 Xem thêm thông tin dự án, vị trí và mặt bằng chi tiết tại: [LINK_WEBSITE]
🌐 Xem bảng hàng, giá bán và chính sách mới nhất tại: [LINK_WEBSITE]
🎥 Xem video thực tế để cảm nhận rõ hơn vị trí, view và tiến độ dự án: [LINK_VIDEO]
```

### CTA Hotline

```text
☎️ Hotline/ Zalo/ Viber: <SỐ_ĐIỆN_THOẠI> <BRAND_NAME> [context]
```

CTA theo giai đoạn:

- Awareness: nhận thêm thông tin chi tiết.
- Interest: nhận thêm thông tin các dòng sản phẩm phù hợp.
- Consideration: nhận layout, bảng hàng, chính sách mới nhất hoặc phương án dòng tiền phù hợp.
- Conversion: kiểm tra tình trạng sản phẩm và nhận chính sách áp dụng mới nhất.

## Quy Tắc

- Có video liên quan thì ưu tiên video trước hotline.
- Có link dự án/website hợp lệ thì website trước hotline.
- Không để link đứng trơ; luôn có lời dẫn.
- Không dùng CTA quá mạnh nếu video chỉ ở giai đoạn awareness/interest.
- Không dùng CTA/link của kênh khác.
