# Quy ước dự án đặt phòng họp (Phương án A - một file)

## Công nghệ và cấu hình
- Dùng React và Vite (`package.json`).
- Cổng API backend là `5191` (`vite.config.js` proxy `/api` tới `http://localhost:5191`).

## Giao diện (Frontend)
- Màu chính là `#b3121b` (`--primary` trong `src/styles.css`).
- Ngày hiển thị dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp `confirm()`.

## API và dữ liệu (Backend)
- Hủy lịch không xóa dòng, ghi `cancelled_at`.
- Trùng giờ cùng phòng trả mã HTTP `409`.
- Không được xóa phòng đã từng có lịch.
