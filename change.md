# Nhật ký Phát hành (Changelog)

## [Version 4.0.7] - 2026-12-02
- Lưu trữ bền vững chữ ký người được khảo sát (**PDF, PNG, JPEG**, tự động rút gọn/nén `<= 384 KB`) và tên người/đơn vị ký (`signerName`) trên Cloudflare Worker + D1 (`survey_signatures`), tự động đồng bộ khi chọn/xóa chữ ký hoặc chỉnh tên trên Public Web (chặn chỉnh sửa khi phiếu đã đóng/hết hạn) và khôi phục nguyên vẹn cả chữ ký lẫn tên khi tra cứu lại `?s=<id>` (cả phiếu đang mở lẫn đã đóng), kèm sao lưu metadata `chu-ky.json` lên GitHub và xóa cascade theo khảo sát.
- Dùng chung bộ xuất PDF thuần TypeScript (`@pmdk/shared/survey-pdf`) giữa Public Web và ứng dụng Desktop, đồng thời chuẩn hóa cờ EXIF Orientation `1..8` cho ảnh JPEG (cả ảnh vuông và ảnh chữ nhật) khi lưu trữ lẫn kết xuất PDF để chữ ký luôn hiển thị đúng chiều đồng nhất.
- Bổ sung trên Admin Desktop (`Phiếu khảo sát → Xem phản hồi`) cột **Chữ ký**, nút xem trước (**Xem**), lưu từng phiếu PDF (**Lưu PDF** qua hộp thoại Save As) và xuất hàng loạt toàn bộ phiếu PDF hợp lệ vào thư mục tự chọn (**Lưu tất cả PDF**) với kiểm tra đường dẫn an toàn và hiển thị đầy đủ bảng phản hồi tại độ phân giải `1366×860`.

## [Version 4.0.6] - 2026-12-02
- Hỗ trợ người được khảo sát điền tự do tên người/đơn vị và chèn file chữ ký định dạng **PDF, PNG hoặc JPEG** ở cuối văn bản PDF phiếu đã khảo sát (`Người khảo sát` → hình chữ ký → tên tự do, tự động chuyển trang bảo toàn nguyên khối không đè footer, kèm khung xem trước thumbnail Canvas 2D chuẩn xác cho PDF/ảnh và từ chối PDF có mật mã bảo vệ bằng thông báo tiếng Việt rõ ràng).
- Canh giữa toàn bộ phần tiêu đề PDF khảo sát (logo, nhãn loại phiếu, tên phiếu, đơn vị tổ chức, phụ đề và thanh phân cách) đồng bộ với banner web, đồng thời tự động đặt nền bo góc theo màu chủ đạo giúp logo trắng nền trong suốt hiển thị sắc nét trên nền giấy trắng.
- Khắc phục quy trình tạo, sửa và đăng nhập tài khoản quản trị: cho phép Admin đặt lại mật khẩu và tự động thu hồi toàn bộ phiên cũ qua `PUT /api/admin/users/:email`, bảo vệ tài khoản Root Admin (`403`), cảnh báo rõ khi gửi email mời thất bại (`inviteSent === false`), bổ sung nút hiện/ẩn và ô xác nhận mật khẩu có nhãn trợ năng UIA tách biệt giữ nguyên bố cục lưới 2 cột, làm rõ nhãn `Ghi chú (tên cán bộ / đơn vị — không nhập mật khẩu)`, tự động cắt khoảng trắng đầu/cuối email khi đăng nhập và cảnh báo khi chưa cấu hình URL máy chủ.

