---
name: youtube-optimize-from-link
description: >
  Xử lý tự động một hoặc nhiều link YouTube/YouTube Shorts cho các kênh đã có profile trong youtube-seo-metadata:
  lấy video ID, check tên kênh, lấy title/transcript, gọi youtube-seo-metadata ở chế độ AUTO, rồi bắt buộc lưu metadata vào
  `<WORKSPACE>/output/YYYY-MM-DD/batchX.md`. Dùng skill này mỗi khi user gửi link
  youtube.com/watch, youtube.com/shorts hoặc youtu.be và muốn tối ưu SEO, tạo title/description/tags,
  hoặc "xử lý video từ link". Skill này ưu tiên hoàn tất file output, không dừng chờ chọn title.
metadata:
  author: iamHTV
  version: 2.1.0
  category: workflow-automation
  tags: [youtube, automation, metadata, transcript]
---

# Skill: YouTube Optimize From Link

Mục tiêu của skill này là biến link YouTube thành file metadata dùng được ngay. Khi chạy từ link, hãy ưu tiên tính tự động và tính chắc chắn của file output hơn việc hỏi qua lại.

## Copy Block Rule

Trong file batch, mọi phần cần copy sang YouTube Studio phải đặt trong fenced code block `text` để giao diện có nút copy riêng và không vỡ format:

- `TITLE ĐÃ CHỌN`
- `DESCRIPTION`
- `TAGS`
- `FIRST COMMENT`

Không đưa ghi chú hoặc lời giải thích vào trong code block copy.

## Quy ước đường dẫn

- `<WORKSPACE>`: thư mục làm việc do user chọn. Nếu user không nói, dùng thư mục hiện tại. Skill tạo `output/` và `tmp/` trong thư mục này.
- `<SEO_SKILL_DIR>`: thư mục skill `youtube-seo-metadata` đã cài. Skill này bắt buộc phải có và cần ít nhất một channel profile trong `channels/`.

Thay hai chỗ trống trên bằng đường dẫn thật trước khi chạy lệnh. Công cụ cần có: `yt-dlp`; tùy chọn `defuddle` và gói Python `youtube-transcript-api` cho hai cách lấy transcript dự phòng.

## Nguyên tắc vận hành

- Chế độ mặc định của skill này là `AUTO_FROM_LINK`.
- Không dừng để hỏi user chọn title nếu đã có đủ title/transcript để tự chọn phương án tốt nhất.
- Nếu thiếu transcript nhưng vẫn có title/dự án, vẫn tạo metadata cơ bản và lưu file, kèm ghi chú rõ "Không lấy được transcript".
- Chỉ hỏi lại user khi không có đủ dữ liệu tối thiểu để viết đúng bản chất video: link không hợp lệ, video nằm ngoài phạm vi nội dung của kênh, hoặc không nhận diện được nội dung nào ngoài một link hỏng.
- Mọi lần chạy thành công phải tạo hoặc cập nhật file batch trong `<WORKSPACE>/output/{YYYY-MM-DD}/`.

## Pre-flight

Trước khi xử lý:

1. Xác định ngày hiện tại bằng system date. Folder output dùng ngày xử lý, không dùng ngày đăng video.
2. Tạo folder nếu chưa tồn tại:
   `<WORKSPACE>/output/{YYYY-MM-DD}/`
3. Xác định batch file:
   - Mỗi request của user tạo một batch mới tiếp theo trong ngày, ví dụ `batch1.md`, `batch2.md`, `batch3.md`.
   - Một batch chứa toàn bộ video trong request hiện tại, không giới hạn số lượng video.
   - Không append vào batch của request cũ và không tách batch theo nhóm 5 video.
   - Khi tạo batch mới, ghi header: `# Metadata Output — YouTube`
4. Với nhiều link, giữ đúng thứ tự user gửi.

## Workflow

### Bước 1 - Extract video ID

Nhận các dạng URL:

- `https://www.youtube.com/shorts/{id}`
- `https://www.youtube.com/watch?v={id}`
- `https://youtu.be/{id}`
- ID YouTube 11 ký tự

Nếu có nhiều URL, xử lý batch.

### Bước 2 - Lấy metadata hiện tại và check kênh

Dùng `yt-dlp` hoặc web/page metadata nếu truy cập được để lấy tối thiểu:

- title hiện tại
- `channel_name` / uploader
- ngày xuất bản nếu có
- duration nếu có
- description hiện tại nếu có

Lệnh ưu tiên:

```powershell
yt-dlp --skip-download --print "%(title)s|%(uploader)s|%(upload_date)s|%(duration)s|%(description)s" "<VIDEO_URL>"
```

Nếu không lấy được title, dùng video ID làm placeholder và ghi chú trong output.

