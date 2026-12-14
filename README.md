# tred-ptb

## REA: Reverse Engineer Anything

Repo này bật sẵn plugin [REA](https://github.com/morluto/rea) (MIT) cho Claude Code
qua `.claude/settings.json`. Plugin gồm skill `reverse-engineer-anything` và MCP server `rea`
(gói npm `rea-agents`, bản cố định theo marketplace của REA).

### Dùng thế nào

1. Cài [Node.js](https://nodejs.org/) (cần lệnh `node` trong PATH).
2. Clone repo, mở Claude Code trong thư mục này và chọn **Trust** khi được hỏi.
   Claude Code sẽ đề nghị cài marketplace `rea` và plugin `rea@rea`, bấm đồng ý.
3. Khởi động lại Claude Code, rồi kiểm tra bằng `/plugin` hoặc `/mcp` (phải thấy `rea`).
4. Hỏi Claude kiểu: "Dùng REA phân tích tính năng X của app Y".

Phân tích file native (exe, dylib, ELF…) cần thêm một công cụ decompile như Hopper,
Ghidra hoặc IDA trên máy. Phân tích app JavaScript/Electron và website thì không cần.

Không muốn dùng plugin? Có thể cài REA cho cả máy bằng `npx rea-agents setup`
(chạy ở thư mục ngoài project). Xem [hướng dẫn cài đặt](https://rea.tools/get-started/).

Chỉ dùng REA với phần mềm bạn có quyền phân tích. Xem
[DISCLAIMER](https://github.com/morluto/rea/blob/main/DISCLAIMER.md) của REA.
