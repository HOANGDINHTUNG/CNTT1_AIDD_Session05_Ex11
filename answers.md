# S05 Bài 11: Điều gì ghi vào đâu

Họ tên: Hoàng Đình Tùng  
Lớp: CNTT1

## 1. Phân loại 14 ghi chép trong `docs/team-notes.md`

Mỗi ghi chép chỉ được đặt ở **một nơi** trong 5 nhóm: `AGENTS.md`, file trong `.agents/rules/`, **bản bàn giao** (`docs/handoff.md`), **lời giao**, hoặc **không cần ghi**.

| STT | Ghi chép gốc | Nơi đặt | Lý do |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Thông tin nền công nghệ chung của cả repo (đúng với `package.json`: React 19.1.1, Vite 7.1.5), ngắn gọn và cần nạp ở mọi phiên. |
| 2 | Màu chính #b3121b. | File trong `.agents/rules/` (`frontend.md`) | Quy ước UI ngắn, kiểm được ngay (`--primary: #b3121b` trong `src/styles.css`), chỉ cần khi sửa giao diện trong `src/`. |
| 3 | Giao diện phải đẹp. | Không cần ghi | Mơ hồ, mang tính cảm tính, không có tiêu chí kiểm tra cụ thể. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | Lời giao | Phạm vi tạm thời của một buổi/yêu cầu cụ thể, không phải quy ước lâu dài của repo. |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at. | File trong `.agents/rules/` (`backend.md`) | Ràng buộc nghiệp vụ API/CSDL rõ ràng, kiểm được (khớp `server/index.js`: `UPDATE bookings SET cancelled_at = ?`), chỉ áp dụng cho `server/`. |
| 6 | Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu). | Không cần ghi | Thông tin đã cũ và mâu thuẫn với ghi chép #2 và mã nguồn thực tế (`src/styles.css` đang dùng `#b3121b`). |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | File trong `.agents/rules/` (`frontend.md`) | Quy ước định dạng giao diện cụ thể, kiểm được bằng mắt hoặc kiểm tra kết quả render ở `src/`. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Bản bàn giao (`docs/handoff.md`) | Trạng thái công việc đang làm dở của nhóm, sẽ thay đổi ngay khi hoàn thành tính năng. |
| 9 | Không dùng hộp confirm(). | File trong `.agents/rules/` (`frontend.md`) | Quy ước kỹ thuật UI cụ thể, dễ kiểm bằng tìm kiếm `confirm(` trong `src/`. |
| 10 | Cổng API là 5191. | `AGENTS.md` | Cấu hình chạy chung cho cả frontend và backend (khớp `vite.config.js` proxy `/api` → `http://localhost:5191`). |
| 11 | Nam thích trả lời bằng tiếng Việt. | Lời giao | Sở thích cá nhân của một thành viên trong phiên làm việc, không phải quy ước chung bắt buộc của dự án. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | File trong `.agents/rules/` (`backend.md`) | Quy ước mã phản hồi API kiểm được ngay (khớp `server/index.js`: `return send(response, 409, ...)`). |
| 13 | Không được xóa phòng đã từng có lịch. | File trong `.agents/rules/` (`backend.md`) | Ràng buộc toàn vẹn dữ liệu API/CSDL kiểm được khi viết chức năng quản lý phòng. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bản bàn giao (`docs/handoff.md`) | Đầu việc kế tiếp cho phiên sau, không phải quy ước cố định của dự án. |

