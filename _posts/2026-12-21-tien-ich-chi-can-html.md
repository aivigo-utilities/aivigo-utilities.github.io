---
layout: post
title: "Tiện ích chỉ cần HTML: dùng AI và lưu dữ liệu mà không cần máy chủ"
date: 2026-12-21 07:15:00 +0700
---

Không phải tiện ích nào cũng cần máy chủ. Một trang tĩnh (HTML, CSS, JavaScript) vẫn dùng được AI và lưu được dữ liệu của người dùng, qua App Bridge.

## Ví dụ: Ghi chú nhanh

Tiện ích mẫu "Ghi chú nhanh" chỉ có bốn file: `aivigo-app.json`, `index.html`, `app.js`, `style.css`. Phần khai báo:

```json
{
  "id": "quick-notes",
  "category": "work",
  "page": { "mobile": true },
  "scopes": ["session", "storage", "ai.user_quota"],
  "credits": { "daily_user_tokens": 5000 }
}
```

## Lưu dữ liệu

```js
const notes = (await aivigo.storage.get('notes').catch(() => null)) ?? [];
await aivigo.storage.set('notes', [text, ...notes]);
```

Dữ liệu gắn với từng người dùng và từng tiện ích: tiện ích khác không đọc được, và khi người dùng gỡ tiện ích thì dữ liệu được xóa.

## Gọi AI

```js
const { text } = await aivigo.ai.complete({
  prompt: `Tóm tắt các ghi chú sau:\n${notes.map((n) => `- ${n}`).join('\n')}`,
  max_tokens: 400,
});
```

Bạn không cần khóa API của nhà cung cấp AI nào. Khi dùng `ai.user_quota`, phần AI tính vào hạn mức của người dùng. Người dùng thấy điều đó trong hộp thoại xin quyền trước khi đồng ý. `daily_user_tokens` đặt trần mỗi ngày, để một tiện ích không dùng hết hạn mức của người dùng.

## Khi nào nên dùng kiểu này

| Trang tĩnh | Có máy chủ |
| --- | --- |
| Ghi chú, danh sách việc, máy tính, công cụ viết | Cần lấy dữ liệu từ nguồn ngoài (giá, thời tiết) |
| Dữ liệu chỉ của người dùng đó | Cần công cụ cho trợ lý gọi trong chat |
| Muốn bắt đầu nhanh nhất | Cần xử lý nặng hoặc lịch chạy định kỳ |

Mã nguồn "Ghi chú nhanh" và lệnh `aivigo-app` (tạo khung, tự kiểm, gửi bản) sẽ được đưa lên một repo công khai trong org. Chúng tôi sẽ báo trên blog này.
