---
layout: post
title: "Chọn nguồn dữ liệu cho tiện ích: điều khoản, ghi nguồn và khi nguồn lỗi"
date: 2026-12-21 08:15:00 +0700
---

Tiện ích giá cả, thời tiết, tỷ giá chỉ tốt bằng nguồn dữ liệu của nó. Lý do bị từ chối hay gặp nhất không nằm ở code, mà ở **dữ liệu lấy sai cách**.

## Đọc điều khoản trước khi viết dòng code đầu tiên

Trước khi dùng một nguồn, trả lời ba câu:

1. **Có được dùng thương mại không?** Nhiều API miễn phí chỉ cho phi thương mại. Ví dụ [Open-Meteo](https://open-meteo.com/en/license): gói miễn phí dành cho phi thương mại và bắt buộc ghi nguồn theo CC BY 4.0.
2. **Có bắt buộc ghi nguồn không?** Nếu có, ghi trong trang tiện ích và trong README.
3. **Có giới hạn tần suất không?** Một số nguồn yêu cầu gửi kèm thông tin liên hệ trong `User-Agent`, và chặn ai gọi quá dày.

Lấy dữ liệu bằng cách cào trang web trái điều khoản sẽ không được duyệt, dù code tốt đến đâu.

## Lưu tạm, đừng gọi mỗi lần

Hàng nghìn người hỏi giá vàng trong một phút không có nghĩa phải gọi nguồn hàng nghìn lần. Repo [gold-price](https://github.com/aivigo-utilities/gold-price) lưu kết quả 10 phút:

- nhanh hơn cho người dùng;
- nhẹ cho nguồn, nên ít bị chặn;
- đúng tinh thần điều khoản của hầu hết nguồn.

## Khi nguồn lỗi

Nguồn ngoài sẽ có lúc lỗi. Cách xử lý tốt:

- **Giữ bản gần nhất** và hiện thời điểm cập nhật, thay vì trang trắng.
- Trả cho trợ lý cả `updated_at`, để nó nói "giá lúc 9 giờ" chứ không nói "giá hiện tại".
- `/health` vẫn trả 200 khi tiện ích chạy, kể cả lúc nguồn tạm lỗi.

## Khai báo `egress`

Mỗi host tiện ích gọi tới phải có trong `egress` của `aivigo-app.json`, và chỉ qua HTTPS. Host không khai báo sẽ bị chặn khi chạy. Người dùng và người duyệt nhờ đó biết tiện ích gửi dữ liệu đi đâu.

Biết một nguồn dữ liệu tốt cho người Việt? Chia sẻ ở [Ideas](https://github.com/orgs/aivigo-utilities/discussions/2).
