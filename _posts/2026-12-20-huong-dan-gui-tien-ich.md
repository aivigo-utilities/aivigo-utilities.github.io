---
layout: post
title: "Đưa tiện ích của bạn lên Aivigo: lộ trình 4 chặng"
date: 2026-12-20 18:47:05 +0700
---

Bạn đã có một ý tưởng: một tiện ích tra giá xăng, một máy tính lương net, hay đơn giản là danh sách việc cần làm có AI tóm tắt. Câu hỏi tiếp theo luôn là: **"Làm sao để nó tới tay người dùng?"**

Bài này vẽ toàn bộ con đường, từ dòng code đầu tiên tới lúc tiện ích hiện trên trang Tiện ích của Aivigo. Mỗi chặng có bài viết chi tiết riêng; bài này là tấm bản đồ.

> **Cập nhật 21/12/2026:** bản đầu của bài này hướng dẫn gửi một file giới thiệu vào repo `marketplace`. Cách đó đã được thay bằng quy trình bên dưới, chạy thẳng trên Aivigo.
>
> **Cập nhật 23/12/2026:** bộ công cụ [app-sdk](https://github.com/aivigo-utilities/app-sdk) đã công khai, và Aivigo đang nhận trang tĩnh trước. Các bước bên dưới đã sửa theo.

## Chặng 1: Làm cho nó chạy trên máy bạn

Bắt đầu từ tiện ích mẫu "Ghi chú nhanh" trong bộ công cụ [app-sdk](https://github.com/aivigo-utilities/app-sdk). Cần Node.js 20 trở lên và Git, không cần tài khoản:

```bash
git clone https://github.com/aivigo-utilities/app-sdk.git
node app-sdk/cli/aivigo-app.mjs init tien-ich-cua-toi
node app-sdk/cli/aivigo-app.mjs dev tien-ich-cua-toi
```

Mở `http://localhost:4000`, rồi đổi khai báo trong `aivigo-app.json` và sửa trang. Khung giả lập cho bạn đổi sáng/tối, ngôn ngữ, cỡ điện thoại, và chuyển giữa "toàn trang" với "thẻ trong chat", nên bạn thấy ngay tiện ích trông thế nào ở mọi nơi nó xuất hiện.

![Cùng một tiện ích ở chế độ tối, cỡ điện thoại](/assets/img/gia-vang-toi-dien-thoai.jpg)

📖 Đọc thêm: [Hướng dẫn đầy đủ](/huong-dan/), [Giải phẫu aivigo-app.json]({% post_url 2026-12-21-giai-phau-aivigo-app-json %}), [Tiện ích có AI chỉ với 4 file]({% post_url 2026-12-21-tien-ich-chi-can-html %}).

## Chặng 2: Tự kiểm như người duyệt

Trước khi gửi, hãy tự đóng vai người duyệt. Năm câu hỏi loại được phần lớn bản bị trả lại:

1. **Có khóa, mật khẩu, token nào trong code hoặc lịch sử commit không?**
2. **Có script viết thẳng trong HTML, `eval`, hay tải code từ CDN không?** Tất cả bị chặn.
3. **Mọi host tiện ích gọi tới đã khai trong `csp.connect` chưa?**
4. **Nguồn dữ liệu có cho phép dùng như vậy không?** Đã ghi nguồn chưa?
5. **Trang có dùng tốt trên điện thoại 375px, ở chế độ tối, khi đang tải và khi lỗi không?**

📖 Đọc thêm: [Chín quy tắc bảo mật]({% post_url 2026-12-21-quy-tac-bao-mat-va-quet-tu-dong %}), [Chọn nguồn dữ liệu]({% post_url 2026-12-21-chon-nguon-du-lieu %}).

## Chặng 3: Xin lời mời và gửi bản

Sàn đang mở theo lời mời. Để được mời, nhắn Aivigo ở mục **Trợ giúp** trong app, kèm ý tưởng và email đăng nhập của bạn. Muốn cộng đồng góp ý trước:

- Đăng tiện ích của bạn ở [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell): ảnh chụp và một câu nói tiện ích giúp được gì.
- Hoặc giới thiệu bản thân dưới [bài chào mừng](https://github.com/orgs/aivigo-utilities/discussions/5).

Khi được mời, bạn đăng ký trên trang **Developer** của Aivigo, đồng ý chính sách developer rồi gửi **thư mục trang tĩnh** của mình. Aivigo phục vụ đúng các file đã duyệt, nên thứ được duyệt chính là thứ sẽ chạy.

## Chặng 4: Duyệt và lên sàn

1. **Quét tự động** ngay khi gửi. Có lỗi chặn thì bạn nhận danh sách để sửa.
2. **Người duyệt đọc code** và **mở thử** bản của bạn trong môi trường riêng, theo danh sách kiểm 8 điểm.
3. **Lên sàn từ từ:** có thể mở cho một phần người dùng trước rồi tăng dần; có lỗi thì quay lại bản cũ ngay.

📖 Đọc thêm: [Từ repo tới sàn]({% post_url 2026-12-21-tu-repo-toi-san %}).

## Bắt đầu từ đâu?

- Chưa có ý tưởng? Chọn một mục trong [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2).
- Có ý tưởng rồi? Mở [trang Bắt đầu](/bat-dau/) và làm theo.
- Bí ở đâu đó? Hỏi ở [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a). Chúng tôi trả lời mọi câu.