Không để lỗi lấy title làm dừng toàn bộ workflow.

`channel_name` là dữ liệu bắt buộc để định tuyến sang đúng profile trong `youtube-seo-metadata`. Không tự mặc định sang một kênh có sẵn nếu video thuộc kênh khác. Nếu nhiều video trong cùng batch thuộc nhiều kênh, xử lý từng video theo đúng `channel_name` riêng.

### Bước 3 - Lấy transcript

Dùng 3 phương pháp theo đúng thứ tự ưu tiên dưới đây. Dừng ngay khi đã lấy được transcript đủ dùng.

#### 3.1. Ưu tiên 1: `yt-dlp` subtitles

Dùng `yt-dlp` trước vì một lần gọi có thể lấy metadata và subtitle/auto-subtitle tốt nhất.

```powershell
yt-dlp --skip-download --write-auto-subs --write-subs --sub-langs "vi,en,vi-orig,en-orig" --sub-format "vtt" -o "<WORKSPACE>/tmp/ytdlp_subs/{VIDEO_ID}.%(ext)s" "<VIDEO_URL>"
```

Quy tắc:

- Ưu tiên file `.vi.vtt`, sau đó `.vi-orig.vtt`, `.en.vtt`, `.en-orig.vtt`.
- Đọc nội dung `.vtt`, bỏ header/cue timing, bỏ inline timestamp tag kiểu `<00:00:00.320>`, giữ nội dung thoại.
- Nếu `yt-dlp` lấy được subtitle đủ dài, dùng transcript này cho `youtube-seo-metadata`.
- Có thể dùng cùng `yt-dlp` để lấy title/metadata nếu chưa có.

#### 3.2. Ưu tiên 2: `defuddle`

Nếu `yt-dlp` không lấy được transcript, dùng `defuddle` để parse trang YouTube.

```powershell
defuddle parse --markdown --output "<WORKSPACE>/tmp/defuddle/{VIDEO_ID}.md" "https://www.youtube.com/watch?v={VIDEO_ID}"
```

Quy tắc:

- Tìm section `## Transcript` trong file markdown.
- Giữ nguyên timestamp dạng `**0:00** · ...` nếu có; không cần tạo bản transcript chỉ toàn text.
- Loại bỏ phần text rác ngoài transcript nếu có.
- Nếu có transcript đủ dài, dùng nguyên phần transcript có timestamp cho `youtube-seo-metadata`.

#### 3.3. Ưu tiên 3: `youtube-transcript-api`

Chỉ dùng script này sau khi cả `yt-dlp` và `defuddle` đều không lấy được transcript.

```powershell
python "<SEO_SKILL_DIR>/scripts/get_transcript.py" "<VIDEO_URL_OR_ID>" --output-dir "<WORKSPACE>/tmp/transcripts" --json --timeout 15
```

Quy tắc:

- Luôn đọc transcript từ file được script báo về, không lấy stdout làm transcript.
- Nếu script không trả JSON do lỗi môi trường, tìm file `transcript_{video_id}.txt` trong `tmp/transcripts` hoặc current directory.
- Nếu transcript dưới 200 ký tự hoặc chủ yếu là nhạc/nhiễu, phân loại `fly-through/no-dialogue`.

#### 3.4. Dọn temp

- Sau khi đã lưu metadata xong, xoá các file tạm do chính lần chạy này tạo trong `<WORKSPACE>/tmp/` (theo video ID). Không xoá file khác có sẵn trong thư mục đó.
- Không để lại `.vtt`, `.md`, `.txt` transcript tạm của lần chạy.

### Bước 4 - Gọi `youtube-seo-metadata` ở chế độ AUTO

Cung cấp context rõ ràng:

```text
MODE: AUTO_FROM_LINK
URL: [url]
VIDEO_ID: [id]
CHANNEL_NAME: [tên kênh lấy từ YouTube]
CURRENT_TITLE: [title lấy được]
UPLOAD_DATE: [YYYYMMDD nếu có]
DURATION_SECONDS: [duration nếu có]
VIDEO_TYPE: short nếu Shorts hoặc transcript ngắn, long nếu video dài/transcript dài
TRANSCRIPT: [nội dung transcript nếu có]
PROJECT_HINT: [dự án nhận diện từ title/transcript nếu có]
OUTPUT_REQUIRED: full metadata + selected title, không dừng chờ user chọn
```

Yêu cầu bắt buộc với `youtube-seo-metadata`:

- Tối ưu đúng theo profile kênh tương ứng với `CHANNEL_NAME`.
- Không dùng block liên hệ, hashtag thương hiệu, CTA hoặc giọng văn của kênh khác.
- Nếu `CHANNEL_NAME` không khớp profile nào trong `youtube-seo-metadata`, dừng và báo: "Chưa có profile kênh cho [CHANNEL_NAME], cần bổ sung trước khi tối ưu."

