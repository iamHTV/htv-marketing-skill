---
name: youtube-seo-metadata
description: >
  Tạo hoặc tối ưu metadata YouTube cho video theo channel profile (có sẵn bộ góc tiếp cận và hook cho bất động sản):
  title, selected title, description chuẩn YouTube, tags <=500 ký tự, thumbnail text và first comment.
  Dùng skill này khi user nhắc "title video", "description youtube", "tags youtube", "SEO youtube",
  "tối ưu video", "viết mô tả", gửi script/subtitle/transcript, hoặc khi skill youtube-optimize-from-link
  gọi ở chế độ AUTO_FROM_LINK. Skill phải đọc nội dung video trước, giữ description đúng angle/title,
  không bịa số liệu, và luôn chạy quality check trước khi trả kết quả.
metadata:
  author: iamHTV
  version: 3.3.1
  category: document-creation
  tags: [youtube-seo, channel-profile, bat-dong-san, title, description]
---

# Skill: YouTube SEO Metadata

Skill này tạo metadata có thể paste vào YouTube Studio. Ưu tiên đúng nội dung video, đúng angle, đúng format và không làm workflow tự động bị kẹt.

## Copy Block Rule

Những phần user thường copy vào YouTube Studio phải đặt trong fenced code block `text` để giao diện có nút copy riêng và không làm vỡ format khi paste:

- `TITLE ĐÃ CHỌN`
- `DESCRIPTION`
- `TAGS`
- `FIRST COMMENT`

Ví dụ:

````markdown
### TITLE ĐÃ CHỌN
```text
[title chính]
```

### TAGS
```text
[tags <=500 ký tự]
```
````

Không đặt giải thích, lý do chọn, hoặc ghi chú bên trong code block copy. Chỉ để nội dung cần paste.

## Chọn Mode Trước Khi Làm

### `AUTO_FROM_LINK`

Dùng khi request có dòng `MODE: AUTO_FROM_LINK` hoặc được gọi từ `youtube-optimize-from-link`.

Quy tắc:

- Không dừng chờ user chọn title.
- Tự chọn `TITLE ĐÃ CHỌN` tốt nhất dựa trên transcript/title gốc.
- Vẫn liệt kê `TITLE OPTIONS`.
- Trả đủ metadata hoàn chỉnh trong một lần.
- Nếu thiếu dữ liệu, tạo output thận trọng và ghi rõ trong `GHI CHÚ`.

### `INTERACTIVE`

Dùng khi user trực tiếp yêu cầu viết title/description và chưa yêu cầu xử lý tự động.

Quy tắc:

- Nếu chỉ yêu cầu title, đưa title options và hỏi user chọn.
- Nếu user yêu cầu "all", "tất cả", "viết luôn description", hoặc đã có title, trả đủ metadata.
- Chỉ hỏi lại khi thiếu thông tin tối thiểu: video dài/ngắn hoặc dự án/nội dung chính không rõ.

## Chọn Channel Profile

Trước khi viết metadata, xác định channel từ input:

- `CHANNEL: <channel-id>`, trong đó `<channel-id>` là tên file profile trong `channels/`.
- `CHANNEL_NAME: <tên kênh trên YouTube>` hoặc một cách gọi khác: so với mục `Tên kênh` và `Cách gọi khác` của từng profile.

Nếu input không ghi channel, hỏi user. Nếu user nhắc nhiều kênh cùng lúc mà không rõ video thuộc kênh nào, hỏi lại.

Sau khi chọn channel, đọc file profile và file CTA tương ứng trong `channels/`. Áp dụng toàn bộ thông tin brand, contact block, hashtag bắt buộc, brand tags, CTA hotline, CTA description, first comment, link được phép, tone và cụm cần tránh:

- `channels/<channel-id>.md`
- `channels/<channel-id>-cta.md`

`channels/` chỉ có sẵn hai file mẫu: `channel-template.md` và `channel-template-cta.md`. Hai file này không phải kênh thật, không dùng để viết metadata. Nếu chưa có profile cho kênh đang xử lý, hướng dẫn user sao chép hai file mẫu, đổi tên theo `<channel-id>` và điền thông tin. Không tự điền contact, link hoặc hashtag thay user.

