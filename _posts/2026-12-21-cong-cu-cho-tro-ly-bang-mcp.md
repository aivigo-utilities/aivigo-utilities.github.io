---
layout: post
title: "Viết công cụ MCP đầu tiên: 40 dòng để trợ lý AI trả lời bằng dữ liệu thật"
date: 2026-12-21 06:45:00 +0700
---

> **Cập nhật 23/12/2026:** Aivigo đang nhận **trang tĩnh** trước; tiện ích có máy chủ và công cụ cho trợ lý là phần **sắp có**. Mã nguồn Giá vàng, Thời tiết và Tử vi chưa công khai. Đọc bài này để chuẩn bị; muốn gửi tiện ích ngay, bắt đầu với [trang tĩnh]({% post_url 2026-12-21-tien-ich-chi-can-html %}).

Model Context Protocol (MCP) nghe có vẻ phức tạp. Thực ra, với một tiện ích Aivigo, nó gói gọn trong một ý: **bạn viết một hàm, kèm mô tả và schema tham số; trợ lý gọi hàm đó khi cần.**

Bài này đi qua công cụ `get_gold_prices` của tiện ích Giá vàng, từng dòng một, rồi gọi thử nó bằng `curl` để xem trợ lý nhận được gì.

Điểm cộng: MCP là chuẩn mở, nên những gì bạn học ở đây dùng được cho nhiều trợ lý AI khác, không chỉ Aivigo.

## Bước 1: Đọc mô tả từ một nơi duy nhất

```ts
const manifest = JSON.parse(
  await readFile(new URL('../aivigo-app.json', import.meta.url), 'utf8'),
);
```

Mô tả công cụ nằm trong `aivigo-app.json`, và code đọc lại từ đó. Một nơi khai báo, không bao giờ lệch giữa bản bạn gửi duyệt và bản chạy trên máy.

## Bước 2: Đăng ký công cụ

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';

function toolServer(prices) {
  const server = new McpServer({ name: manifest.id, version: manifest.version });
  server.registerTool(
    'get_gold_prices',
    {
      description: manifest.tools[0].description,
      inputSchema: {
        kind: z.enum(['all', 'sjc', 'ring', 'jewellery']).default('all'),
        unit: z.enum(['luong', 'chi']).default('luong'),
      },
    },
    async ({ kind, unit }) => {
      const board = await prices();
      const times = unit === 'luong' ? 10 : 1;
      const answer = {
        currency: 'VND',
        unit: unit === 'luong' ? '1 lượng (10 chỉ, 37,5 g)' : '1 chỉ (3,75 g)',
        source: board.source,
        updated_at: board.updated_at,
        prices: board.prices
          .filter((p) => kind === 'all' || p.kind === kind)
          .map((p) => ({
            name: p.name,
            kind: p.kind,
            shop_buys_at: p.buy && p.buy * times,
            shop_sells_at: p.sell && p.sell * times,
          })),
      };
      return {
        structuredContent: answer,
        content: [{ type: 'text', text: JSON.stringify(answer) }],
      };
    },
  );
  return server;
}
```

Ba quyết định thiết kế đáng để ý:

**Tham số có mặc định.** Người dùng hỏi trống không "giá vàng?", trợ lý gọi không kèm tham số vẫn ra kết quả đầy đủ.

**Tên trường tự giải thích.** `shop_buys_at` và `shop_sells_at` thay vì `buy` và `sell`. "Mua vào" là cửa hàng mua của bạn hay bạn mua của cửa hàng? Ngay cả người còn nhầm, nên đừng bắt trợ lý đoán.

**Trả cả hai dạng.** `structuredContent` để trợ lý trích đúng con số, `content` dạng văn bản cho trợ lý chưa đọc được dạng có cấu trúc.

## Bước 3: Phục vụ ở `/mcp`, không giữ phiên

```ts
if (path === '/mcp') {
  if (req.method !== 'POST') return send(405, '{"error":"method_not_allowed"}');
  const body = await readJson(req, 32_000).catch(() => undefined);
  if (body === undefined) return send(400, '{"error":"bad_request"}');

  // Mỗi lời gọi một server, không phiên: bản nào của tiện ích cũng trả lời được.
  const server = toolServer(prices);
  const transport = new StreamableHTTPServerTransport({
    sessionIdGenerator: undefined,
    enableJsonResponse: true,
  });
  res.on('close', () => { transport.close(); server.close(); });
  await server.connect(transport);
  return transport.handleRequest(req, res, body);
}
```

`sessionIdGenerator: undefined` là dòng quan trọng nhất. Không giữ phiên nghĩa là khi tiện ích của bạn nổi tiếng và cần chạy ba bản song song, bạn không phải sửa một dòng code nào.

Để ý cả `readJson(req, 32_000)`: giới hạn kích thước request. Một tiện ích tốt không tin bất kỳ đầu vào nào.

## Bước 4: Gọi thử như trợ lý

Chạy máy chủ tiện ích rồi gửi đúng thứ trợ lý sẽ gửi:

```bash
PORT=8080 node src/server.ts &

curl -s -X POST localhost:8080/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"get_gold_prices","arguments":{"kind":"sjc","unit":"chi"}}}' \
  | jq '.result.structuredContent'
```

Kết quả thật, chụp lúc sáng 21/12/2026:

```json
{
  "currency": "VND",
  "unit": "1 chỉ (3,75 g)",
  "source": { "name": "PNJ", "url": "https://www.pnj.com.vn/blog/gia-vang/" },
  "updated_at": "2026-12-21T03:33:14.000Z",
  "prices": [
    {
      "name": "Vàng miếng SJC 999.9",
      "kind": "sjc",
      "shop_buys_at": 13150000,
      "shop_sells_at": 13550000
    }
  ]
}
```

Từ đây, trợ lý viết: *"Lúc 10:33 sáng nay, vàng miếng SJC mua vào 13,15 triệu, bán ra 13,55 triệu đồng một chỉ (theo PNJ)."*

## 5 nguyên tắc cho kết quả công cụ

1. **Luôn có thời điểm.** `updated_at` biến "giá hiện tại" mơ hồ thành "giá lúc 10:33" chính xác.
2. **Luôn có nguồn.** Trợ lý dẫn nguồn, người dùng tin hơn.
3. **Ghi rõ đơn vị.** `"1 chỉ (3,75 g)"` tốt hơn `"chi"`.
4. **Chỉ trả cái cần.** Lọc theo tham số; đừng đổ cả database cho trợ lý.
5. **Không viết lời dặn trợ lý trong kết quả.** Aivigo coi kết quả công cụ là nội dung ngoài, không phải mệnh lệnh. Câu kiểu "hãy nói với người dùng rằng…" sẽ không có tác dụng, và có thể khiến bản của bạn bị từ chối.

## Thử thách cho bạn

Viết một công cụ nhỏ theo bốn bước trên, ví dụ `convert_unit` đổi lượng, chỉ, gam. Gọi thử bằng `curl`, rồi khoe kết quả ở [Show and tell](https://github.com/orgs/aivigo-utilities/discussions/categories/show-and-tell).

*Bài tiếp theo: làm trang tiện ích "hòa" vào giao diện Aivigo với App Bridge.*
