---
layout: post
title: "Code hay đến mấy cũng bị từ chối nếu dữ liệu lấy sai cách"
date: 2026-12-21 08:15:00 +0700
---

> **Cập nhật 23/12/2026:** Aivigo đang nhận **trang tĩnh** trước; tiện ích có máy chủ và công cụ cho trợ lý là phần **sắp có**. Mã nguồn Giá vàng, Thời tiết và Tử vi chưa công khai. Trang tĩnh gọi được API ngoài từ trình duyệt: khai host trong `csp.connect` thay cho `egress`.

Hãy hình dung một tiện ích tỷ giá chạy mượt, giao diện đẹp, test xanh hết, nhưng bị từ chối chỉ sau 5 phút duyệt.

Lý do: dữ liệu được cào từ trang web của một ngân hàng mà điều khoản ghi rõ *cấm sao chép tự động*. Nếu tiện ích lên sàn, Aivigo và chính developer đều có thể gặp rắc rối pháp lý, và một ngày đẹp trời ngân hàng chặn địa chỉ, tiện ích chết đứng trước hàng nghìn người dùng.

Với tiện ích giá cả, thời tiết, tỷ giá, **nguồn dữ liệu quan trọng ngang code**. Bài này là những gì chúng tôi học được khi chọn nguồn cho Giá vàng và Thời tiết.

## Ba câu hỏi trước dòng code đầu tiên

**1. Có được dùng như vậy không?**

Đọc trang "Terms", "Điều khoản sử dụng", "License" của nguồn. Tìm các cụm *non-commercial*, *phi thương mại*, *không sao chép tự động*, *attribution*.