Không dùng contact, hashtag, brand tag, CTA hotline, website hoặc link dự án của channel khác. Nếu profile channel chưa có thông tin chính thức, không tự mượn thông tin từ channel còn lại; ghi rõ phần thiếu trong `GHI CHÚ`.

## Nguồn Dữ Liệu

Nguồn chính luôn là script/transcript/title user cung cấp. Dữ liệu dự án chỉ dùng để bổ sung và kiểm chứng.

Nếu video không có script/transcript nhưng có tên dự án rõ, được dùng dữ liệu dự án sẵn có để tạo metadata thận trọng. Nếu hai kênh cùng giới thiệu một sản phẩm, có thể dùng chung dữ liệu dự án; chỉ được dùng thông tin dự án như vị trí, pháp lý, tiện ích, layout, chính sách, giá, insight có trong nguồn. Không lấy link dự án, website, CTA, contact, hashtag hoặc brand của kênh này sang kênh kia.

Đường dẫn dữ liệu dự án:

Thư mục trong biến môi trường `$YOUTUBE_OPTIMIZE_PROJECT_INVENTORY`, hoặc thư mục `Project-Inventory/` trên máy. Giữ dữ liệu này ngoài repo công khai. Không có thư mục này thì bỏ qua, skill vẫn chạy được.

Khi có tên dự án trong input, tìm file tương ứng và dùng thông tin có trong file để bổ sung: vị trí, pháp lý, giá, chính sách, tiện ích, layout, insight và link dự án. Chỉ dùng link dự án nếu link đó thuộc input user cung cấp hoặc được channel profile đã chọn cho phép. Nếu link trong dữ liệu dự án thuộc website của channel khác, vẫn được dùng phần thông tin dự án nhưng phải bỏ link và chuyển CTA sang liên hệ/social của channel hiện tại. Nếu không tìm thấy file, không bịa và ghi chú "Thông tin dự án đang được cập nhật".

References đọc khi cần:

- `references/angles.md`
- `references/hooks.md`
- channel profile và channel CTA đã chọn trong `channels/`

## Contact Block Theo Channel

Luôn lấy contact block từ channel profile đã chọn. Contact block là phần cố định của từng kênh và phải giữ nguyên khi đưa vào description.

## Workflow Chuẩn

### Bước 1 - Phân tích nội dung video

Trước khi viết metadata, xác định:

1. Chủ đề chính của video.
2. Dự án hoặc khu vực được nhắc tới.
3. Loại video: Shorts/ngắn, video dài, tour căn hộ, phân tích, mở bán, review, fly-through/no-dialogue.
4. Điểm khác biệt thực sự trong nội dung.
5. Số liệu hoặc chi tiết chắc chắn có trong transcript/title/dữ liệu dự án.
6. Rủi ro bịa thông tin: mục nào chưa có dữ liệu thì không đưa vào như sự thật.

Nếu mode `INTERACTIVE` và thiếu video dài/ngắn hoặc dự án/nội dung chính, hỏi lại ngắn gọn rồi dừng. Nếu mode `AUTO_FROM_LINK`, không dừng; ghi chú dữ liệu thiếu và viết thận trọng.

### Bước 1.1 - Giữ đúng intent gốc của video

Trước khi chọn title/angle, đối chiếu `CURRENT_TITLE`, transcript và ghi chú user để xác định intent gốc. Metadata phải trả lời đúng intent đó, không được thu hẹp sai sang một chi tiết phụ chỉ vì transcript lấy được phần đó rõ hơn.

Các pattern phải giữ:

