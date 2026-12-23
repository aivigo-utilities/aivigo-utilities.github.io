---
layout: page
title: Bắt đầu
permalink: /bat-dau/
---

Trang này dành cho developer muốn làm tiện ích chạy trong Aivigo: trên web, trong app điện thoại và ngay trong khung chat với trợ lý AI.

## Tiện ích Aivigo là gì

Một trang web nhỏ, một bộ công cụ cho trợ lý AI, hoặc cả hai. Tiện ích gọi AI và lưu dữ liệu qua **App Bridge** của Aivigo, nên bạn không cần thuê máy chủ hay khóa OpenAI, Gemini. Người dùng đồng ý từng quyền trước khi tiện ích dùng tới. Tiện ích không bao giờ biết email của họ, và chỉ biết tên hiển thị khi họ cho phép.

| Dạng | Bạn gửi | Hợp với |
| --- | --- | --- |
| Trang tĩnh | Thư mục HTML, CSS, JS | Ghi chú, máy tính, công cụ dùng AI |
| Có máy chủ (sắp có) | Repo GitHub và một commit | Lấy dữ liệu từ trang khác, công cụ cho trợ lý |

## Bốn bước

1. **Đăng ký** trên trang Developer của Aivigo: tên, logo, mô tả tiện ích và thông tin liên hệ của bạn. Đang mở theo lời mời: nhắn Aivigo ở mục **Trợ giúp** trong app, kèm ý tưởng và email đăng nhập. Chưa có lời mời vẫn làm được bước 2 và 3.
2. **Tạo tiện ích từ mẫu**: tải [app-sdk](https://github.com/aivigo-utilities/app-sdk) rồi chạy `aivigo-app init ten-tien-ich`. Đợt này Aivigo nhận trang tĩnh.
3. **Chạy thử trên máy** trong khung giả lập Aivigo (`aivigo-app dev`): sáng/tối, tiếng Việt và tiếng Anh, màn hình điện thoại.
4. **Gửi phiên bản** trên trang Developer hoặc bằng `aivigo-app submit`. Bộ quét tự động báo kết quả ngay, rồi người của Aivigo đọc code, dùng thử và trả lời.

Chi tiết từng bước, tham chiếu đầy đủ và các lỗi hay gặp: **[Hướng dẫn làm tiện ích Aivigo](/huong-dan/)**.

## Tự kiểm trước khi gửi

- Không có khóa, mật khẩu, token hay file `.env`, kể cả trong lịch sử commit.
- Không script hay `style="…"` viết thẳng trong HTML, không tải code từ trang khác, không `eval`.
- Dùng tốt ở màn hình 375px; có trạng thái đang tải, trống, lỗi và hết lượt AI.
- Tiếng Việt rõ ràng; `<html lang="vi">`.
- Chỉ xin quyền thật sự dùng.
- Ghi rõ nguồn dữ liệu và đã đọc điều khoản của nguồn đó. Nhiều API miễn phí chỉ cho dùng phi thương mại hoặc bắt buộc ghi nguồn.
- Không link, mã QR hay cổng thu tiền: tiện ích Aivigo chỉ dùng Credit Aivigo.

## Hỏi ở đâu

- Vướng khi làm: [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a)
- Đề xuất tiện ích hoặc tính năng: [Ideas](https://github.com/orgs/aivigo-utilities/discussions/categories/ideas)
- Khoe thứ bạn đã làm: [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell)
- Tin mới: [Announcements](https://github.com/orgs/aivigo-utilities/discussions/categories/announcements) và blog này
