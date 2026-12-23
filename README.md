# Blog Aivigo Utilities

**Mã nguồn của [aivigo-utilities.github.io](https://aivigo-utilities.github.io/): blog và trang hướng dẫn cho developer làm tiện ích Aivigo.**

[![Trang web](https://img.shields.io/badge/trang-aivigo--utilities.github.io-0A7EA4)](https://aivigo-utilities.github.io/)
[![Jekyll](https://img.shields.io/badge/Jekyll-GitHub%20Pages-CC0000?logo=jekyll&logoColor=white)](https://docs.github.com/pages/setting-up-a-github-pages-site-with-jekyll)
[![Giao diện: minima](https://img.shields.io/badge/giao%20di%E1%BB%87n-minima-555)](https://github.com/jekyll/minima)

Blog chạy bằng [GitHub Pages](https://pages.github.com/) với Jekyll và giao diện minima. Mỗi commit lên nhánh `main` tự dựng lại trang trong khoảng một phút. Không có bước build hay CI riêng.

## Mục lục

- [Có gì trên blog](#có-gì-trên-blog)
- [Viết bài mới](#viết-bài-mới)
- [Chạy thử trên máy](#chạy-thử-trên-máy)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Quy ước nội dung](#quy-ước-nội-dung)
- [Đóng góp](#đóng-góp)

## Có gì trên blog

| Trang | Nội dung |
| --- | --- |
| [Trang chủ](https://aivigo-utilities.github.io/) | Danh sách bài viết |
| [Bắt đầu](https://aivigo-utilities.github.io/bat-dau/) | Mọi thứ cần để làm tiện ích đầu tiên |
| [Hướng dẫn](https://aivigo-utilities.github.io/huong-dan/) | Từng bước, tham chiếu đầy đủ và các lỗi hay gặp |
| [Bài viết](https://aivigo-utilities.github.io/) | Giới thiệu, hướng dẫn kỹ thuật, quy trình duyệt, kinh nghiệm chọn nguồn dữ liệu |
| [Feed](https://aivigo-utilities.github.io/feed.xml) | RSS/Atom để theo dõi bài mới |

## Viết bài mới

### Trên GitHub, không cần cài gì

1. Mở thư mục [`_posts`](_posts), bấm **Add file → Create new file**.
2. Đặt tên theo dạng `YYYY-MM-DD-ten-bai.md`, ví dụ `2026-12-25-tien-ich-ty-gia.md`. Phần sau ngày thành đường dẫn của bài, nên dùng chữ thường không dấu, nối bằng gạch ngang.
3. Mở đầu file bằng khối thông tin, rồi viết nội dung bằng Markdown:

```markdown
---
layout: post
title: "Tiêu đề bài: ngắn, cụ thể, gợi tò mò"
date: 2026-12-25 08:00:00 +0700
---

Đoạn mở đầu: một tình huống thực tế, nói ngay người đọc được gì.

## Mục đầu tiên

Nội dung…
```

4. Bấm **Commit changes**. Khoảng một phút sau bài hiện trên blog.

> **Lưu ý về `date`:** bài có ngày giờ ở tương lai sẽ **không hiện** cho tới khi trang được dựng lại sau thời điểm đó. Luôn ghi múi giờ `+0700`.

### Ảnh

Đặt ảnh trong [`assets/img/`](assets/img), tên chữ thường không dấu, rồi chèn:

```markdown
![Mô tả ảnh cho người không xem được ảnh](/assets/img/ten-anh.jpg)

*Chú thích ảnh, nằm ở dòng riêng.*
```

Ảnh chụp màn hình nên cắt sát phần cần xem, rộng tối đa khoảng 1000 px, định dạng JPG.

### Liên kết giữa các bài

Dùng `post_url` để Jekyll báo lỗi khi bài đích bị đổi tên, thay vì để link hỏng:

```markdown
[Chín quy tắc bảo mật]({% post_url 2026-12-21-quy-tac-bao-mat-va-quet-tu-dong %})
```

### Trang tĩnh

Trang không theo ngày (như [Bắt đầu](bat-dau.md)) nằm ở thư mục gốc, dùng `layout: page` và một `permalink`. Trang có `title` tự hiện trên thanh điều hướng.

## Chạy thử trên máy

Cách nhanh nhất là Docker, dùng đúng bộ Jekyll của GitHub Pages:

```bash
git clone https://github.com/aivigo-utilities/aivigo-utilities.github.io.git
cd aivigo-utilities.github.io
docker run --rm -v "$PWD":/srv/jekyll -p 4000:4000 jekyll/jekyll:pages jekyll serve --host 0.0.0.0
```

Mở <http://localhost:4000>. Trang tự dựng lại khi bạn sửa file. Chỉ kiểm tra bài có dựng được không:

```bash
docker run --rm -v "$PWD":/srv/jekyll jekyll/jekyll:pages jekyll build
```

Lần chạy đầu mất vài phút để tải image. Thư mục `_site/` sinh ra khi dựng, đừng commit nó.

## Cấu trúc thư mục

```
_config.yml           tên, mô tả, giao diện, ngôn ngữ của blog
index.md              trang chủ
bat-dau.md            trang Bắt đầu (/bat-dau/)
huong-dan.md          trang Hướng dẫn (/huong-dan/)
_posts/               bài viết, mỗi bài một file YYYY-MM-DD-ten-bai.md
_includes/header.html phần đầu trang có logo Aivigo (bản sửa từ minima 2.5.1)
assets/main.scss      CSS thêm cho minima
assets/aivigo-logo.png
assets/img/           ảnh trong bài
favicon.ico
```

Muốn đổi giao diện, sửa `assets/main.scss` hoặc chép thêm file từ [minima](https://github.com/jekyll/minima) vào `_includes/` hay `_layouts/` rồi sửa bản chép.

## Quy ước nội dung

Blog là nơi công khai, ai cũng đọc được. Trước khi đăng:

- **Chỉ nói những gì developer cần:** chuẩn kết nối, code tiện ích, cách chạy thử, quy trình duyệt. Không đưa kiến trúc nội bộ, tên service, tên miền quản trị, địa chỉ máy chủ hay khóa.
- **Đúng với code.** Ví dụ code, tên trường, giới hạn lấy từ repo thật; kết quả mẫu là kết quả đã chạy thật.
- **Không hứa trước.** Tính năng chưa có thì ghi "sắp có"; không nêu con số Credit thưởng chưa được công bố.
- **Ví dụ giả định thì nói rõ** ("Hãy hình dung…"), không kể như chuyện đã xảy ra.
- **Tiếng Việt tự nhiên**, câu ngắn. Thuật ngữ kỹ thuật giữ nguyên tiếng Anh khi đó là tên trong code.
- **Cuối bài có bước tiếp theo:** link tới bài liên quan, repo, hoặc chuyên mục Discussions phù hợp.

## Đóng góp

Thấy lỗi chính tả, link hỏng, hay ví dụ không còn đúng? Fork repo, sửa, rồi gửi pull request. Muốn viết bài khách, ví dụ chia sẻ cách bạn làm một tiện ích, hãy đề xuất trước ở [Discussions](https://github.com/orgs/aivigo-utilities/discussions).

Mã nguồn các tiện ích nằm ở những repo riêng của org [aivigo-utilities](https://github.com/aivigo-utilities).
