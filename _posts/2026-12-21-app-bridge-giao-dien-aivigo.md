---
layout: post
title: "App Bridge: làm trang tiện ích hợp với giao diện Aivigo"
date: 2026-12-21 07:00:00 +0700
---

Trang của tiện ích chạy bên trong Aivigo. Để nó trông như một phần của Aivigo (sáng/tối, ngôn ngữ, cỡ chữ), trang dùng **App Bridge**: một script nhỏ do Aivigo phục vụ.

## Nạp bridge

```html
<script src="/_aivigo/bridge-v1.js"></script>
<link rel="stylesheet" href="/_aivigo/theme-v1.css">
```

Bridge do Aivigo phục vụ, nên khi bridge được sửa lỗi, mọi tiện ích có bản mới mà không phải build lại. `theme-v1.css` cung cấp các biến CSS chung về màu, chữ, khoảng cách.

## Biết mình đang ở đâu

```js
const { theme, language, platform, view } = await aivigo.getContext();
aivigo.onContextChange((ctx) => applyTheme(ctx));
```

- `theme`: `light` hoặc `dark`, đổi ngay khi người dùng đổi.
- `language`: hiện chữ theo ngôn ngữ người dùng chọn.
- `platform`: web hay app di động.
- `view`: `page` (trang đầy đủ) hoặc `card` (thẻ trong câu trả lời của trợ lý).

## Một trang, hai kiểu hiển thị

Cùng một trang vừa mở thành trang đầy đủ, vừa hiện thành thẻ trong chat. Ở chế độ `card`, hãy hiện bản gọn và báo chiều cao:

```js
if (view === 'card') {
  showCompact();
  aivigo.resize(320);
}
```

## Nói chuyện với Aivigo

```js
aivigo.toast('Đã lưu');
aivigo.openChat('So giá vàng SJC và nhẫn trơn giúp tôi');
```

`openChat` chỉ điền sẵn câu hỏi; người dùng tự bấm gửi. Tiện ích không bao giờ tự gửi tin thay người dùng.

## Những gì trang không làm được

Để an toàn cho người dùng, trang tiện ích không chạy script viết thẳng trong HTML, không tải script từ trang khác, không dùng `eval`, và không điều hướng được trang Aivigo bên ngoài. Viết JavaScript trong file riêng ở `page/` là đủ.