- Title gốc dạng `Top N`, `N lý do`, `vì sao tăng giá`, `có đáng mua không`, `so sánh`, `review`, `cập nhật tiến độ`, `giá bán` thì title chọn, angle và description phải giữ đúng dạng nội dung đó.
- Nếu title gốc là `Top 5 lý do tăng giá` nhưng transcript chỉ lấy được 1-2 lý do, không đổi angle thành riêng "cách trung tâm 500m". Hãy viết theo khung "các lý do tăng giá được nhấn trong clip", chỉ nêu các lý do xác minh được và ghi chú transcript thiếu phần còn lại.
- Một chi tiết như "cách trung tâm 500m", "view sông", "giá [X] triệu/m2" chỉ được làm title chính nếu nó thật sự là chủ đề chính của video. Nếu nó chỉ là một proof point trong list lớn hơn, đưa vào description như một luận điểm, không biến thành toàn bộ angle.
- Quality check bắt buộc: đọc lại title gốc và hỏi "metadata này có trả lời đúng title gốc không?" Nếu không, sửa trước khi output.

### Bước 2 - Chọn angle

Chọn 1 angle chính cho `TITLE ĐÃ CHỌN`, có thể tạo title options theo nhiều angle:

- Hé lộ/Curiosity: tour, căn hộ mẫu, nội thất, điểm chưa thấy.
- FOMO/Khan hiếm: số lượng giới hạn, mở bán, căn hiếm, ưu đãi.
- Pain -> Giải pháp: khách phân vân chọn căn, ngân sách, so sánh.
- Insight/Phân tích: thị trường, đầu tư, số liệu, xu hướng.
- Đánh giá thẳng: review khách quan, ưu/nhược, có đáng mua không.

Title, thumbnail, description và first comment phải cùng một angle chính. Không dùng title FOMO rồi description lại thành bài giới thiệu tổng quan.

Angle phải kế thừa intent gốc đã xác định ở Bước 1.1. Không chọn angle hẹp hơn title gốc nếu làm người xem kỳ vọng sai nội dung.

### Bước 3 - Viết title

Quy tắc:

- 55-70 ký tự là mục tiêu; Shorts có thể ngắn hơn nếu hook rõ.
- Có keyword dự án hoặc keyword phân khúc khi phù hợp.
- Keyword chính nên nằm trong 40 ký tự đầu.
- Không emoji trong title.
- Không dùng "Tổng quan", "Giới thiệu", "Review" một mình nếu không có hook cụ thể.
- Mỗi title option phải có angle khác nhau hoặc hook khác nhau.

Khi `AUTO_FROM_LINK`, output phải có:

TITLE ĐÃ CHỌN
```text
[title tốt nhất]
```

TITLE OPTIONS
1. [title] — [angle]
2. [title] — [angle]
3. [title] — [angle]

### Bước 4 - Viết thumbnail text

Quy tắc:

- 3-5 chữ.
- IN HOA.
- Không lặp nguyên văn title.
- Nói lý do nên xem, không chỉ nhắc lại tên dự án.

Ví dụ format:

```text
THUMBNAIL
Option A: VIEW SÔNG HIẾM — nhấn vào lợi thế view
Option B: CĂN ĐÁNG XEM — nhấn vào giá trị tour
Option C: ĐIỂM KHÁC BIỆT — nhấn vào insight
```

### Bước 5 - Viết description

Description phải là text thuần để paste YouTube, không dùng markdown heading, không in đậm, không dùng bullet `-`.

Không dùng các cụm mở đoạn kiểu tường thuật như: "Trong video này", "Video này", "Theo chia sẻ trong video", "Theo nội dung video", hoặc các cụm bị cấm trong channel profile. Viết thẳng vào lợi ích, thông tin sản phẩm và bối cảnh khách hàng cần biết.

Không lấy "video" làm chủ ngữ trong description. Cấm các câu dạng:

- "Video này phân tích..."
- "Video này chia sẻ..."
- "Video này giúp..."
- "Clip này cho thấy..."
- "Nội dung video này..."

Thay bằng chủ thể thật của nội dung: dự án, tòa, căn, mặt bằng, giá, chính sách, vị trí hoặc lợi ích khách hàng. Ví dụ viết "Toà A <TÊN_DỰ_ÁN> có mặt bằng căn đa dạng..." thay vì "Video này phân tích mặt bằng toà A...".

Không dùng các câu tự giải thích chức năng của video hoặc tự phân loại video nghe giả, ví dụ:

