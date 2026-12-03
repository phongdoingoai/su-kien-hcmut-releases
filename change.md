# Nhật ký Phát hành (Changelog)

## [Version 4.0.10] - 2026-12-04
- Áp dụng **phân quyền 3 cấp RBAC (Option A: `Quản trị gốc` / `Quản trị viên` / `Biên tập viên`)** đồng bộ nguồn chuẩn duy nhất `@pmdk/shared/rbac` (`getRoleCapabilities`, `formatRoleLabel`) từ API Worker (`requireRootAdmin` và 12 lớp kiểm tra quyền trước truy vấn D1) đến giao diện Desktop: chỉ `Quản trị gốc` (`Root Admin`) truy cập **Tài khoản**, **Cài đặt** và **Sao lưu GitHub** (`403` với `Admin`/`Editor`); `Quản trị viên` (`Admin`) quản lý toàn bộ sự kiện và phiếu khảo sát (kể cả sửa, nhân bản, xóa, reset); `Biên tập viên` (`Editor`) tạo mới và vận hành các mục do mình tạo (đóng/mở, xem/xuất danh sách, ẩn/khôi phục phản hồi, mã QR) nhưng không sửa, nhân bản, xóa hoặc reset (kể cả mục chưa có dữ liệu) và tự khóa biểu mẫu ngay sau khi tạo.
- Bổ sung hộp thoại **Đổi mật khẩu (`ChangePasswordDialog`)** hỗ trợ cả thẻ bắt buộc khi `mustChangePassword` (không điều hướng sang Cài đặt) lẫn nút **Đổi mật khẩu** tự phục vụ trên thanh bên cho cả 3 cấp tài khoản; đồng thời bổ sung `runtimeConfig` an toàn chỉ gồm `{ publicSiteUrl, footerName }` (không chứa bí mật/token) trong `/api/auth/login` và `/api/auth/me` để `Admin` và `Editor` hiển thị liên kết công khai, mã QR và chân trang PDF mà không cần gọi `/api/admin/settings`.
- Bổ sung luồng tạo sự kiện kèm ảnh nguyên tử 1 lần (**1-shot `multipart/form-data`** trên `POST /api/admin/events` gồm `payload` + ảnh `logo`, diễn giả và chương trình ghi đồng thời vào `events` và `event_assets` qua `db.batch`), giúp `Editor` tạo trọn vẹn sự kiện có hình ảnh mà không cần quyền sửa sau khi tạo (`0` migration D1 mới).
- Tối ưu tốc độ phản hồi tức thì cho thao tác **Reset** và các thao tác danh sách/phản hồi (`SurveysListPage`, `SurveyResponsesPage`, `EventsListPage`): cập nhật giao diện lạc quan (optimistic UI) giữ ổn định bố cục (`0 px` nhảy dòng), bỏ tải nối tiếp dư thừa nhờ cập nhật bộ nhớ đệm SWR tại chỗ, nén thao tác `resetSurveyResponses` và `deleteSurveyResponse` vào đúng 1 `db.batch` trên D1, dùng truy vấn metadata gọn nhẹ cho danh sách/xóa/tải chữ ký, ổn định bộ xử lý `ConfirmDialog` và làm mượt hiệu ứng chuyển động (`pmdk-fade`).
- Khắc phục lỗi tương thích runtime Cloudflare `workerd` trong `githubBackupService.ts` (`githubFetch`): thay `redirect: 'error'` bằng `redirect: 'manual'`, hủy luồng thân phản hồi và chặn cứng mọi phản hồi `3xx`/`opaqueredirect` bằng `500 GITHUB_REDIRECT_REJECTED` (không làm rò rỉ `Location`/token và không ghi đè ngày sao lưu).

