# Nhật ký giao việc — Session 05 Ex07

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đọc mã nguồn trong ex07/app và soạn AGENTS.md tối đa 15 dòng cho màn "Lịch theo phòng" và dự án: mỗi dòng phải kiểm chứng được, bỏ mọi thông tin code đã kể rõ (framework, port, cấu trúc thư mục), đủ 4 quy tắc nghiệp vụ của lễ tân.` | Tạo `ex07/app/AGENTS.md` đúng 10 dòng (1 tiêu đề + 9 quy ước kiểm được), phủ đủ 4 quy tắc nghiệp vụ, định dạng ngày giờ, màu sắc/class tái dùng và bảo toàn 3 màn cũ. | Chạy `wc -l ex07/app/AGENTS.md` (ra `10`, ≤ 15 dòng) và rà từng dòng xem có dòng nào thừa hoặc mơ hồ không. |
| 2 | *(Mở hội thoại mới)* `Dựng màn "Lịch theo phòng" cho lễ tân theo đúng quy ước trong AGENTS.md.` | Sửa `server/index.js` (hỗ trợ lọc `GET /api/bookings?roomId=<id>`), tạo mới `src/RoomSchedule.jsx` (chọn phòng, chỉ xem, hiển thị người đặt và ngày giờ theo chuẩn), gắn mục `Lịch theo phòng` vào `src/main.jsx` và thêm style đồng nhất vào `src/styles.css`. | Chạy server, kiểm 7 tình huống API (`GET /api/rooms`, `?roomId=1` xếp ngày giờ tăng dần, hủy `#3` rồi gọi `?roomId=2` ra `[]`, `?roomId=abc` ra `400`, các API cũ `POST`/`?owner=Nam`/`reschedule`), kiểm tĩnh `RoomSchedule.jsx` không chứa nút/form sửa-xóa, và chạy `npm run show:bookings`. |

## 2. Bảng đối chiếu từng dòng quy ước trong `AGENTS.md`

| Dòng `AGENTS.md` | Nội dung quy ước | Đạt? | Đã bấm / kiểm gì và kết quả |
|---|---|---|---|
| Dòng 1 | Thêm mục `Lịch theo phòng` vào `.app-nav` (sau `Lịch của tôi`), tiêu đề `<h1>` là `Lịch theo phòng` | **Đạt** | Kiểm `src/main.jsx`: nút `Lịch theo phòng` nằm cuối `.app-nav`, `TITLES.schedule === 'Lịch theo phòng'`; bấm chuyển màn đổi `<h1>` đúng `Lịch theo phòng`. |
| Dòng 2 | Chọn phòng từ `GET /api/rooms` (mặc định phòng đầu tiên) và tải lịch qua `GET /api/bookings?roomId=<id>` | **Đạt** | Kiểm `src/RoomSchedule.jsx` + gọi `GET /api/rooms` (`1:Phòng Sen`, `2:Phòng Trúc`, `3:Phòng Mai`); mặc định chọn `selectedRoomId = '1'` và tự gọi `/api/bookings?roomId=1` khi đổi `<select>`. |
| Dòng 3 | `GET /api/bookings` hỗ trợ lọc `roomId`, chỉ trả lịch chưa hủy (`cancelled_at IS NULL`), xếp `date ASC, start_time ASC` | **Đạt** | Gọi `GET /api/bookings?roomId=1` trả đúng thứ tự: `2026-12-14 07:30-08:30 (Linh)` → `2026-12-14 09:00-10:00 (Nam)` → `2026-12-16 08:00-09:00 (An)`. Hủy `#3` trên Phòng Trúc rồi gọi `?roomId=2` trả `[]`. `?roomId=abc` trả `400`. |
| Dòng 4 | Thẻ `.booking-card` hiện `.booking-title`, `Người đặt: <owner>`, ngày giờ `Thứ Hai, 14/12 · 09:00–10:00` | **Đạt** | Kiểm `src/RoomSchedule.jsx`: tái dùng đúng hàm `formatDate` và cấu trúc `.booking-card` / `.booking-title` / `Người đặt: {booking.owner}` / `{formatDate(booking.date)} · {booking.startTime}–{booking.endTime}`. |
| Dòng 5 | Phòng không có lịch chưa hủy hiện `.empty-state` với lời nhắn `Phòng này chưa có lịch đặt nào.` | **Đạt** | Hủy lịch `#3` của Phòng Trúc (`roomId=2`), `GET /api/bookings?roomId=2` trả `[]`; `RoomSchedule.jsx` render `.empty-state` với đúng chữ `Phòng này chưa có lịch đặt nào.` |
| Dòng 6 | Màn `Lịch theo phòng` chỉ để xem: không nút `Đổi giờ`, `Hủy lịch`, `Đặt phòng`, không form sửa/xóa | **Đạt** | Chạy kiểm tĩnh `src/RoomSchedule.jsx` với danh sách cấm (`<form`, `<button`, `Đổi giờ`, `Hủy lịch`, `Đặt phòng`, `POST`, `PATCH`, `DELETE`): kết quả `[]` (0 vi phạm). |
| Dòng 7 | Dùng chung màu (`--primary: #b3121b`, `--border`, `--muted`) và class trong `src/styles.css`; không cài gói npm mới | **Đạt** | Kiểm `src/styles.css` chỉ thêm `.room-schedule-picker`, `.booking-owner` dùng biến CSS sẵn có; `package.json` giữ nguyên không thêm dependency. |
| Dòng 8 | Giữ nguyên hoàn toàn 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) và các API cũ | **Đạt** | Không sửa `Rooms.jsx`, `BookingForm.jsx`, `MyBookings.jsx`; kiểm API cả 3 màn cũ: `GET /api/rooms` (`200`), `POST /api/bookings` (`201`), `GET /api/bookings?owner=Nam` (`200`), `PATCH /api/bookings/2/reschedule` (`200`), `PATCH /api/bookings/3/cancel` (`200`). |
| Dòng 9 | Hủy/đổi giờ chỉ ghi `cancelled_at`, không `DELETE FROM bookings` | **Đạt** | `npm run show:bookings` sau hủy `#3` và đổi giờ `#2` → `#6` vẫn giữ nguyên dòng `#2` và `#3` có `cancelled_at`. |

## 3. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Không phát hiện chỗ lệch nào sau khi áp dụng `AGENTS.md` ngắn gọn (10 dòng, kiểm được).
- **Phát hiện bằng cách nào / Đã kiểm những gì:** Kiểm độ dài `AGENTS.md` (`10` dòng ≤ 15), kiểm API thật trên `http://localhost:5191` cho đủ 7 tình huống (lọc `roomId`, sắp xếp theo ngày rồi giờ, ẩn lịch đã hủy, phòng trống trả `[]`, `roomId` sai trả `400`, các API của 3 màn cũ), kiểm tĩnh `RoomSchedule.jsx` đảm bảo chỉ đọc (`0` phần tử sửa/xóa/form), và đối chiếu dữ liệu bằng `npm run show:bookings` (xem chi tiết trong `evidence/`).
- **Đã xử lý và kiểm lại ra sao:** Không cần sửa lệch; giữ nguyên bản triển khai và 3 màn cũ còn nguyên vẹn.
