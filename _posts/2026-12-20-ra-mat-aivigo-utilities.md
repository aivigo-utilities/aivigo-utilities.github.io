---
layout: post
title: "Ra mắt Aivigo Utilities: viết một lần, chạy trong tay người dùng Việt"
---

8 giờ sáng, chị Lan mở Aivigo trước giờ họp và gõ: *"Giá vàng SJC hôm nay bao nhiêu, có nên mua thêm một chỉ không?"*

Vài giây sau, trợ lý trả lời bằng **giá mua vào, bán ra cập nhật lúc 10:33**, ghi rõ nguồn, kèm một thẻ bảng giá ngay trong khung chat. Chị không phải mở trình duyệt, không phải tìm trang giá vàng, không phải đoán con số mô hình AI "nhớ" từ năm ngoái có còn đúng không.

Thứ tạo ra câu trả lời đó không phải mô hình AI. Đó là một **tiện ích**: vài trăm dòng TypeScript lấy giá mới nhất và đưa cho trợ lý. Và từ hôm nay, bạn cũng viết được những tiện ích như vậy.

![Tiện ích Giá vàng hiện thành thẻ trong chat](/assets/img/gia-vang-the-chat.jpg)

*Tiện ích Giá vàng ở dạng thẻ trong chat, chụp từ khung giả lập Aivigo ngày 21/12/2026.*

## Aivigo Utilities là gì

**Aivigo Utilities** là nơi Aivigo mở mã nguồn các tiện ích của mình, để cộng đồng developer cùng làm, cùng sửa, và đưa tiện ích của chính mình tới người dùng Aivigo.

Mỗi tiện ích có thể có hai mặt:

- **Một trang** người dùng mở trên web và app di động, như một ứng dụng nhỏ.
- **Công cụ cho trợ lý AI**: trợ lý tự gọi khi câu hỏi cần tới, rồi trả lời bằng dữ liệu thật thay vì đoán.

Cùng một đoạn code phục vụ cả ba nơi: web, điện thoại và ngay trong câu trả lời của trợ lý.

## Có gì trong ngày ra mắt

| Repo | Tiện ích | Bạn học được gì từ nó |
| --- | --- | --- |
| [gold-price](https://github.com/aivigo-utilities/gold-price) | Giá vàng SJC, nhẫn trơn, nữ trang | **Repo mẫu**: lấy dữ liệu ngoài, lưu tạm, giữ bản cũ khi nguồn lỗi |
| [weather](https://github.com/aivigo-utilities/weather) | Thời tiết hiện tại và 7 ngày tới | Công cụ có tham số địa điểm, trợ lý tự hỏi lại khi thiếu |
| [horoscope](https://github.com/aivigo-utilities/horoscope) | Âm lịch, Can Chi, ngày giờ hoàng đạo | Tiện ích không cần nguồn ngoài, chỉ tính toán |
| [deal-hunter](https://github.com/aivigo-utilities/deal-hunter) | Săn deal, báo khi giảm giá | **Còn trống, đang chờ bạn viết** |

Ngoài code, org còn có:

- **[Blog này](/)**: hướng dẫn, kinh nghiệm, tin mới.
- **[Discussions](https://github.com/orgs/aivigo-utilities/discussions)**: hỏi đáp, đề xuất ý tưởng, khoe sản phẩm.
- **[Trang Bắt đầu](/bat-dau/)**: mọi thứ cần để làm tiện ích đầu tiên.

## Vì sao developer nên để mắt tới

**Bạn viết web bình thường.** HTML, CSS, JavaScript cho trang. Công cụ cho trợ lý theo [Model Context Protocol](https://modelcontextprotocol.io), chuẩn mở mà nhiều trợ lý AI đang dùng. Không framework độc quyền, không bước build bắt buộc.

**Chạy thử trọn vẹn trên máy mình.** Mỗi repo có khung giả lập Aivigo: đổi sáng/tối, ngôn ngữ, cỡ điện thoại, và xem tiện ích gọi những gì. Không cần tài khoản, không cần khóa API của Aivigo.

**AI và lưu trữ có sẵn.** Tiện ích gọi AI và lưu dữ liệu người dùng qua Aivigo, sau khi người dùng đồng ý. Bạn không phải trả tiền máy chủ AI hay dựng database chỉ để lưu vài ghi chú.

**Người dùng được bảo vệ, nên họ dám cài.** Tiện ích không nhận tên, email hay mã người dùng. Mọi bản gửi đều được quét và có người đọc code trước khi lên sàn.

**Code vẫn là của bạn.** Các repo mẫu dùng Apache-2.0; tiện ích của bạn nằm ở repo của bạn.

## Bắt đầu trong 5 phút

```bash
git clone https://github.com/aivigo-utilities/gold-price.git
cd gold-price
npm ci --ignore-scripts
npm run dev
```

Mở `http://localhost:4000`, bạn sẽ thấy đúng giao diện ở ảnh dưới, chạy bằng dữ liệu thật:

![Tiện ích Giá vàng trong khung giả lập Aivigo](/assets/img/gia-vang-sang-may-tinh.jpg)

## Tiếp theo là gì

Sàn tiện ích đang **thử nghiệm kín**: chúng tôi mời developer theo từng đợt để cùng hoàn thiện quy trình trước khi mở rộng. Muốn có tên trong đợt đầu?

1. Đọc [trang Bắt đầu](/bat-dau/) và làm thử một tiện ích.
2. Giới thiệu bản thân và ý tưởng dưới [bài chào mừng trên Discussions](https://github.com/orgs/aivigo-utilities/discussions/5).
3. Hoặc nhận ngay một việc trong [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2). `deal-hunter` đang chờ người đầu tiên.

Hẹn gặp bạn trong pull request đầu tiên. 🚀