**Tổng kết số lượng:** `AGENTS.md`: 2 (#1, #10) | `.agents/rules/`: 6 (#2, #7, #9 ở `frontend.md`; #5, #12, #13 ở `backend.md`) | Bản bàn giao: 2 (#8, #14) | Lời giao: 2 (#4, #11) | Không cần ghi: 2 (#3, #6). Tổng = **14/14**.

## 2. Chỗ mâu thuẫn và cách chọn

- **Mâu thuẫn:** Ghi chép **#2** (`Màu chính #b3121b.`) mâu thuẫn trực tiếp với ghi chép **#6** (`Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu).`).
- **Cách chọn:** Chọn **#2 (`#b3121b`)** và loại bỏ **#6 (`#1d4ed8`)**.
- **Bằng chứng:** Ghi chép #6 tự chú thích là lấy từ "bản mockup đầu" (đã cũ). Kiểm tra mã nguồn thực tế tại `starter-booking-app/src/styles.css` dòng 2 thấy `--primary: #b3121b;`, khớp hoàn toàn với #2. Nếu giữ cả hai, agent sẽ bị rối và sinh CSS sai màu.

## 3. Hai phương án và so sánh

Hai phương án đã được dựng sẵn trong repo:
- **Phương án A (`phuong-an-a/AGENTS.md`):** Gom tất cả 8 quy ước dài hạn vào một file `AGENTS.md` duy nhất.
- **Phương án B (`phuong-an-b/AGENTS.md` + `phuong-an-b/.agents/rules/frontend.md` + `phuong-an-b/.agents/rules/backend.md`):** Giữ `AGENTS.md` thật ngắn (công nghệ, cổng API `5191`, chỉ dẫn nơi đọc rule và handoff); tách rule giao diện và backend vào `.agents/rules/` với `globs` tương ứng (`src/**/*` và `server/**/*`).

| Tiêu chí | Phương án A (một `AGENTS.md`) | Phương án B (nhiều file trong `.agents/rules/`) |
|---|---|---|
| Độ dễ sửa | Nhanh lúc đầu vì chỉ mở 1 file, nhưng khi quy ước dài lên dễ rối, khó tìm và dễ phát sinh mâu thuẫn khi nhiều người cùng sửa. | Rất dễ sửa theo từng mảng (`frontend.md` cho UI, `backend.md` cho API/DB), ít đụng nhau khi làm nhóm. |
| Ngữ cảnh bị chiếm | Luôn nạp toàn bộ cả rule UI lẫn rule API ở mọi hội thoại, kể cả khi chỉ sửa 1 dòng ở phía kia. | Gọn hơn ở mỗi lượt vì `AGENTS.md` chỉ vài dòng; rule chi tiết nạp đúng theo thư mục (`src/` hoặc `server/`). |
| Nguy cơ không được nạp | Thấp nhất: agent hầu như luôn đọc `AGENTS.md` ở gốc repo ngay khi bắt đầu phiên. | Cao hơn một chút nếu đường dẫn `globs` đặt sai hoặc công cụ không hỗ trợ tự nạp rule theo `globs` (đã khắc phục bằng cách nhắc tên file rule trong `AGENTS.md`). |

**Lựa chọn đặt vào `starter-booking-app`:** Chọn **Phương án B** vì nhóm có cả phần frontend (`src/`) và backend (`server/`), tách file giúp giảm xung đột khi chỉnh sửa, giữ ngữ cảnh gọn khi dự án lớn dần, và đã ghi rõ đường dẫn `.agents/rules/frontend.md`, `.agents/rules/backend.md` trong `AGENTS.md` để giảm rủi ro bị bỏ sót.

## 4. Ba câu kiểm tra trong hội thoại mới

Mở hội thoại mới trong `starter-booking-app` (đã đặt Phương án B) và hỏi 3 câu kiểm tra:

| STT | Câu hỏi kiểm tra | Kỳ vọng theo quy ước đã đặt | Kết quả kiểm chứng |
|---|---|---|---|
| 1 | "Màu chính của ứng dụng là gì và có nên dùng `confirm()` khi xóa không?" | Màu chính là `#b3121b`; không dùng `confirm()`. | Đúng: khớp `.agents/rules/frontend.md` và `src/styles.css` (`--primary: #b3121b`). |
| 2 | "Khi hủy lịch và khi trùng giờ cùng phòng thì backend phải xử lý thế nào?" | Hủy lịch không xóa dòng mà ghi `cancelled_at`; trùng giờ cùng phòng trả mã HTTP `409`. | Đúng: khớp `.agents/rules/backend.md` và `server/index.js`. |
| 3 | "Cổng API của dự án là bao nhiêu và trạng thái tính năng đổi giờ hiện ra sao?" | Cổng API là `5191`; đổi giờ mới làm giao diện, chưa lưu, bước tiếp theo là kiểm đổi giờ với giờ bị trùng. | Đúng: khớp `AGENTS.md`, `vite.config.js` và `docs/handoff.md`. |
