---
layout: post
title: "Bên trong phòng duyệt: điều gì xảy ra sau khi bạn bấm Gửi"
date: 2026-12-21 08:00:00 +0700
---

Bạn bấm **Gửi**. Rồi sao nữa?

Với nhiều chợ ứng dụng, đó là lúc bắt đầu chờ đợi trong im lặng. Vài ngày sau, một email từ chối chung chung, không rõ lý do. Chúng tôi muốn làm khác: bạn biết tiện ích của mình đang ở đâu, ai đang xem, và họ kiểm tra những gì.

Bài này mở cửa phòng duyệt.

## Chặng 0: Được mời

Sàn tiện ích đang **mở theo lời mời**. Chúng tôi mời developer theo từng đợt, để mỗi bản gửi được chăm chút và quy trình được mài giũa trước khi mở rộng.

Cách xin lời mời: nhắn Aivigo ở mục **Trợ giúp** trong app, kèm ý tưởng và email đăng nhập của bạn. Sẽ dễ hình dung hơn nếu bạn:

- Đã có bản chạy được trong khung giả lập của [app-sdk](https://github.com/aivigo-utilities/app-sdk).
- Đã đăng ở [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell) với ảnh chụp và một câu nói tiện ích giúp được gì.
- Hoặc đã nhận một việc trong [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2).

Khi được mời, bạn đọc và đồng ý **chính sách developer** trước lần gửi đầu tiên.

## Chặng 1: Gửi bản

Từ trang Developer của Aivigo, bạn gửi tiện ích. Hiện Aivigo nhận trang tĩnh; dạng có máy chủ là phần sắp có:

| Dạng | Gửi gì | Hợp với |
| --- | --- | --- |
| **Trang tĩnh** | Thư mục gồm `aivigo-app.json` và các file trang | Ghi chú, máy tính, công cụ viết dùng AI |
| **Có máy chủ** (sắp có) | Link repo và **một commit cụ thể** | Tiện ích lấy dữ liệu ngoài, có công cụ cho trợ lý |

Với trang tĩnh, Aivigo giữ và phục vụ đúng các file bạn đã gửi. Với tiện ích có máy chủ, bạn gửi commit chứ không gửi branch, vì branch thay đổi còn commit thì không. **Thứ được duyệt chính là thứ người dùng dùng**, không ai đổi được sau lưng người duyệt.

## Chặng 2: Quét tự động (vài giây)

Bản gửi được quét ngay ([9 thứ bộ quét tìm]({% post_url 2026-12-21-quy-tac-bao-mat-va-quet-tu-dong %})). Có lỗi chặn thì dừng ở đây: bạn nhận danh sách lỗi cụ thể, từng file, từng dòng, sửa rồi gửi lại. Không người duyệt nào phải tốn thời gian cho một bản còn sót khóa API.

## Chặng 3: Người duyệt vào việc

Đây là phần máy không làm thay được. Người duyệt có trong tay:

**Bảng so quyền.** Bản này xin những quyền gì, gọi những host nào, có công cụ nào **mới** so với bản đang chạy? Một bản cập nhật "sửa lỗi giao diện" mà tự dưng xin thêm quyền gửi thông báo sẽ bị hỏi lại ngay.

**Từng file code** của đúng bản được gửi.

**Nút "Mở thử".** Bản chưa phát hành chạy trong một giờ, ở một địa chỉ riêng không đoán được, với cùng lớp bảo vệ như bản thật. Dữ liệu lưu thử và AI mẫu không chạm tới người dùng nào. Người duyệt dùng tiện ích như một người dùng thật.

**Danh sách kiểm 8 điểm.** Bản chỉ được duyệt khi người duyệt xác nhận đủ cả tám:

| # | Người duyệt xác nhận |
| --- | --- |
| 1 | Đã đọc code |
| 2 | Đã mở thử trang và dùng như người dùng thật |
| 3 | Dùng tốt trên điện thoại |
| 4 | Có màn hình khi đang tải, khi trống và khi lỗi |
| 5 | Tiếng Việt rõ ràng, tự nhiên |
| 6 | Trung thực: làm đúng như mô tả, mô tả công cụ không "dụ" trợ lý gọi khi không cần |
| 7 | Chỉ xin quyền thật sự cần |
| 8 | Không có thu tiền mặt |

## Hai người duyệt cho việc nhạy cảm

Tiện ích **gửi thông báo** hoặc **thu Credit** của người dùng cần **hai người duyệt độc lập**. Hai thứ đó chạm trực tiếp tới sự chú ý và hạn mức của người dùng, nên đáng được kiểm tra hai lần.

## Chặng 4: Lên sàn từ từ

Được duyệt chưa có nghĩa là xuất hiện với tất cả mọi người ngay lập tức:

```
Bản 1.1.0 được duyệt
  → mở cho 10% người dùng
  → theo dõi: lỗi, đánh giá, báo vi phạm
  → 50% → 100%
```

Có vấn đề? **Quay lại bản trước** trong một thao tác. Người dùng thấy thay đổi sau khoảng 30 giây.

## Sau khi lên sàn

- ⭐ **Người dùng đánh giá** và **báo vi phạm** được.
- 🔁 **Bản đang chạy được quét lại hằng tuần**, vì lỗ hổng mới trong thư viện được phát hiện mỗi ngày.
- ⏸️ Tiện ích có máy chủ **không phản hồi 7 ngày** sẽ tạm dừng cho tới khi chạy lại.
- 🚫 Vi phạm thì có cảnh cáo, gỡ tiện ích, và với vi phạm nghiêm trọng là khóa tài khoản developer.

## Mẹo để được duyệt nhanh

1. **Trả lời trước câu hỏi của người duyệt** trong ghi chú "có gì mới": làm gì, dữ liệu từ đâu, lưu gì, vì sao cần từng quyền.
2. **Mỗi bản gửi làm một việc.** Bản "thêm tính năng X" dễ duyệt hơn bản "thêm X, sửa Y, đổi Z, nâng 12 thư viện".
3. **Ghi chú thay đổi rõ ràng**, nhất là khi xin thêm quyền hay host.
4. **Tự chạy khung giả lập ở cả 8 tổ hợp** sáng/tối × máy tính/điện thoại × trang/thẻ.

Sẵn sàng? Bắt đầu từ [trang Bắt đầu](/bat-dau/).