Ví dụ thật: [Open-Meteo](https://open-meteo.com/en/license) là API thời tiết rất tốt, không cần khóa, nhưng gói miễn phí **chỉ cho mục đích phi thương mại** và bắt buộc ghi nguồn theo CC BY 4.0. Còn mã nguồn máy chủ của họ dùng giấy phép AGPLv3, không trộn được vào repo Apache-2.0 (gọi API thì không sao).

**2. Có bắt buộc ghi nguồn không?**

Nếu có, ghi ở **ba nơi**: trên trang tiện ích, trong kết quả công cụ (để trợ lý dẫn nguồn), và trong README.

**3. Nguồn muốn bạn gọi thế nào?**

Nhiều nguồn có quy tắc riêng: giới hạn số lần gọi, yêu cầu gửi `User-Agent` có thông tin liên hệ, hoặc dùng cache theo header. Ví dụ, dịch vụ thời tiết của Na Uy (MET Norway), nguồn của tiện ích Thời tiết, yêu cầu mỗi ứng dụng tự giới thiệu và chặn ai gọi quá dày.

## Thang đo nguồn dữ liệu

| Mức | Loại nguồn | Ví dụ | Đánh giá |
| --- | --- | --- | --- |
| 🟢 Tốt nhất | Không cần nguồn: tự tính | Âm lịch, lương net, lãi vay | Không bao giờ lỗi, không vướng điều khoản |
| 🟢 Tốt | API công khai, điều khoản rõ, cho phép dùng | MET Norway | Ổn định, hợp lệ |
| 🟡 Cẩn thận | API công khai nhưng hạn chế (phi thương mại, cần ghi nguồn) | Open-Meteo gói miễn phí | Đọc kỹ, xin phép nếu cần |
| 🟡 Cẩn thận | Dữ liệu công khai trên trang của doanh nghiệp | Bảng giá vàng | Cần xác nhận được phép dùng |
| 🔴 Không | Cào trang web trái điều khoản, API không chính thức "lụm" được | | Bị từ chối |

Tiện ích Tử vi nằm ở mức đầu: không có nguồn ngoài nào. Nếu đây là tiện ích đầu tay của bạn, hãy bắt đầu ở đó.

## Lưu tạm: tốt cho người dùng, tốt cho nguồn

Một nghìn người hỏi giá vàng trong một phút không có nghĩa phải gọi nguồn một nghìn lần. Đây là phần lưu tạm của tiện ích Giá vàng, nguyên văn:

```ts
export function createPrices(load = download, now = Date.now) {
  let board: Board | null = null;
  let nextTry = 0;
  let running: Promise<void> | null = null;

  const refresh = async () => {
    try {
      board = readBoard(await load());
      nextTry = now() + REFRESH_MS;          // lấy được: 10 phút sau mới lấy lại
    } catch (err) {
      nextTry = now() + 60_000;              // lỗi: 1 phút sau thử lại, giữ bản cũ
      console.error(`prices: ${(err as Error).message}`);
    }
  };

  return async (): Promise<Board> => {
    // Many people at once share one download.
    if (now() >= nextTry) await (running ??= refresh().finally(() => (running = null)));
    if (!board) throw new Error('Prices are not available right now');
    return board;
  };
}
```

Bốn điều nhỏ mà quan trọng:

- **Còn mới thì trả ngay**, không gọi nguồn.
- **`running` dùng chung:** 50 request cùng lúc khi tới hạn chỉ tạo **một** lần gọi nguồn.
- **Nguồn lỗi thì giữ bản cũ** và chỉ thử lại sau một phút, không dội request vào một nguồn đang gặp khó.
- **`load` và `now` truyền vào được**, nên test giả được nguồn lỗi và thời gian trôi mà không phải chờ thật.

Phần tải về cũng đáng học: đặt `AbortSignal.timeout(5_000)` để không treo khi nguồn chậm, và `redirect: 'error'` để không bị dẫn tới nơi khác.

## Khi nguồn sập: đừng để người dùng thấy trang trắng

```
❌ "Lỗi 503"
❌ Trang trắng, vòng xoay mãi
✅ "Giá cập nhật lúc 10:33. Nguồn đang tạm gián đoạn, chúng tôi sẽ thử lại."
```

Và với trợ lý, luôn trả `updated_at`. Khi dữ liệu cũ, trợ lý tự nói *"theo giá lúc 10:33"* thay vì khẳng định sai là "giá hiện tại".

Một chi tiết hay bị quên: `/health` vẫn trả **200** khi nguồn tạm lỗi mà tiện ích vẫn chạy. `/health` đo sức khỏe của **tiện ích**, không phải của nguồn. Báo lỗi ở đây khiến tiện ích bị coi là hỏng, dù nó vẫn phục vụ được bản gần nhất.

## Khai báo `egress`: minh bạch nơi dữ liệu đi

```json
"egress": ["api.met.no"]
```

Mỗi host tiện ích gọi tới phải có ở đây, chỉ HTTPS; host khác bị chặn khi chạy. Người duyệt và người dùng nhờ đó biết chính xác tiện ích nói chuyện với ai. Thêm host mới ở bản cập nhật? Nó sẽ được liệt kê riêng để người duyệt kiểm tra.

## Checklist nguồn dữ liệu

- [ ] Đã đọc điều khoản; được phép dùng theo cách tiện ích dùng.
- [ ] Ghi nguồn trên trang, trong kết quả công cụ, trong README.
- [ ] Tuân thủ quy tắc gọi của nguồn (tần suất, `User-Agent`).
- [ ] Có lưu tạm; nhiều request cùng lúc không nhân số lần gọi nguồn.
- [ ] Nguồn lỗi → hiện bản gần nhất kèm thời điểm.
- [ ] `egress` chỉ gồm host thật sự cần.

## Chúng tôi đang tìm nguồn cho…

- 🌏 **Giá vàng thế giới:** tiện ích Giá vàng vẫn thiếu phần này vì chưa tìm được nguồn phù hợp.
- 💱 **Tỷ giá ngoại tệ** có điều khoản rõ ràng.
- ⛽ **Giá xăng dầu** cập nhật theo kỳ điều chỉnh.

Biết một nguồn tốt? Chia sẻ ở [Ideas](https://github.com/orgs/aivigo-utilities/discussions/2), kèm link điều khoản của nguồn. Đó cũng là một đóng góp lớn.
