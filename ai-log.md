# Nhật ký giao việc

Bài: AIDD Session 05 — Ex09 [Nâng cao] "Đổi phòng" (web đặt phòng họp, từ starter-booking-app).
Người làm: Lê Toàn (AIDD). Bài này chia **hai hội thoại**: hội thoại 1 dựng giao diện, hội thoại 2 nối phần lưu.

> Ghi chú công cụ: bản Antigravity GUI không dùng được lúc làm bài, nên tôi cho agent sửa trực tiếp vào mã,
> nhưng vẫn giữ đúng kỷ luật bàn giao hai pha: hội thoại 1 chỉ dừng ở giao diện và viết `docs/handoff.md`,
> hội thoại 2 đọc handoff rồi mới làm phần lưu.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Hội thoại 1 — giao diện) | "Đọc `src/MyBookings.jsx` xem nó đang làm 'Đổi giờ' thế nào. Thêm giao diện 'Đổi phòng' tương tự: mỗi thẻ lịch có nút 'Đổi phòng', bấm vào mở form nhỏ gồm `<select>` phòng (lấy từ `/api/rooms`) và nút 'Lưu phòng'. CHƯA nối lưu. Giữ 'Đổi giờ' và 'Hủy lịch' chạy như cũ, giữ style giống form sửa hiện có. Viết `docs/handoff.md`: mục tiêu, đã xong, 2 quy tắc đã chốt, bước tiếp (nối endpoint lưu), cách kiểm." | Thêm state + nút "Đổi phòng" + form `<select>` (đổ từ `/api/rooms`) + nút "Lưu phòng"/"Đóng", dùng lại class `booking-edit-form`. Chỉ mở một form một lúc. Nút "Lưu phòng" chưa gọi server. Viết xong `docs/handoff.md`. | Đọc lại `MyBookings.jsx`: form đổi phòng dùng đúng class như form "Đổi giờ"; `<select>` map từ state `rooms`; mở "Đổi phòng" thì đóng "Đổi giờ"/xác nhận hủy. Xác nhận chưa có lệnh `fetch` nào trỏ tới endpoint lưu. |
| 2 (Hội thoại 2 — nối lưu) | "Đọc `docs/handoff.md` rồi làm phần lưu. Server `server/index.js`: cho cổng cấu hình được (`const PORT = Number(process.env.PORT) || 5191;`, `.listen(PORT,`) và thêm endpoint `PATCH /api/bookings/:id/move` nhận `{roomId}` — đánh dấu hủy lịch cũ (`cancelled_at`) + tạo lịch mới ở phòng đích trong transaction; phòng đích bận giờ đó → 409 và lịch cũ giữ nguyên. Frontend: nối nút 'Lưu phòng' gọi endpoint này, thành công thì thay lịch bằng `result.booking`, 409 thì hiện lỗi. Kiểm bằng curl ở cổng 5209 và `show-bookings`." | Thêm `PORT` cấu hình + endpoint `/move` (400/404/400/409 + transaction hủy-cũ-tạo-mới, trả `{ok,booking}`). Nối `saveRoomChange` gọi `PATCH .../move`, cập nhật + sort lại danh sách, 409 hiện thông báo. | `node --check server/index.js` OK. Chạy `PORT=5209 node server/index.js`, curl 2 ca (thành công + trùng giờ), đối chiếu `node server/show-bookings.js` trước/sau. Kết quả thật lưu ở `evidence/ket-qua.md`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Lần đầu lấy bằng chứng ca "thành công", tôi gọi curl hai lần (một lần lấy mã HTTP, một lần lấy body) vào cùng `/api/bookings/1/move`. Lần gọi thứ hai trả về `404 "Không tìm thấy"` làm body nhìn như bị lỗi, dễ hiểu nhầm là endpoint sai.
- **Phát hiện bằng cách nào:** Đọc kỹ output thấy dòng status là `200` còn body `404` — nhận ra đó là vì lịch #1 đã bị hủy ngay ở lần gọi đầu (đúng quy tắc 1: đổi phòng = hủy cũ + tạo mới), nên lần gọi thứ hai không còn tìm thấy lịch #1 đang hoạt động nữa. Bản thân endpoint hoạt động đúng.
- **Đã xử lý và kiểm lại ra sao:** Chạy lại trên DB mới, lấy status + body trong **một** request duy nhất → `HTTP 200` kèm `{"ok":true,"booking":{...roomName:"Phòng Trúc"...}}`. Sau đó `show-bookings` xác nhận #1 có `cancelled_at`, sinh dòng mới #4 ở room 2 giữ nguyên ngày/giờ/người/tiêu đề. Ca trùng giờ chạy trên DB mới khác: tạo trước lịch chiếm Phòng Trúc 09:00–10:00 rồi đổi #1 sang → `409`, `show-bookings` xác nhận #1 vẫn `cancelled_at = null`. Cuối cùng xóa `server/data.db` để không commit DB.

Ngoài chỗ trên, tôi đã kiểm: cả hai nút cũ "Đổi giờ" và "Hủy lịch" vẫn còn nguyên trong `MyBookings.jsx`; `.gitignore` đã loại `node_modules/` và `server/data.db`; không cài npm, không chạy vite, server chạy bằng Node thuần đúng yêu cầu.
