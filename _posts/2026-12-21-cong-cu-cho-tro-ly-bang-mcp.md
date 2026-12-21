---
layout: post
title: "Viết công cụ cho trợ lý AI bằng MCP, từng bước với get_gold_prices"
date: 2026-12-21 06:45:00 +0700
---

Phần làm tiện ích "thông minh" là công cụ cho trợ lý. Aivigo dùng chuẩn mở [Model Context Protocol](https://modelcontextprotocol.io) (MCP), nên kiến thức ở đây dùng được cả ngoài Aivigo.

## Công cụ là một hàm có mô tả

Trong [gold-price](https://github.com/aivigo-utilities/gold-price), công cụ `get_gold_prices` được đăng ký với SDK chính thức của MCP:

```ts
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
    const answer = { currency: 'VND', source: '…', updated_at: '…', prices: [ … ] };
    return { structuredContent: answer, content: [{ type: 'text', text: JSON.stringify(answer) }] };
  },
);
```

Ba điều đáng chú ý:

1. **Mô tả lấy từ `aivigo-app.json`.** Một nơi khai báo duy nhất, không lệch giữa code và bản đã duyệt.
2. **Tham số có giá trị mặc định.** Người dùng hỏi "giá vàng?" thì trợ lý gọi không kèm tham số vẫn ra kết quả.
3. **Trả cả `structuredContent` lẫn văn bản.** Dữ liệu có cấu trúc giúp trợ lý trích đúng con số.

## Không giữ phiên

Công cụ được phục vụ ở `POST /mcp` theo kiểu Streamable HTTP, **mỗi lời gọi một server, không giữ phiên**:

```ts
const transport = new StreamableHTTPServerTransport({ sessionIdGenerator: undefined, enableJsonResponse: true });
```

Nhờ vậy, bản nào của tiện ích cũng trả lời được mọi lời gọi; nhân bản tiện ích khi đông người dùng không phải làm gì thêm.

## Trả lời cho trợ lý, không cho người

Kết quả công cụ đi vào trợ lý, rồi trợ lý viết câu trả lời. Vài kinh nghiệm:

- Ghi rõ đơn vị và thời điểm cập nhật (`updated_at`), để trợ lý nói "giá lúc 9 giờ sáng".
- Ghi nguồn dữ liệu, để trợ lý dẫn nguồn.
- Đừng viết câu chỉ dẫn cho trợ lý trong kết quả. Aivigo coi kết quả công cụ là nội dung ngoài, không phải mệnh lệnh.
- Giữ kết quả gọn: chỉ trả những trường cần cho câu hỏi.

## Thử ngay

Chạy `npm run dev` trong repo mẫu. Khung giả lập Aivigo cho xem mỗi lời gọi tiện ích nhận và trả gì.
