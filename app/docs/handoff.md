# Bàn giao — Đổi phòng giữ nguyên ngày/giờ

## 1. Mục tiêu

Phòng Mai sắp sửa máy chiếu. Người dùng cần chuyển một lịch đã đặt sang **phòng khác**, giữ nguyên ngày, giờ bắt đầu và giờ kết thúc. Ứng dụng hiện chỉ đổi được giờ.

## 2. Quy tắc nghiệp vụ (không được thay đổi)

1. **Đổi phòng không sửa dòng cũ:** đánh dấu hủy lịch cũ bằng `cancelled_at`, sau đó tạo một dòng lịch mới với phòng đích. Không `UPDATE room_id` trên dòng cũ.
2. **Phòng đích đã có người trong giờ đó thì báo lỗi:** trả lỗi trùng lịch, **lịch cũ giữ nguyên** (không bị hủy, không tạo dòng mới).

Hệ quả cần giữ:

- Lịch mới giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`; chỉ đổi `room_id`.
- Kiểm tra trùng trước khi ghi bất cứ thứ gì. Nếu trùng thì không được đánh dấu hủy lịch cũ.
- Lịch đã hủy không hiện trong danh sách; khung giờ cũ được giải phóng.

## 3. Đã xong (hội thoại 1 — chỉ giao diện, chưa lưu)

### Đã dựng

- Thêm nút **"Đổi phòng"** cạnh "Đổi giờ" và "Hủy lịch" trên mỗi thẻ lịch.
- Bấm "Đổi phòng" mở form ngay trên thẻ:
  - Dòng thông tin: `Giữ nguyên Thứ Hai, 14/12 · 09:00–10:00`.
  - Ô chọn **"Phòng mới"**, chỉ liệt kê các phòng khác phòng hiện tại.
  - Nút **"Xác nhận đổi phòng"** và **"Đóng"**.
- Khi bấm xác nhận, hiện thông báo xanh: *"Giao diện đã sẵn sàng. Chưa lưu — phần xử lý dữ liệu sẽ làm ở hội thoại 2."*
- Không gọi API lưu dữ liệu ở hội thoại này.

### Đã thử gì

- Mở "Lịch của tôi", bấm "Đổi phòng" trên lịch `id = 1` (Nam, Phòng Sen, 14/12 09:00–10:00).
- Ô "Phòng mới" hiện đúng 2 lựa chọn: `Phòng Trúc`, `Phòng Mai` (không có Phòng Sen).
- Bấm "Xác nhận đổi phòng" → hiện đúng thông báo "chưa lưu".
- Chạy `npm run show:bookings` sau khi bấm: vẫn đúng 3 dòng ban đầu, `cancelled_at` đều `null` → xác nhận **chưa lưu gì**.
- `npm run build` thành công.

Ảnh: `evidence/after-01-giao-dien-co-doi-phong.png`, `evidence/after-02-form-doi-phong.png`, `evidence/after-03-chua-luu.png`; dữ liệu: `evidence/after-ui-chua-luu-show-bookings.txt`.

### File đã sửa

- `src/MyBookings.jsx`: thêm state `rooms`, `movingId`, `moveRoomId`, `moveNotice`; hàm `startMoving`, `cancelMoving`, `submitRoomChange` (chỉ hiện thông báo).
- `src/styles.css`: thêm `.booking-move-info`, `.booking-edit-notice`.

### Còn thiếu

- Endpoint backend đổi phòng.
- Nối nút "Xác nhận đổi phòng" với API và cập nhật danh sách sau khi lưu.

## 4. Việc tiếp theo (hội thoại 2) — ĐÃ XONG

> Trạng thái: đã hoàn thành ở hội thoại 2. Chi tiết và kết quả kiểm tra ở mục 6.

### API cần thêm

`PATCH /api/bookings/:id/change-room`

Body:

```json
{ "roomId": 2 }
```

Xử lý:

1. `id` không tồn tại hoặc lịch đã hủy → `404 { "error": "Không tìm thấy" }`.
2. `roomId` không hợp lệ hoặc trùng phòng hiện tại → `400 { "error": "Thông tin chưa hợp lệ" }`.
3. Phòng đích đã có lịch chưa hủy trùng ngày và giao giờ → `409 { "error": "Phòng đã có người đặt trong giờ này" }`, **không thay đổi dữ liệu**.
4. Không trùng → trong một transaction:
   - `UPDATE` lịch cũ: `cancelled_at = thời điểm hiện tại`.
   - `INSERT` lịch mới: phòng đích, cùng `owner`, `title`, `date`, `start_time`, `end_time`.
   - Trả `200 { "ok": true, "booking": <lịch mới>, "previousBookingId": <id cũ> }`.

Điều kiện trùng giờ dùng công thức hiện có:

```sql
room_id = ? AND date = ? AND cancelled_at IS NULL
AND id != ? AND start_time < ? AND end_time > ?
```

### Giao diện cần nối

- Thay `submitRoomChange` để gọi API trên.
- Thành công: thay lịch cũ trong state bằng `result.booking`, sắp xếp lại theo ngày/giờ, đóng form.
- Lỗi `409`: hiện `result.error` trong form, **giữ nguyên form** và lịch cũ trên giao diện.
- Thêm state `moveError` và hiển thị cạnh nút, dùng lại style `.booking-edit-error`.

## 5. Dữ liệu và cách kiểm

Dữ liệu mẫu hiện tại:

| id | Phòng | Chủ | Tiêu đề | Ngày | Giờ |
|---|---|---|---|---|---|
| 1 | Phòng Sen (1) | Nam | Họp nhóm tuần | 2026-12-14 | 09:00–10:00 |
| 2 | Phòng Mai (3) | Nam | Demo cho khách | 2026-12-15 | 14:00–15:30 |
| 3 | Phòng Trúc (2) | Hà | Phỏng vấn | 2026-12-14 | 13:30–14:30 |

Chạy:

```bash
npm run server   # API 5191
npm run dev      # web 5190
npm run show:bookings
```

### Ca thành công

Đổi lịch `id = 1` từ Phòng Sen sang **Phòng Trúc**, giữ 14/12 09:00–10:00.

Kỳ vọng: `id = 1` có `cancelled_at`; có thêm một dòng mới phòng `2`, cùng chủ/tên/ngày/giờ, `cancelled_at = null`.

### Ca trùng

Tạo trước một lịch ở phòng đích đúng ngày/giờ (ví dụ Phòng Sen 15/12 14:00–15:30), rồi đổi lịch `id = 2` (Phòng Mai 15/12 14:00–15:30) sang Phòng Sen.

Kỳ vọng: API trả `409`, lịch `id = 2` vẫn `cancelled_at = null`, không có dòng mới.

Muốn dữ liệu về ban đầu: tắt server, xóa `server/data.db`, chạy lại `npm run server`.

## 6. Đã xong (hội thoại 2 — backend + nối giao diện)

### API

- Thêm `PATCH /api/bookings/:id/change-room` trong `server/index.js`.
- Thứ tự kiểm tra:
  1. `id` không tồn tại hoặc đã hủy → `404 { "error": "Không tìm thấy" }`.
  2. `roomId` không phải số nguyên, không tồn tại, hoặc trùng phòng hiện tại → `400 { "error": "Thông tin chưa hợp lệ" }`.
  3. Phòng đích trùng ngày và giao giờ → `409 { "error": "Phòng đã có người đặt trong giờ này" }`, không ghi gì.
  4. Không trùng → transaction: `UPDATE` lịch cũ (`cancelled_at`), `INSERT` lịch mới cùng `owner`, `title`, `date`, `start_time`, `end_time`, chỉ đổi `room_id`. Trả `200 { "ok": true, "booking": <lịch mới>, "previousBookingId": <id cũ> }`.
- Công thức kiểm tra trùng dùng lại của API hiện có, kèm `id != ?`.

### Giao diện

- `src/MyBookings.jsx`:
  - `submitRoomChange` gọi API thật; thêm state `moveError` và `savingMove`; bỏ thông báo tạm của hội thoại 1.
  - Thành công: thay lịch cũ trong state bằng `result.booking`, sắp xếp lại theo ngày/giờ, đóng form.
  - Lỗi (kể cả `409`): hiện `result.error` bằng `.booking-edit-error`, giữ nguyên form và lịch cũ trên giao diện.
  - Khóa nút "Xác nhận đổi phòng"/"Đóng" khi đang lưu.
- `src/styles.css`: xóa `.booking-edit-notice` không còn dùng.

### Đã kiểm

- `npm run build` thành công (31 modules).
- `404`: `id = 999`; và gọi lại `id = 1` sau khi đã đổi phòng.
- `400`: `roomId` trùng phòng hiện tại (`id 2 → phòng 3`) và phòng không tồn tại (`99`).
- `409`: tạo lịch `id = 5` ở Phòng Sen 15/12 14:00–15:30, đổi `id = 2` (Phòng Mai cùng giờ) sang Phòng Sen → `409`; `id = 2` vẫn `cancelled_at = null`, không có dòng mới.
- Thành công: đổi `id = 1` từ Phòng Sen sang Phòng Trúc → `200`; `id = 1` có `cancelled_at`, dòng mới `id = 4` phòng `2`, cùng chủ/tên/ngày/giờ, `cancelled_at = null`.

Evidence (thư mục `CNTT3_AIDD_Session05_Ex09/evidence`):

- `after-04-doi-phong-thanh-cong.png` — giao diện sau khi đổi phòng thành công.
- `after-04-show-bookings-thanh-cong.txt` / `.png` — id 1 đã hủy, id 4 là dòng mới cùng giờ.
- `after-05-doi-phong-trung-loi.png` — form báo lỗi trùng, lịch cũ vẫn Phòng Mai.
- `after-05-show-bookings-trung.txt` / `.png` — id 2 vẫn `cancelled_at = null`, không có dòng mới.
- `after-06-api-kiem-tra.txt` / `.png` — mã 409/404/400 và dữ liệu Nam không đổi sau các lần gọi lỗi.

### File đã sửa

- `server/index.js`
- `src/MyBookings.jsx`
- `src/styles.css`
- `docs/handoff.md`
