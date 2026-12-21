---
layout: post
title: "Chín quy tắc bảo mật mà bản gửi nào cũng được quét"
date: 2026-12-21 07:45:00 +0700
---

Mỗi bản gửi lên Aivigo được quét tự động trước khi có người đọc code. Bộ quét chỉ đọc file, không chạy code của bạn. Đây là những gì nó tìm, và vì sao.

| # | Bị chặn khi | Vì sao |
| --- | --- | --- |
| 1 | Có khóa, mật khẩu, token, file `.env` | Code công khai thì khóa cũng công khai. Kể cả commit cũ |
| 2 | Có `eval` hoặc `new Function` | Chạy được chuỗi bất kỳ là chạy được mã không ai duyệt |
| 3 | Có script viết thẳng trong HTML | Trang tiện ích chặn script inline; tách ra file `.js` |
| 4 | Tải code từ trang khác (CDN) | Thứ được duyệt phải đúng là thứ chạy |
| 5 | Gọi host không khai trong `egress` | Tiện ích chỉ nói chuyện với nơi đã khai báo |
| 6 | Thiếu `package-lock.json` hoặc thư viện không từ npm | Biết chính xác đang dùng thư viện nào, phiên bản nào |
| 7 | Thư viện có lỗ hổng mức cao | `npm audit` trước khi gửi |
| 8 | `Dockerfile` chạy bằng root | Thêm `USER node` |
| 9 | Có link hay mã QR thu tiền | Trong Aivigo chỉ dùng Credit Aivigo, không thu tiền mặt |

Bộ quét còn tìm chữ bị giấu, file nhị phân lạ và script chạy khi cài thư viện.

## Quét sạch chưa phải là được duyệt

Bộ quét bắt lỗi kỹ thuật, không hiểu ý đồ. Sau khi quét, người duyệt đọc code ở **đúng commit bạn gửi** và tự dùng thử tiện ích. Tiện ích chỉ vào Aivigo qua commit cố định đó, không qua branch hay tag, nên không ai đổi được code sau khi đã duyệt.

## Tự kiểm trước khi gửi

```bash
npm audit --audit-level=high
git log -p | grep -iE "api[_-]?key|secret|password|token"   # tìm khóa trong lịch sử
```

Lỡ đẩy khóa lên GitHub thì **đổi khóa ngay**. Xóa commit không đủ, vì người khác có thể đã tải về.

Gặp lỗi khó hiểu? Hỏi ở [Q&A trên Discussions](https://github.com/orgs/aivigo-utilities/discussions/3).
