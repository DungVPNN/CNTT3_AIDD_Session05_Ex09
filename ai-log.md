# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc dự án `starter-booking-app`. Tự đề xuất và dựng giao diện đổi phòng cho màn 'Lịch của tôi': giữ nguyên ngày/giờ, cho chọn phòng mới. Chỉ dựng giao diện, chưa lưu dữ liệu. Viết `docs/handoff.md` ghi quy tắc nghiệp vụ, mục 'đã xong' phải nói rõ đã thử gì, và các việc còn lại cho hội thoại sau." | Agent thêm nút "Đổi phòng", form chọn phòng mới (ẩn phòng hiện tại), nút "Xác nhận đổi phòng"/"Đóng". Bấm xác nhận chỉ hiện thông báo "chưa lưu"; không gọi API. Agent viết `docs/handoff.md` với quy tắc, hợp đồng API đề xuất và 2 ca kiểm thử. | Mở form, thấy đúng 2 phòng khác; bấm xác nhận thấy thông báo; chạy `show:bookings` vẫn đúng 3 dòng, `cancelled_at` đều `null`; `npm run build` thành công. |
| 2 | "Dự án nằm tại C:\Users\bk1\Downloads\homework-session-05-bank\starter-booking-app. Hãy đọc docs/handoff.md và làm tiếp." | Agent mới thêm `PATCH /api/bookings/:id/change-room` (404/400/409/200, transaction hủy dòng cũ + tạo dòng mới), nối form gọi API, hiện lỗi trùng và giữ form. Build thành công. | Tự chạy lại từ dữ liệu sạch: ca thành công id 1 → id 4 phòng Trúc; ca trùng id 2 → Phòng Sen trả 409, id 2 vẫn `cancelled_at = null`; kiểm thêm 404/400; chụp ảnh và lưu `show:bookings`. |

Lời giao lần 2 **chỉ yêu cầu đọc bản bàn giao**, không nhắc lại quy tắc nghiệp vụ nào.

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch/thiếu gì:** Agent hội thoại 2 làm đúng phần chức năng nhưng phần bằng chứng còn thiếu: chỉ lưu file text, chưa có ảnh chụp màn hình; nội dung text bị lỗi mã hóa tiếng Việt và dùng id kiểm thử khác với lần chạy cuối.
- **Phát hiện bằng cách nào:** Mở thư mục `evidence/`, đọc các file agent tạo; thấy không có ảnh UI, chữ tiếng Việt bị lỗi font/mã hóa, và id dòng mới (`id = 5`) không khớp với dữ liệu sẽ dùng để chấm.
- **Đã xử lý và kiểm lại ra sao:** Xóa các file text lỗi, tự chạy lại toàn bộ từ database sạch: ca thành công (`id 1 → id 4`), ca trùng (`id 2 → Phòng Sen` trả `409`), thêm 404/400. Chụp ảnh giao diện, lưu output `show:bookings` bằng UTF-8 và cập nhật lại mục "Đã kiểm" trong `docs/handoff.md`.

## 3. Bằng chứng kiểm tra

- Bản bàn giao: `app/docs/handoff.md`
- Ảnh giao diện và dữ liệu: `evidence/after-*.png`
- Output `show:bookings`: `evidence/*show-bookings*.txt`
- Kết quả gọi API: `evidence/after-06-api-kiem-tra.txt`
