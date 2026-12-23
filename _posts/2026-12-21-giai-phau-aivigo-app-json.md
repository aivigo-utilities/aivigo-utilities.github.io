---
layout: post
title: "aivigo-app.json: 20 dòng quyết định tiện ích của bạn có được dùng hay không"
date: 2026-12-21 06:30:00 +0700
---

> **Cập nhật 23/12/2026:** Aivigo đang nhận **trang tĩnh** trước; tiện ích có máy chủ và công cụ cho trợ lý là phần **sắp có**. Trang tĩnh không khai `tools` và `egress`; muốn gọi API từ trang thì khai `csp.connect`. Xem [tham chiếu đầy đủ](/huong-dan/#4-tham-chiếu-aivigo-appjson).

Hãy hình dung hai tiện ích thời tiết: code giống hệt nhau, giao diện đẹp như nhau. Một cái được trợ lý gọi mỗi khi ai đó hỏi về mưa; cái kia nằm im trên sàn.

Khác biệt nằm ở **một câu mô tả** trong `aivigo-app.json`.

File này là "giấy khai sinh" của tiện ích. Aivigo đọc nó để biết tiện ích tên gì, nằm ở nhóm nào, cho trợ lý những công cụ gì, được gọi tới đâu, và xin người dùng những quyền gì. Bài này đi qua từng trường, kèm những lỗi chúng tôi thấy nhiều nhất.

## File đầy đủ của Giá vàng

Đây là một tiện ích có máy chủ, dùng gần hết các trường (địa chỉ hỗ trợ đã thay bằng ví dụ):

```json
{
  "id": "gold-price",
  "version": "1.0.0",
  "name": { "vi": "Giá vàng", "en": "Gold price" },
  "description": {
    "vi": "Giá vàng miếng SJC, nhẫn trơn và vàng nữ trang trong ngày.",
    "en": "Today's prices for SJC bars, plain rings and jewellery gold."
  },
  "category": "finance",
  "icon": "coins",
  "developer": {
    "name": "Aivigo",
    "support_url": "https://example.com/support"
  },
  "page": { "mobile": true },
  "tools": [
    {
      "name": "get_gold_prices",
      "description": "Today's gold prices in Vietnam (VND): SJC bars, plain 9999 rings and jewellery gold, with buy and sell prices, the source and when the source last updated them. Use it when the user asks about the gold price in Vietnam.",
      "input_schema": {
        "type": "object",
        "properties": {
          "kind": { "type": "string", "enum": ["all", "sjc", "ring", "jewellery"], "description": "Which gold; default all" },
          "unit": { "type": "string", "enum": ["luong", "chi"], "description": "Price per lượng (10 chỉ, 37.5 g) or per chỉ; default luong" }
        },
        "additionalProperties": false
      }
    }
  ],
  "egress": ["edge-api.pnj.io"]
}
```

## Phần nhận diện

| Trường | Ý nghĩa | Lưu ý |
| --- | --- | --- |
| `id` | Định danh duy nhất | Chữ thường và gạch ngang. **Không đổi được** sau khi lên sàn, chọn kỹ |
| `version` | Phiên bản `MAJOR.MINOR.PATCH` | Mỗi bản gửi mới phải tăng |
| `name`, `description` | Tên và mô tả hiện cho người dùng | Có cả `vi` và `en`. Viết cho người, không cho máy |
| `category` | Nhóm trên trang Tiện ích | `finance`, `shopping`, `life`, `work`, `learning` |
| `icon` | Biểu tượng | Chọn **tên** trong danh sách có sẵn |
| `developer` | Người làm, nơi báo lỗi | Aivigo thay bằng thông tin bạn đăng ký. `support_url` phải mở được |

**Muốn dùng logo riêng?** Tải lên trong form đăng ký trên trang Developer: PNG, JPG hoặc WebP, vuông, từ 512 × 512, tối đa 1 MB. Không nhận SVG, vì file SVG có thể chứa mã chạy được.

## Phần trang

```json
"page": { "mobile": true }
```

Có trường này nghĩa là tiện ích có trang. `mobile: true` là lời hứa rằng trang dùng tốt trên điện thoại. Người duyệt sẽ kiểm ở cỡ 375px, nên hãy thử trong khung giả lập trước.

## Phần công cụ: nơi tiện ích "nói chuyện" với trợ lý

Đây là phần quan trọng nhất và cũng hay bị viết ẩu nhất.

**`name`** là tên hàm: động từ cộng danh từ, như `get_gold_prices` hay `get_weather`.

**`description`** quyết định trợ lý có gọi công cụ hay không. So sánh:

| ❌ Mô tả kém | ✅ Mô tả tốt |
| --- | --- |
| "Gets weather." | "Weather now and for the next days in a city or province of Vietnam: temperature, rain, humidity and wind, with the source. Use it when the user asks about the weather or rain in Vietnam. Ask which city if the user has not said." |

Mô tả tốt trả lời đủ ba câu: **trả về gì**, **khi nào nên dùng**, và **làm gì khi thiếu thông tin**.

**`input_schema`** là JSON Schema của tham số. Ba thói quen tốt:

- Dùng `enum` khi giá trị có giới hạn, để trợ lý không bịa ra `"kind": "vàng tây"`.
- Viết `description` cho từng tham số, ghi cả giá trị mặc định.
- Đặt `"additionalProperties": false`.

> **Quan trọng:** danh sách công cụ trợ lý thấy được lấy từ **bản đã duyệt** của file này, không phải từ máy chủ của bạn lúc chạy. Muốn đổi mô tả công cụ, bạn gửi bản mới. Nhờ vậy không ai lén đổi hành vi tiện ích sau khi đã duyệt.

## Phần mạng: `egress`

```json
"egress": ["edge-api.pnj.io"]
```

Danh sách host tiện ích được gọi tới, chỉ qua HTTPS. Host nào không có trong danh sách sẽ bị chặn khi chạy. Tiện ích không gọi ra ngoài (như Tử vi) thì bỏ trường này.

Người duyệt xem kỹ trường này. Bản mới thêm host nào, host đó được liệt kê riêng để kiểm tra.

## Phần quyền: `scopes` và `credits`

Tiện ích "Ghi chú nhanh" cần lưu dữ liệu và gọi AI, nên khai:

```json
"scopes": ["session", "storage", "ai.user_quota"],
"credits": { "daily_user_tokens": 5000 }
```

| Quyền | Cho phép |
| --- | --- |
| `session` | Biết "đây là cùng một người" qua một mã riêng cho tiện ích |
| `storage` | Lưu dữ liệu theo từng người dùng |
| `ai.user_quota` | Gọi AI, tính vào hạn mức của người dùng |
| `profile.basic` | Biết tên hiển thị và ngôn ngữ |
| `notify.send` (sắp có) | Gửi thông báo trong Aivigo (tối đa 5 tin mỗi ngày, người dùng tắt được) |

Mỗi quyền hiện trong hộp thoại người dùng phải bấm đồng ý. Bản mới xin thêm quyền thì người dùng được hỏi lại. **Xin ít quyền là cách đơn giản nhất để được nhiều người cài.**

## Checklist trước khi gửi

- [ ] `id` ngắn, rõ, chắc chắn không muốn đổi.
- [ ] `version` đã tăng so với bản trước.
- [ ] `name` và `description` có tiếng Việt tự nhiên.
- [ ] Mỗi công cụ có mô tả nói rõ *khi nào nên dùng*.
- [ ] Tham số dùng `enum` khi được, có mặc định hợp lý.
- [ ] `csp.connect` (hoặc `egress`) chỉ gồm host thật sự cần.
- [ ] `scopes` chỉ gồm quyền thật sự cần.

Có thắc mắc về trường nào? Hỏi ngay ở [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a).

*Bài tiếp theo: viết công cụ MCP đầu tiên, từng dòng một.*
