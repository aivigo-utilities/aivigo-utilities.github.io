---
layout: post
title: "Không máy chủ, không khóa API: tiện ích có AI chỉ với 4 file"
date: 2026-12-21 07:15:00 +0700
---

Thông thường, muốn làm một ứng dụng nhỏ có AI, bạn phải: thuê máy chủ, đăng ký tài khoản nhà cung cấp AI, giấu khóa API, dựng database, làm đăng nhập… Trước khi viết được dòng tính năng đầu tiên, cả cuối tuần đã trôi qua.

Với tiện ích Aivigo, bạn bỏ qua toàn bộ phần đó. Tiện ích mẫu **"Ghi chú nhanh"** chỉ có 4 file tĩnh, vậy mà lưu được ghi chú của từng người và tóm tắt chúng bằng AI.

```
quick-notes/
├── aivigo-app.json
├── index.html
├── app.js
└── style.css
```

Không `package.json`. Không `Dockerfile`. Không máy chủ.

## Bước 1: Khai báo quyền

```json
{
  "id": "quick-notes",
  "version": "1.0.0",
  "name": { "vi": "Ghi chú nhanh", "en": "Quick notes" },
  "description": {
    "vi": "Ghi lại việc cần nhớ và tóm tắt bằng AI.",
    "en": "Write down what to remember and sum it up with AI."
  },
  "category": "work",
  "icon": "book",
  "developer": { "name": "Tên của bạn", "support_url": "https://example.com/support" },
  "page": { "mobile": true },
  "scopes": ["session", "storage", "ai.user_quota"],
  "credits": { "daily_user_tokens": 5000 }
}
```

Lần đầu người dùng dùng tính năng cần quyền, Aivigo hiện hộp thoại của chính nó, nói bằng lời dễ hiểu tiện ích muốn gì. Người dùng đồng ý thì bridge mới chạy tiếp.

## Bước 2: Lưu dữ liệu

```js
let notes = (await aivigo.storage.get('notes').catch(() => null)) ?? [];

async function add(text) {
  const next = [text, ...notes];
  try {
    await aivigo.storage.set('notes', next);
    notes = next;
    draw();
  } catch (err) {
    say(err);
  }
}
```

Bạn được gì:

| | |
| --- | --- |
| Định dạng | JSON bất kỳ |
| Dung lượng | 100 khóa, mỗi khóa 32 KB, tổng 512 KB cho mỗi người |
| Ai đọc được | Chỉ tiện ích của bạn, chỉ dữ liệu của người đang dùng |
| Khi người dùng gỡ tiện ích | Dữ liệu bị xóa theo |

512 KB nghe nhỏ, nhưng đủ cho vài nghìn ghi chú văn bản. Với một tiện ích cá nhân, bạn hiếm khi chạm trần.

## Bước 3: Gọi AI

```js
$('sum').onclick = async () => {
  $('sum').disabled = true;
  try {
    const { text } = await aivigo.ai.complete({
      prompt: `Tóm tắt các ghi chú sau thành 3 ý chính:\n${notes.map((n) => `- ${n}`).join('\n')}`,
      max_tokens: 400,
    });
    $('summary').textContent = text;
  } catch (err) {
    say(err);
  }
  $('sum').disabled = false;
};
```

Cần hội thoại nhiều lượt? Truyền `messages` thay cho `prompt`:

```js
const { text } = await aivigo.ai.complete({
  messages: [
    { role: 'system', content: 'Bạn là trợ lý viết email ngắn gọn, lịch sự.' },
    { role: 'user', content: 'Viết email xin nghỉ phép thứ sáu này.' },
  ],
  model: 'aivigo-fast',   // hoặc 'aivigo-smart' cho việc khó hơn
  max_tokens: 500,
});
```

Không khóa API nào trong code. Không ai đánh cắp được thứ không tồn tại.

## Ai trả tiền AI?

Với `ai.user_quota`, phần AI **tính vào hạn mức gói Aivigo của người dùng**, và họ thấy điều đó trong hộp thoại xin quyền. Có hai lớp bảo vệ để không ai bị "rút cạn":

- `daily_user_tokens` trong manifest: trần mỗi người mỗi ngày do bạn đặt (ở đây là 5.000 token).
- Trần của Aivigo cho mỗi tiện ích.

Khi chạm trần, bridge trả lỗi `utility_daily_limit_reached` hoặc `token_limit_reached`. Hãy hiện thông báo tử tế thay vì nút bấm mãi không chạy:

```js
function say(err) {
  const text = {
    denied: 'Bạn cần cho phép tiện ích dùng AI để tóm tắt.',
    utility_daily_limit_reached: 'Hôm nay bạn đã tóm tắt đủ nhiều rồi, mai quay lại nhé!',
    token_limit_reached: 'Gói của bạn đã hết lượt AI.',
    content_blocked: 'Nội dung này không thể xử lý.',
  }[err.code];
  aivigo.toast(text ?? 'Có lỗi, thử lại sau.');
}
```

## Khi nào chọn trang tĩnh, khi nào cần máy chủ?

| Chọn trang tĩnh khi… | Cần máy chủ (sắp có) khi… |
| --- | --- |
| Dữ liệu là của riêng người dùng (ghi chú, việc cần làm, nhật ký) | Nguồn dữ liệu cần khóa bí mật, hoặc không cho trình duyệt gọi thẳng |
| Tính toán chạy được trên trình duyệt (máy tính lương, đổi đơn vị) | Muốn trợ lý gọi công cụ trong chat |
| Cần AI để viết, tóm tắt, phân loại | Cần chạy định kỳ hoặc xử lý nặng |
| Muốn ra mắt trong một buổi tối | Muốn kiểm soát hoàn toàn logic phía sau |

## 5 ý tưởng trang tĩnh làm được ngay cuối tuần này

1. **Viết caption bán hàng:** dán mô tả sản phẩm, AI viết 3 caption cho Facebook.
2. **Sổ chi tiêu cá nhân:** ghi khoản chi, AI tổng kết cuối tháng.
3. **Luyện từ vựng:** lưu từ mới, AI đặt câu ví dụ.
4. **Kế hoạch tuần:** liệt kê việc, AI xếp lịch theo độ ưu tiên.
5. **Máy tính lương net:** không cần AI, chỉ cần tính đúng thuế và bảo hiểm.

## Chạy thử ngay

Mã nguồn đầy đủ của "Ghi chú nhanh" và lệnh `aivigo-app` nằm trong [app-sdk](https://github.com/aivigo-utilities/app-sdk). Cần Node.js 20 trở lên và Git:

```bash
git clone https://github.com/aivigo-utilities/app-sdk.git
node app-sdk/cli/aivigo-app.mjs init tien-ich-cua-toi
node app-sdk/cli/aivigo-app.mjs dev tien-ich-cua-toi
```

Mở `http://localhost:4000`. Không cần tài khoản hay khóa; AI trong khung giả lập chỉ trả lời mẫu. Làm tiếp theo [Hướng dẫn đầy đủ](/huong-dan/).

Đã chọn được ý tưởng? Đăng ở [Ideas](https://github.com/orgs/aivigo-utilities/discussions/2) để giữ chỗ.
