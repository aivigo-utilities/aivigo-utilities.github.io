---
layout: page
title: Bắt đầu
permalink: /bat-dau/
---

Trang này dành cho developer muốn làm tiện ích cho Aivigo, hoặc góp sức cho các tiện ích có sẵn. Một tiện ích Aivigo vừa là một trang người dùng mở trên web và app di động, vừa là công cụ trợ lý AI gọi trong chat ([giới thiệu]({% post_url 2026-12-21-tien-ich-aivigo-la-gi %})).

## Hiện đã có gì

| Đã có | Sắp có |
| --- | --- |
| Chuẩn kết nối: `aivigo-app.json`, công cụ theo [MCP](https://modelcontextprotocol.io), App Bridge cho trang | Repo công khai cho lệnh `aivigo-app` (tạo khung, tự kiểm, gửi bản) và tiện ích mẫu "Ghi chú nhanh" |
| Mã nguồn [gold-price](https://github.com/aivigo-utilities/gold-price) (repo mẫu), [weather](https://github.com/aivigo-utilities/weather), [horoscope](https://github.com/aivigo-utilities/horoscope), kèm khung giả lập Aivigo | Mở đăng ký developer rộng rãi |
| Sàn tiện ích thử nghiệm kín: gửi bản, quét tự động, duyệt, đăng dần | |
| [Discussions](https://github.com/orgs/aivigo-utilities/discussions) để hỏi đáp và góp ý | |

## Làm tiện ích đầu tiên

Cần Node.js 24 trở lên. Không cần tài khoản hay khóa của Aivigo.

```bash
git clone https://github.com/aivigo-utilities/gold-price.git my-utility
cd my-utility
npm ci --ignore-scripts
npm run dev     # mở http://localhost:4000: khung giả lập Aivigo
npm test
```

Rồi biến nó thành tiện ích của bạn:

1. Đổi `id`, `name`, `description` trong `aivigo-app.json` ([từng trường nghĩa là gì]({% post_url 2026-12-21-giai-phau-aivigo-app-json %})).
2. Thay phần lấy dữ liệu trong `src/`, khai host nguồn trong `egress` ([chọn nguồn dữ liệu]({% post_url 2026-12-21-chon-nguon-du-lieu %})).
3. Sửa công cụ cho trợ lý ([viết công cụ bằng MCP]({% post_url 2026-12-21-cong-cu-cho-tro-ly-bang-mcp %})).
4. Sửa trang trong `page/` ([App Bridge]({% post_url 2026-12-21-app-bridge-giao-dien-aivigo %})).

Tiện ích không cần dữ liệu ngoài có thể chỉ là một trang tĩnh, vẫn dùng được AI và lưu dữ liệu ([chi tiết]({% post_url 2026-12-21-tien-ich-chi-can-html %})).

Bài hướng dẫn từng bước: [Làm tiện ích đầu tiên trong 15 phút](https://github.com/orgs/aivigo-utilities/discussions/1).

## Tự kiểm trước khi gửi

- Không có khóa, mật khẩu, token hay file `.env`, kể cả trong commit cũ.
- Không `eval`, không script viết thẳng trong HTML, không tải code từ trang khác.
- Có `package-lock.json`; `npm audit --audit-level=high` sạch.
- `Dockerfile` không chạy bằng root; `/health` trả 200.
- Mọi host gọi ra ngoài đều có trong `egress`, chỉ HTTPS.
- Trang dùng tốt trên điện thoại và chế độ tối, có màn hình khi đang tải, khi chưa có dữ liệu và khi lỗi.
- README ghi rõ tiện ích làm gì, nguồn dữ liệu, điều khoản của nguồn và người bảo trì.
- Chỉ xin quyền thật sự cần ([quyền riêng tư]({% post_url 2026-12-21-quyen-rieng-tu-trong-tien-ich %})).

Danh sách đầy đủ và lý do: [Chín quy tắc bảo mật]({% post_url 2026-12-21-quy-tac-bao-mat-va-quet-tu-dong %}).

## Đưa tiện ích lên Aivigo

Sàn đang thử nghiệm kín và mời developer theo từng đợt.

1. **Xin lời mời:** giới thiệu tiện ích của bạn, kèm link repo, ở [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell) hoặc dưới [bài chào mừng](https://github.com/orgs/aivigo-utilities/discussions/5).
2. **Gửi bản** từ trang Developer của Aivigo sau khi được mời và đồng ý chính sách developer: một thư mục trang tĩnh, hoặc repo có máy chủ kèm commit cụ thể.
3. **Quét tự động**, rồi người duyệt đọc code ở đúng commit đó và dùng thử.
4. **Lên sàn**, có thể mở dần cho một phần người dùng trước.

Chi tiết: [Từ repo tới sàn]({% post_url 2026-12-21-tu-repo-toi-san %}).

Đừng gọi thẳng vào các API của app Aivigo. Đó là API nội bộ, có thể đổi hoặc bị chặn bất cứ lúc nào; tiện ích chỉ nói chuyện với Aivigo qua App Bridge và chuẩn kết nối ở trên.

## Góp cho tiện ích của Aivigo

| Tiện ích | Repo | Cần gì |
| --- | --- | --- |
| Săn deal: theo dõi giá, báo khi giảm | [deal-hunter](https://github.com/aivigo-utilities/deal-hunter) | **Cần người viết code** |
| Giá vàng | [gold-price](https://github.com/aivigo-utilities/gold-price) | Nguồn giá vàng thế giới phù hợp, góp ý giao diện |
| Thời tiết | [weather](https://github.com/aivigo-utilities/weather) | Sửa lỗi, tính năng |
| Tử vi | [horoscope](https://github.com/aivigo-utilities/horoscope) | Sửa lỗi, tính năng |

Fork repo, sửa trên bản của bạn rồi gửi pull request. Ý tưởng tiện ích mới: xem [danh sách đang cần](https://github.com/orgs/aivigo-utilities/discussions/2).

Các repo dùng license Apache-2.0; đóng góp được merge cũng theo license đó. License không cho phép dùng tên và logo Aivigo.

## Hỏi ở đâu

- Vướng khi làm: [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a)
- Đề xuất tiện ích hoặc tính năng: [Ideas](https://github.com/orgs/aivigo-utilities/discussions/categories/ideas)
- Khoe thứ bạn đã làm: [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell)
- Tin mới: blog này và [Announcements](https://github.com/orgs/aivigo-utilities/discussions/categories/announcements)
