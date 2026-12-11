# Handoff — Tính năng "Đổi phòng" (Ex09)

> Viết cuối **Hội thoại 1** để bàn giao sang **Hội thoại 2**. Bài làm chia hai hội thoại:
> Hội thoại 1 dựng giao diện, Hội thoại 2 nối phần lưu.

## Mục tiêu
Thêm chức năng **Đổi phòng** cho một lịch đã đặt: chuyển lịch sang phòng khác nhưng **giữ nguyên ngày/giờ/người/tiêu đề**.
Starter đã có sẵn "Đổi giờ" (reschedule) và "Hủy lịch" (cancel); "Đổi phòng" làm tương tự "Đổi giờ" nhưng đổi phòng thay vì đổi giờ.

## Đã xong (Hội thoại 1 — chỉ giao diện)
- Trong `src/MyBookings.jsx`, mỗi thẻ lịch có thêm nút **"Đổi phòng"** bên cạnh "Đổi giờ" / "Hủy lịch".
- Bấm "Đổi phòng" mở một form nhỏ (dùng lại class `booking-edit-form` cho đồng bộ giao diện) gồm:
  - một `<select>` danh sách phòng (lấy từ `GET /api/rooms`), mặc định chọn phòng hiện tại của lịch;
  - nút **"Lưu phòng"** và nút **"Đóng"**.
- Chỉ mở một form tại một thời điểm: mở "Đổi phòng" sẽ đóng form "Đổi giờ"/hộp xác nhận hủy và ngược lại.
- **Đã thử:** mở/đóng form, `<select>` đổ đúng 3 phòng (Phòng Sen / Phòng Trúc / Phòng Mai), chọn được phòng khác. Phần bấm "Lưu phòng" **chưa gọi server** (chưa nối persist).

## Quyết định đã chốt (2 quy tắc nghiệp vụ)
1. Đổi phòng **KHÔNG sửa dòng cũ**: đánh dấu hủy lịch cũ bằng `cancelled_at` rồi **tạo lịch mới** ở phòng đích (giữ nguyên ngày/giờ/người/tiêu đề). Giống cách "Đổi giờ" đang làm.
2. Nếu phòng đích **đã có người** trong khung giờ đó thì trả **409** và lịch cũ **giữ nguyên** (không bị hủy) — toàn bộ thao tác nằm trong transaction, lỗi thì rollback.

## Bước tiếp (Hội thoại 2 — nối phần lưu)
- Server `server/index.js`: thêm endpoint `PATCH /api/bookings/:id/move` nhận `{roomId}`:
  - 400 nếu thiếu `roomId`; 404 nếu lịch không tồn tại/đã hủy; 400 nếu `roomId` không có thật;
  - kiểm tra trùng giờ ở phòng đích → 409 nếu bận;
  - transaction: `UPDATE ... SET cancelled_at` cho lịch cũ + `INSERT` lịch mới ở phòng đích; trả `{ok, booking}`.
  - (Tiện thể làm cổng server cấu hình được: `const PORT = Number(process.env.PORT) || 5191;` và `.listen(PORT, ...)` để chạy kiểm thử ở cổng khác.)
- Frontend: nối nút "Lưu phòng" gọi `PATCH /api/bookings/:id/move` với `{roomId}`; thành công thì thay lịch đó trong danh sách bằng `result.booking` (hiện phòng mới); lỗi 409 thì hiện thông báo lỗi; vẫn giữ "Đổi giờ" và "Hủy lịch" chạy bình thường.

## Cách kiểm
- Chạy server Node thuần ở cổng riêng: `PORT=5209 node server/index.js`.
- Xem dữ liệu trước/sau: `node server/show-bookings.js`.
- Thành công: `curl -s -X PATCH http://localhost:5209/api/bookings/1/move -d '{"roomId":2}'` → 200; show:bookings thấy #1 bị hủy, có dòng mới ở room 2 cùng ngày/giờ.
- Trùng giờ: tạo trước một lịch chiếm room 2 lúc 09:00–10:00 rồi đổi #1 sang room 2 → 409; show:bookings thấy #1 vẫn còn (chưa hủy).
- Kết quả thật ghi ở `evidence/ket-qua.md`.
