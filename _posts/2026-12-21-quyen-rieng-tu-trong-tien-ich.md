---
layout: post
title: "Quyền riêng tư: tiện ích không biết người dùng là ai"
date: 2026-12-21 07:30:00 +0700
---

Người dùng chỉ dám cài tiện ích của cộng đồng khi họ chắc dữ liệu của mình an toàn. Vì vậy, quyền riêng tư được đưa vào cách Aivigo kết nối với tiện ích ngay từ đầu, chứ không chỉ nằm trong điều khoản.

## Tiện ích không nhận tên, email hay mã người dùng

Khi trợ lý gọi công cụ của tiện ích, lời gọi chỉ mang **tham số của công cụ**: không tên, email, cookie hay token của người dùng. Nếu câu hỏi chứa dữ liệu nhạy cảm đã được che (như số điện thoại), dữ liệu đó vẫn được che khi gửi đi.

Khi trang tiện ích cần biết "đây là cùng một người" (để lưu ghi chú chẳng hạn), mỗi người có **một mã riêng cho từng tiện ích**. Hai tiện ích khác nhau không thể ghép mã để nhận ra cùng một người. Quyền `profile.basic`, nếu tiện ích xin và người dùng đồng ý, chỉ cho biết tên hiển thị.

## Hỏi trước, hỏi lại khi đổi

- Tiện ích xin quyền (lưu dữ liệu, gửi thông báo, dùng AI) thì người dùng được hỏi **một lần** trước khi dùng.
- Bản mới xin **thêm** quyền thì người dùng được hỏi lại.
- Người dùng gỡ tiện ích ở trang của nó bất cứ lúc nào.

## Gỡ là xóa

Khi người dùng gỡ tiện ích hoặc xóa tài khoản Aivigo, tiện ích được báo để xóa dữ liệu của người đó. Nếu tiện ích chưa phản hồi, Aivigo thử lại trong vài ngày.

## Developer cần làm gì

- Chỉ xin quyền thật sự cần.
- Không thu thập dữ liệu ngoài mục đích đã nêu trong README.
- Xử lý sự kiện xóa dữ liệu khi tiện ích có máy chủ lưu dữ liệu riêng.
- Không cố nhận diện người dùng qua dấu vết trình duyệt.

Tiện ích vi phạm các điều trên sẽ bị gỡ khỏi sàn.
