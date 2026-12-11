# CNTT3 — Session 05 — Bài 09

**Tính năng:** Đổi phòng giữ nguyên ngày/giờ, chia làm hai hội thoại và nối bằng bản bàn giao.
**Dự án:** `app` (lấy từ `starter-booking-app`).

## Kết quả

- **Hội thoại 1:** chỉ dựng giao diện đổi phòng, chưa lưu. Đã thử mở form, chọn phòng, bấm xác nhận và kiểm tra dữ liệu không đổi.
- **Bàn giao:** `app/docs/handoff.md` có quy tắc nghiệp vụ, mục "đã xong" ghi rõ đã thử gì, hợp đồng API và các ca kiểm thử.
- **Hội thoại 2:** agent mới chỉ đọc `docs/handoff.md` rồi làm tiếp, không được nhắc lại quy tắc trong lời giao.
- **Kiểm thử:** đạt cả ca thành công và ca trùng, có dữ liệu `show:bookings` và ảnh giao diện trong `evidence/`.

## Hai quy tắc nghiệp vụ

1. Đổi phòng **không sửa dòng cũ**: đánh dấu hủy bằng `cancelled_at` và tạo dòng lịch mới.
2. Nếu phòng đích đã có người trong giờ đó: báo lỗi `409`, **lịch cũ giữ nguyên**, không tạo dòng mới.

## Kết quả kiểm thử

| Ca | Thao tác | Kết quả |
|---|---|---|
| Thành công | Đổi lịch `id = 1` (Nam, Phòng Sen, 14/12 09:00–10:00) sang Phòng Trúc | `id = 1` có `cancelled_at`; sinh dòng mới `id = 4` phòng Trúc, giữ nguyên chủ/tên/ngày/giờ |
| Trùng | Tạo lịch `id = 5` ở Phòng Sen 15/12 14:00–15:30; đổi lịch `id = 2` (Phòng Mai, cùng giờ) sang Phòng Sen | API trả `409`; `id = 2` vẫn `cancelled_at = null`; không có dòng mới |
| Lỗi khác | Gọi `id = 999`, gọi lại `id = 1` đã hủy, chọn trùng phòng hiện tại | Lần lượt `404`, `404`, `400` |

## Cấu trúc thư mục

```text
CNTT3_AIDD_Session05_Ex09/
├─ app/                     # sản phẩm
│  ├─ docs/handoff.md       # bản bàn giao giữa hai hội thoại
│  ├─ server/index.js       # PATCH /api/bookings/:id/change-room
│  └─ src/MyBookings.jsx    # nút "Đổi phòng" + form + gọi API
├─ evidence/                # ảnh giao diện, output show:bookings, kết quả API
├─ ai-log.md                # nhật ký giao việc theo mẫu
└─ README.md
```

## Chạy dự án

Cần Node.js 22.13 trở lên. Mở thư mục `app` và chạy 2 terminal:

```bash
npm install
npm run server   # API tại http://localhost:5191
npm run dev      # web tại http://localhost:5190
```

Xem dữ liệu:

```bash
npm run show:bookings
```

Dữ liệu mẫu tự tạo khi chạy lần đầu. Muốn về ban đầu: tắt server, xóa `app/server/data.db`, chạy lại `npm run server`.

## Bằng chứng

- `evidence/after-01-giao-dien-co-doi-phong.png` — giao diện có nút "Đổi phòng".
- `evidence/after-02-form-doi-phong.png` — form chọn phòng mới.
- `evidence/after-03-chua-luu.png` — hội thoại 1 bấm xác nhận nhưng chưa lưu.
- `evidence/after-ui-chua-luu-show-bookings.png` — dữ liệu vẫn 3 dòng sau khi bấm thử.
- `evidence/after-04-doi-phong-thanh-cong.png` + `after-04-show-bookings-thanh-cong.png` — ca thành công.
- `evidence/after-05-doi-phong-trung-loi.png` + `after-05-show-bookings-trung.png` — ca trùng, lịch cũ giữ nguyên.
- `evidence/after-06-api-kiem-tra.png` — mã lỗi `409/404/400` và dữ liệu không đổi.