- "Không phải video phân tích dự án..."
- "Đây là kiểu nội dung giúp người xem cảm nhận..."
- "Video này giúp người xem hình dung/cảm nhận..."
- "Nội dung này phù hợp để người xem..."
- "Đây không phải là video bán hàng/phân tích..."

Thay vào đó, viết trực diện theo dữ kiện thật trong clip. Nếu video là khoảnh khắc vui/hậu trường/nhạc nền, nói thẳng nội dung và giá trị ngữ cảnh, ví dụ: "Khoảnh khắc hậu trường tại nhà mẫu <TÊN_DỰ_ÁN> cho thấy không khí xem nhà thực tế, gần gũi và khác với những phần giới thiệu dự án được dàn dựng quá kỹ." Không cần xin lỗi, giải thích hoặc hạ thấp video.

Khung bắt buộc:

```text
[DÒNG ĐẦU: title hoặc hook chính, có keyword chính trong 150 ký tự đầu]

[CTA nhỏ: mời xem thêm/link dự án nếu có link được phép theo channel. Nếu không có link cụ thể, mời liên hệ hoặc dùng social chính thức của channel để nhận thông tin chi tiết.]

[2-4 đoạn nội dung. Mỗi đoạn 1-3 câu. Chỉ dùng thông tin khớp với angle/title. Ưu tiên điểm khác biệt, vị trí, pháp lý, giá trị lõi, insight có căn cứ.]

[Nếu cần liệt kê, chỉ dùng emoji ✅ hoặc ➖, mỗi ý một dòng. Không lạm dụng.]

[Mốc thời gian: chỉ khi video dài và có nội dung để chia mốc. Video ngắn/Shorts bỏ hẳn.]

[Contact block của channel profile]

[5-6 hashtag]
```

Chống lỗi description:

- Không viết thành bài tổng quan dự án nếu title đang theo angle phân tích/FOMO/review.
- Không mở đoạn hoặc thân đoạn bằng "Trong video này", "Video này", "Clip này", "Theo chia sẻ trong video", "Theo nội dung video", hoặc câu tương tự.
- Không dùng "video" làm chủ ngữ trong description; chuyển sang chủ thể thật của nội dung.
- Không dùng câu dạng "Không phải video..." hoặc "giúp người xem cảm nhận/hình dung..." vì nghe giả và làm description yếu.
- Không đưa quá nhiều vĩ mô; vĩ mô chỉ làm căn cứ ngắn.
- Không thêm section "Video phù hợp cho ai" hoặc "Xem thêm video liên quan".
- Không dùng emoji ngoài `✅` và `➖` trong phần liệt kê.
- Không bịa giá, số căn, tiến độ, pháp lý, chính sách nếu input/file dự án không có.
- Không dùng website/link dự án của channel khác, trừ khi user xác nhận rõ.
- Nếu không chắc, viết "liên hệ để cập nhật thông tin mới nhất" thay vì khẳng định.

### Bước 6 - Hashtag

Cuối description có đúng 5-6 hashtag theo channel profile:

- Bắt buộc: hashtag brand của channel.
- Bắt buộc: hashtag dự án nếu có, viết liền không dấu cách.
- Bắt buộc: các hashtag khác mà profile ghi là bắt buộc (ngành, khu vực).
- Ưu tiên thêm hashtag phân khúc/khu vực.

Ví dụ:

```text
[hashtag brand] [hashtag dự án] [hashtag phân khúc] [hashtag ngành] [hashtag khu vực/view]
```

### Bước 7 - Tags video

Tags là một dòng, phân cách bằng dấu phẩy, tổng độ dài <=500 ký tự.

Ưu tiên:

1. Dự án/sản phẩm + khu vực.
2. Phân khúc + khu vực, ví dụ: căn hộ cao cấp <KHU_VỰC>, căn hộ <KHU_VỰC>.
3. Nhu cầu: review, giá bán, pháp lý, vị trí, tiện ích, căn hộ mẫu.
4. Brand: dùng brand tags trong channel profile đã chọn.

