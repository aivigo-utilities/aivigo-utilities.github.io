---
layout: page
title: Hướng dẫn làm tiện ích Aivigo
permalink: /huong-dan/
---

Hướng dẫn này dành cho người muốn làm tiện ích chạy trong Aivigo: trên web, trong app điện thoại và ngay trong khung chat với trợ lý AI. Bạn chỉ cần biết HTML, CSS và JavaScript. Không cần thuê máy chủ, không cần khóa OpenAI hay Gemini.

**Mục lục**

1. [Tiện ích là gì](#1-tiện-ích-là-gì)
2. [Bắt đầu nhanh: trang tĩnh trong 15 phút](#2-bắt-đầu-nhanh-trang-tĩnh-trong-15-phút)
3. [Tiện ích có máy chủ](#3-tiện-ích-có-máy-chủ)
4. [Tham chiếu `aivigo-app.json`](#4-tham-chiếu-aivigo-appjson)
5. [Tham chiếu App Bridge](#5-tham-chiếu-app-bridge)
6. [Quyền và người dùng thấy gì](#6-quyền-và-người-dùng-thấy-gì)
7. [Platform API cho máy chủ của bạn](#7-platform-api-cho-máy-chủ-của-bạn)
8. [Giao diện](#8-giao-diện)
9. [Gửi, duyệt, phát hành](#9-gửi-duyệt-phát-hành)
10. [Lỗi hay gặp và cách sửa](#10-lỗi-hay-gặp-và-cách-sửa)
11. [Credit](#11-credit)
12. [Hỏi ở đâu](#12-hỏi-ở-đâu)

## 1. Tiện ích là gì

Một tiện ích có thể có **một trang** (người dùng mở từ mục Tiện ích, hoặc thấy dạng thẻ trong chat), **công cụ cho trợ lý** (trợ lý gọi khi người dùng hỏi đúng việc), hoặc cả hai.

Chọn dạng tiện ích:

| | Trang tĩnh | Có máy chủ |
| --- | --- | --- |
| Hợp với | Ghi chú, máy tính, tra cứu tự tính, công cụ dùng AI | Lấy dữ liệu từ trang khác, công cụ cho trợ lý |
| Bạn gửi lên | Một thư mục HTML, CSS, JS | Repo GitHub và một commit |
| Gọi AI, lưu dữ liệu | Có, qua App Bridge | Có, qua App Bridge hoặc Platform API |
| Công cụ cho trợ lý (`tools`) | Không | Có |
| Gọi trang web khác | Chỉ từ trình duyệt, host khai trong `csp` | Từ máy chủ, host khai trong `egress` |
| Ai chạy | Aivigo phục vụ đúng các file đã duyệt | Aivigo build và chạy đúng commit đã duyệt |

Mới làm lần đầu: chọn **trang tĩnh**.

Những điều đúng với mọi tiện ích:

- Tiện ích chạy trên tên miền riêng của nó, tách khỏi Aivigo. Nó không đọc được cookie, dữ liệu hay giao diện của Aivigo, và không biết email hay tài khoản của người dùng. Mỗi người chỉ là một mã riêng cho tiện ích của bạn; tên hiển thị chỉ có khi họ cho phép (quyền `profile.basic`).
- Mọi thứ đi qua **App Bridge** (`window.aivigo`): lấy sáng/tối và ngôn ngữ, gọi AI, lưu dữ liệu, xin token cho máy chủ.
- Người dùng đồng ý từng quyền trong hộp thoại của Aivigo trước khi tiện ích dùng tới.
- Tiện ích chỉ dùng **Credit Aivigo**, không thu tiền (mục 11).

## 2. Bắt đầu nhanh: trang tĩnh trong 15 phút

Cần: Node.js 20 trở lên và Git. Tài khoản Aivigo chỉ cần khi đăng ký và gửi.

### Bước 1: Đăng ký

> **Đang mở theo lời mời.** Muốn tham gia, nhắn Aivigo ở mục **Trợ giúp** trong app, kèm ý tưởng và email đăng nhập của bạn. Trong lúc chờ, bạn vẫn làm và chạy thử tiện ích trên máy được: bỏ qua bước này, sang bước 2.

Trên Aivigo, mở trang **Developer** (đường `/developer`; ở trang Tiện ích bấm **Làm tiện ích cho Aivigo**) và điền form. Đăng ký xong là dùng được ngay, không phải chờ duyệt.

| Phần | Cần có | Ai thấy |
| --- | --- | --- |
| Tiện ích | Logo (PNG, JPG hoặc WebP, vuông, từ 512 × 512, tối đa 1 MB), tên và mô tả ngắn tiếng Việt và tiếng Anh, danh mục, trang hỗ trợ bắt đầu bằng `https://` | Mọi người dùng |
| Tên của bạn | Họ tên, hoặc tên tổ chức; không chứa "Aivigo" | Mọi người dùng |
| Liên hệ | Số điện thoại, email của tài khoản Aivigo, mã số thuế nếu là tổ chức | Chỉ người duyệt của Aivigo |

Sau đó bấm **Tải aivigo-app.json** để lấy file khai báo đã điền sẵn `id`, tên và mô tả. Từ đây form là bản chính: muốn đổi tên, mô tả hay logo thì sửa trong form, và người dùng thấy thay đổi khi phiên bản tiếp theo được duyệt.

### Bước 2: Tạo tiện ích từ mẫu

```bash
git clone https://github.com/aivigo-utilities/app-sdk.git
node app-sdk/cli/aivigo-app.mjs init ghi-chu-cua-toi
```

Thư mục mới là tiện ích mẫu "Ghi chú nhanh": lưu ghi chú và tóm tắt bằng AI.

| File | Việc |
| --- | --- |
| `aivigo-app.json` | Khai báo: tên, nhóm, quyền cần xin |
| `index.html` | Trang. Phải có `<html lang="vi">`, thẻ viewport và nạp `/_aivigo/bridge-v1.js` |
| `app.js` | Logic, gọi `window.aivigo` |
| `style.css` | Giao diện, có sẵn sáng và tối |

### Bước 3: Sửa thành tiện ích của bạn

1. Thay `aivigo-app.json` của mẫu bằng file bạn tải ở bước 1. Mẫu gọi AI, nên thêm `"ai.user_quota"` vào `scopes` nếu giữ phần đó. Chỉ xin quyền bạn thật sự dùng.
2. Sửa `index.html`, `app.js`, `style.css`. Không viết script hay `style="…"` ngay trong HTML; để trong file `.js`, `.css`.
3. Đọc sáng/tối và ngôn ngữ từ bridge, đừng tự đoán:

```js
const { aivigo } = window
const follow = ({ theme, language }) => {
  document.documentElement.dataset.theme = theme // "light" hoặc "dark"
  document.documentElement.lang = language // "vi" hoặc "en"
}
follow(await aivigo.getContext())
aivigo.onContextChange(follow)
```

### Bước 4: Chạy thử trên máy

```bash
node app-sdk/cli/aivigo-app.mjs dev ghi-chu-cua-toi
```

Mở `http://localhost:4000`: khung giả lập Aivigo với sáng/tối, ngôn ngữ, khung điện thoại 375px, thẻ trong chat, hộp xin quyền, AI mẫu và kho lưu trên máy. Chọn được cả các lỗi hay gặp: hết lượt AI, nội dung bị chặn, hết chỗ lưu. Trang tự tải lại khi bạn lưu file. Không cần tài khoản hay khóa.

Kiểm trước khi gửi: trang dùng được ở màn hình 375px, có trạng thái đang tải, trống, lỗi (kèm nút thử lại) và hết lượt AI, chữ tiếng Việt rõ ràng.

### Bước 5: Gửi lần đầu

Trên trang **Developer**, bấm **Gửi phiên bản**, chọn **Chỉ có trang web**, chọn thư mục (có `aivigo-app.json` và `index.html`, tối đa 3 MB), viết một câu "có gì mới". Bộ quét tự động chạy ngay:

- Có lỗi **chặn**: sửa theo báo cáo rồi gửi lại (mục 10).
- Quét qua: bản vào hàng chờ duyệt. Bạn theo dõi trạng thái trên cùng trang.

### Bước 6: Gửi các bản sau từ dòng lệnh

Sau bản đầu, mở tiện ích trên trang **Developer**, bấm **Khoá API** và tạo **khóa test** (bắt đầu bằng `avk_test_`, chỉ hiện một lần). Lưu vào biến môi trường cùng địa chỉ API hiện cạnh khóa:

```bash
export AIVIGO_APP_KEY=avk_test_...
export AIVIGO_API_URL=https://...        # địa chỉ hiện cạnh khóa
node app-sdk/cli/aivigo-app.mjs check ghi-chu-cua-toi    # quét, không lưu gì
node app-sdk/cli/aivigo-app.mjs submit ghi-chu-cua-toi --notes "Thêm nút xóa tất cả"
```

Nhớ tăng `version` trong `aivigo-app.json` trước mỗi lần gửi.

### Gọi API bên ngoài từ trang

Trang tĩnh gọi được API riêng của bạn hoặc của bên khác ngay từ trình duyệt:

1. Khai tên host trong `aivigo-app.json`: `"csp": { "connect": ["api.example.com"] }`, tối đa 10 host. Host chưa khai bị chặn.
2. API phải dùng HTTPS và cho phép gọi từ trang của tiện ích (CORS).
3. Đừng đặt khóa bí mật trong trang: ai mở trang cũng đọc được. API cần khóa bí mật thì phải gọi từ máy chủ (mục 3).

Người duyệt xem từng host và hỏi lại nếu không rõ dùng để làm gì.

## 3. Tiện ích có máy chủ

> **Sắp có:** Aivigo đang nhận trang tĩnh trước. Mục này để bạn chuẩn bị; gửi bản có máy chủ hoặc quyền `notify.send` lúc này sẽ bị trả lại.

Dùng khi tiện ích cần lấy dữ liệu từ trang khác hoặc cho trợ lý công cụ để gọi.

### 3.1 Repo cần có

| File | Bắt buộc |
| --- | --- |
| `aivigo-app.json` | Có |
| `Dockerfile` | Có. Chạy bằng người dùng thường (`USER node`), không chạy root |
| `README.md` | Có: tiện ích làm gì, cách chạy, nguồn dữ liệu, ai bảo trì |
| `LICENSE` | Có |
| `package-lock.json` | Có nếu có `package.json`. Thư viện lấy từ npm, không dùng script cài đặt (Aivigo không chạy chúng khi build) |

### 3.2 Máy chủ phải trả lời những gì

Container nghe HTTP ở **cổng 8080**:

| Đường | Khi nào | Việc |
| --- | --- | --- |
| `GET /app/…` (và `POST`) | Có `page` | Trang của tiện ích. Người dùng chỉ tới được `/app/*`; mọi đường khác chỉ Aivigo gọi |
| `POST /mcp` | Có `tools` | Công cụ cho trợ lý, theo [Model Context Protocol](https://modelcontextprotocol.io): JSON-RPC 2.0, method `tools/call` |
| `POST /events` | Có `scopes` | Nhận sự kiện cài, gỡ tiện ích |
| `GET /health` | Nên có | Trả `200` khi máy chủ khỏe |

Mỗi yêu cầu có header `X-Aivigo-App-Version` là phiên bản đang chạy; giữ máy chủ hiểu được cả bản trước đó để Aivigo quay lại bản cũ an toàn.

**Trang (`/app/…`)**

- Chỉ nhận `GET`, `HEAD`, `POST`; yêu cầu tối đa 64 KB, trả lời tối đa 5 MB; quá 10 giây là hết giờ.
- Không chuyển hướng (`3xx` bị chặn), không đặt cookie. Aivigo tự gắn header bảo mật; header bạn gửi chỉ giữ `content-type`, `cache-control`, `etag`.
- Từ trình duyệt chỉ đi tới máy chủ các header `accept`, `accept-language`, `content-type`, `if-none-match`. Muốn biết ai đang dùng, trang lấy token bằng `aivigo.getSessionToken()` rồi gửi **trong thân yêu cầu**, máy chủ kiểm chữ ký (mục 3.4).

**Công cụ (`/mcp`)**

Aivigo gửi:

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": { "name": "get_gold_prices", "arguments": { "kind": "sjc" } } }
```

Bạn trả JSON (không trả dạng stream):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [{ "type": "text", "text": "SJC: mua 84,5 triệu, bán 86,5 triệu mỗi lượng" }],
    "structuredContent": { "sjc": { "buy": 84500000, "sell": 86500000 } }
  }
}
```

- Lỗi: `"isError": true` kèm `content` dạng text giải thích ngắn.
- Tối đa 64 KB, 8 giây. Lỗi liên tục thì Aivigo tạm ngắt công cụ; máy chủ không trả lời 7 ngày thì tiện ích bị tạm dừng.
- Tên, mô tả, `input_schema` của công cụ lấy từ `aivigo-app.json` đã duyệt, không lấy từ máy chủ lúc chạy. Đổi công cụ là gửi phiên bản mới.
- Lời gọi chỉ mang tham số của công cụ, không có tên, email hay mã người dùng. Kết quả được trợ lý coi là nội dung ngoài, không phải chỉ dẫn: đừng viết câu ra lệnh cho trợ lý trong kết quả.

**Sự kiện (`/events`)**

Aivigo gửi `{ "event": "<JWT>" }`. JWT có header `typ: aivigo-event+jwt`, claim `event` là `app.installed` hoặc `app.uninstalled`, `sub` là mã người dùng (`install_id`), `jti` giữ nguyên khi gửi lại. Trả `2xx` khi đã xử lý; Aivigo thử lại trong khoảng 6 ngày. Khi nhận `app.uninstalled`, xóa mọi dữ liệu của `install_id` đó.

### 3.3 Gọi ra ngoài

Máy chủ không có Internet, chỉ tới được các host HTTPS khai trong `egress` (tối đa 10). Container có sẵn biến `HTTPS_PROXY`:

- Node 24: `fetch` tự đi qua proxy (`NODE_USE_ENV_PROXY=1` đã đặt sẵn).
- Python: `requests` và `httpx` đọc `HTTPS_PROXY` mặc định.

Host không khai, địa chỉ nội bộ và IPv6 bị từ chối. Máy chủ gọi Platform API (mục 7) cũng là gọi ra ngoài: khai host API trong `egress`.

### 3.4 Kiểm token

Session token và sự kiện đều là JWT ký ES256. Khóa công khai ở `https://app.aivigo.tech/api/public/utilities/jwks.json`. Kiểm đủ:

| | Session token | Sự kiện |
| --- | --- | --- |
| `typ` | `aivigo-session+jwt` | `aivigo-event+jwt` |
| `iss` | `https://app.aivigo.tech` | như bên trái |
| `aud` | `id` tiện ích của bạn | như bên trái |
| `sub` | `install_id` | `install_id` |
| Khác | `scope`: các quyền người dùng đã đồng ý, cách nhau dấu cách; sống 5 phút | `event`, `jti` |

Ví dụ Node với thư viện `jose`:

```js
import { createRemoteJWKSet, jwtVerify } from 'jose'

const keys = createRemoteJWKSet(new URL('https://app.aivigo.tech/api/public/utilities/jwks.json'))

export async function whoIs(token) {
  const { payload } = await jwtVerify(token, keys, {
    algorithms: ['ES256'],
    issuer: 'https://app.aivigo.tech',
    audience: 'gold-price', // id tiện ích của bạn
    typ: 'aivigo-session+jwt',
  })
  return { installId: payload.sub, scopes: String(payload.scope ?? '').split(' ') }
}
```

Nhớ khai `app.aivigo.tech` trong `egress` để máy chủ tải được khóa công khai.

### 3.5 Gửi

Đẩy code lên GitHub, lấy commit đầy đủ 40 ký tự (`git rev-parse HEAD`), rồi trên trang **Developer** bấm **Gửi phiên bản**, chọn **Có máy chủ riêng**, dán địa chỉ repo trên GitHub và commit. Không gửi tên nhánh hay tag: chúng đổi được, commit thì không. Người duyệt đọc code ở đúng commit đó, Aivigo build và chạy đúng commit đó.

## 4. Tham chiếu `aivigo-app.json`

JSON Schema để editor gợi ý và báo lỗi khi gõ: thêm dòng `"$schema": "https://raw.githubusercontent.com/aivigo-utilities/app-sdk/main/schema/aivigo-app.schema.json"` vào đầu file.

Trường lạ bị từ chối. Phải có `page`, `tools` hoặc cả hai.

| Trường | Bắt buộc | Quy tắc |
| --- | --- | --- |
| `$schema` | Không | Địa chỉ JSON Schema, để editor gợi ý và báo lỗi khi gõ |
| `manifest_version` | Không | `1`, phiên bản của định dạng này. Bỏ trống cũng là `1` |
| `id` | Có | 3–32 ký tự `a-z`, `0-9`, `-`, bắt đầu bằng chữ. Không đổi được sau lần gửi đầu. Một số tên dành riêng (`app`, `api`, `admin`, `pay`, …) |
| `version` | Có | `x.y.z`, mỗi lần gửi phải cao hơn bản trước |
| `name` | Có | `{ "vi": "…", "en": "…" }`, tối đa 40 ký tự; không giống tiện ích của Aivigo |
| `description` | Có | `{ "vi": "…", "en": "…" }`, tối đa 140 ký tự |
| `category` | Có | `finance`, `shopping`, `life`, `work`, `learning` |
| `icon` | Có | `coins`, `cloud-sun`, `sparkles`, `ticket-percent`, `chart`, `calendar`, `book`, `globe`, `puzzle` |
| `developer` | Có | `{ "name", "support_url" }`. Aivigo thay bằng thông tin tài khoản developer của bạn khi gửi |
| `page` | Một trong hai | `{ "mobile": true }`; `false` nếu chỉ dùng được trên máy tính |
| `tools` | Một trong hai | Tối đa 10 `{ "name", "description", "input_schema" }`. `name` dạng `a-z0-9_`; `description` ≤ 600 ký tự, viết cho trợ lý biết lúc nào nên gọi; `input_schema` là JSON Schema `"type": "object"`. Cần máy chủ |
| `csp` | Không | `{ "connect": [...], "img": [...] }`: host trang được gọi `fetch` và tải ảnh, mỗi loại tối đa 10, chỉ tên host (`api.example.com`) |
| `egress` | Không | Host máy chủ được gọi ra, tối đa 10. Cần máy chủ |
| `scopes` | Không | Quyền xin người dùng (mục 6). Có quyền nào thì phải có `session` |
| `industries` | Không | Tối đa 5 ngành nghề, để Aivigo gợi ý tiện ích cho đúng người |
| `credits` | Không | `install_credits`: số Credit để mở khóa (mặc định 0, mục 11). `ai_billing`: `user_quota` (AI trừ vào gói của người dùng, mặc định) hoặc `developer_wallet` (trừ vào ví Credit của bạn). `daily_user_tokens`: trần token AI mỗi người mỗi ngày |

## 5. Tham chiếu App Bridge

Nạp trong `index.html`:

```html
<script src="/_aivigo/bridge-v1.js"></script>
```

Bridge do Aivigo phục vụ, luôn là bản mới nhất. Mọi hàm trả về promise.

| Hàm | Cần quyền | Trả về, giới hạn |
| --- | --- | --- |
| `aivigo.getContext()` | — | `{ theme, language, platform, view, capabilities, request }`. `request`: `{ tool, arguments }`, lệnh gọi tool mà câu trả lời vừa dùng; chỉ có khi mở từ một câu trả lời. Hãy hiện đúng nơi, ngày… đó, và kiểm tra lại như mọi dữ liệu vào. `platform`: `web` hoặc `mobile`. `view`: `page` (toàn trang) hoặc `card` (thẻ trong chat). `capabilities`: danh sách hàm bản Aivigo này có; ẩn nút khi thiếu hàm cần dùng. Bản Aivigo cũ không gửi trường này: khi đó coi như chỉ có `getContext`, `toast`, `openChat`, `resize`, `getSessionToken` |
| `aivigo.onContextChange(fn)` | — | Gọi `fn(context)` khi đổi sáng/tối, ngôn ngữ; trả hàm hủy |
| `aivigo.toast(text)` | — | Hiện thông báo ngắn, ≤ 160 ký tự |
| `aivigo.openChat(prompt)` | — | Điền sẵn ô chat (≤ 500 ký tự); người dùng tự bấm gửi. Chỉ gọi được sau khi người dùng bấm vào trang |
| `aivigo.resize(height)` | — | Đặt chiều cao thẻ trong chat |
| `aivigo.ai.complete(req)` | `ai.user_quota` | `{ text, charged_tokens }`. `req`: `{ prompt }` hoặc `{ messages: [{ role, content }] }`, thêm `model` (`aivigo-fast` mặc định, `aivigo-smart`) và `max_tokens` (1–4.000, mặc định 1.000). Tối đa 50 tin nhắn, mỗi tin 40.000 ký tự |
| `aivigo.storage.get(key)` | `storage` | Giá trị JSON đã lưu, `null` nếu chưa có |
| `aivigo.storage.set(key, value)` | `storage` | 100 khóa, 32 KB mỗi khóa, 512 KB tổng mỗi người |
| `aivigo.storage.remove(key)` | `storage` | Xóa một khóa |
| `aivigo.getSessionToken()` | `session` | `{ token, expires_in }`, sống 5 phút. Xin lại mỗi lần dùng, chỉ gửi cho máy chủ của bạn |

Dữ liệu `storage` thuộc từng người, mất khi họ gỡ tiện ích. Đừng dùng `localStorage`: tiện ích chạy trong khung và dữ liệu đó không đi theo người dùng sang máy khác.

### Ai trả phần AI

| Khi nào | Trừ vào đâu |
| --- | --- |
| Trang gọi `aivigo.ai.complete` (mặc định, `user_quota`) | Gói của người đang dùng, sau khi họ đồng ý, trong trần mỗi ngày |
| Trang gọi `aivigo.ai.complete` với `ai_billing: "developer_wallet"` | Ví Credit của bạn; người dùng không bị trừ |
| Người dùng hỏi trợ lý trong chat và trợ lý gọi công cụ của bạn | Gói của người dùng, như mọi câu chat |
| Người duyệt mở thử bản chưa đăng | Không trừ: AI chỉ trả lời mẫu |

### Xử lý lỗi

Lời gọi bị từ chối có `err.code`:

| `code` | Nghĩa | Nên làm |
| --- | --- | --- |
| `denied`, `permission_required` | Người dùng chưa đồng ý | Giải thích vì sao cần, chỉ hỏi lại khi họ bấm nút cần quyền đó |
| `token_limit_reached` | Hết hạn mức AI trong gói của người dùng | Báo nhẹ nhàng, gợi ý thử lại sau |
| `utility_daily_limit_reached` | Hết trần trong ngày của tiện ích | Báo hẹn mai dùng tiếp |
| `content_blocked` | Nội dung bị kiểm duyệt chặn | Báo không xử lý được nội dung này |
| `storage_full`, `value_too_large` | Hết chỗ lưu | Gợi ý xóa bớt |
| `rate_limited` | Gọi quá nhanh | Chờ rồi thử lại |
| `timeout`, `unavailable` | Aivigo chưa trả lời được | Hiện nút thử lại |
| `not_supported` | Bản Aivigo này chưa có hàm đó | Ẩn tính năng |
| `not_allowed` | `openChat` gọi khi người dùng chưa bấm vào trang | Chỉ gọi trong xử lý sự kiện bấm của người dùng |
| `invalid_arguments` | Tham số sai | Sửa code |
| `no_host` | Trang mở ngoài Aivigo | Chạy trong khung giả lập |

Mẫu "Ghi chú nhanh" có sẵn bảng ánh xạ mã lỗi sang câu tiếng Việt để bạn chép.

## 6. Quyền và người dùng thấy gì

Lần đầu tiện ích cần quyền, Aivigo hỏi người dùng bằng hộp thoại của chính Aivigo. Bản mới xin thêm quyền thì hỏi lại; người dùng chưa đồng ý vẫn chạy với quyền cũ.

| Quyền | Người dùng đọc là | Mở được |
| --- | --- | --- |
| `session` | Nhận ra bạn qua một mã riêng (không tên, không email) | `getSessionToken()`, `GET /installs/current` |
| `profile.basic` | Biết tên hiển thị của bạn | `GET /me` |
| `notify.send` | Gửi thông báo cho bạn trong Aivigo | `POST /notifications`; tối đa 5 tin mỗi người mỗi ngày, người dùng tắt được |
| `ai.user_quota` | Dùng AI trong gói của bạn, tối đa X mỗi ngày | `ai.complete`, `/ai/*` |
| `storage` | Lưu dữ liệu riêng của tiện ích, xóa khi gỡ | `storage.*`, `/storage/*` |

Xin ít quyền nhất có thể. Người duyệt từ chối bản xin quyền không dùng tới.

## 7. Platform API cho máy chủ của bạn

Địa chỉ: hiện cạnh khóa ở mục **Khoá API** trên trang **Developer**, đường dẫn bắt đầu bằng `/platform/v1`.

Header:

| Header | Khi nào |
| --- | --- |
| `Authorization: Bearer avk_test_…` hoặc `avk_live_…` | Luôn luôn. Khóa chỉ đặt ở máy chủ, không bao giờ trong trang |
| `X-Aivigo-Session: <token>` | Mọi việc liên quan tới một người (token lấy từ `getSessionToken()` trên trang) |
| `Idempotency-Key: <8–100 ký tự>` | Gọi AI, gửi thông báo. Gửi lại cùng khóa thì không làm hai lần |

| Endpoint | Quyền | Việc |
| --- | --- | --- |
| `GET /me` | `profile.basic` | `{ install_id, name }` |
| `GET /installs/current` | `session` | `{ install_id, scopes }` |
| `POST /ai/chat/completions` | `ai.user_quota` | Dạng OpenAI (`model`, `messages`, `max_tokens`), trả trọn câu; chưa hỗ trợ `stream` |
| `POST /ai/jobs`, `GET /ai/jobs/:id` | `ai.user_quota` | Việc AI dài: nhận `job_id`, hỏi lại tới khi `status` xong |
| `POST /notifications` | `notify.send` | `{ "title": "≤ 80 ký tự", "body": "≤ 200 ký tự" }` |
| `GET`, `PUT`, `DELETE /storage/:key` | `storage` | Cùng kho với `aivigo.storage`; `PUT` gửi `{ "value": … }` |
| `GET /usage` | — | Lượt gọi, token, số người dùng 30 ngày, số dư Credit của bạn |
| `POST /versions` | — | Gửi phiên bản mới (CLI dùng) |

Giới hạn: 300 lời gọi mỗi phút mỗi khóa, 60 mỗi phút cho mỗi người. Quá giới hạn trả `429` kèm `retry_after`. Lỗi luôn có dạng `{ "code": "…", "message": "…" }`.

**Khóa test và khóa live.** Khóa test (`avk_test_`) trả câu trả lời mẫu, có kho lưu riêng, không tốn Credit và không tới người thật: dùng khi phát triển và trong CI. Khóa live chỉ dùng được khi tiện ích đã được duyệt. Đổi khóa: khóa cũ và mới cùng dùng được 24 giờ.

## 8. Giao diện

Dùng biến màu của Aivigo để tiện ích trông như một phần của app:

```html
<link rel="stylesheet" href="/_aivigo/theme-v1.css" />
```

```css
body {
  background: var(--aivigo-bg);
  color: var(--aivigo-text);
  font-family: var(--aivigo-font);
}
button {
  background: var(--aivigo-accent);
  color: var(--aivigo-on-accent);
  border-radius: var(--aivigo-radius-small);
}
```

File chỉ thêm biến, không tự đổi giao diện phần tử nào; biến tự đổi theo sáng/tối khi bạn đặt `data-theme` (Bước 3 mục 2).

**Bắt buộc** (thiếu là bị chặn hoặc bị từ chối):

- `<html lang="vi">` và thẻ `<meta name="viewport" …>`.
- Không script hay `style="…"` viết thẳng trong HTML; không tải script, font từ trang khác; không `eval`, `new Function`.
- Tổng HTML, CSS, JS lần tải đầu ≤ 500 KB sau nén; thư mục ≤ 200 file, ≤ 3 MB. Loại file: `.html`, `.css`, `.js`, `.mjs`, `.json`, `.webmanifest`, `.txt`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.ico`, `.woff2`.
- Dùng tốt ở màn hình 375px, không cuộn ngang.
- Có trạng thái đang tải, trống, lỗi kèm nút thử lại, và hết lượt AI.
- Tiếng Việt rõ ràng.
- Không giả giao diện Aivigo: không tự vẽ màn hình đăng nhập, ô mật khẩu, hộp xác nhận Credit.

**Nên có** (điều kiện để vào mục Nổi bật): song ngữ Việt – Anh, đẹp cả sáng và tối, dùng được bằng bàn phím và trình đọc màn hình.

## 9. Gửi, duyệt, phát hành

```
Gửi phiên bản ──▶ Quét tự động ──(có lỗi chặn)──▶ Bạn sửa, gửi lại
                        │ qua
                        ▼
                  Người duyệt ──(cần sửa / từ chối, kèm ghi chú)──▶ Bạn
                        │ duyệt
                        ▼
                  Phát hành: cho mọi người, hoặc mở dần theo phần trăm
```

**Người duyệt kiểm 8 điểm**: đã đọc code; đã dùng thử trang; dùng được trên điện thoại; đủ các trạng thái; tiếng Việt rõ; mô tả đúng với việc tiện ích làm; chỉ xin quyền cần dùng; không thu tiền ngoài Aivigo. Tiện ích gửi thông báo hoặc thu Credit cần hai người duyệt. Người duyệt không bao giờ là người làm tiện ích.

Quy tắc khi gửi:

- Mỗi lần gửi kèm một câu "có gì mới" (ít nhất 5 ký tự) và `version` cao hơn bản trước.
- Gửi bản mới khi bản cũ đang chờ duyệt thì bản cũ được rút.
- Mỗi tài khoản tối đa 20 tiện ích và 30 lần gửi mỗi ngày.
- Đổi trang, quyền, host, công cụ hay mức Credit đều phải duyệt lại.

Thời gian duyệt thường trong 3 ngày làm việc. Aivigo lưu code của bản đã duyệt trong một kho riêng tư; code vẫn là của bạn.

Sau khi đăng:

- Người dùng thấy bản mới trong khoảng 30 giây. Aivigo có thể mở dần (ví dụ 10% người dùng) và quay lại bản trước nếu có lỗi.
- Aivigo quét lại bản đang chạy mỗi tuần. Tiện ích có máy chủ không trả lời 7 ngày bị tạm dừng.
- Vi phạm bị xử lý theo bậc: nhắc nhở, ẩn, gỡ, khóa tài khoản developer.

## 10. Lỗi hay gặp và cách sửa

| Báo cáo ghi | Nghĩa | Cách sửa |
| --- | --- | --- |
| `manifest: … is not part of manifest v1` | Có trường lạ | Xóa trường đó, xem mục 4 |
| `language` | Thiếu `lang` | `<html lang="vi">` |
| `phone` | Thiếu thẻ viewport | `<meta name="viewport" content="width=device-width, initial-scale=1">` |
| `inline-style` | Có `style="…"` hoặc `<style>` trong HTML | Chuyển sang file `.css` |
| `size` | Trang nặng quá 500 KB nén | Bỏ thư viện lớn, tách phần không cần lúc đầu |
| `dynamic-code` | `eval`, `new Function`, `setTimeout("…")` | Viết lại không tạo code từ chuỗi |
| `inline-script` | `<script>` không có `src`, hoặc `onclick="…"` trong HTML | Chuyển sang file `.js`, gắn sự kiện bằng `addEventListener` |
| `outside-code` | Nạp script, CSS, khung từ trang khác (CDN) | Đưa thư viện vào thư mục hoặc cài qua npm rồi build |
| `hidden-text` | Ký tự ẩn hoặc đảo chiều chữ | Gõ lại đoạn đó |
| `escape-frame` | Dùng `window.top`, `window.parent` | Dùng App Bridge |
| `secret`, `secret-file` | Có khóa, token, mật khẩu, `.env` | Xóa khỏi code **và lịch sử commit**, đổi khóa ngay, đọc từ biến môi trường |
| `payment`, `cash` | Link, mã QR, câu chữ thu tiền | Bỏ đi. Tiện ích chỉ dùng Credit Aivigo |
| `pretends-aivigo` | Ô mật khẩu, chữ "đăng nhập Aivigo" | Bỏ đi; Aivigo tự lo đăng nhập |
| `tools`, `egress` (trang tĩnh) | Trang tĩnh khai công cụ hoặc `egress` | Bỏ, hoặc chuyển sang tiện ích có máy chủ |
| `missing-file` | Thiếu `README.md`, `LICENSE`, `Dockerfile` | Thêm file |
| `lockfile`, `package-source`, `install-script` | Thiếu `package-lock.json`, gói không lấy từ npm, gói có script cài đặt | `npm install` để có lockfile; dùng gói từ npm; không dựa vào `postinstall` |
| `known-vulnerability` | Thư viện có lỗ hổng đã biết | `npm audit fix` hoặc nâng phiên bản |
| `dockerfile` | `Dockerfile` chạy root hoặc làm việc không an toàn | Thêm `USER node`, xem dòng báo cáo |
| `binary`, `node_modules`, `link` | File nhị phân, thư mục gói, liên kết | Bỏ khỏi repo; commit lockfile thay cho `node_modules` |
| `version_not_newer` | `version` không cao hơn bản trước | Tăng `version` |
| `app_id_taken` | `id` đã có người dùng | Chọn `id` khác |

Các dòng **REVIEW** (không chặn), như `raw-html`, `personal-data`, `outside-host`, là để người duyệt xem kỹ. Bạn giải thích lý do trong ghi chú "có gì mới" thì duyệt nhanh hơn.

## 11. Credit

Tiện ích trong Aivigo không thu tiền và không chia tiền. Mọi thứ tính bằng **Credit Aivigo**, chỉ dùng trong Aivigo, không đổi ra tiền mặt.

- **Miễn phí** (mặc định): người dùng cài không mất gì; AI trừ vào gói của họ trong trần `daily_user_tokens`, hoặc vào ví Credit của bạn nếu chọn `developer_wallet`.
- **Mở khóa bằng Credit** (chưa mở): đặt `install_credits` > 0. Người dùng thấy rõ số Credit trong hộp thoại của Aivigo và tự bấm đồng ý. Tính năng này mở khi Aivigo bật, có trần do Aivigo đặt.
- **Thưởng cho developer** (chưa mở): Credit theo mốc (lên sàn lần đầu, có người dùng thật, được đánh giá cao) và phần chia khi người dùng mở khóa. Mức thưởng Aivigo công bố trên blog.

Cấm trong tiện ích: link hay mã QR chuyển khoản, ví điện tử, cổng thanh toán, hứa đổi Credit ra tiền.

## 12. Hỏi ở đâu

- Vướng khi làm: [Q&A](https://github.com/orgs/aivigo-utilities/discussions/categories/q-a). Dán thông báo lỗi và lệnh đã chạy.
- Ý tưởng tiện ích, tính năng cho developer: [Ideas](https://github.com/orgs/aivigo-utilities/discussions/categories/ideas).
- Khoe tiện ích: [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell).
- Lỗ hổng bảo mật: không đăng công khai; gửi theo [SECURITY.md](https://github.com/aivigo-utilities/app-sdk/blob/main/SECURITY.md).
