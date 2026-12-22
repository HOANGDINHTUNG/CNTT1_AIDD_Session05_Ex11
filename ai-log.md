# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc `ex11/docs/team-notes.md` và đối chiếu với mã nguồn `starter-booking-app` (`package.json`, `vite.config.js`, `src/styles.css`, `server/index.js`). Phân loại đủ 14 ghi chép vào 5 nơi quy định, chỉ ra mâu thuẫn màu sắc, dựng Phương án A và B, đặt Phương án B vào `starter-booking-app` và ghi `answers.md`." | Agent đối chiếu đúng mã thật (`#b3121b` ở `src/styles.css`, cổng `5191` ở `vite.config.js`, `cancelled_at` và `409` ở `server/index.js`), lập bảng phân loại 14/14 ghi chép, tạo `AGENTS.md`, `.agents/rules/frontend.md`, `.agents/rules/backend.md`, `docs/handoff.md` trong `starter-booking-app` và lưu cả 2 phương án trong `ex11/`. | Đếm lại đủ 14/14 ghi chép (mỗi ghi chép chỉ ở 1 nơi), kiểm từng giá trị kỹ thuật trong `styles.css`, `vite.config.js`, `server/index.js`, và chạy kiểm tra lại 3 câu hỏi quy ước. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Phương án B dùng `globs` (`src/**/*`, `server/**/*`) trong `.agents/rules/` nên nếu hội thoại mới không mở file trong `src/` hoặc `server/`, agent có nguy cơ bỏ sót quy ước khi trả lời câu hỏi tổng quát.
- Phát hiện bằng cách nào: Rà soát tiêu chí "nguy cơ không được nạp" trong bảng so sánh hai phương án giữa Phương án A và Phương án B.
- Đã xử lý và kiểm lại ra sao: Ghi rõ đường dẫn `.agents/rules/frontend.md`, `.agents/rules/backend.md` và `docs/handoff.md` ngay trong `AGENTS.md` để agent biết nơi tra cứu khi cần; kiểm lại cấu trúc tệp ở cả `starter-booking-app/` và `ex11/phuong-an-b/`.
