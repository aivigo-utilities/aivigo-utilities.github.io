---
layout: post
title: "Vì sao trợ lý AI cần tiện ích, và vì sao bạn nên là người viết chúng"
date: 2026-12-21 06:00:00 +0700
---

> **Cập nhật 23/12/2026:** Aivigo đang nhận **trang tĩnh** trước; tiện ích có máy chủ và công cụ cho trợ lý là phần **sắp có**. Mã nguồn Giá vàng, Thời tiết và Tử vi chưa công khai. Bài đã sửa theo.

Hỏi một mô hình AI *"Mai Đà Nẵng có mưa không?"* và bạn sẽ nhận một trong hai kiểu câu trả lời: một lời từ chối lịch sự ("tôi không có dữ liệu thời gian thực"), hoặc tệ hơn, một dự báo nghe rất tự tin mà hoàn toàn bịa.

Mô hình AI giỏi hiểu câu hỏi và viết câu trả lời. Nó **không biết** giá vàng sáng nay, trời mai thế nào, hay hôm nay là ngày bao nhiêu âm lịch. Muốn biết, nó cần ai đó đưa dữ liệu cho nó. Ở Aivigo, "ai đó" chính là **tiện ích**.

## Một câu hỏi đi qua tiện ích như thế nào

```
Người dùng: "Giá vàng SJC hôm nay bao nhiêu một chỉ?"
     │
     ▼
Trợ lý đọc danh sách công cụ, thấy get_gold_prices hợp với câu hỏi
     │
     ▼
Gọi get_gold_prices { kind: "sjc", unit: "chi" }
     │
     ▼
Tiện ích Giá vàng trả dữ liệu thật:
  { "unit": "1 chỉ (3,75 g)", "updated_at": "2026-12-21T03:33:14Z",
    "prices": [{ "name": "Vàng miếng SJC 999.9",
                 "shop_buys_at": 13150000, "shop_sells_at": 13550000 }] }
     │
     ▼
Trợ lý: "Sáng nay (10:33) vàng miếng SJC mua vào 13,15 triệu,
        bán ra 13,55 triệu đồng một chỉ, theo bảng giá PNJ."
```

Kết quả ở giữa là kết quả thật, lấy từ tiện ích Giá vàng chạy trên máy chúng tôi sáng 21/12/2026. Trợ lý chỉ làm phần nó giỏi: hiểu câu hỏi, chọn công cụ, và viết câu trả lời dễ đọc.

## Hai mặt của một tiện ích

**Mặt thứ nhất: công cụ cho trợ lý.** Người dùng không cần biết tiện ích tồn tại. Họ hỏi, trợ lý tự gọi.

**Mặt thứ hai: một trang.** Khi người dùng muốn *xem*, chứ không chỉ *hỏi*, họ mở tiện ích trên trang Tiện ích của web hoặc app. Cùng trang đó còn hiện thành **thẻ ngay trong câu trả lời** của trợ lý:

![Thẻ Giá vàng trong chat](/assets/img/gia-vang-the-chat.jpg)

Tiện ích có thể chỉ có một mặt. Tử vi trả lời tốt trong chat; một tiện ích ghi chú chỉ cần trang. Nhưng tiện ích mạnh nhất thường có cả hai.

## Vì sao không để Aivigo tự viết hết?

Vì nhu cầu của người Việt rộng hơn sức của bất kỳ đội nào. Người bán hàng online cần tra phí ship. Kế toán cần tính thuế thu nhập cá nhân. Sinh viên cần tra từ điển chuyên ngành. Người đi làm cần biết giá xăng tuần này. Mỗi nhu cầu cần một người hiểu nó, và rất có thể người đó là bạn.

## Developer được gì

| Bạn cần | Aivigo lo |
| --- | --- |
| Viết HTML, CSS, JS | Hiển thị trên web, app di động và trong chat |
| Mô tả công cụ cho rõ (sắp có) | Trợ lý tự quyết định khi nào gọi |
| Gọi `aivigo.ai.complete(...)` | Mô hình AI, hạn mức, đo lường |
| Gọi `aivigo.storage.set(...)` | Lưu dữ liệu theo từng người dùng |
| Xin quyền trong `aivigo-app.json` | Hộp thoại xin đồng ý, gỡ cài, xóa dữ liệu |

Bạn tập trung vào phần duy nhất chỉ bạn làm được: **hiểu vấn đề và giải nó cho tốt**.

## Người dùng được gì

Người dùng được bảo vệ chặt, nên họ yên tâm cài tiện ích của người lạ:

- Tiện ích **không nhận email hay tài khoản của họ**, và chỉ biết tên hiển thị khi họ cho phép.
- Mọi quyền phải được người dùng đồng ý, và gỡ được bất cứ lúc nào.
- Mọi bản đều được quét tự động và có người đọc code trước khi lên sàn.

## Hiện có gì để bạn bắt đầu

| Có gì | Ở đâu |
| --- | --- |
| Bộ công cụ, khung giả lập, tiện ích mẫu "Ghi chú nhanh" | [app-sdk](https://github.com/aivigo-utilities/app-sdk) |
| Hướng dẫn từng bước và tham chiếu đầy đủ | [Hướng dẫn làm tiện ích](/huong-dan/) |
| Ý tưởng đang cần người làm | [Danh sách trên Discussions](https://github.com/orgs/aivigo-utilities/discussions/2) |

## Việc bạn có thể làm ngay hôm nay

1. Tải [app-sdk](https://github.com/aivigo-utilities/app-sdk), chạy tiện ích mẫu theo [trang Bắt đầu](/bat-dau/), nghịch khung giả lập trong 10 phút.
2. Nghĩ một việc nhỏ bạn làm hằng ngày mà một trang có AI giúp được.
3. Đăng ý tưởng đó ở [Ideas](https://github.com/orgs/aivigo-utilities/discussions/2). Đó là tiện ích đầu tiên của bạn.

*Bài tiếp theo: ba bài học từ Giá vàng, Thời tiết và Tử vi.*
