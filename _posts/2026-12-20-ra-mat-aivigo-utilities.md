---
layout: post
title: "Ra mắt Aivigo Utilities: viết một lần, chạy trong tay người dùng Việt"
---

> **Cập nhật 23/12/2026:** bộ công cụ [app-sdk](https://github.com/aivigo-utilities/app-sdk) đã công khai. Aivigo đang nhận trang tĩnh trước; tiện ích có máy chủ và công cụ cho trợ lý là phần sắp có. Bài đã sửa theo.

8 giờ sáng, chị Lan mở Aivigo trước giờ họp và gõ: *"Giá vàng SJC hôm nay bao nhiêu, có nên mua thêm một chỉ không?"*

Vài giây sau, trợ lý trả lời bằng **giá mua vào, bán ra cập nhật lúc 10:33**, ghi rõ nguồn, kèm một thẻ bảng giá ngay trong khung chat. Chị không phải mở trình duyệt, không phải tìm trang giá vàng, không phải đoán con số mô hình AI "nhớ" từ năm ngoái có còn đúng không.

Thứ tạo ra câu trả lời đó không phải mô hình AI. Đó là một **tiện ích**: vài trăm dòng TypeScript lấy giá mới nhất và đưa cho trợ lý. Và từ hôm nay, bạn cũng viết được những tiện ích như vậy.

![Tiện ích Giá vàng hiện thành thẻ trong chat](/assets/img/gia-vang-the-chat.jpg)

*Tiện ích Giá vàng ở dạng thẻ trong chat, chụp từ khung giả lập Aivigo ngày 21/12/2026.*

## Aivigo Utilities là gì

**Aivigo Utilities** là nơi cộng đồng developer tìm bộ công cụ, hướng dẫn và chỗ hỏi đáp để đưa tiện ích của chính mình tới người dùng Aivigo.

Mỗi tiện ích có thể có hai mặt:

- **Một trang** người dùng mở trên web và app di động, như một ứng dụng nhỏ.
- **Công cụ cho trợ lý AI** (sắp mở cho developer): trợ lý tự gọi khi câu hỏi cần tới, rồi trả lời bằng dữ liệu thật thay vì đoán.

Cùng một đoạn code phục vụ cả ba nơi: web, điện thoại và ngay trong câu trả lời của trợ lý.

## Có gì trong ngày ra mắt

| Có gì | Để làm gì |
| --- | --- |
| Lệnh `aivigo-app` | Tạo tiện ích từ mẫu, chạy thử trên máy, tự quét, gửi phiên bản |
| Khung giả lập Aivigo | Thử sáng/tối, ngôn ngữ, cỡ điện thoại, hộp xin quyền và các lỗi hay gặp |
| Tiện ích mẫu "Ghi chú nhanh" | Lưu dữ liệu và gọi AI, không cần máy chủ |

Tất cả nằm trong một repo: [app-sdk](https://github.com/aivigo-utilities/app-sdk).

Ngoài code, org còn có:

- **[Blog này](/)**: hướng dẫn, kinh nghiệm, tin mới.
- **[Discussions](https://github.com/orgs/aivigo-utilities/discussions)**: hỏi đáp, đề xuất ý tưởng, khoe sản phẩm.
- **[Trang Bắt đầu](/bat-dau/)**: mọi thứ cần để làm tiện ích đầu tiên.

## Vì sao developer nên để mắt tới

**Bạn viết web bình thường.** HTML, CSS, JavaScript cho trang. Công cụ cho trợ lý (sắp có) theo [Model Context Protocol](https://modelcontextprotocol.io), chuẩn mở mà nhiều trợ lý AI đang dùng. Không framework độc quyền, không bước build bắt buộc.

**Chạy thử trọn vẹn trên máy mình.** Bộ công cụ có khung giả lập Aivigo: đổi sáng/tối, ngôn ngữ, cỡ điện thoại, và xem tiện ích gọi những gì. Không cần tài khoản, không cần khóa API của Aivigo.

**AI và lưu trữ có sẵn.** Tiện ích gọi AI và lưu dữ liệu người dùng qua Aivigo, sau khi người dùng đồng ý. Bạn không phải trả tiền máy chủ AI hay dựng database chỉ để lưu vài ghi chú.

**Người dùng được bảo vệ, nên họ dám cài.** Tiện ích không nhận email hay tài khoản của họ, và chỉ biết tên hiển thị khi họ cho phép. Mọi bản gửi đều được quét và có người đọc code trước khi lên sàn.

**Code vẫn là của bạn.** Bộ công cụ và tiện ích mẫu dùng Apache-2.0; tiện ích bạn làm từ mẫu là của bạn.

## Bắt đầu trong 5 phút

```bash
git clone https://github.com/aivigo-utilities/app-sdk.git
node app-sdk/cli/aivigo-app.mjs init tien-ich-cua-toi
node app-sdk/cli/aivigo-app.mjs dev tien-ich-cua-toi
```

Mở `http://localhost:4000`: tiện ích mẫu "Ghi chú nhanh" chạy trong khung giả lập Aivigo. Sửa file rồi lưu, trang tự tải lại. Ảnh dưới là một tiện ích của Aivigo trong khung giả lập:

![Tiện ích Giá vàng trong khung giả lập Aivigo](/assets/img/gia-vang-sang-may-tinh.jpg)

## Tiếp theo là gì

Sàn tiện ích đang **mở theo lời mời**: chúng tôi mời developer theo từng đợt để cùng hoàn thiện quy trình trước khi mở rộng. Muốn có tên trong đợt đầu?

1. Đọc [trang Bắt đầu](/bat-dau/) và làm thử một tiện ích.
2. Nhắn Aivigo ở mục **Trợ giúp** trong app, kèm ý tưởng và email đăng nhập của bạn.
3. Chưa có ý tưởng? Xem [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2), hoặc chào mọi người trên [Discussions](https://github.com/orgs/aivigo-utilities/discussions/5).

Hẹn gặp tiện ích đầu tiên của bạn. 🚀
