---
layout: post
title: "App Bridge: làm trang tiện ích trông như sinh ra trong Aivigo"
date: 2026-12-21 07:00:00 +0700
---

Người dùng bật chế độ tối lúc 11 giờ đêm, mở tiện ích của bạn, và… bị lóa mắt bởi một trang trắng toát.

Đó là khoảnh khắc người dùng quyết định tiện ích của bạn "không chuyên nghiệp". Tin tốt: tránh nó chỉ mất 5 dòng code, nhờ **App Bridge**, một script nhỏ giúp trang của bạn biết mình đang ở đâu và nói chuyện được với Aivigo.

![Cùng một trang ở chế độ tối, cỡ điện thoại](/assets/img/gia-vang-toi-dien-thoai.jpg)

*Giá vàng tự đổi sang tối và xếp lại cho màn hình 375px.*

## Nạp bridge và bộ màu

```html
<script src="/_aivigo/bridge-v1.js" defer></script>
<link rel="stylesheet" href="/_aivigo/theme-v1.css">
<script src="/app.js" defer></script>
```

Cả hai file do Aivigo phục vụ, ngay trên địa chỉ trang của bạn. Bạn không cài gói npm nào, và khi bridge được sửa lỗi, mọi tiện ích có bản mới mà không phải build lại.

## Biết mình đang ở đâu: `getContext`

```js
const context = await aivigo.getContext();
// { theme: "dark", language: "vi", platform: "web", view: "page" }
```

| Trường | Giá trị | Dùng để |
| --- | --- | --- |
| `theme` | `light`, `dark` | Đổi màu |
| `language` | `vi`, `en` | Đổi chữ |
| `platform` | `web`, `mobile` | Tinh chỉnh nhỏ theo nền tảng |
| `view` | `page`, `card` | Toàn trang hay thẻ trong chat |

Người dùng có thể đổi giao diện hay ngôn ngữ khi trang đang mở, nên hãy lắng nghe:

```js
function follow({ theme, language }) {
  document.documentElement.dataset.theme = theme;
  document.documentElement.lang = language;
  render(language);
}

follow(await aivigo.getContext());
aivigo.onContextChange(follow);
```

## Bộ màu có sẵn, đạt chuẩn tương phản

`theme-v1.css` chỉ thêm **biến CSS**, không tự định kiểu phần tử nào. Bạn dùng chúng như sau:

```css
body {
  background: var(--aivigo-bg);
  color: var(--aivigo-text);
  font-family: var(--aivigo-font);
}
.card {
  background: var(--aivigo-card);
  border: 1px solid var(--aivigo-border);
  border-radius: var(--aivigo-radius-card);
}
button.primary {
  background: var(--aivigo-accent);
  color: var(--aivigo-on-accent);
  border-radius: var(--aivigo-radius);
}
.error { color: var(--aivigo-error); background: var(--aivigo-error-muted); }
```

Mỗi biến có sẵn giá trị cho cả sáng và tối, và chữ trên nền đạt độ tương phản 4,5:1 ở cả hai chế độ. Có đủ nhóm: nền, thẻ, viền, chữ, màu nhấn, thành công, cảnh báo, lỗi, thông tin, bo góc và font. **Bạn được chế độ tối và giao diện đồng bộ với Aivigo mà gần như không phải thiết kế gì.**

## Một trang, hai chỗ đứng

Cùng một trang vừa mở toàn màn hình, vừa hiện thành thẻ trong câu trả lời của trợ lý:

![Thẻ Giá vàng trong chat](/assets/img/gia-vang-the-chat.jpg)

Ở dạng thẻ, hãy bỏ bớt (Giá vàng ẩn nút đổi đơn vị và bảng nữ trang), rồi báo chiều cao để thẻ không bị cắt hay thừa khoảng trắng:

```js
const { view } = await aivigo.getContext();
document.body.classList.toggle('card', view === 'card');

new ResizeObserver(() => {
  aivigo.resize(document.body.scrollHeight);
}).observe(document.body);
```

## Nói chuyện với Aivigo

```js
aivigo.toast('Đã lưu');
```
Thông báo ngắn kiểu Aivigo, thay cho `alert()`.

```js
aivigo.openChat('So giá vàng SJC và nhẫn trơn giúp tôi');
```
Mở chat và **điền sẵn** câu hỏi. Người dùng tự bấm gửi; tiện ích không bao giờ gửi tin thay họ. Đây là cách hay để nối trang với trợ lý: một nút "Hỏi trợ lý về bảng giá này" dưới bảng của bạn.

## Xử lý lỗi cho đàng hoàng

Mọi hàm của bridge trả về Promise. Khi bị từ chối, lỗi có `code` cho biết lý do:

```js
try {
  await aivigo.storage.set('notes', notes);
  aivigo.toast('Đã lưu');
} catch (err) {
  const messages = {
    denied: 'Bạn chưa cho phép lưu dữ liệu.',
    storage_full: 'Đã hết chỗ lưu, hãy xóa bớt ghi chú cũ.',
    timeout: 'Aivigo chưa phản hồi, thử lại sau nhé.',
    not_supported: 'Bản Aivigo này chưa hỗ trợ, hãy cập nhật app.',
  };
  showError(messages[err.code] ?? 'Có lỗi, thử lại sau.');
}
```

Mẹo: khi chạy ngoài Aivigo (mở thẳng file HTML), bridge báo lỗi `no_host`. Dùng khung giả lập (`aivigo-app dev`, trong [app-sdk](https://github.com/aivigo-utilities/app-sdk)) để luôn có Aivigo giả bên cạnh.

## Những gì trang không làm được, và vì sao

Trang tiện ích chạy trong khung riêng với quy tắc bảo mật chặt:

- ❌ Script viết thẳng trong HTML (`<script>…</script>`, `onclick="…"`) → viết trong file `.js`.
- ❌ Script, font, ảnh từ trang khác → đưa vào thư mục của tiện ích.
- ❌ `eval`, `new Function`, worker → viết lại.
- ❌ Điều hướng trang Aivigo bên ngoài → dùng `openChat` hoặc link mở tab mới.

Nghe gò bó, nhưng chính những quy tắc này giúp người dùng yên tâm mở tiện ích của người lạ.

## Thử ngay

Trong khung giả lập, đổi lần lượt **Giao diện → Tối**, **Màn hình → Điện thoại 375px**, **Nơi mở → Thẻ trong chat**. Nếu trang của bạn vẫn đẹp ở cả 8 tổ hợp, bạn đã vượt qua một nửa danh sách kiểm của người duyệt.

*Bài tiếp theo: một tiện ích không cần máy chủ mà vẫn có AI và lưu trữ.*
