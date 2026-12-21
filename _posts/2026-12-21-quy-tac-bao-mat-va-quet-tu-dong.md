---
layout: post
title: "9 lý do bản gửi của bạn bị chặn (và cách sửa từng cái trong 5 phút)"
date: 2026-12-21 07:45:00 +0700
---

Bạn bấm gửi lúc 11 giờ đêm, đầy hào hứng. Ba giây sau: **"Bị chặn: phát hiện khóa bí mật trong `src/config.ts`"**.

Đó là chiếc khóa API thử nghiệm bạn dán vào từ tuần trước rồi quên. Nó đã nằm trong lịch sử commit của repo công khai suốt 7 ngày.

Mỗi bản gửi lên Aivigo đều qua **bộ quét tự động** trước khi có người đọc code. Bộ quét chỉ đọc file, không bao giờ chạy code của bạn. Nó tồn tại để bắt những lỗi như trên **trước** khi chúng thành sự cố. Dưới đây là 9 thứ nó tìm, vì sao, và cách sửa.

## 1. Khóa, mật khẩu, token, file `.env`

```ts
// ❌ Bị chặn
const API_KEY = 'sk_live_51Hx…';

// ✅ Đọc từ biến môi trường
const API_KEY = process.env.SHOP_API_KEY;
```

**Vì sao:** code công khai thì khóa cũng công khai. Có những bot quét GitHub tìm khóa lộ chỉ vài phút sau mỗi lần push.

**Lỡ rồi thì sao:** **đổi khóa ngay** ở nhà cung cấp. Xóa commit không đủ, vì người khác có thể đã tải về. Rồi tìm trong lịch sử:

```bash
git log -p | grep -inE "api[_-]?key|secret|password|token" | head
```

## 2. `eval` và `new Function`

```js
// ❌
const result = eval(userFormula);
// ✅ Viết bộ tính riêng, hoặc chỉ chấp nhận các phép tính đã định
const ops = { '+': (a, b) => a + b, '-': (a, b) => a - b };
```

**Vì sao:** chạy được chuỗi bất kỳ nghĩa là chạy được code không ai duyệt.

## 3. Script viết thẳng trong HTML

```html
<!-- ❌ -->
<button onclick="save()">Lưu</button>
<script>init()</script>

<!-- ✅ -->
<button id="save">Lưu</button>
<script src="/app.js" defer></script>
```
```js
// app.js
document.getElementById('save').addEventListener('click', save);
```

**Vì sao:** trang tiện ích chặn mọi script inline. Đây là lớp phòng thủ quan trọng nhất trước tấn công chèn mã.

## 4. Tải code từ trang khác

```html
<!-- ❌ -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
```

**Cách sửa:** chép file thư viện vào `page/`, hoặc cài qua npm rồi phục vụ từ máy chủ của bạn.

**Vì sao:** thứ được duyệt phải đúng là thứ chạy. CDN đổi file một lần là tiện ích của bạn đổi theo mà không ai duyệt.

## 5. Gọi host không khai báo

```json
"egress": ["api.met.no"]
```

Gọi tới host nào khác sẽ bị chặn khi chạy, và bộ quét báo trước nếu thấy trong code. Thêm host vào `egress`, chỉ HTTPS.

## 6. Thiếu `package-lock.json` hoặc thư viện không từ npm

```bash
npm install          # tạo package-lock.json
git add package-lock.json
```

Thư viện lấy từ link GitHub hay file tarball lạ cũng bị chặn. **Vì sao:** phải biết chính xác thư viện nào, phiên bản nào đang chạy.

Bộ quét cũng để ý **script chạy khi cài thư viện** (`postinstall`). Đó là lý do mọi repo mẫu dùng `npm ci --ignore-scripts`.

## 7. Thư viện có lỗ hổng mức cao

```bash
npm audit --audit-level=high
npm audit fix
```

Không sửa được tự động? Nâng phiên bản bằng tay, hoặc tìm thư viện thay thế.

## 8. `Dockerfile` chạy bằng root

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY --chown=node:node . .
RUN npm ci --omit=dev --ignore-scripts
USER node            # ← dòng quan trọng
EXPOSE 8080
CMD ["node", "src/server.ts"]
```

**Vì sao:** nếu tiện ích bị chiếm quyền, kẻ tấn công không có quyền root trong container.

## 9. Link hay mã QR thu tiền

Mọi thứ trong Aivigo chỉ dùng **Credit Aivigo**. Link chuyển khoản, ví điện tử, mã QR thanh toán trong tiện ích đều bị chặn. **Vì sao:** bảo vệ người dùng khỏi lừa đảo, và giữ tiện ích tuân thủ quy định của App Store và Google Play.

## Bộ quét còn tìm gì nữa

- **Chữ bị giấu:** ký tự vô hình, chữ cùng màu nền, những thủ thuật nhằm lừa người đọc code.
- **File nhị phân lạ:** file chạy được giấu trong repo.
- **Thoát khung:** code cố điều khiển trang Aivigo bên ngoài.

## Quét sạch chưa phải là được duyệt

Bộ quét bắt lỗi kỹ thuật, nhưng không hiểu ý đồ. Sau khi quét sạch, **một người thật** đọc code ở đúng commit bạn gửi và dùng thử tiện ích. Aivigo chỉ chạy đúng commit đó, nên không ai đổi được code sau khi đã duyệt, kể cả bạn.

## Tự quét trước khi gửi: script 30 giây

```bash
#!/bin/sh
set -e
echo "→ Lỗ hổng thư viện";  npm audit --audit-level=high
echo "→ Lockfile";          test -f package-lock.json
echo "→ Khóa trong lịch sử"; ! git log -p | grep -iqE "sk_live|api[_-]?key *[:=] *['\"][a-z0-9]{16,}"
echo "→ Script inline";      ! grep -rqiE "<script>|onclick=|onload=" page/
echo "→ eval";               ! grep -rqE "\beval\(|new Function\(" src/ page/
echo "→ Dockerfile";         grep -q "^USER " Dockerfile
echo "✓ Sẵn sàng gửi"
```

Lệnh `aivigo-app check` (sắp công khai) sẽ chạy đúng bộ quét của Aivigo trên máy bạn mà không lưu gì.

Bị chặn vì lý do không có trong bài này? Hỏi ở [Q&A trên Discussions](https://github.com/orgs/aivigo-utilities/discussions/3), dán nguyên thông báo lỗi.
