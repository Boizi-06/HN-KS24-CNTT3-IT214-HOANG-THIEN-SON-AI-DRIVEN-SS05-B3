# Quy ước màn Lịch theo phòng & dự án
1. Thêm mục `Lịch theo phòng` vào `.app-nav` (sau `Lịch của tôi`), tiêu đề `<h1>` là `Lịch theo phòng`.
2. Cho chọn phòng từ `GET /api/rooms` (mặc định phòng đầu tiên) và tải lịch qua `GET /api/bookings?roomId=<id>`.
3. `GET /api/bookings` hỗ trợ lọc `roomId`, chỉ trả lịch chưa hủy (`cancelled_at IS NULL`), xếp `date ASC, start_time ASC`.
4. Mỗi thẻ `.booking-card` hiện tiêu đề (`.booking-title`), người đặt (`Người đặt: <owner>`), ngày giờ dạng `Thứ Hai, 14/12 · 09:00–10:00`.
5. Phòng không có lịch chưa hủy thì hiện `.empty-state` với đúng lời nhắn `Phòng này chưa có lịch đặt nào.`
6. Màn `Lịch theo phòng` chỉ để xem: không có nút `Đổi giờ`, `Hủy lịch`, `Đặt phòng` hay bất kỳ form sửa/xóa nào.
7. Dùng chung bảng màu (`--primary: #b3121b`, `--border`, `--muted`) và class hiện có trong `src/styles.css`; không cài gói npm mới.
8. Giữ nguyên hoàn toàn hành vi và giao diện 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) và các API cũ.
9. Mọi thao tác hủy/đổi giờ chỉ ghi `cancelled_at`, không xóa cứng (`DELETE FROM bookings`).
