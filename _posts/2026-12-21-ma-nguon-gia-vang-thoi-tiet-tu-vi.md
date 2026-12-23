---
layout: post
title: "Ba tiện ích, ba bài học: bên trong Giá vàng, Thời tiết và Tử vi"
date: 2026-12-21 06:15:00 +0700
---

> **Cập nhật 23/12/2026:** Aivigo đang nhận **trang tĩnh** trước; tiện ích có máy chủ và công cụ cho trợ lý là phần **sắp có**. Mã nguồn Giá vàng, Thời tiết và Tử vi chưa công khai. Bài này kể cách chúng được làm; muốn có code chạy ngay, dùng tiện ích mẫu trong [app-sdk](https://github.com/aivigo-utilities/app-sdk).

Cách nhanh nhất để học viết tiện ích không phải đọc tài liệu, mà là xem một tiện ích thật được làm thế nào. Dưới đây là ba tiện ích của Aivigo, mỗi cái dạy một điều khác nhau:

- **Giá vàng:** lấy dữ liệu từ nguồn ngoài mà không làm sập nguồn đó.
- **Thời tiết:** công cụ có tham số, và trợ lý biết hỏi lại khi thiếu.
- **Tử vi:** tiện ích không cần Internet, chỉ cần tính đúng.

Cả ba có chung một bố cục.

## Bố cục chung

```
aivigo-app.json   khai báo: tên, nhóm, công cụ, host được gọi
page/             trang: index.html, app.js, style.css
src/server.ts     máy chủ nhỏ: /app/* (trang), /mcp (công cụ), /health
src/…             phần dữ liệu hoặc tính toán riêng của tiện ích
dev/              khung giả lập Aivigo, chạy ở http://localhost:4000
test/             test bằng node:test, không cần thư viện test ngoài
Dockerfile        đóng gói, chạy bằng user thường, không phải root
```

Phụ thuộc chỉ có hai gói: SDK chính thức của [Model Context Protocol](https://modelcontextprotocol.io) và `zod`. Không framework web, không bundler. TypeScript chạy thẳng bằng Node 24.

## Bài học 1 — Giá vàng: tôn trọng nguồn dữ liệu

Giá vàng lấy bảng giá công khai từ PNJ. Điểm đáng học nằm ở `src/prices.ts`:

- **Lưu tạm 10 phút.** Một nghìn người hỏi trong một phút chỉ tạo một lần gọi nguồn.
- **Giữ bản gần nhất khi nguồn lỗi.** Người dùng thấy giá của 15 phút trước, kèm giờ cập nhật, thay vì trang trắng.
- **Trả kèm `updated_at` và `source`.** Trợ lý nói được "theo PNJ, lúc 10:33", chứ không nói chung chung "giá hiện tại".

Trang cũng làm tốt việc của nó: đổi đơn vị lượng/chỉ, hai thẻ lớn cho SJC và nhẫn trơn, bảng chi tiết cho vàng nữ trang.

![Trang Giá vàng](/assets/img/gia-vang-sang-may-tinh.jpg)

## Bài học 2 — Thời tiết: dạy trợ lý hỏi lại

Tiện ích này dự báo hiện tại và 7 ngày tới cho các tỉnh, thành Việt Nam, lấy từ dịch vụ thời tiết của Na Uy (MET Norway). Hãy để ý mô tả công cụ `get_weather`:

> *"…Use it when the user asks about the weather or rain in Vietnam. Ask which city if the user has not said."*

Câu cuối là một mẹo nhỏ mà hiệu quả. Người dùng hỏi "mai có mưa không?" mà không nói ở đâu, trợ lý sẽ hỏi lại thay vì đoán bừa là Hà Nội. **Mô tả công cụ là nơi bạn dạy trợ lý cách dùng tiện ích của mình.**

Tiện ích này cũng khai báo đúng một host trong `egress`: `api.met.no`. Không khai thì không gọi được, kể cả khi code có lỗi hay bị chèn mã.

## Bài học 3 — Tử vi: không Internet vẫn hữu ích

Tử vi không có `egress` nào. Mọi thứ được tính ngay trong code: ngày âm lịch, Can Chi của ngày, tháng, năm, ngày và giờ hoàng đạo, tuổi hợp hay xung.

Không phụ thuộc nguồn ngoài nghĩa là không bao giờ "nguồn lỗi", không vướng điều khoản dữ liệu, phản hồi tức thì. Nếu bạn đang tìm ý tưởng đầu tay, **tiện ích tính toán** (lương net, lãi vay, đổi đơn vị) là lựa chọn an toàn nhất.

Mô tả công cụ `get_day` cũng có một chi tiết đáng học: *"Folk belief, for reference only."* Trợ lý nhờ đó trình bày kết quả như tham khảo, không như lời phán.

## Đến lượt bạn

Tiện ích tính toán như Tử vi làm được ngay ở dạng trang tĩnh, không cần máy chủ:

```bash
git clone https://github.com/aivigo-utilities/app-sdk.git
node app-sdk/cli/aivigo-app.mjs init tien-ich-cua-toi
node app-sdk/cli/aivigo-app.mjs dev tien-ich-cua-toi
```

Mở `http://localhost:4000`, đổi "Nơi mở" sang **Thẻ trong chat** và bật khung điện thoại để thấy cùng một trang thích nghi ra sao.

- 📖 **Làm từng bước:** [Hướng dẫn làm tiện ích Aivigo](/huong-dan/).
- ✨ **Biết nguồn giá vàng thế giới có điều khoản rõ ràng?** Đề xuất ở [Ideas](https://github.com/orgs/aivigo-utilities/discussions/categories/ideas).
- 🛒 **Cần ý tưởng?** Xem [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2).
