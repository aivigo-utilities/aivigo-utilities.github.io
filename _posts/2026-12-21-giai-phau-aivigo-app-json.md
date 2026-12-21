---
layout: post
title: "Giải phẫu aivigo-app.json: từng trường nghĩa là gì"
date: 2026-12-21 06:30:00 +0700
---

Mọi tiện ích bắt đầu bằng một file `aivigo-app.json`. Đây là "giấy khai sinh" của tiện ích: Aivigo đọc nó để biết tiện ích tên gì, làm gì, được gọi tới đâu và xin quyền gì. Ví dụ từ repo [gold-price](https://github.com/aivigo-utilities/gold-price):

```json
{
  "id": "gold-price",
  "version": "1.0.0",
  "name": { "vi": "Giá vàng", "en": "Gold price" },
  "description": { "vi": "Giá vàng miếng SJC, nhẫn trơn và vàng nữ trang trong ngày.", "en": "…" },
  "category": "finance",
  "icon": "coins",
  "developer": { "name": "Aivigo", "support_url": "https://github.com/aivigo-utilities/gold-price/issues" },
  "page": { "mobile": true },
  "tools": [ { "name": "get_gold_prices", "description": "…", "input_schema": { … } } ],
  "egress": ["edge-api.pnj.io"]
}
```

## Từng trường

| Trường | Ý nghĩa |
| --- | --- |
| `id` | Tên định danh, chữ thường và gạch ngang. Không đổi sau khi lên sàn |
| `version` | Phiên bản theo dạng `1.2.3`. Mỗi bản gửi mới tăng số |
| `name`, `description` | Hiện cho người dùng, có cả tiếng Việt và tiếng Anh |
| `category` | Nhóm trên trang Tiện ích: `finance`, `shopping`, `life`, `work`, `learning` |
| `icon` | Tên một biểu tượng trong danh sách có sẵn. Không tự nộp file SVG, vì SVG có thể chứa mã chạy được |
| `developer` | Tên người làm và nơi người dùng báo lỗi |
| `page` | Tiện ích có trang; `mobile: true` nghĩa là trang dùng tốt trên điện thoại |
| `tools` | Công cụ cho trợ lý: tên, mô tả và schema tham số |
| `egress` | Các host tiện ích được gọi tới. Host không có ở đây sẽ bị chặn |
| `scopes` | Quyền xin người dùng, ví dụ `storage`, `ai.user_quota` |

## Ba lưu ý hay bị bỏ qua

**Mô tả công cụ viết cho AI đọc.** Trợ lý dựa vào `description` để quyết định khi nào gọi công cụ. Hãy nói rõ công cụ trả gì và *khi nào nên dùng*, như "Use it when the user asks about the gold price in Vietnam".

**Danh sách công cụ lấy theo bản đã duyệt.** Mô tả mà máy chủ của bạn trả lúc chạy không bao giờ tới được trợ lý. Muốn đổi công cụ thì gửi bản mới.

**Xin ít quyền nhất có thể.** Mỗi quyền hiện trong hộp thoại người dùng phải đồng ý. Bản mới xin thêm quyền thì người dùng được hỏi lại.
