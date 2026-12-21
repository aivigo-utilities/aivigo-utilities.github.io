---
layout: post
title: "Ba tiện ích, ba bài học: đọc code Giá vàng, Thời tiết và Tử vi"
date: 2026-12-21 06:15:00 +0700
---

Cách nhanh nhất để học viết tiện ích không phải đọc tài liệu, mà là đọc một tiện ích đang chạy. Chúng tôi đã mở mã nguồn ba tiện ích, chọn có chủ đích để mỗi cái dạy một điều khác nhau:

- **Giá vàng:** lấy dữ liệu từ nguồn ngoài mà không làm sập nguồn đó.
- **Thời tiết:** công cụ có tham số, và trợ lý biết hỏi lại khi thiếu.
- **Tử vi:** tiện ích không cần Internet, chỉ cần tính đúng.

Cả ba có chung một bố cục, nên đọc xong một cái là đọc được cả ba.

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

[gold-price](https://github.com/aivigo-utilities/gold-price) lấy bảng giá công khai từ PNJ. Điểm đáng học nằm ở `src/prices.ts`:

- **Lưu tạm 10 phút.** Một nghìn người hỏi trong một phút chỉ tạo một lần gọi nguồn.
- **Giữ bản gần nhất khi nguồn lỗi.** Người dùng thấy giá của 15 phút trước, kèm giờ cập nhật, thay vì trang trắng.
- **Trả kèm `updated_at` và `source`.** Trợ lý nói được "theo PNJ, lúc 10:33", chứ không nói chung chung "giá hiện tại".

Trang cũng làm tốt việc của nó: đổi đơn vị lượng/chỉ, hai thẻ lớn cho SJC và nhẫn trơn, bảng chi tiết cho vàng nữ trang.

![Trang Giá vàng](/assets/img/gia-vang-sang-may-tinh.jpg)

## Bài học 2 — Thời tiết: dạy trợ lý hỏi lại

[weather](https://github.com/aivigo-utilities/weather) dự báo hiện tại và 7 ngày tới cho các tỉnh, thành Việt Nam, lấy từ dịch vụ thời tiết của Na Uy (MET Norway). Hãy để ý mô tả công cụ `get_weather`:

> *"…Use it when the user asks about the weather or rain in Vietnam. Ask which city if the user has not said."*

Câu cuối là một mẹo nhỏ mà hiệu quả. Người dùng hỏi "mai có mưa không?" mà không nói ở đâu, trợ lý sẽ hỏi lại thay vì đoán bừa là Hà Nội. **Mô tả công cụ là nơi bạn dạy trợ lý cách dùng tiện ích của mình.**

Tiện ích này cũng khai báo đúng một host trong `egress`: `api.met.no`. Không khai thì không gọi được, kể cả khi code có lỗi hay bị chèn mã.

## Bài học 3 — Tử vi: không Internet vẫn hữu ích

[horoscope](https://github.com/aivigo-utilities/horoscope) không có `egress` nào. Mọi thứ được tính ngay trong code: ngày âm lịch, Can Chi của ngày, tháng, năm, ngày và giờ hoàng đạo, tuổi hợp hay xung.

Không phụ thuộc nguồn ngoài nghĩa là không bao giờ "nguồn lỗi", không vướng điều khoản dữ liệu, phản hồi tức thì. Nếu bạn đang tìm ý tưởng đầu tay, **tiện ích tính toán** (lương net, lãi vay, đổi đơn vị) là lựa chọn an toàn nhất.

Mô tả công cụ `get_day` cũng có một chi tiết đáng học: *"Folk belief, for reference only."* Trợ lý nhờ đó trình bày kết quả như tham khảo, không như lời phán.

## Chạy cả ba trong 3 phút

```bash
for r in gold-price weather horoscope; do
  git clone -q https://github.com/aivigo-utilities/$r.git
done
cd horoscope && npm ci --ignore-scripts && npm run dev
```

Thử đổi "Nơi mở" sang **Thẻ trong chat** và "Chiều rộng" sang **Điện thoại** trong khung giả lập để thấy cùng một trang thích nghi ra sao.

## Đến lượt bạn

- 🐛 **Tìm thấy lỗi?** Mở issue ở repo tương ứng.
- ✨ **Muốn thêm tính năng?** Giá vàng thế giới vẫn đang thiếu vì chưa có nguồn phù hợp. Biết nguồn tốt, hãy đề xuất.
- 🛒 **Muốn viết từ đầu?** [deal-hunter](https://github.com/aivigo-utilities/deal-hunter) mới có README và đang chờ người nhận. Bình luận "Mình nhận" ở [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2).