## [Version 4.0.9] - 2026-12-03
- Bổ sung **Dashboard thống kê trực quan theo từng phiếu khảo sát** (`<SurveyDashboard />` dùng chung nguồn dữ liệu chuẩn `@pmdk/shared/surveyStats`): hiển thị 4 thẻ KPI tổng quan (*Phiếu hợp lệ/Tổng phản hồi*, *Có chữ ký*, *Hoàn tất TB*, *Cập nhật gần nhất*), phân nhóm theo *Phần nội dung*, vẽ SVG thuần cho đủ 6 loại câu hỏi (biểu đồ tròn Donut kể cả vòng 100%, cột đứng thang điểm kèm `TB` & `Top-2`, thanh ngang xếp hạng nhiều lựa chọn, thanh chồng 100% & bảng cột cho ma trận, giá trị nổi bật & mẫu câu trả lời cho văn bản), tooltip tương tác khi rê chuột/focus, chuyển đổi dạng biểu đồ từng thẻ hoặc toàn trang (`Mặc định` / `Tròn` / `Cột`), bộ lọc theo phần & từ khóa câu hỏi (`useDeferredValue`), tùy chọn `Bao gồm phiếu đã ẩn`, và bấm `#seq` mở trực tiếp hộp thoại **Xem** chi tiết phản hồi.
- Bổ sung tính năng **Xuất PDF Biểu đồ** vector nhiều trang chuẩn khoa học (`buildSurveyDashboardPdfBytes` tái sử dụng `drawSurveyHeroHeader` và font nhúng `BeVietnamPro`): trình bày dải 4 KPI, tự động đo kích thước để ghép 2 cột gọn hoặc bung toàn chiều rộng cho ma trận/câu nhiều lựa chọn/văn bản dài, chống mồ côi tiêu đề phần, tách trang mục `"Khác"` và lặp lại chú giải màu cột ma trận trên các trang nối tiếp kèm chân trang `Trang X/Y`.
- Hợp nhất toàn bộ luồng xuất tệp đơn trên Admin Desktop (`.xlsx` danh sách đăng ký/khảo sát, ảnh QR `.png`, PDF từng phiếu và PDF biểu đồ) qua giao tiếp nhị phân thô `pick_save_file` + `write_approved_binary_raw` (tiền tải dữ liệu song song với hộp thoại Save As, hỗ trợ đường dẫn tiếng Việt) và loại bỏ hoàn toàn các hàm/hộp thoại chặn cũ (`save_binary_file`, `write_file_in_directory`, `triggerBrowserPdfDownload`, `checkForUpdate`, `window.alert`, thẻ thống kê cũ).
- Nâng cấp hiệu năng toàn diện ứng dụng Desktop & API công khai: bộ nhớ đệm SWR theo phiên có tự động làm mới nền và cô lập theo phiên đăng nhập/mutation (`api/client.ts`), `React.memo` cho bảng danh sách/trình soạn nhiều câu hỏi và xem trước liên kết sự kiện, đóng gói cục bộ 4 độ đậm font `Be Vietnam Pro` (`fonts.css`, bỏ tải Google Fonts ngoài), tối ưu CSS modal `.overlay` phẳng không `backdrop-filter` & bỏ `scroll-behavior: smooth`, tách gói Vite `manualChunks`, đồng thời truy vấn song song cấu hình phiếu và footer D1 trên `GET /api/public/surveys/:id` (0 migration D1 mới).

## [Version 4.0.8] - 2026-12-03
- Bổ sung thao tác **Xóa** từng phản hồi và **Reset** toàn bộ phản hồi phiếu khảo sát dành riêng cho quản trị viên `admin` (`403` với `editor`): xóa nguyên tử cả bản ghi chữ ký `survey_signatures`, cập nhật tức thì thống kê/danh sách, giữ nguyên `STT` còn lại khi xóa lẻ hoặc đưa `STT` về `1` trong khi bảo toàn cấu hình, logo, liên kết `?s=` và trạng thái phiếu khi reset, đồng thời cập nhật đồng bộ tệp sao lưu GitHub.
- Bổ sung tính năng tự động xóa nền giấy chụp chữ ký (`cleanSignatureImageRgba` thuần TypeScript) trên cả Public Web (`#svCleanSignatureBg`, mặc định bật) lẫn Admin Desktop (xem trước và xuất PDF, làm sạch cả chữ ký cũ từ `v4.0.7` ngay trên dữ liệu đệm), giữ nguyên mực xanh/đen sắc nét và tự động bỏ qua ảnh PNG trong suốt, nền `#FFFFFF`, ảnh quá nhỏ/tối/phức tạp hoặc chữ ký PDF.
- Tăng tốc toàn diện quy trình tạo và lưu PDF khảo sát: tối ưu `WeakMap` cache font, `wrapText` `O(W)`, tái sử dụng `logoImage` đã giải mã, bỏ bước mã hóa preview/base64 dư thừa khi xuất PDF; bổ sung lệnh IPC nhị phân thô Tauri chạy `spawn_blocking` (`pick_save_file`, `write_approved_binary_raw`, `write_file_in_directory_raw` hỗ trợ đường dẫn tiếng Việt), gọi song song hộp thoại Save As với tiền tải dữ liệu và giới hạn đồng thời `<= 3` khi **Lưu tất cả PDF**.
- Tái cấu trúc hộp thoại **Xem** chi tiết phản hồi khảo sát (`.sv-detail`) thành 3 tầng cố định với thanh nút căn giữa và ngắt dòng chống tràn; cân chỉnh cột **Thao tác** bảng danh sách phiếu khảo sát gọn đẹp tối đa 2 hàng ở `1366×860`; và thay thế toàn bộ `window.confirm` trên 8 trang quản trị Desktop bằng thành phần `ConfirmDialog` trong ứng dụng tương thích ổn định trên WebView2.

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
