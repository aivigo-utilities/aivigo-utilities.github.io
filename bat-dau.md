---
layout: page
title: Bắt đầu
permalink: /bat-dau/
---

Trang này dành cho developer muốn đóng góp cho các tiện ích của Aivigo hoặc gửi tiện ích của mình.

## Hiện đã có gì

| Đã có | Chưa có |
| --- | --- |
| [Danh mục `marketplace`](https://github.com/aivigo-utilities/marketplace) nhận tiện ích qua pull request | API hoặc bộ công cụ để tiện ích kết nối với Aivigo |
| Repo của bốn tiện ích đầu tiên, mới có phần giới thiệu | Mã nguồn của bốn tiện ích đó |
| [Discussions](https://github.com/orgs/aivigo-utilities/discussions) để hỏi đáp và góp ý | Cách đưa tiện ích vào app Aivigo |

Tiện ích được duyệt sẽ có tên trong danh mục, nhưng **chưa tự hiện trong app Aivigo**. Khi có cách kết nối, chúng tôi sẽ công bố trên blog này.

## Gửi tiện ích của bạn

Tiện ích nằm ở repo public của bạn. Danh mục chỉ lưu một file giới thiệu.

**1. Chuẩn bị repo.** README cần nói rõ tiện ích làm gì, cách chạy, lấy dữ liệu từ đâu và ai bảo trì. Repo phải có license mã nguồn mở.

**2. Fork [`marketplace`](https://github.com/aivigo-utilities/marketplace/fork)**, rồi tạo file giới thiệu từ file mẫu:

```bash
git clone https://github.com/TAI-KHOAN-CUA-BAN/marketplace.git
cd marketplace
git switch -c them-lich-am
cp utilities/_template.yml utilities/lich-am.yml
```

**3. Điền thông tin.** Ví dụ:

```yaml
name: lich-am
title: Lịch âm
description: Xem ngày âm lịch và đổi ngày dương sang ngày âm
category: doi-song # tai-chinh, mua-sam hoặc doi-song
author: tai-khoan-cua-ban
repo: https://github.com/tai-khoan-cua-ban/lich-am
version: 0.1.0
license: Apache-2.0
data_sources:
  - Tự tính trong code, không dùng nguồn ngoài
```

**4. Gửi pull request.** Mỗi pull request chỉ thêm hoặc sửa một tiện ích:

```bash
git add utilities/lich-am.yml
git commit -m "Thêm tiện ích Lịch âm"
git push -u origin them-lich-am
```

Mở fork của bạn trên GitHub và bấm **Compare & pull request**. Admin Aivigo xem code, chạy thử và trả lời ngay trong pull request.

## Tự kiểm tra trước khi gửi

- Một người khác làm theo README là chạy được.
- Không có API key, mật khẩu hay token trong code, kể cả trong các commit cũ.
- Không thu thập dữ liệu người dùng ngoài mục đích đã nêu.
- Đã ghi nguồn dữ liệu và đọc điều khoản của nguồn đó. Nhiều API miễn phí chỉ cho dùng phi thương mại hoặc bắt buộc ghi nguồn.
- Có người chịu trách nhiệm bảo trì.

## Góp cho tiện ích của Aivigo

| Tiện ích | Repo |
| --- | --- |
| Săn deal: theo dõi giá, gợi ý lúc nên mua | [deal-hunter](https://github.com/aivigo-utilities/deal-hunter) |
| Giá vàng: SJC, nhẫn và thế giới trong ngày | [gold-price](https://github.com/aivigo-utilities/gold-price) |
| Thời tiết: hôm nay và 7 ngày tới | [weather](https://github.com/aivigo-utilities/weather) |
| Tử vi hằng ngày | [horoscope](https://github.com/aivigo-utilities/horoscope) |

Trong lúc chưa có mã nguồn, góp ý hữu ích nhất là nguồn dữ liệu đáng tin và tính năng bạn cần. Hãy đăng ở mục [Ideas](https://github.com/orgs/aivigo-utilities/discussions/categories/ideas). Khi có mã nguồn, bạn fork repo, sửa trên bản của mình rồi gửi pull request.

Các repo tiện ích và `marketplace` dùng license Apache-2.0. Đóng góp được merge vào các repo này cũng theo license đó. License không cho phép dùng tên và logo Aivigo.

## Làm sao để sau này dễ đưa vào app

Chuẩn kết nối với Aivigo chưa công bố. Những điểm dưới đây là gợi ý, chưa phải điều kiện duyệt:

- Làm giao diện dạng trang web tĩnh, tải nhanh, không phụ thuộc script từ trang khác.
- Dùng tốt trên màn hình điện thoại rộng 375px.
- Có tiếng Việt rõ ràng.
- Có màn hình khi đang tải, khi chưa có dữ liệu và khi lỗi.
- Tách phần lấy dữ liệu khỏi phần giao diện, để sau này dễ đổi cách kết nối.

Đừng gọi thẳng vào các API của app Aivigo. Đó là API nội bộ, có thể đổi hoặc bị chặn bất cứ lúc nào.

## Sắp tới

1. Đưa mã nguồn các tiện ích đầu tiên lên GitHub.
2. Công bố chuẩn kết nối và một tiện ích mẫu.
3. Mở cổng để developer đưa tiện ích vào app.

Thứ tự có thể thay đổi. Tin mới sẽ có trên blog và ở mục [Announcements](https://github.com/orgs/aivigo-utilities/discussions/categories/announcements).

## Hỏi ở đâu

- Vướng khi làm: [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a)
- Đề xuất tiện ích hoặc tính năng: [Ideas](https://github.com/orgs/aivigo-utilities/discussions/categories/ideas)
- Khoe thứ bạn đã làm: [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell)
