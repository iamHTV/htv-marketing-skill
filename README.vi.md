# htv-marketing-skill

[English](README.md) | Tiếng Việt

Chín skill cho AI agent đọc được thư mục `SKILL.md` (ví dụ Claude Code), phục vụ hai luồng việc marketing:

- **SEO website**: lên cụm chủ đề, viết bài, gắn liên kết nội bộ, rồi đăng lên WordPress kèm ảnh và metadata Rank Math.
- **SEO YouTube**: từ link video, kịch bản hoặc dòng dữ liệu trong sheet, tạo title, description, tags, chữ thumbnail và bình luận đầu tiên.

Repo không gắn sẵn website, kênh hay tài khoản nào. Bạn khai báo thông tin của mình trong các file trên máy mà git đã bỏ qua.

## Danh sách skill

| Skill | Dùng khi | Ngôn ngữ |
| --- | --- | --- |
| `topic-cluster-architecture` | Cần quyết định nên có trang nào, trang nào trả lời câu hỏi nào, đăng theo thứ tự nào | [vi](skills/vi/topic-cluster-architecture/SKILL.md) |
| `content-geo` | Cần content brief, bài hoàn chỉnh, audit, hoặc AI Summary Box / Key Takeaways cho một trang | [vi](skills/vi/content-geo/SKILL.md) |
| `semantic-internal-linking` | Đã có trang, cần lên kế hoạch, audit hoặc đặt liên kết nội bộ | [vi](skills/vi/semantic-internal-linking/SKILL.md) |
| `wordpress-post-upload` | Tạo hoặc sửa bài WordPress: tác giả, danh mục, tags, lịch đăng, ảnh, quan hệ JetEngine (tùy chọn) | [en](skills/en/wordpress-post-upload/SKILL.md) · [vi](skills/vi/wordpress-post-upload/SKILL.md) |
| `wordpress-image-upload` | Tối ưu ảnh sang WebP, viết title/alt/caption/mô tả rồi upload | [en](skills/en/wordpress-image-upload/SKILL.md) · [vi](skills/vi/wordpress-image-upload/SKILL.md) |
| `wordpress-rankmath-seo` | Đặt tiêu đề SEO, mô tả và từ khóa chính Rank Math cho bài viết | [en](skills/en/wordpress-rankmath-seo/SKILL.md) · [vi](skills/vi/wordpress-rankmath-seo/SKILL.md) |
| `youtube-optimize-from-link` | Có một hoặc nhiều link YouTube, muốn nhận metadata hoàn chỉnh lưu thành file | [vi](skills/vi/youtube-optimize-from-link/SKILL.md) |
| `youtube-seo-metadata` | Có kịch bản, transcript hoặc title, muốn metadata đúng giọng kênh | [vi](skills/vi/youtube-seo-metadata/SKILL.md) |
| `youtube-sheet-reader` | Dữ liệu video nằm trong Google Sheet, CSV hoặc bảng dán vào chat | [vi](skills/vi/youtube-sheet-reader/SKILL.md) |

Ba skill WordPress có hướng dẫn bằng cả hai ngôn ngữ. Sáu skill còn lại chỉ có tiếng Việt. Các skill YouTube viết metadata tiếng Việt; ví dụ title lấy từ ngành bất động sản, tên dự án đã thay bằng chỗ trống.

## Các skill phối hợp thế nào

```text
Website:  topic-cluster-architecture → content-geo → semantic-internal-linking
          → wordpress-image-upload / wordpress-post-upload / wordpress-rankmath-seo

YouTube:  youtube-optimize-from-link ─┐
                                      ├→ youtube-seo-metadata → title, description, tags, bình luận đầu
          youtube-sheet-reader ───────┘
```

- Mỗi skill website cũng dùng riêng được. Ba skill WordPress dùng chung hồ sơ website nên chỉ cần nhập tài khoản một lần.
- `youtube-optimize-from-link` cần cài kèm `youtube-seo-metadata`. `youtube-sheet-reader` là tùy chọn.

## Cài đặt

1. Clone hoặc tải repo về máy.
2. Sao chép các thư mục skill cần dùng vào thư mục skills của agent. Với Claude Code là `~/.claude/skills/`. Giữ nguyên cả thư mục.

   ```bash
   cp -r skills/vi/wordpress-post-upload ~/.claude/skills/
   ```

   ```powershell
   Copy-Item -Recurse skills\vi\wordpress-post-upload "$HOME\.claude\skills\"
   ```

