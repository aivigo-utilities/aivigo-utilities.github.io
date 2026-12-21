---
layout: post
title: "Đưa tiện ích của bạn lên Aivigo: lộ trình 4 chặng"
date: 2026-12-20 18:47:05 +0700
---

Bạn đã có một ý tưởng: một tiện ích tra giá xăng, một máy tính lương net, hay đơn giản là danh sách việc cần làm có AI tóm tắt. Câu hỏi tiếp theo luôn là: **"Làm sao để nó tới tay người dùng?"**

Bài này vẽ toàn bộ con đường, từ dòng code đầu tiên tới lúc tiện ích hiện trên trang Tiện ích của Aivigo. Mỗi chặng có bài viết chi tiết riêng; bài này là tấm bản đồ.

> **Cập nhật 21/12/2026:** bản đầu của bài này hướng dẫn gửi một file giới thiệu vào repo `marketplace`. Cách đó đã được thay bằng quy trình bên dưới, chạy thẳng trên Aivigo.

## Chặng 1: Làm cho nó chạy trên máy bạn

Mọi tiện ích bắt đầu từ [repo mẫu Giá vàng](https://github.com/aivigo-utilities/gold-price):

```bash
git clone https://github.com/aivigo-utilities/gold-price.git my-utility
cd my-utility
npm ci --ignore-scripts
npm run dev     # khung giả lập Aivigo ở http://localhost:4000
```

Đổi khai báo trong `aivigo-app.json`, thay phần lấy dữ liệu, sửa trang. Khung giả lập cho bạn đổi sáng/tối, ngôn ngữ, cỡ điện thoại, và chuyển giữa "toàn trang" với "thẻ trong chat", nên bạn thấy ngay tiện ích trông thế nào ở mọi nơi nó xuất hiện.

![Cùng một tiện ích ở chế độ tối, cỡ điện thoại](/assets/img/gia-vang-toi-dien-thoai.jpg)

📖 Đọc thêm: [Giải phẫu aivigo-app.json]({% post_url 2026-12-21-giai-phau-aivigo-app-json %}), [Viết công cụ cho trợ lý bằng MCP]({% post_url 2026-12-21-cong-cu-cho-tro-ly-bang-mcp %}).

## Chặng 2: Tự kiểm như người duyệt

Trước khi gửi, hãy tự đóng vai người duyệt. Năm câu hỏi loại được phần lớn bản bị trả lại:

1. **Có khóa, mật khẩu, token nào trong code hoặc lịch sử commit không?**
2. **Có script viết thẳng trong HTML, `eval`, hay tải code từ CDN không?** Tất cả bị chặn.
3. **Mọi host tiện ích gọi tới đã khai trong `egress` chưa?**
4. **Nguồn dữ liệu có cho phép dùng như vậy không?** Đã ghi nguồn chưa?
5. **Trang có dùng tốt trên điện thoại 375px, ở chế độ tối, khi đang tải và khi lỗi không?**

📖 Đọc thêm: [Chín quy tắc bảo mật]({% post_url 2026-12-21-quy-tac-bao-mat-va-quet-tu-dong %}), [Chọn nguồn dữ liệu]({% post_url 2026-12-21-chon-nguon-du-lieu %}).

## Chặng 3: Xin lời mời và gửi bản

Sàn đang thử nghiệm kín. Để được mời:

- Đăng tiện ích của bạn ở [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell): ảnh chụp, link repo, một câu người dùng sẽ hỏi trợ lý.
- Hoặc giới thiệu bản thân dưới [bài chào mừng](https://github.com/orgs/aivigo-utilities/discussions/5).

Khi được mời, bạn đồng ý chính sách developer rồi gửi từ trang Developer của Aivigo: **một thư mục trang tĩnh**, hoặc **repo có máy chủ kèm commit cụ thể**. Aivigo chỉ nhận đúng commit đó, không theo branch, nên thứ được duyệt chính là thứ sẽ chạy.

## Chặng 4: Duyệt và lên sàn

1. **Quét tự động** ngay khi gửi. Có lỗi chặn thì bạn nhận danh sách để sửa.
2. **Người duyệt đọc code** và **mở thử** bản của bạn trong môi trường riêng, theo danh sách kiểm 8 điểm.
3. **Lên sàn từ từ:** có thể mở cho một phần người dùng trước rồi tăng dần; có lỗi thì quay lại bản cũ ngay.

📖 Đọc thêm: [Từ repo tới sàn]({% post_url 2026-12-21-tu-repo-toi-san %}).

## Bắt đầu từ đâu?

- Chưa có ý tưởng? Chọn một mục trong [danh sách tiện ích đang cần](https://github.com/orgs/aivigo-utilities/discussions/2).
- Có ý tưởng rồi? Mở [trang Bắt đầu](/bat-dau/) và làm theo.
- Bí ở đâu đó? Hỏi ở [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a). Chúng tôi trả lời mọi câu.