Yêu cầu kết quả từ `youtube-seo-metadata` phải có:

- `TITLE ĐÃ CHỌN`
- `TITLE OPTIONS`
- `ANGLE`
- `PHÂN TÍCH TRANSCRIPT` hoặc ghi chú không có transcript
- `DESCRIPTION`
- `TAGS`
- `THUMBNAIL`
- `FIRST COMMENT`
- `QUALITY CHECK`

### Bước 5 - Lưu file batch

Mỗi video phải được append vào batch theo format. Dòng header `## VIDEO [N]:` luôn dùng **title gốc lấy từ YouTube**, không dùng `TITLE ĐÃ CHỌN`. Title tối ưu chỉ đặt trong mục `### TITLE ĐÃ CHỌN` để dễ phân biệt nguồn gốc và nội dung đề xuất.

````markdown
## VIDEO [N]: [Title gốc lấy từ YouTube]
**URL:** [url]
**Video ID:** [id]
**Kênh:** [channel_name]
**Title gốc:** [title lấy được]
**Ngày xử lý:** YYYY-MM-DD
**Loại video:** short | long | fly-through/no-dialogue

### GHI CHÚ
[ghi chú lỗi, dữ liệu thiếu, hoặc ghi chú profile kênh nếu có]

### PHÂN TÍCH TRANSCRIPT
[tóm tắt ngắn hoặc "Không có transcript đủ dài."]

### TITLE ĐÃ CHỌN
```text
[title chính để dùng]
```

### TITLE OPTIONS
1. ...
2. ...
3. ...

### ANGLE
[angle]

### DESCRIPTION
```text
[description text thuần để paste YouTube]
```

### TAGS
```text
[tags, <=500 ký tự]
```

### THUMBNAIL TEXT
[3 option]

### FIRST COMMENT
```text
[first comment]
```

### QUALITY CHECK
- File đã lưu: yes
- Description đúng format: yes/no
- Tags <=500 ký tự: yes/no
- Contact block đầy đủ: yes/no
````

Sau khi ghi file, đọc lại file để xác nhận block vừa append có tồn tại. Nếu chưa tồn tại, ghi lại một lần nữa và báo lỗi nếu vẫn thất bại.

## Description cho video không có thoại

Vẫn dùng `youtube-seo-metadata` nhưng truyền `VIDEO_TYPE: fly-through/no-dialogue`.

Vẫn phải truyền `CHANNEL_NAME`. Video không có thoại cũng không được dùng nhầm contact block, hashtag hoặc CTA của kênh khác.

Description nên ngắn hơn, tập trung vào:

- Tên dự án/căn hộ nếu nhận diện được
- View/vị trí/điểm đáng chú ý từ title
- CTA liên hệ cố định
- Hashtag chuẩn

Không dùng các cụm mở đoạn kiểu "Trong video này", "Theo chia sẻ trong video", "Theo nội dung video", hoặc "[Tên kênh] ghi nhận...". Description phải đi thẳng vào thông tin sản phẩm và lý do nên quan tâm.

Không bịa số liệu nếu không có transcript hoặc dữ liệu dự án.

## Xử lý lỗi

### Không lấy được transcript

Không dừng workflow. Tạo output từ title và dữ liệu dự án nếu có.

Trong `GHI CHÚ`, ghi:

```text
Không lấy được transcript hoặc video không có subtitle. Metadata được tạo từ title hiện tại và dữ liệu dự án nhận diện được.
```

### Không tạo được file output

Thử lại theo thứ tự:

1. Kiểm tra folder ngày đã tồn tại chưa.
2. Tạo folder bằng PowerShell `New-Item -ItemType Directory -Force`.
3. Ghi batch bằng UTF-8.
4. Đọc lại file để xác nhận.

Không kết luận hoàn tất nếu chưa đọc lại được file output.

### Không nhận diện được dự án

Vẫn có thể xử lý nếu nội dung thuộc phạm vi của kênh. Viết chung, không gán sai dự án.

### Video nằm ngoài phạm vi nội dung của kênh

Không tạo metadata. Trả lời ngắn:

```text
Video này nằm ngoài phạm vi nội dung đã khai báo cho kênh [CHANNEL_NAME] trong youtube-seo-metadata.
```

### Kênh chưa có profile trong `youtube-seo-metadata`

Không tạo metadata bằng profile kênh khác. Trả lời ngắn:

```text
Chưa có profile kênh cho [CHANNEL_NAME], cần bổ sung vào youtube-seo-metadata trước khi tối ưu để tránh sai CTA/brand/hashtag.
```