3. Mỗi skill chỉ cài một ngôn ngữ. Hai bản trùng tên và dùng cùng script.

Yêu cầu của từng nhóm:

| Skill | Cần có |
| --- | --- |
| Nội dung và liên kết | Không cần gì thêm |
| WordPress | Node.js 18+, website WordPress chạy HTTPS, Application Password |
| `wordpress-image-upload` | Thêm Python 3 và Pillow có hỗ trợ WebP |
| `youtube-optimize-from-link` | `yt-dlp`. Dự phòng, không bắt buộc: `defuddle`, và Python với `youtube-transcript-api` |
| `youtube-sheet-reader` | Không cần gì nếu dùng CSV hoặc bảng dán. Apps Script kèm theo cần Google Sheet và dịch vụ YouTube Data API v3 |

## Cấu hình

### WordPress

Chạy từ thư mục gốc của repo, thay key và URL bằng của bạn:

```powershell
node ./skills/vi/wordpress-post-upload/scripts/wp-setup.mjs init --root ./private-wordpress --key blog-a --site https://example.com
```

Lệnh này tạo file env trống và hồ sơ website trong `private-wordpress/`, không dùng mạng. Điền username và Application Password bằng trình soạn thảo trên máy, không dán vào chat. Sau đó kiểm tra kết nối (chỉ đọc):

```powershell
node ./skills/vi/wordpress-post-upload/scripts/wp-setup.mjs check --profile ./private-wordpress/references/sites/blog-a.json
```

Mỗi website thêm mới dùng một key khác. Xem [hướng dẫn đầy đủ](skills/vi/wordpress-post-upload/references/site-setup.md) và file mẫu trống cho [một website](skills/vi/wordpress-post-upload/assets/single-site.env.example) hoặc [nhiều website](skills/vi/wordpress-post-upload/assets/multi-site.env.example).

### YouTube

1. Trong thư mục `youtube-seo-metadata`, sao chép [channel-template.md](skills/vi/youtube-seo-metadata/channels/channel-template.md) thành `channels/<channel-id>.md` và [channel-template-cta.md](skills/vi/youtube-seo-metadata/channels/channel-template-cta.md) thành `channels/<channel-id>-cta.md`.
2. Thay mọi `<...>` bằng thông tin kênh của bạn. Mỗi kênh một cặp file.
3. Tùy chọn: đặt biến môi trường `YOUTUBE_OPTIMIZE_PROJECT_INVENTORY` trỏ tới thư mục dữ liệu dự án hoặc sản phẩm của bạn.
4. Tùy chọn: muốn đổ dữ liệu kênh vào Google Sheet thì làm theo phần Apps Script trong [youtube-sheet-reader](skills/vi/youtube-sheet-reader/SKILL.md).

## Giữ dữ liệu riêng tư

- `.gitignore` đã bỏ qua file `.env` thật, `private-wordpress/`, receipts và profile kênh thật. Không ép git thêm các file này.
- `.gitignore` không lọc file khi bạn tự nén ZIP, và không xóa được mật khẩu đã lỡ commit. Nếu lộ Application Password thì thu hồi ngay.
- Ảnh đã upload lên WordPress có thể xem công khai dù bài còn là bản nháp.

## Cấu trúc

```text
README.md, README.vi.md
skills/
  en/<tên-skill>/      hướng dẫn tiếng Anh
  vi/<tên-skill>/      hướng dẫn tiếng Việt
    SKILL.md           file agent đọc đầu tiên
    references/        chi tiết, chỉ đọc khi cần
    scripts/           script hỗ trợ
    assets/            file mẫu trống
    evals/             prompt mẫu và kết quả mong đợi
    agents/            thông tin hiển thị cho ứng dụng agent
```

Không phải skill nào cũng có đủ các thư mục trên. `youtube-seo-metadata` có thêm `channels/`, `youtube-sheet-reader` có thêm `apps-script/`.

## Kiểm thử

Các bài test dùng dữ liệu giả trên máy, không gọi tới website nào:

```powershell
node --test ./skills/vi/wordpress-post-upload/scripts/wp-api.test.mjs ./skills/vi/wordpress-post-upload/scripts/wp-setup.test.mjs
python -B -m unittest discover -s ./skills/vi/wordpress-image-upload/scripts -p test_optimize_webp.py
```

## Giấy phép

[MIT](LICENSE)
