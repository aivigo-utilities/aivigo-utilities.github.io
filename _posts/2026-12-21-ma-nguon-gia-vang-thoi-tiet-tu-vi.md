---
layout: post
title: "Đã mở mã nguồn Giá vàng, Thời tiết và Tử vi"
date: 2026-12-21 06:15:00 +0700
---

Khi ra mắt, các repo tiện ích mới có README. Hôm nay ba repo đã có code chạy được, kèm test và khung giả lập Aivigo để chạy thử trên máy.

## Ba repo, ba kiểu tiện ích

**[gold-price](https://github.com/aivigo-utilities/gold-price): lấy dữ liệu từ nguồn ngoài.** Lấy bảng giá vàng công khai, lưu tạm 10 phút, và giữ bản gần nhất khi nguồn lỗi. Đây là repo mẫu, nên đọc trước.

**[weather](https://github.com/aivigo-utilities/weather): dữ liệu theo vị trí.** Dự báo hôm nay và các ngày tới, có công cụ để trợ lý trả lời "mai Hà Nội có mưa không?".

**[horoscope](https://github.com/aivigo-utilities/horoscope): tính toán ngay trong code.** Không phụ thuộc nguồn ngoài, hợp để xem một tiện ích gọn nhất trông thế nào.

## Cấu trúc chung

Cả ba có cùng bố cục, nên đọc một repo là hiểu cả ba:

```
aivigo-app.json   khai báo tiện ích
page/             trang: HTML, CSS, JS thường
src/server.ts     máy chủ nhỏ: trang, công cụ cho trợ lý, /health
dev/              khung giả lập Aivigo để chạy thử
test/             test
Dockerfile        đóng gói
```

Chạy thử bất kỳ repo nào:

```bash
npm ci --ignore-scripts
npm run dev     # mở http://localhost:4000
npm test
```

## Góp sức thế nào

- Thấy lỗi hay muốn thêm tính năng: mở issue hoặc gửi pull request vào repo đó.
- Muốn làm một tiện ích mới từ đầu: [deal-hunter](https://github.com/aivigo-utilities/deal-hunter) đang chờ người nhận. Xem thêm [danh sách ý tưởng](https://github.com/orgs/aivigo-utilities/discussions/2).