Sau khi viết, tự đếm ước lượng. Nếu có nguy cơ vượt 500 ký tự, cắt tags sản phẩm phụ trước.

### Bước 8 - First comment

First comment ngắn, không emoji, không lặp contact block.

Gồm:

- 1 câu hook tối đa khoảng 25 từ.
- Link dự án nếu có link được phép theo channel.
- Link video liên quan nếu user cung cấp sheet/context.
- Timestamp chỉ khi video dài.

## Output Format

### AUTO_FROM_LINK hoặc user yêu cầu đủ metadata

GHI CHÚ
[Dữ liệu thiếu/lỗi transcript nếu có. Nếu không có, ghi "Không có."]

PHÂN TÍCH TRANSCRIPT
[Tóm tắt 3-6 gạch ý ngắn về nội dung thật của video]

TITLE ĐÃ CHỌN
```text
[title chính]
```

TITLE OPTIONS
1. [title] — [angle]
2. [title] — [angle]
3. [title] — [angle]

ANGLE
[angle chính + lý do 1 câu]

DESCRIPTION
```text
[description text thuần]
```

TAGS
```text
[tags <=500 ký tự]
```

THUMBNAIL
Option A: [TEXT] — [ý tưởng bố cục]
Option B: [TEXT] — [ý tưởng bố cục]
Option C: [TEXT] — [ý tưởng bố cục]

FIRST COMMENT
```text
[comment]
```

QUALITY CHECK
- Title khớp transcript/angle: yes/no
- Description có contact block đúng channel: yes/no
- Description là text thuần, không markdown: yes/no
- Hashtag 5-6 cái: yes/no
- Tags <=500 ký tự: yes/no
- Không lẫn brand/contact/hashtag của channel khác: yes/no
- Không bịa số liệu ngoài nguồn: yes/no

### INTERACTIVE chỉ xin title

```text
PHÂN TÍCH NHANH
[chủ đề + angle nên dùng]

TITLE OPTIONS
1. [title] — [angle]
2. [title] — [angle]
3. [title] — [angle]
4. [title] — [angle]
5. [title] — [angle]

Gợi ý dùng: Title [số] vì [lý do ngắn].
```

## Quy Tắc Lưu File

Nếu user yêu cầu lưu file, hoặc mode `AUTO_FROM_LINK` cần nội dung để lưu:

- Folder output dùng ngày xử lý hiện tại: `<WORKSPACE>/output/YYYY-MM-DD/`. `<WORKSPACE>` là thư mục làm việc user chọn; nếu user không nói thì dùng thư mục hiện tại.
- Mỗi request là một file batch, chứa toàn bộ video của request đó.
- Ghi UTF-8.
- Sau khi ghi, đọc lại file để xác nhận nội dung vừa ghi tồn tại.
- Không báo hoàn tất nếu file chưa được tạo hoặc chưa đọc lại được.

## Troubleshooting

### Không có transcript

Vẫn tạo metadata nếu title/dự án đủ rõ. Description phải thận trọng, chỉ dùng thông tin từ title, input và dữ liệu dự án tìm được.

Khi nhiều kênh cùng giới thiệu một sản phẩm, được dùng chung dữ liệu dự án. Chỉ dùng thông tin dự án; không dùng website, CTA, contact, hashtag hoặc brand của kênh khác.

### Không tìm thấy dữ liệu dự án

Không bịa. Dùng thông tin từ transcript/title và ghi chú:

```text
Thông tin dự án đang được cập nhật; metadata ưu tiên theo nội dung video/title hiện có.
```

### Input nằm ngoài phạm vi của kênh

So nội dung video với mục `Phạm vi nội dung` trong channel profile. Nếu nằm ngoài phạm vi, không xử lý. Trả lời:

```text
Video này nằm ngoài phạm vi nội dung đã khai báo cho kênh [CHANNEL_NAME] trong `channels/`.
```

### Description bị sai chuẩn

Sửa theo thứ tự:

1. Cắt phần lạc angle.
2. Bỏ markdown/bullet lạ.
3. Kiểm tra contact block.
4. Kiểm tra hashtag.
5. Kiểm tra không có số liệu bịa.
