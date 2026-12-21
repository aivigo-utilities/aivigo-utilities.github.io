---
layout: post
title: "Tiện ích Aivigo là gì, và vì sao developer nên quan tâm"
date: 2026-12-21 06:00:00 +0700
---

Hỏi trợ lý Aivigo "giá vàng hôm nay bao nhiêu?", câu trả lời không đến từ trí nhớ của mô hình AI mà từ một **tiện ích**: một chương trình nhỏ lấy giá mới nhất rồi đưa cho trợ lý. Bài này giải thích tiện ích là gì và vì sao chúng tôi mở nó cho cộng đồng.

## Một tiện ích, hai cách dùng

Mỗi tiện ích Aivigo có thể gồm:

- **Một trang:** người dùng mở trên trang Tiện ích của web và app di động, như một ứng dụng nhỏ.
- **Công cụ cho trợ lý:** trợ lý AI tự gọi khi câu hỏi cần tới, rồi trả lời bằng dữ liệu thật. Trang của tiện ích cũng có thể hiện thành thẻ ngay trong câu trả lời.

Một tiện ích có thể chỉ có trang, chỉ có công cụ, hoặc có cả hai.

## Vì sao nên làm tiện ích cho Aivigo

- **Viết bằng công nghệ web quen thuộc.** HTML, CSS, JavaScript; công cụ cho trợ lý theo chuẩn mở [Model Context Protocol](https://modelcontextprotocol.io). Không phải học framework riêng.
- **Một lần viết, chạy ở ba nơi:** web, app di động và trong chat.
- **Không phải lo AI và lưu trữ.** Tiện ích gọi AI và lưu dữ liệu qua Aivigo, sau khi người dùng đồng ý.
- **Chạy thử trọn vẹn trên máy mình**, không cần tài khoản hay khóa của Aivigo.
- **Code vẫn là của bạn.** Các repo mẫu dùng Apache-2.0.

## Hiện có những tiện ích nào

| Tiện ích | Repo | Trạng thái |
| --- | --- | --- |
| Giá vàng | [gold-price](https://github.com/aivigo-utilities/gold-price) | Có code, là repo mẫu |
| Thời tiết | [weather](https://github.com/aivigo-utilities/weather) | Có code |
| Tử vi | [horoscope](https://github.com/aivigo-utilities/horoscope) | Có code |
| Săn deal | [deal-hunter](https://github.com/aivigo-utilities/deal-hunter) | **Đang tìm người viết** |

Sàn tiện ích đang thử nghiệm kín và mời developer theo từng đợt. Muốn tham gia, hãy giới thiệu bản thân dưới [bài chào mừng trên Discussions](https://github.com/orgs/aivigo-utilities/discussions/5).

Bài tiếp theo trong loạt này: cách làm tiện ích đầu tiên từ repo mẫu Giá vàng.
