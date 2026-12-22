---
description: Quy ước API và cơ sở dữ liệu trong server/
globs: server/**/*
---

# Quy ước backend và dữ liệu

- Hủy lịch không xóa dòng trong bảng `bookings`, phải ghi `cancelled_at`.
- Đặt hoặc đổi lịch trùng giờ cùng phòng phải trả mã HTTP `409`.
- Không được xóa phòng đã từng có lịch đặt.
