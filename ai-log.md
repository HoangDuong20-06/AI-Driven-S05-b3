# Nhật ký giao việc — Bài 04

## 1. Bảng đối chiếu màn hình với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy (Trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` | `Thứ Hai, 14/12` | `evidence/01-before-my-bookings.png` → `evidence/02-after-my-bookings.png` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu gạch nối có khoảng trắng) | `09:00–10:00` (en-dash, không khoảng trắng) | `evidence/01-before-my-bookings.png` → `evidence/02-after-my-bookings.png` |
| 3 | Xác nhận hủy lịch | Dùng `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `Chắc chắn hủy`, không dùng `confirm()` | `src/MyBookings.jsx` & `evidence/03-after-confirm-cancel.png` |

## 2. Nguyên nhân file quy ước không được áp dụng tự động

- File `.agents/rules/conventions.md` ban đầu **thiếu phần YAML frontmatter `trigger: always_on`**.
- Theo cơ chế nạp Rules của Antigravity (`agy-customizations`), chỉ các file rule có `trigger: always_on` mới được nạp tự động vào ngữ cảnh ở mọi hội thoại; nếu thiếu frontmatter, rule không được nạp vô điều kiện nên agent ở hội thoại mới không thấy quy ước khi không được nhắc.
- **Cách sửa:** Thêm frontmatter vào đầu `.agents/rules/conventions.md`:
  ```yaml
  ---
  trigger: always_on
  ---
  ```

## 3. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra vì sao `.agents/rules/conventions.md` không tự áp dụng và bổ sung cấu hình đúng theo tài liệu Rules của Antigravity. | Phát hiện file thiếu frontmatter `trigger: always_on` nên không được nạp tự động ở mọi hội thoại; đã thêm `trigger: always_on`. | Mở hội thoại mới hỏi agent đang thấy quy ước nào; agent đọc được đủ 4 quy ước trong `.agents/rules/conventions.md`. |
| 2 | Sửa màn "Lịch của tôi" trong `src/MyBookings.jsx` theo đúng quy ước dự án hiện có (không dán lại nội dung quy ước). | Đã cập nhật `MyBookings.jsx`: format ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, bỏ `window.confirm()`, thêm xác nhận inline với nút `"Chắc chắn hủy"`. | Chạy `npm run build`, kiểm tra UI tại `http://localhost:5190` và chụp `evidence/02-after-my-bookings.png`, `evidence/03-after-confirm-cancel.png`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch sau khi thêm `trigger: always_on` và sửa `MyBookings.jsx`.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp trên trình duyệt và chạy `npm run build`.
- Đã xử lý và kiểm lại ra sao: Cả 4 quy ước trong `.agents/rules/conventions.md` (màu `#b3121b`/bo góc `8px`, định dạng ngày/giờ, thẻ, nút `Chắc chắn hủy`) đều khớp.
