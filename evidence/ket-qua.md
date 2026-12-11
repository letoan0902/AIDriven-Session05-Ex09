# Kết quả kiểm thử — Đổi phòng (Ex09)

Server chạy bằng Node thuần (`node server/index.js`) trên cổng **5209** (`PORT=5209`), kiểm thử bằng `curl`.
Xem dữ liệu bằng `node server/show-bookings.js`.

Seed ban đầu (mỗi kịch bản chạy trên DB mới, xóa `server/data.db` trước):

| id | room_id | phòng | owner | title | ngày | giờ | cancelled_at |
|----|---------|-------|-------|-------|------|-----|--------------|
| 1 | 1 | Phòng Sen | Nam | Họp nhóm tuần | 2026-12-14 | 09:00–10:00 | null |
| 2 | 3 | Phòng Mai | Nam | Demo cho khách | 2026-12-15 | 14:00–15:30 | null |
| 3 | 2 | Phòng Trúc | Hà | Phỏng vấn | 2026-12-14 | 13:30–14:30 | null |

Phòng Trúc (room 2) ngày 14/12 chỉ bận 13:30–14:30 → khung 09:00–10:00 còn trống, nên chuyển #1 sang được.

## Bảng tổng hợp

| Trường hợp | Request | HTTP | Kết quả show:bookings |
|---|---|---|---|
| Thành công | `PATCH /api/bookings/1/move` body `{"roomId":2}` | **200** | #1 bị đánh dấu hủy (`cancelled_at` có giá trị); sinh dòng mới #4 ở room 2 (Phòng Trúc), **giữ nguyên** owner `Nam`, title `Họp nhóm tuần`, ngày 2026-12-14, 09:00–10:00 |
| Trùng giờ | tạo lịch chiếm room 2 lúc 09:00–10:00 rồi `PATCH /api/bookings/1/move {"roomId":2}` | **409** | trả lỗi `Phòng đã có người đặt trong giờ này`; **#1 vẫn còn hoạt động** (`cancelled_at = null`), KHÔNG sinh lịch mới |

## 1. Trường hợp THÀNH CÔNG (đổi #1 sang Phòng Trúc)

Phản hồi 200 (một request, có cả status + body):

```
{"ok":true,"booking":{"id":4,"roomId":2,"roomName":"Phòng Trúc","owner":"Nam","title":"Họp nhóm tuần","date":"2026-12-14","startTime":"09:00","endTime":"10:00"}}
HTTP 200
```

`node server/show-bookings.js` sau khi đổi:

```
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T02:57:40.472Z' │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 2       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

Nhận xét: dòng cũ #1 KHÔNG bị sửa, chỉ được đánh dấu hủy (`cancelled_at`); lịch mới #4 nằm ở room 2, giữ nguyên ngày/giờ/người/tiêu đề. Đúng quy tắc (1).

## 2. Trường hợp TRÙNG GIỜ (đích đã có người)

Chuẩn bị: tạo trước một lịch chiếm Phòng Trúc 14/12 09:00–10:00:

```
POST /api/bookings {"roomId":2,"owner":"Linh","title":"Chiem cho Truc","date":"2026-12-14","startTime":"09:00","endTime":"10:00"}
{"ok":true}
HTTP 201
```

Thử đổi #1 sang Phòng Trúc → bị chặn:

```
{"error":"Phòng đã có người đặt trong giờ này"}
HTTP 409
```

`node server/show-bookings.js` sau khi bị chặn:

```
┌─────────┬────┬─────────┬────────┬──────────────────┬──────────────┬────────────┬──────────┬──────────────┐
│ (index) │ id │ room_id │ owner  │ title            │ date         │ start_time │ end_time │ cancelled_at │
├─────────┼────┼─────────┼────────┼──────────────────┼──────────────┼────────────┼──────────┼──────────────┤
│ 0       │ 1  │ 1       │ 'Nam'  │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null         │
│ 1       │ 2  │ 3       │ 'Nam'  │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null         │
│ 2       │ 3  │ 2       │ 'Hà'   │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null         │
│ 3       │ 4  │ 2       │ 'Linh' │ 'Chiem cho Truc' │ '2026-12-14' │ '09:00'    │ '10:00'  │ null         │
└─────────┴────┴─────────┴────────┴──────────────────┴──────────────┴────────────┴──────────┴──────────────┘
```

Nhận xét: #1 vẫn `cancelled_at = null` (còn nguyên, không bị hủy), và không có lịch mới nào được tạo ở Phòng Trúc cho Nam. Đúng quy tắc (2) — giao dịch được rollback.

Sau cùng: dừng server, xóa `server/data.db` (không commit DB).
