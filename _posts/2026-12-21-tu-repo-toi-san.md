---
layout: post
title: "Từ repo tới sàn: một tiện ích được duyệt như thế nào"
date: 2026-12-21 08:00:00 +0700
---

Bạn đã có tiện ích chạy tốt trên máy. Đây là đường đi của nó tới người dùng Aivigo.

## 1. Được mời

Sàn đang **thử nghiệm kín**. Developer được mời theo từng đợt, ưu tiên người đã có tiện ích chạy được và repo rõ ràng. Hãy giới thiệu dự án của bạn ở [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell), hoặc dưới [bài chào mừng](https://github.com/orgs/aivigo-utilities/discussions/5).

## 2. Gửi bản

Developer được mời gửi tiện ích từ trang Developer của Aivigo: một thư mục trang tĩnh, hoặc repo có máy chủ kèm commit cụ thể. Developer phải đồng ý chính sách developer trước khi gửi.

## 3. Quét tự động

Bản gửi được quét ngay ([chín quy tắc]({% post_url 2026-12-21-quy-tac-bao-mat-va-quet-tu-dong %})). Có lỗi chặn thì bạn nhận danh sách lỗi để sửa, chưa tới người duyệt.

## 4. Người duyệt đọc code và dùng thử

Người duyệt:

- đọc code ở đúng commit được gửi;
- xem quyền và host mới so với bản đang chạy;
- **mở thử** bản chưa phát hành trong môi trường riêng, dữ liệu thử không chạm tới người dùng thật;
- đi qua danh sách kiểm: chạy đúng như mô tả, giao diện ổn trên điện thoại và chế độ tối, ghi nguồn dữ liệu, không thu thập thừa.

Tiện ích gửi thông báo hoặc thu Credit cần **hai người** duyệt.

## 5. Lên sàn từ từ

Bản được duyệt có thể mở cho một phần người dùng trước, rồi tăng dần. Có lỗi thì quay lại bản cũ ngay. Người dùng thấy thay đổi trong khoảng nửa phút.

## 6. Sau khi lên sàn

Người dùng đánh giá và báo vi phạm được. Bản đang chạy được quét lại định kỳ. Tiện ích có máy chủ ngừng trả lời quá lâu sẽ tạm dừng cho tới khi chạy lại.

Có câu hỏi về quy trình? Hỏi ở [Discussions](https://github.com/orgs/aivigo-utilities/discussions).
