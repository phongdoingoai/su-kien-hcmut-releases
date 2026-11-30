# Nhật ký Phát hành (Changelog)

## [Version 4.0.1] - 2026-11-30
- Giao diện mới cho 7 màn hình quản trị, gọn và dễ thao tác hơn.
- Cập nhật ứng dụng chỉ với 1 chạm ngay trong app (tải, xác thực chữ ký số và cài đặt tự động).
- Sao lưu dữ liệu lên GitHub ổn định hơn, báo lỗi rõ ràng khi kết nối gián đoạn.
- Thêm quản lý **Diễn giả & tham luận** trong trình soạn sự kiện; trang đăng ký công khai hiển thị diễn giả, danh sách và lịch trình chương trình.
- **Lưu ý:** cần cập nhật app lên 4.0.1 trước khi soạn sự kiện có chương trình nhiều bài tham luận; bản 4.0.0 sửa diễn giả của sự kiện đã có chương trình sẽ bị máy chủ ghi đè.

## [Version 4.0.0] - 2026-11-28
- Ra mắt nền tảng **Phần mềm Quản lý Đăng ký Sự kiện v4.0.0** trên kiến trúc Windows Desktop (Tauri v2) kết hợp Cloudflare Workers, D1 và Cloudflare Pages.
- Tích hợp bóc tách thông báo sự kiện đa phương thức (văn bản, `.docx`, `.pdf`, hình ảnh) qua Gemini AI kèm chế độ phân tích dự phòng cục bộ.
- Hỗ trợ đồng bộ danh sách đăng ký 1 chiều sang Google Sheets chống CSV/Formula Injection (`INV-07`) và gửi email xác nhận tự động qua GAS Relay / OAuth2.
- Trang bị cơ chế tự cập nhật trong ứng dụng xác thực chữ ký số Ed25519 (`phongdoingoai/su-kien-hcmut-releases`) và sao lưu dữ liệu toàn vẹn lên kho GitHub Private (`INV-06`).
