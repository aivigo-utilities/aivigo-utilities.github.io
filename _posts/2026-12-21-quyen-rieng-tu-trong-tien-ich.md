---
layout: post
title: "Tiện ích của bạn sẽ không bao giờ biết người dùng là ai, và đó là điều tốt"
date: 2026-12-21 07:30:00 +0700
---

> **Cập nhật 23/12/2026:** Aivigo đang nhận **trang tĩnh** trước; tiện ích có máy chủ và công cụ cho trợ lý là phần **sắp có**. Phần về công cụ, máy chủ và `notify.send` bên dưới để bạn chuẩn bị. Mẫu gửi token đã sửa: token nằm trong thân yêu cầu.

Hãy đặt mình vào vị trí người dùng. Bạn thấy một tiện ích "Tính lương net" do một developer lạ làm. Bạn sẽ nhập lương thật vào chứ? Nếu tiện ích đó biết tên bạn, email bạn, công ty bạn thì sao?

Phần lớn người dùng sẽ đóng tab. Và đó là lý do số một khiến tiện ích của bên thứ ba không ai dùng: **không phải vì chúng dở, mà vì người dùng không dám tin.**

Aivigo giải bài toán này từ gốc: tiện ích của bạn **không thể** biết người dùng là ai, kể cả khi bạn muốn. Thứ duy nhất có thể xin là tên hiển thị, và người dùng phải đồng ý. Nghe như một hạn chế, nhưng thực ra đó là lợi thế lớn nhất của bạn.

## Khi trợ lý gọi công cụ: chỉ có tham số

Người dùng hỏi: *"Mai Đà Nẵng có mưa không? Mình định đi biển với gia đình."*

Tiện ích Thời tiết nhận được:

```json
{ "name": "get_weather", "arguments": { "place": "Đà Nẵng", "days": 2 } }
```

Chỉ vậy. Không câu hỏi gốc, không tên, không email, không cookie, không token. Tiện ích không biết ai hỏi, không biết họ đi với gia đình, không biết họ hỏi gì trước đó.

Nếu câu hỏi có dữ liệu nhạy cảm mà Aivigo đã che (ví dụ số điện thoại thành `[SĐT_1]`), nó **vẫn bị che** khi tới tiện ích.

## Khi trang cần nhớ người dùng: một mã riêng cho riêng bạn

Tiện ích ghi chú cần biết "đây là cùng người hôm qua" để hiện đúng ghi chú. Aivigo cấp cho mỗi người **một mã ngẫu nhiên riêng cho từng tiện ích**:

```
Người dùng A  ──▶  Ghi chú nhanh: mã x7Kp…
              ──▶  Tính lương:    mã Qm2w…   (không liên quan tới x7Kp…)
```

Hai tiện ích, kể cả của cùng một developer, không thể ghép mã để nhận ra cùng một người. Không có "hồ sơ người dùng" nào được dựng lên sau lưng họ.

## Quyền: hỏi trước, hỏi lại, gỡ được

| Quyền | Người dùng thấy gì |
| --- | --- |
| `session` | Tiện ích được nhớ bạn bằng một mã riêng, không tên, không email |
| `profile.basic` | Tiện ích biết tên hiển thị và ngôn ngữ của bạn |
| `storage` | Tiện ích được lưu một ít dữ liệu của bạn, xóa khi gỡ |
| `ai.user_quota` | Tiện ích dùng AI, tính vào hạn mức gói của bạn, có trần mỗi ngày |
| `notify.send` | Tiện ích gửi thông báo trong Aivigo, bạn tắt được |

Ba nguyên tắc:

1. **Hỏi một lần**, trong hộp thoại của Aivigo, trước lần dùng đầu tiên. Không quyền nào bật sẵn.
2. **Hỏi lại khi xin thêm.** Bản mới cần thêm quyền thì người dùng được hỏi lại, không lặng lẽ cấp.
3. **Gỡ được bất cứ lúc nào**, ở trang của tiện ích.

Người dùng từ chối? Bridge trả lỗi `denied`. Đừng hỏi lại liên tục; chờ tới khi họ bấm vào thứ thật sự cần quyền đó.

## Khi máy chủ của bạn cần xác minh người dùng

Tiện ích có máy chủ riêng đôi khi cần chắc rằng request đến từ một người dùng Aivigo thật. Dùng phiên:

```js
// Trên trang
const { token } = await aivigo.getSessionToken();
await fetch('api/my-data', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ token }),
});
```

Token được ký bằng ES256, **sống 5 phút**, chứa mã riêng của người dùng cho tiện ích của bạn. Máy chủ của bạn kiểm chữ ký bằng khóa công khai Aivigo công bố. Header `authorization` không được chuyển tới máy chủ, nên gửi token trong thân yêu cầu. Ba quy tắc:

- Xin token mới cho mỗi lần dùng; đừng lưu lại.
- Chỉ gửi token tới máy chủ của chính bạn.
- **Luôn** kiểm chữ ký phía máy chủ.

## Gỡ là xóa thật

Khi người dùng gỡ tiện ích hoặc xóa tài khoản Aivigo:

- Dữ liệu trong `storage` bị xóa ngay.
- Tiện ích có máy chủ nhận một sự kiện yêu cầu xóa dữ liệu của người đó. Nếu máy chủ chưa phản hồi, Aivigo gửi lại trong khoảng 6 ngày.

Nếu tiện ích của bạn lưu dữ liệu trên máy chủ riêng, **hãy xử lý sự kiện này**. Đó là điều kiện duyệt.

## Vì sao đây là lợi thế của bạn

Bạn không phải viết chính sách quyền riêng tư dài 10 trang. Không phải lo rò rỉ email người dùng, vì bạn chưa bao giờ có email. Không phải làm đăng nhập. Và người dùng cài tiện ích của bạn dễ dàng như cài tiện ích của chính Aivigo, vì cả hai được bảo vệ như nhau.

## Checklist quyền riêng tư

- [ ] Chỉ xin quyền thật sự cần. Mỗi quyền thừa là một lý do để người dùng bấm "Không".
- [ ] Trang nói rõ tiện ích lưu gì và để làm gì.
- [ ] Không cố nhận diện người dùng qua dấu vết trình duyệt.
- [ ] Có máy chủ lưu dữ liệu riêng → xử lý sự kiện xóa dữ liệu.
- [ ] Xử lý lỗi `denied` nhẹ nhàng, không làm phiền.

Có câu hỏi về quyền riêng tư? Hỏi ở [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a).