## [Version 4.0.5] - 2026-12-02
- Bổ sung xuất file PDF tiếng Việt (`%PDF-1.4`, nhúng font nội bộ `BeVietnamPro`, đầy đủ 6 loại câu hỏi gồm ma trận và mục "Khác", xử lý thuần trên trình duyệt tuân thủ CSP) kèm tóm tắt câu trả lời và mã phiếu ngay tại màn hình Cảm ơn sau khảo sát (`?s=<id>`).
- Bổ sung tra cứu lại và chỉnh sửa tại chỗ phiếu đã khảo sát qua đúng liên kết cũ (`?s=<id>`) trên mọi trình duyệt và thiết bị bằng thông tin ban đầu đã cung cấp: tự động nhận diện không cần cấu hình cho phiếu Edu Hub, Doanh nghiệp V1.2 và phiếu tùy biến; chống dò quét (`404`/`409` kèm bước bổ sung tiêu chí gỡ trùng); cập nhật tại chỗ bảo vệ bằng HMAC-SHA256 `svt1.` và giới hạn tần suất, giữ nguyên `STT` không nhân đôi thống kê hay tệp Excel; phiếu đã đóng vẫn hỗ trợ tra cứu tải PDF nhưng chặn chỉnh sửa.
- Hiển thị bổ sung **Mã phiếu** và **Cập nhật lúc** trong hộp thoại **Xem** chi tiết phản hồi khảo sát trên ứng dụng Desktop (0 migration D1).

## [Version 4.0.4] - 2026-12-01
- Khắc phục lỗi chồng lấn giao diện giữa ô **Hạn đóng phiếu (giờ Việt Nam)** / **Hạn đăng ký** với ô **Màu chủ đạo** trên cả màn hình rộng và hẹp.
- Nâng cấp toàn diện mô hình Gemini mặc định sang `gemini-3.8-flash`: tự động quy đổi cấu hình cũ (`gemini-1.5/2.0/2.5*`) trong Cài đặt và D1 mà không cần migration; dùng `thinkingLevel: LOW`, `maxOutputTokens: 65536`, lọc phần `thought: true` và tự thử lại 1 lần khi gặp lỗi `404` model ngừng hỗ trợ trước khi chuyển dự phòng cục bộ.
- Gia cố bộ phân tích phiếu khảo sát cho cả tệp `.docx` và văn bản dán tay: chuẩn hóa NFC/NBSP, nhận diện `<w:sym>`/`<w:checkBox>`, thang đo `0–10`, câu hỏi ma trận tối đa `30` hàng (`A..J`), tách câu dính dạng `…………22.` và bảo toàn ranh giới hàng bảng `<w:tr>` có ô đầu/giữa trống (nhận diện trọn vẹn `42/42` mục Phiếu ĐH/Viện V1.1 và `31/31` mục Phiếu Doanh nghiệp V1.2).

## [Version 4.0.3] - 2026-12-01
- Cho phép gắn logo riêng (tải ảnh lên hoặc lấy từ sự kiện sẵn có) và nhãn đầu trang tùy chỉnh cho từng phiếu khảo sát công khai.
- Bổ sung hộp thoại chia sẻ phiếu khảo sát kèm mã QR (sao chép liên kết, tải ảnh QR `.png`, mở trang và tự hiển thị sau khi xuất bản).
- Tạo nhanh phiếu khảo sát từ tài liệu Word (`.docx`), PDF hoặc hình ảnh qua Gemini AI kết hợp bộ phân tích dự phòng cục bộ.
- Khắc phục tràn khung xem trước logo, tự ngắt dòng đường dẫn dài trong hộp chia sẻ, cải thiện thông báo lỗi phân tích tài liệu/sao chép liên kết, ẩn chỉ số rỗng giả khi mất kết nối và xuất cột `STT` dạng số trong tệp Excel khảo sát.

## [Version 4.0.2] - 2026-12-01
- Thêm mục **Phiếu khảo sát** riêng trong app: tạo, sửa, mở/đóng phiếu và chia sẻ qua link công khai `?s=<mã phiếu>`.
- Hỗ trợ câu hỏi chọn một, chọn nhiều (giới hạn số lựa chọn), lựa chọn "Khác" có ô nhập, câu hỏi ma trận và câu trả lời tự do.
- Xem thống kê theo từng câu hỏi và xuất toàn bộ phản hồi ra Excel.
- Có sẵn phiếu mẫu khảo sát doanh nghiệp (DN V1.2) để dùng ngay.
- Sửa một số lỗi nhỏ về giao diện và nhập liệu.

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
