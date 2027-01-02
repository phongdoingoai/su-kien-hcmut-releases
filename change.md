# Nhật ký Phát hành (Changelog)

## [Version 4.0.37] - 2027-01-02
- **Email nhắc sự kiện: tự động theo lịch và chính xác hơn (`0` migration D1; `0` thay đổi GAS):**
  - **`Nhắc tự động theo lịch`:** mỗi sự kiện đặt được tối đa 8 mốc (trước 3 ngày, 1 ngày, 2 giờ hoặc ngày giờ cụ thể). Máy chủ tự gửi đúng giờ; bật, tắt, sửa nội dung từng mốc.
  - **Thông tin lấy lúc gửi:** tên sự kiện, giờ, ngày, địa điểm, "hôm nay / ngày mai" dùng biến, nên đổi lịch sự kiện thì thư vẫn đúng. Cảnh báo khi nội dung gõ tay có ngày, giờ khác sự kiện; chặn biến viết sai.
  - **Đúng người nhận:** kiểm tra lại danh sách ngay trước khi gửi, bỏ người đã hủy, dùng họ tên và email mới nhất. Mặc định chỉ gửi khách Hợp lệ.
  - **Đúng thời điểm:** không gửi nhắc khi sự kiện đã bắt đầu hoặc trễ quá 3 giờ; nhiều mốc trễ cùng lúc chỉ gửi mốc mới nhất; hết hạn mức ngày thì mốc tự động gửi tiếp khi có hạn mức mới.
  - **Mẫu thư mới:** trình bày lại, có nút Thêm vào lịch và Xem trang sự kiện; lời văn hành chính, mẫu riêng cho Danh sách chờ.

## [Version 4.0.36] - 2026-12-31
- **Canh giữa logo theo phần nhìn thấy (`0` migration D1; `0` thay đổi GAS):**
  - **Nguyên nhân:** tệp logo có viền trong suốt, bên rộng bên hẹp. Trang canh giữa cả viền trống nên cụm logo lệch sang một bên.
  - **Đã sửa:** trang tự đo phần nhìn thấy của từng logo rồi canh giữa cả hàng; các logo cùng hàng thẳng tâm theo chiều dọc. Khoảng cách và kích thước đã chỉnh giữ nguyên.
  - **Áp dụng ở mọi nơi:** trang công khai sự kiện và phiếu khảo sát, khung xem trước, PDF của phiếu. Bố cục có logo nằm bên trái vẫn canh trái.

## [Version 4.0.35] - 2026-12-31
- **Chỉnh khoảng cách giữa các logo (`0` migration D1; `0` thay đổi GAS):**
  - **`Khoảng cách chung giữa các logo`:** thanh kéo Gần – Xa, từ -40 đến 160px, có ở cả sự kiện và phiếu khảo sát khi trang có từ 2 logo trở lên. Số âm dành cho tệp logo có viền trống.
  - **`Cách →` dưới mỗi logo:** khoảng cách riêng đến logo kế tiếp; giữ nguyên vị trí khi đổi thứ tự logo.
  - **Áp dụng ở mọi nơi:** trang công khai, khung xem trước, PDF phiếu trả lời và PDF thống kê. Trên điện thoại khoảng cách thu nhỏ theo tỷ lệ; hàng logo xuống dòng vẫn cân giữa.
  - **Trang chưa chỉnh khoảng cách:** giữ nguyên như cũ.

## [Version 4.0.34] - 2026-12-31
- **Chỉnh kích thước riêng cho từng logo (`0` migration D1; `0` thay đổi GAS):**
  - **Thanh kéo dưới mỗi logo:** từ 32 đến 220px, có ở cả sự kiện và phiếu khảo sát khi trang có từ 2 logo trở lên.
  - **`Kích thước chung cho tất cả logo`:** đưa mọi logo về cùng một cỡ và thay các cỡ riêng.
  - **Áp dụng ở mọi nơi:** trang công khai, khung xem trước, PDF phiếu trả lời và PDF thống kê. Cỡ riêng đi theo logo khi đổi thứ tự.
  - **Tệp logo nhỏ:** được phóng lên khi thêm vào để thanh kéo có tác dụng ở mọi cỡ.

## [Version 4.0.33] - 2026-12-31
- **Chèn nhiều logo cho sự kiện và phiếu khảo sát (`0` migration D1; `0` thay đổi GAS):**
  - **Tối đa 5 logo mỗi trang, trước đây 1:** chọn nhiều tệp một lần, thêm từ `Thư viện logo HCMUT` hoặc, với phiếu khảo sát, lấy toàn bộ logo của một sự kiện.
  - **Sắp xếp và bỏ từng logo:** nút mũi tên đổi thứ tự, nút `✕` bỏ một logo.
  - **`Nền trắng`:** đặt một logo màu tối lên khung trắng để đọc rõ trên đầu trang.
  - **Hiện ở mọi nơi:** trang công khai (6 bố cục sự kiện và phiếu khảo sát, máy tính và điện thoại), khung xem trước, PDF phiếu trả lời và PDF thống kê.
  - Trang đang có một logo giữ nguyên cách hiển thị.

## [Version 4.0.32] - 2026-12-31
- **Kho nền và họa tiết tổ ong mới (`0` migration D1; `0` thay đổi GAS):**
  - **29 mẫu nền, trước đây 13:** thêm 16 mẫu tổ ong; hiện có 10 mẫu tổ ong nền sáng và 10 mẫu tổ ong nền tối, bên cạnh 9 mẫu nền trơn.
  - **8 kiểu tổ ong:** Lưới mảnh, Viền kép, Khảm màu, Mạch kết nối, Khối 3D, Hai lớp, Chấm hạt, Sóng lan. Chọn được cho bất kỳ mẫu nền nào ở mục `Kiểu tổ ong`.
  - **Nền hiện đúng màu đã chọn:** nền vừa bằng màn hình, không còn bị kéo giãn theo chiều dài phiếu.
  - **Hết lệch màu giữa đầu trang và thân trang:** đầu trang cùng tông với nền, chuyển dần vào thân trang, không còn đường cắt ngang.
  - **Xem trước giống trang thật:** ô mẫu trong bảng chọn và khung xem trước dùng chung cách vẽ với trang công khai.
  - Phiếu và trang sự kiện đã lưu giữ nguyên mẫu nền đang chọn, tự nhận họa tiết mới.

## [Version 4.0.31] - 2026-12-31
- **Cảnh báo sao lưu qua email (`0` migration D1; `0` thay đổi GAS):**
  - **Khi tự sao lưu bị lỗi:** hệ thống gửi email nêu lý do và cách xử lý; lỗi kéo dài thì nhắc lại sau mỗi 3 ngày.
  - **Trước khi mã GitHub hết hạn:** gửi email trước 14, 7, 3 và 1 ngày. Mục `Sao lưu GitHub` trong Cài đặt hiện ngày hết hạn của mã.
  - **Email nhận cảnh báo:** chọn được địa chỉ nhận và bấm `Gửi thư thử`; để trống thì gửi tới Quản trị gốc.
  - **Sao lưu hằng đêm:** vẫn chạy trong ngày đã bấm `Sao lưu ngay`, để không bỏ sót phản hồi gửi sau đó.

## [Version 4.0.30] - 2026-12-30
- **Khôi phục hai phiếu khảo sát Đợt 01 theo bản gốc V1.2 và chặn mất nội dung phiếu (`1` bảng D1 mới, chỉ thêm; `0` thay đổi GAS):**
  - **Hai phiếu Đợt 01:** phiếu Đại học (`KS261201-5MJ9QR`) có lại đủ 38 câu; phiếu Doanh nghiệp (`KS261201-29KPPB`) có lại lời dẫn, phần lưu ý và số câu như bản gốc. Liên kết, mã QR và mọi phản hồi đã nộp giữ nguyên.
  - **Chặn thay nhầm:** phiếu đã có phản hồi thì không nạp được mẫu dựng sẵn; đổi câu hỏi làm sai nghĩa phản hồi cũ thì phần mềm nêu rõ thay đổi và hỏi lại trước khi lưu.
  - **Lịch sử cấu hình:** mỗi lần lưu phiếu được giữ lại một bản, để khôi phục khi cần.
  - **Phiên bản phiếu:** phản hồi trước và sau khôi phục được ghi ở cột `Phiên bản phiếu`; màn hình phản hồi lọc được theo phiên bản.
  - **Bám phiếu giấy:** in được số câu theo phiếu gốc, chú thích hai đầu thang điểm, bảng chọn đúng số nhóm và mỗi mức chỉ dùng một lần.

## [Version 4.0.29] - 2026-12-23
- **Tự tải bản mới ở nền, chỉ cần khởi động lại để cài (`0` thay đổi cấu trúc D1/GAS):**
  - **Tự động:** phần mềm tự kiểm tra khi mở và mỗi 2 giờ, tự tải bản mới ở nền trong lúc vẫn làm việc bình thường.
  - **Thông báo:** tải xong, góc dưới bên phải hiện thẻ `Khởi động lại để cài`. Chọn `Để sau` thì phần mềm nhắc lại sau 4 giờ hoặc ở lần mở tiếp theo.
  - **Không mất nội dung đang soạn:** nếu sự kiện hoặc phiếu khảo sát chưa lưu, phần mềm hỏi trước khi khởi động lại.
  - **An toàn:** gói cập nhật vẫn được kiểm tra chữ ký số trước khi cài. Mất mạng khi đang tải thì phần mềm tự thử lại.

## [Version 4.0.28] - 2026-12-23
- **Hiển thị đúng thông tin khi gửi liên kết qua Zalo, Facebook, Messenger và email (`0` thay đổi cấu trúc D1/GAS):**
  - **Phiếu khảo sát:** liên kết hiện `Phiếu khảo sát:` kèm tên phiếu, đơn vị thực hiện và hạn gửi phiếu, không còn hiện `Đăng ký sự kiện`.
  - **Sự kiện:** liên kết hiện `Sự kiện:` kèm tên sự kiện, thời gian, địa điểm và hạn đăng ký.
  - **Ảnh kèm theo:** mỗi loại có một ảnh riêng mang logo Trường.
  - **Khi mở trang:** phiếu khảo sát báo `Đang tải phiếu khảo sát...` thay cho dòng chữ của sự kiện.
  - **Phạm vi:** áp dụng cho tên miền mới và cả hai tên miền cũ. Nếu không lấy được thông tin, trang vẫn mở bình thường.

## [Version 4.0.27] - 2026-12-23
- **Chuyển trang công khai sang tên miền mới `https://eao-hcmut-edu-vn.pages.dev` (`0` thay đổi cấu trúc D1/GAS):**
  - **Liên kết và mã QR:** mọi liên kết, nút `Sao chép link`, nút `Mở trang` và mã QR của Sự kiện lẫn Phiếu khảo sát, kể cả các mục đã tạo trước đây, dùng tên miền mới. Phần mềm đang mở cần đăng nhập lại để nhận địa chỉ mới.
  - **Tên miền cũ vẫn hoạt động:** `su-kien-hcmut.pages.dev` và `su-kien-hcmut-v4.pages.dev` tiếp tục mở được và nhận phản hồi, nên liên kết đã gửi và mã QR đã in không bị gián đoạn.
  - **Cấu hình:** địa chỉ trang công khai vẫn quản lý tập trung ở `Cài đặt`.

## [Version 4.0.26] - 2026-12-23
- **Sửa mã hóa dữ liệu, thống kê và trình bày PDF của phiếu khảo sát (`0` thay đổi D1/GAS, không đổi phân hệ Sự kiện):**
  - **Mã hóa "Không ý kiến" (`N/A`):** trang `Dữ liệu mã hóa` ghi chữ `N/A` thay cho số thứ tự, nên không còn bị tính nhầm vào điểm trung bình khi phân tích bằng Excel/SPSS. Tệp Excel đã xuất từ bản 4.0.25 cần xuất lại.
  - **Bảng do người trả lời tự điền tên dòng (sản phẩm, thị trường, kênh phân phối…):** thêm phần tổng hợp `Tất cả các dòng` (trung bình chung, thấp nhất, cao nhất; không gia quyền) trong Excel, trang thống kê và PDF biểu đồ. Trang thống kê và PDF biểu đồ hiện 5 tên đầu; danh sách đầy đủ nằm ở trang `Phản hồi` của Excel. `Số lượt` theo từng tên đếm đúng số dòng của tên đó.
  - **PDF phiếu trả lời:** bảng nhiều cột được kẻ thành bảng thật, có tiêu đề gộp, chú giải thang điểm và lặp tiêu đề khi sang trang; phiếu dài gọn hơn đáng kể.
  - **PDF phiếu và PDF biểu đồ:** tiêu đề phần và tên câu hỏi không còn nằm trơ ở cuối trang.

## [Version 4.0.25] - 2026-12-23
- **Nâng cấp tạo phiếu khảo sát từ tệp có sẵn (phân hệ Phiếu khảo sát — `0` thay đổi D1/GAS, không đổi phân hệ Sự kiện):**
  - **Đọc trọn vẹn tệp Word:** giữ đúng bảng, ô gộp, số thứ tự và ô đánh dấu; phiếu dài nhiều phần được đọc đủ, không cắt bớt hàng. Tệp Word vẫn đọc được khi AI không hoạt động.
  - **Kiểu câu hỏi mới:** bảng nhiều cột khác kiểu có nhóm hàng và nhóm cột, bảng nhãn riêng từng dòng, bảng cho người trả lời tự thêm dòng, xếp hạng ưu tiên, phân bổ tỷ trọng %, thang điểm rộng (ví dụ 1–12), ẩn/hiện câu hỏi theo câu trả lời trước và tự chèn câu trả lời trước vào tiêu đề câu sau.
  - **Soát lỗi bản thô:** liệt kê nhãn bị lặp, số thứ tự trùng, khoảng giá trị bị hở, thuật ngữ nhầm giữa các phần; người soạn tự bấm `Áp dụng sửa`, phần mềm không tự sửa ngầm.
  - **Yêu cầu chỉnh sửa kèm tệp:** gõ yêu cầu bằng tiếng Việt khi phân tích tài liệu; mọi thay đổi được liệt kê rõ và có nút `Hoàn tác`.
  - **Đổ vào phiếu an toàn:** chọn `Thay thế phiếu hiện tại` hoặc `Thêm vào cuối`; giữ nguyên logo, màu, nền, hạn đóng, chữ ký, mã phiếu và các thông tin đã nhập.
  - **Trang khảo sát, thống kê và xuất dữ liệu:** bảng phức tạp hiển thị dạng thẻ trên điện thoại; Excel có trang dữ liệu mã hóa cột để phân tích; PDF phiếu và PDF biểu đồ hỗ trợ đủ kiểu câu mới.
  - **Tương thích:** các phiếu đã tạo trước đây giữ nguyên nội dung, cách hiển thị và dữ liệu xuất.

## [Version 4.0.24] - 2026-12-22
- **Sửa lỗi cắt dấu tiếng Việt trên tiêu đề gradient ở màn hình Chọn không gian làm việc & phòng ngừa hồi quy (`@pmdk/desktop` — `0` thay đổi D1/GAS):**
  - **Bảo toàn đầy đủ khoảng đệm hiển thị dấu mũ/dấu nặng (`apps/desktop/src/style.css`):** Bổ sung `display: inline-block;`, `padding-block: 0.22em 0.14em;`, `overflow: visible;` trước `background: var(--stage-heading-gradient);` trên `.launcher-title-gradient` và nâng `line-height` lên `1.35` trên `.launcher-title` (đồng thời nâng `line-height` lên `1.3` phòng ngừa cho `.login-brand-copy h1`), loại bỏ tình trạng cắt ngang phần đỉnh dấu mũ (`Ô`, `À`, `Ệ`) và mép dưới dấu nặng (`Ọ`, `Ệ`) trên đủ 3 giao diện (`Xanh Công Nghệ EAO` / `tech-blue`, `Trầm Ấm Hội Trường` / `warm-hall`, `Sáng Tổ Ong` / `honeycomb-light`) ở cả `1280×860` và `800×600`.
  - **Kiểm thử chống hồi quy đa chủ đề (`apps/desktop/test/ui-navigation.test.tsx`):** Bổ sung kiểm tra ràng buộc CSS (`padding-block`, `overflow: visible`, `line-height >= 1.3`, thứ tự `background:` trước `background-clip: text`, token `--stage-heading-gradient`) cùng DOM tiêu đề gradient trên `LauncherPage`, `LoginPage` và `ResetPasswordPage` qua đủ 3 chủ đề.

## [Version 4.0.23] - 2026-12-21
- **Tinh gọn phần đầu trang công khai & căn giữa tiêu đề Sự kiện đồng bộ với Khảo sát (`@pmdk/public-web`, `@pmdk/desktop`):**
  - **Gỡ khối đồ họa 2.5D không yêu cầu trên hero Sự kiện:** Xóa `apps/public-web/src/atelierArt.ts` (`buildHeroIsoPavilionSvg`) cùng các lớp `.hero-aurora-grid`, `.hero-atelier-stage` và `.hero-iso-svg` trong `renderEvent.ts` và `styles.css`.
  - **Căn giữa phần đầu trang Sự kiện & đồng bộ Xem trước Desktop:** Căn giữa `.hero-in` và `<h1>` trên `banner`, `twocol`, `poster`, `minimal` (`styles.css` & Xem trước trong `EventEditorPage.tsx`), căn giữa khối đầu trang `editorial` trên màn hình hẹp (`max-width: 959px` / `.is-mobile`), đồng thời cho phép xuống dòng linh hoạt tại `.ws-brand` và `.preview-ws-brand`.
- **Tùy chỉnh kích thước logo (`logoSize` `32..220px`) đồng bộ trên Sự kiện & Phiếu khảo sát (`@pmdk/shared`, `@pmdk/api-worker`, `@pmdk/desktop`, `@pmdk/public-web`):**
  - **Lược đồ & hằng số dùng chung (`packages/shared` — `0` migration D1):** Bổ sung `LOGO_SIZE_MIN=32`, `LOGO_SIZE_MAX=220`, `DEFAULT_EVENT_LOGO_SIZE=68`, `DEFAULT_SURVEY_LOGO_SIZE=52`, `clampLogoSize` và `LogoSizeSchema` cho `EventLayout.logoSize` và `SurveyConfig.logoSize`.
  - **Bộ điều khiển `LogoSizeControl` & đồng bộ hiển thị:** Bổ sung `LogoSizeControl.tsx` (thanh trượt bước `2px`, 4 mức nhanh `Nhỏ` `48px` / `Mặc định` / `Lớn` `110px` / `Rất lớn` `160px`, nút `Đặt lại`, đồng bộ trạng thái active/hover trên cả 3 chủ đề `tech-blue`, `warm-hall`, `honeycomb-light`) dùng chung giữa `EventEditorPage.tsx` và `SurveyEditorPage.tsx` (nâng ngưỡng nén logo khảo sát lên `1000px` ≤ `90 KB`, bảo toàn `logoSize` khi áp dụng kết quả AI và xóa `logoSize` khi bấm `Bỏ logo`); áp dụng biến CSS `--logo-size` / `--ed-logo-size` / `--ws-logo-size` / `--sv-logo-size` (tỷ lệ `0.85x` trên Desktop Preview và giới hạn chiều ngang `4.5x` trên Trang công khai).

## [Version 4.0.22] - 2026-12-21
- **Tinh gọn đầu trang, phân quyền Quản trị gốc (`RBAC`) trên Launcher & nút tạo chính bên trái (`apps/desktop`):**
  - **Dọn gọn thanh đầu trang (`TopBarShell`) & gom tác vụ hệ thống theo `RBAC`:** Gỡ các nút quản trị/cài đặt dư thừa khỏi màn hình danh sách, tích hợp `Quản trị gốc` (`Quản lý cấp quyền`, `Cài đặt`) vào trình đơn tài khoản theo đúng quyền hạn (`isRoot` / `caps`) trên Launcher và thanh đầu trang, đồng thời đưa nút hành động chính (`+ Tạo sự kiện mới`, `+ Tạo phiếu khảo sát`) về phía bên trái theo luồng đọc tự nhiên.
- **Cân đối bố cục Master-Detail danh sách, khung QR nền trắng & thanh tác vụ bám dính (`apps/desktop`):**
  - **Loại bỏ thẻ tăng tốc & cân đối 2 cột Master-Detail:** Gỡ bỏ cụm thẻ tăng tốc dư thừa khỏi `EventsListPage` và `SurveysListPage`, tối ưu tỷ lệ danh sách và khung xem nhanh `QuickInspector`, đặt mã QR trong khung nền trắng chuẩn (`#ffffff`) dễ quét và giữ thanh nút tác vụ dưới cùng luôn bám dính, hiển thị trọn vẹn không bị cắt mép.
- **Thống nhất thao tác bấm/nhấp đúp trên hàng danh sách & sửa lỗi chỉnh sửa khảo sát hết hạn (`apps/desktop`, `@pmdk/api-worker`):**
  - **Tương tác nhất quán & mở khóa sửa phiếu hết hạn:** Đồng bộ thao tác bấm 1 lần để xem nhanh trong `QuickInspector` và nhấp đúp để mở trình chỉnh sửa trên cả Sự kiện lẫn Phiếu khảo sát; cho phép mở chỉnh sửa/gia hạn phiếu khảo sát đã hết hạn bình thường thay vì bị chặn.
- **Xem trước Khảo sát 2 cột bám dính cô lập chủ đề Desktop & chuẩn hóa xuống dòng tiếng Việt (`apps/desktop`):**
  - **Khung xem trước trực tiếp `SurveyPreviewPane` & cô lập `.public-preview-isolated`:** Bổ sung chế độ xem trước 2 cột bám dính ngay trong `SurveyEditorPage` (`Máy tính` / `Điện thoại` `390px`), khóa chặt 8 token sáng cô lập khỏi chủ đề tối Desktop (bảo toàn bảng ma trận Likert, focus ring `#0d9488`, nhãn `"Chờ xác nhận"` và dòng nhập `"Khác:"`) cùng quy tắc ngắt dòng tiếng Việt chuẩn ranh giới từ (`overflow-wrap: break-word; word-break: normal;`) trên cả xem trước Sự kiện và Khảo sát.
- **Shared Background Studio với 13 mẫu CSS/SVG thuần đồng bộ Desktop & Trang công khai (`@pmdk/shared`, `@pmdk/api-worker`, `@pmdk/desktop`, `@pmdk/public-web`):**
  - **13 mẫu nền CSS/SVG thuần & tùy chỉnh tổ ong trực quan:** Bổ sung `packages/shared/src/backgroundStudio.ts` (5 mẫu `Nền Sáng`, 4 mẫu `Nền Tối`, 4 mẫu `Tổ Ong & Blended`) và bảng điều khiển `BackgroundStudioPanel` (bật/tắt lưới tổ ong SVG, thanh trượt độ mờ/độ nhòe), lưu đồng bộ qua `eventService.ts`/`surveyService.ts` và hiển thị nhất quán trên Xem trước Desktop, `QuickInspector` lẫn Trang công khai (`renderEvent.ts`, `renderSurvey.ts`, `styles.css`) không phụ thuộc CDN.

## [Version 4.0.21] - 2026-12-21
- **Tối giản màn hình Chọn không gian làm việc (`LauncherPage`) & đồng bộ biểu tượng ứng dụng 3D `EAO-Event-Studio` (`apps/desktop`):**
  - **Tối giản không gian khởi chạy theo phong cách `EAO-Studio`:** Gỡ pill `Quản trị gốc · ...`, dòng phụ đề dưới tiêu đề và dòng `Mở không gian ... →` trong từng thẻ; người dùng bấm trực tiếp vào biểu tượng hoặc thẻ để vào ngay phân hệ Quản lý Sự kiện / Khảo sát.
  - **Nâng cấp tiêu đề & bộ biểu tượng 3D isometric sắc nét:** Hiển thị tiêu đề `CHỌN KHÔNG GIAN LÀM VIỆC` to, đậm nổi bật bằng phông chữ `Be Vietnam Pro 800` (`.ttf` offline), căn giữa 2 thẻ cùng bộ icon 3D isometric `180×132` rõ nét trên cả 3 chủ đề (`tech-blue` / `warm-hall` / `honeycomb-light`), tương thích an toàn ở cả `1280×860` và `800×600` (không cắt mép trên).
  - **Thay mới đồng bộ biểu tượng ứng dụng 3D `EAO-Event-Studio`:** Cập nhật `icon.ico` đa kích thước (`16/24/32/48/64/256`), bộ ảnh PNG chuẩn cho Windows MSI / Start Menu / Taskbar / Titlebar, favicon WebView (`favicon.svg`, `favicon-32x32.png`) và biểu tượng `app-icon-64.png` trên pill `EAO-Event-Studio` sau khi đăng nhập.

## [Version 4.0.20] - 2026-12-21
- **Nâng cấp toàn diện giao diện `EAO-Event-Studio 3D Glassmorphism`, bộ 3 chủ đề & khung điều hướng 3 tầng (`apps/desktop`):**
  - **Hệ thống 3 chủ đề trực quan (`tech-blue` / `warm-hall` / `honeycomb-light`):** Bổ sung nền 3D `StudioBackdrop`, trình chuyển chủ đề tức thì `ThemeSwitcherPill` lưu cấu hình theo máy (`utils/theme.ts`), cùng chân trang `AppFooter` và tiêu đề cửa sổ đồng bộ `EAO-Event-Studio`.
  - **Trình khởi chạy 3 tầng & thanh `TopBarShell` tất định:** Thay thế `TopNavHeader` bằng `LauncherPage` (phân hệ Quản lý Sự kiện, Khảo sát, Hệ thống theo quyền RBAC) kết hợp `TopBarShell` có nút `← Quay lại` 1 cấp tất định, hộp thoại cập nhật và popover tài khoản nền đặc chống xuyên thấu.
  - **Tối ưu tương phản nền tối & bố cục `800×600`:** Chuẩn hóa toàn diện hệ token chữ/viền/trạng thái (`--status-err-text`, `--status-warn-text`, `--badge-open-text`, `--badge-draft-*`, `--surface-ai-border`) trên nền kính tối `tech-blue`/`warm-hall` (tab lọc cảnh báo, trình soạn chương trình, `QuickInspector`, hộp thoại xác nhận/rời trang, hiệu ứng hover CTA không bị bạc màu) và căn giữa an toàn trên cửa sổ `800×600` cho `LoginPage`, `ResetPasswordPage`, `EventsListPage`, `SurveysListPage` (giữ nguyên độ sắc nét AA+ trên `honeycomb-light`).
- **Nguồn chuẩn duy nhất (SSOT) cho Trạng thái hiệu lực theo giờ Việt Nam `UTC+7` (`@pmdk/shared`, `@pmdk/api-worker`, `@pmdk/desktop`, `@pmdk/public-web`):**
  - **Đồng bộ tính toán trạng thái hiệu lực (`effectiveStatus`):** Chuẩn hóa logic xác định trạng thái hiệu lực sự kiện và phiếu khảo sát theo mốc giờ Việt Nam (`UTC+7`, bao gồm ranh giới hạn đăng ký, ngày diễn ra sự kiện và hạn đóng phiếu) tại `packages/shared/src/{types.ts,utils.ts}` và áp dụng nhất quán trên Worker (`eventService.ts`, `registrationService.ts`, `surveyService.ts`), Desktop và Trang công khai (`renderEvent.ts`, `renderSurvey.ts`), không phát sinh migration D1 mới (`0` migration).
  - **Hộp thoại Mở lại bắt buộc gia hạn (`ReopenDeadlineDialog`):** Khi mở lại sự kiện hoặc phiếu khảo sát đã hết hạn, hệ thống yêu cầu chọn mốc hạn mới trong tương lai theo giờ Việt Nam kèm kiểm tra phân quyền RBAC và nhãn trạng thái/danh sách chờ thống nhất trên toàn bộ bề mặt.
- **Thư viện 8 Logo chính thức HCMUT / BK tích hợp sẵn (`apps/desktop`):**
  - **8 tệp logo PNG chuẩn độ phân giải cao & bộ chọn `PresetLogoPicker`:** Đóng gói sẵn 8 logo chính thức (`hcmut-blue`, `hcmut-white`, `hcmut-bilingual-blue`, `hcmut-bilingual-white`, `bk-icon`, `bk-icon-outlined`, `bk-vi-horizontal`, `bk-en-horizontal`) ngay trong `EventEditorPage` và `SurveyEditorPage` giúp chọn nhanh logo thương hiệu offline và tự động tối ưu dung lượng khi gắn vào sự kiện/phiếu khảo sát.

## [Version 4.0.19] - 2026-12-08
- **Hệ thống gửi email đa nhà cung cấp, hàng đợi nền & webhook (`@pmdk/shared`, `@pmdk/api-worker`, `@pmdk/desktop`, `@pmdk/public-web`, `apps/gas-relay`, migration `0005_mail_platform.sql`):**
  - **Đa kênh vận chuyển 1-to-1 & bảo mật cấu hình:** Hỗ trợ 6 nhà cung cấp (`Resend`, `Amazon SES` ký AWS Signature V4 thuần WebCrypto, `Mailgun` US/EU, `SMTP Bridge` ký HMAC-SHA256, `GAS Relay` bổ sung `replyTo` tùy chọn tương thích ngược `v2.0.0`, và `Gmail OAuth2` tái sử dụng access token theo lô), chuẩn hóa gửi `1-to-1` `To:` + `Reply-To` (quy mô 200–300+ email/ngày), ưu tiên `MAIL_PROVIDER` tách biệt `GOOGLE_RELAY_URL` và mã hóa AES-GCM 7 khóa bí mật mới trong `settingsService.ts`.
  - **D1 Outbox, Cron/Queue & Public Web:** Migration cộng thêm `0005_mail_platform.sql` (`email_outbox`, `email_suppressions`, `email_webhook_events`, các cột `sending_provider`/`reply_to_email`/`next_retry_at`/`delivery_state` cùng 5 chỉ mục mới); gửi email xác nhận đăng ký bất đồng bộ qua Outbox + Cron `*/2 * * * *` (mặc định Workers Free, `[env.paid]` hỗ trợ Cloudflare Queues) và hiển thị thông báo chờ gửi khi `emailQueued === true` trên `apps/public-web`.
  - **Webhook, danh sách chặn & cầu dao ngắt mạch:** Endpoint `/api/webhooks/email/:provider` xác thực chữ ký Svix / Mailgun HMAC / AWS SNS SPKI / EventBridge HMAC, chống trùng qua `email_webhook_events`, ghi nhận `email_suppressions` (miễn trừ email đặt lại mật khẩu) và cập nhật `delivery_state` cô lập từng người nhận; tự động tạm dừng chiến dịch khi gặp `auth_error` (bảo toàn các lượt đã gửi và hoàn hàng `pending`), điều khiển chạy nền `autoStart` kèm **Tạm dừng / Gửi tiếp / Thử lại**, lọc & phân trang danh sách người nhận, cảnh báo DMARC & hạn mức Free 100/ngày trong `SettingsPage` và `EventRemindersPage`.
- **Đại tu giao diện `02 · Aurora Glass 2.5D` cho Desktop và Trang công khai (`@pmdk/desktop`, `@pmdk/public-web`):**
  - **Typography offline & hệ thống 2.5D:** Đóng gói cục bộ phông chữ `Playfair Display` (`400/600/700/800`) cùng `Be Vietnam Pro` dạng `.ttf` offline (`fonts.css`, 0 kết nối CDN, 0 `backdrop-filter` trong CSS Desktop để giữ mượt GPU WebView2), chuẩn hóa `@layer`, `.card-25d`, `.stack-plate`, `.btn-tactile` và đồ họa isometric SVG thuần (`AtelierSvgArt.tsx`, `atelierArt.ts`).
  - **Ứng dụng Desktop (`apps/desktop`):** Chuyển sang thanh **Left Atelier Dock (`64px`)** kết hợp **Glass Ribbon (`52px`)** trên nền Aurora Mesh & lưới chấm SVG và popover tài khoản nền đặc; lưới Bento cho danh sách `Sự kiện` / `Phiếu khảo sát` (dải 4 KPI, bộ tăng tốc danh sách ngắn `IsoTicketStack`, `QuickInspector` kèm poster), lưới 12 cột toàn chiều rộng trên `SettingsPage` (tới `1760px`, chân trang nối trọn hàng, thanh nhảy phần thích ứng), bố cục Dual-Rail Inbox trên `EventRemindersPage`, nút chuyển mật độ bảng `Thoáng`/`Gọn` (`RegistrationsPage`, `SurveyResponsesPage`), cùng đồng bộ giao diện `LoginPage`, `ResetPasswordPage`, `UsersPage` và màn hình Xem trước (tương thích từ `800×600` đến `1920×1080`).
  - **Trang công khai (`apps/public-web`):** Nền Aurora Mesh & lưới chấm SVG trên `.pg` / `.sv-page` bảo toàn thanh CTA bám dính và khung chữ ký (không dùng `contain`/`transform`/`filter`), mở rộng `.wrap` `1200px`, sân khấu hero isometric (`banner` / `twocol`), thẻ trạng thái nổi `editorial` (`.ed-status-card.card-25d.stack-plate`), double-ring avatar diễn giả và thẻ câu hỏi/chữ ký khảo sát `card-25d`.

## [Version 4.0.18] - 2026-12-07
- **Đồng bộ chẩn đoán Google Apps Script (GAS) Relay sang màn hình Email nhắc (`@pmdk/shared`, `@pmdk/api-worker`, `@pmdk/desktop`):**
  - **Hợp đồng & Worker (`packages/shared/src/types.ts`, `apps/api-worker/src/services/emailService.ts`):** Bổ sung `healthStatus?: GasRelayHealthStatus` vào `ReminderQuotaInfo`; cập nhật `getEmailQuotaInfo` kiểm tra cấu hình GAS Relay qua `resolveGoogleRelayFromMap` trước khi chuyển dự phòng sang `'gmail_api'` (chỉ chuyển `'gmail_api'` khi `!resolved.url && !resolved.hasSecret`, cấu hình dở dang trả `provider: 'gas_relay'` và `healthStatus: 'error'`), thực hiện 1 lượt kiểm tra `ping` giao thức `2.0.0` và chỉ thử `readLegacyQuota` (`getQuota`) khi `report.status === 'outdated'` để phân biệt `v4.0.15`/`v4.0.16` (`supportsBatch: true`) với `v1` (`UNKNOWN_ACTION`, `supportsBatch: false`), đồng thời ẩn bí mật qua `sanitizeSecretMessage`.
  - **Giao diện Email nhắc theo quyền (`apps/desktop/src/pages/EventRemindersPage.tsx`, `apps/desktop/src/main.tsx`):** Phân tách thông báo lỗi (`.notice.error`) và cảnh báo (`.notice.warning`) theo `healthStatus`, ẩn chi tiết kỹ thuật (`Code.gs`, `appsscript.json`, `Apps Script Editor`, `authorizeRelay`) khỏi Biên tập viên qua `formatQuotaNoteForRole`, và hiển thị nút `Kiểm tra trong Cài đặt →` chỉ khi tài khoản có quyền cài đặt (`caps.canAccessSettings && openSettings && provider === 'gas_relay'`).
- **Bảo toàn nguồn cấu hình `env`/`D1` trên Cài đặt & siết chuẩn kiểm tra `ping` (`@pmdk/api-worker`, `@pmdk/desktop`):**
  - **Nguồn cấu hình `googleRelayUrlSource` (`'db' | 'env' | 'none'`):** Bổ sung trên `GET /api/admin/settings` (`apps/api-worker/src/routes/admin.ts`) và `Settings` (`apps/desktop/src/api/client.ts`); cập nhật `buildSettingsPayloadFromForm` ở cả 3 điểm lưu (`runGoogleRelayCheck`, `runGitHubFormAction`, `onSubmit` trong `apps/desktop/src/pages/SettingsPage.tsx`) để không tự ghi đè URL mặc định máy chủ (`wrangler.toml`) xuống D1 khi giá trị `'env'` chưa thay đổi, chỉ gửi `googleRelayUrl: ''` khi chủ động xóa bản ghi đè `'db'`.
  - **Nút Kiểm tra GAS Relay & bảo toàn dữ liệu đang nhập (`SettingsPage.tsx`):** Bỏ qua gọi `saveSettings` khi biểu mẫu không thay đổi (`hasSettingsFormChanges`), bổ sung kiểm tra URL HTTPS phía client (`isValidDesktopHttpsUrl`), và dùng cờ `let saved = false` để bảo toàn dữ liệu người dùng đang nhập dở nếu `saveSettings` gặp lỗi (chỉ `refresh()` khi đã lưu thành công).
  - **Chuẩn hóa `parseGasRelayPingResponse` (`apps/api-worker/src/services/googleRelayService.ts`):** Đồng nhất 100% với `scripts/check_gas_relay.ps1`, yêu cầu `service === 'pmdk-gas-relay'` và `checks.mailAppAuthorized === true && checks.externalRequestAuthorized === true` (thiếu `checks` trả `unauthorized`), đồng thời phân biệt rõ `unconfigured`, thiếu URL/Secret và sai định dạng HTTPS.
- **Xác nhận triển khai GAS Relay `v2.0.0` trên môi trường thực tế (`apps/gas-relay`):**
  - Xác nhận bản triển khai GAS Relay (`Code.gs` + `appsscript.json` đủ 3 OAuth scopes gồm `script.external_request`, đã ủy quyền `authorizeRelay()` trên tài khoản `eaohcmut3@gmail.com`, Deployment `AKfycbwpJdTq5tHV2NFY9aC5eHs2QNmCha0O4jK0Pbt8OKi3KlFo6Rc9E1Kn-RwF5sKao7RmEg` `Version 2`) đã hoạt động ổn định trên production (`GAS Relay v2.0.0 hoạt động bình thường (đủ 6 năng lực; còn 99 email/ngày)`).

## [Version 4.0.17] - 2026-12-07
- **Chẩn đoán sức khỏe Google Apps Script (GAS) Relay tách rời (`@pmdk/shared`, `apps/gas-relay`, `@pmdk/api-worker`, `@pmdk/desktop` & cổng `scripts/check_gas_relay.ps1`):**
  - **Hợp đồng giao thức (`@pmdk/shared`):** Bổ sung `GAS_RELAY_PROTOCOL_VERSION = '2.0.0'`, `REQUIRED_GAS_RELAY_CAPABILITIES` (`ping`, `getQuota`, `sendEmail`, `sendEmailBatch`, `syncSheet`, `geminiGenerateContent`) và kiểu `GasRelayHealthStatus` / `GasRelayHealthReport` trong `packages/shared/src/types.ts`.
  - **GAS Relay (`apps/gas-relay/Code.gs`, `apps/gas-relay/README.md`):** Nâng cấp action `ping` qua `handlePing_` kiểm tra phiên bản, danh sách năng lực `capabilities[]`, quota `MailApp.getRemainingDailyQuota()` và quyền `UrlFetchApp.getRequest(...)` không tiêu tốn quota; bổ sung tài liệu hướng dẫn triển khai và kiểm chứng tại `apps/gas-relay/README.md`.
  - **Worker API (`@pmdk/api-worker`):** Bổ sung `checkGoogleRelayHealth` trong `googleRelayService.ts` và endpoint `POST /api/admin/google-relay/check` bảo vệ bởi `requireRootAdmin()`.
  - **Desktop & Preflight (`apps/desktop`, `scripts/check_gas_relay.ps1`):** Tích hợp kiểm tra thụ động, nút **Kiểm tra GAS Relay** thủ công và khối trạng thái `quickSections` trên `SettingsPage.tsx` (chỉ Root Admin); bổ sung cổng kiểm tra tĩnh `-StaticOnly` (chạy tự động trong `scripts/build_windows.ps1`) và kiểm tra live preflight `-WorkerUrl` / `-RelayUrl` trong `scripts/check_gas_relay.ps1`.
- **Mở thẳng màn hình sửa sự kiện khi bấm vào tiêu đề danh sách cho Admin (`apps/desktop`):**
  - Cập nhật `EventsListPage.tsx` (`EventListRow`) cho phép Quản trị viên (`caps.canEditEvent`) bấm trực tiếp vào tiêu đề sự kiện ở danh sách bên trái để mở thẳng màn hình chỉnh sửa (`onEdit`), trong khi Biên tập viên vẫn giữ nguyên hành vi chọn xem nhanh (`Quick Inspector`).
- **Khắc phục giải mã luồng UTF-8 và `WebException` trên Windows PowerShell 5.1 (`scripts/check_gas_relay.ps1`):**
  - Bổ sung `Read-StreamUtf8`, `Read-HttpResponseUtf8` và `Read-WebExceptionBodyUtf8` giải mã đúng UTF-8 từ `RawContentStream`, hoàn lại vị trí `SyncMemoryStream` khi xử lý `WebException`, ẩn dữ liệu HTML/bí mật và từ chối phản hồi JSON rỗng hoặc sai cú pháp ở cả chế độ `-WorkerUrl` và `-RelayUrl`.

## [Version 4.0.16] - 2026-12-07
- **Chuyển tiếp Gemini API qua Google Apps Script Relay (Phương án A — `0` migration D1 mới):**
  - **Cầu nối GAS Relay (`apps/gas-relay/Code.gs`, `appsscript.json`):** Bổ sung action `geminiGenerateContent` (ES5 thuần, gọi `UrlFetchApp.fetch` bằng header `'x-goog-api-key'`, `timeoutSeconds: 60`, `muteHttpExceptions: true`, giữ nguyên HTTP `status` cho cơ chế thử lại `404` model), bổ sung scope `https://www.googleapis.com/auth/script.external_request` trong `appsscript.json`, cập nhật `authorizeRelay()` gọi `UrlFetchApp.getRequest(...)` và hàm `redactRelaySecrets_` che `RELAY_SECRET`, `apiKey`, `?key=` và khóa `AIza...` trong thông báo lỗi.
  - **Worker API (`@pmdk/api-worker`):** Bổ sung `GEMINI_RELAY_TIMEOUT_MS = 70_000` và `sanitizeSecretMessage` trong `googleRelayService.ts` (bảo toàn truyền thẳng `TimeoutError`/`AbortError` cho Google Sheets); định tuyến đồng bộ **cả 4 luồng Gemini** (`POST /api/admin/ai/parse` cho sự kiện, `POST /api/admin/surveys/ai/parse` cho khảo sát, `POST /api/admin/events/:id/reminders/ai-draft` cho email nhắc và cron Phase 2 `runScheduledRemindersTick` chế độ `ai_at_send`) qua GAS Relay khi đã cấu hình, giữ tương thích ngược tự hạ cấp gọi trực tiếp bằng header `'x-goog-api-key'` khi GAS chưa cập nhật trả `UNKNOWN_ACTION` (không hạ cấp khi gặp `GOOGLE_RELAY_UNAUTHORIZED`, `GEMINI_FETCH_ERROR` hoặc `INVALID_GEMINI_PAYLOAD`), đồng thời ánh xạ lỗi Gemini không đọc được PDF/ảnh sang HTTP `400 GEMINI_FAILED` thay vì `500 INTERNAL_ERROR`.
- **Cô lập ghi chú AI khỏi bản nháp email nhắc cục bộ (`@pmdk/shared` & `apps/desktop`):**
  - Tách `collectReminderDraftMetadataWarnings` trong `packages/shared/src/reminder.ts`, không còn tự chèn `**Ghi chú bổ sung:**` từ `extraInstruction` vào `bodyMarkdown` của `buildLocalReminderDraft` và chỉ gắn cảnh báo hướng dẫn khi `Ghi chú thêm cho AI` khác rỗng (giữ sạch kết quả `source: 'gemini'`).
  - Cập nhật `EventRemindersPage` (`handleAiDraft`) chống trùng lặp cảnh báo và hiển thị thông báo hướng dẫn người dùng tự bổ sung nội dung nếu cần khi bản nháp rơi về dự phòng cục bộ.

## [Version 4.0.15] - 2026-12-07
- Bổ sung phân hệ **Email nhắc sự kiện (Event Email Reminders — Phase 1)** trên cả `@pmdk/shared`, Worker API, Google Apps Script Relay và ứng dụng Quản trị Desktop (kèm migration D1 `0004_event_reminders.sql` thêm 3 bảng mới `event_reminder_rules`, `event_email_campaigns`, `event_email_recipients` và 6 index mới):
  - **Soạn thảo Markdown có kiểm soát & Xem trước dùng chung (`@pmdk/shared`):** Bổ sung mô-đun `reminder.ts` là nguồn chuẩn duy nhất (SSOT) cho biên dịch Controlled Markdown sang HTML email an toàn (`escapeReminderHtml`, kiểm tra URL `http/https`), chèn biến cá nhân hóa `{{ho_ten}}`, `{{stt}}`, `{{trang_thai}}`, tạo bản nháp cục bộ theo mục đích/đối tượng và tính lịch nhắc theo giờ Việt Nam (`computeScheduledReminderIso`).
  - **API Worker `/reminders/*`, phân quyền RBAC & độ bền chiến dịch (`@pmdk/api-worker`):** Mở rộng các endpoint `/api/admin/events/:id/reminders/*` bảo vệ bằng RBAC (Admin toàn quyền và Editor trên sự kiện của mình), khóa lease nguyên tử (`lease_owner` / `lease_expires_at`), tự khôi phục bản ghi `'processing'` kẹt (`processReminderCampaignBatch`, `retryFailedReminderRecipients`, `cancelReminderCampaign`), chạy lịch nhắc tự động theo cron giờ (`runScheduledRemindersTick`), soạn nháp AI kèm dự phòng cục bộ và xóa cascade sạch các bảng nhắc lịch trong `deleteEvent`.
  - **Cầu nối Google Apps Script (`apps/gas-relay/Code.gs`) & tương thích ngược:** Bổ sung action `getQuota` và `sendEmailBatch` (`MAX_BATCH_ITEMS = 15`, `BATCH_TIME_BUDGET_MS = 20000`) cho GAS Relay; khi gặp GAS bản cũ trả `UNKNOWN_ACTION`, Worker tự chuyển sang gửi tuần tự giới hạn `batchSize = 5` với ngưỡng thời gian mềm `20_000 ms` (`requeue: true`) mà không làm gián đoạn chiến dịch.
  - **Tab `Email nhắc` trên Desktop (`apps/desktop`):** Tích hợp tab `Email nhắc` trong `EventViewTabs` (giữ trạng thái sáng mục `Sự kiện` trên `TopNavHeader`), hỗ trợ theo dõi hạn mức gửi trong ngày, chọn đối tượng (*Hợp lệ & Danh sách chờ* / *Hợp lệ* / *Danh sách chờ* / *Chọn thủ công*), soạn nháp AI/cục bộ và xem trước trực tiếp, gửi thử về email tài khoản đang đăng nhập, theo dõi tiến trình gửi từng lô kèm thanh phân tách Đã xử lý / Thất bại, nút **Kiểm tra & khôi phục**, **Thử lại phần lỗi**, **Hủy đợt còn lại** và cấu hình lịch nhắc tự động.

## [Version 4.0.14] - 2026-12-06
- Chuyển tên miền trang công khai mặc định sang **`https://su-kien-hcmut.pages.dev`** (Option 1) và hỗ trợ đường dẫn ngắn **`/e/<id>`** (sự kiện), **`/s/<id>`** (phiếu khảo sát) (Option 2) đồng bộ từ `@pmdk/shared` (`DEFAULT_PUBLIC_SITE_URL`, tách `KNOWN_SHORTHAND_HOSTS` dạng `Map` độc lập cho `su-kien-hcmut` và `su-kien-hcmut-v4`) tới liên kết chia sẻ & mã QR trên Desktop (`shareUrl`, `surveyShareUrl`, `0` migration D1 mới).
- Duy trì vận hành không gián đoạn cho toàn bộ liên kết `v4` hiện hành: Worker `@pmdk/api-worker` bổ sung danh sách CORS đa nguồn (`PUBLIC_SITE_URL` + `PUBLIC_SITE_ALIASES` + cấu hình D1 `settings.PUBLIC_SITE_URL`), phục vụ đồng thời `https://su-kien-hcmut.pages.dev` và `https://su-kien-hcmut-v4.pages.dev` trong khi chặn nghiêm ngặt nguồn giả mạo (`403`); `apps/public-web` hỗ trợ định tuyến `/e/<id>` & `/s/<id>` song song với tham số truy vấn cũ (`/?e=`, `/?s=` giữ quyền ưu tiên) và triển khai đồng bộ trên cả 2 trang Pages.
- Khắc phục lỗi xác thực nhập tên miền viết tắt trên `SettingsPage` (`publicSiteUrl` chuyển sang `type="text"` + `inputMode="url"`), cho phép lưu trực tiếp tên viết tắt (`su-kien-hcmut`, `su-kien-hcmut-v4`) hoặc tên miền chưa kèm `https://` qua `normalizePublicSiteUrl` mà vẫn giữ nguyên ràng buộc hợp lệ HTML5 cho `backupHour` và `googleRelayUrl`.

## [Version 4.0.13] - 2026-12-06
- Tinh gọn giao diện trang Khảo sát công khai (`?s=`): loại bỏ thanh nhảy phần dư thừa (`#svSectionNav` / `.sv-sec-pills`) để giữ lại dải tiến độ câu bắt buộc bám dính `#svReqStrip` (`#svReqProgress` / `#svReqProgressBar`), đồng thời chuẩn hóa các nhãn đầu trang (`.sv-hero-pills`, giữ nguyên một dòng cho nhãn `Liên hệ:` qua `.sv-hero-pill-lbl` và bo góc `12px` cân đối trên nhiều kích thước màn hình).
- Bổ sung cơ chế **tùy chọn thu thập & bắt buộc chữ ký** theo từng phiếu khảo sát (`collectSignature`, `requireSignature`, `0` migration D1 mới):
  - **Mặc định an toàn & tương thích ngược (`@pmdk/shared` & `SurveyEditorPage`):** Phiếu khảo sát mới và phiếu bóc tách từ AI/tệp mặc định tắt thu thập chữ ký (`collectSignature: false, requireSignature: false`), đồng thời bảo toàn nguyên vẹn hành vi bật + tùy chọn cho các phiếu cũ chưa khai báo cờ (`undefined`); bổ sung cụm điều khiển `.survey-sig-config` (hiển thị 3 trạng thái `Tắt` / `Tùy chọn` / `Bắt buộc`) trong mục **Thông tin chung** ngoài `.form-grid` và giữ nguyên cấu hình chữ ký khi nạp mẫu hoặc áp dụng kết quả AI.
  - **Thẻ chữ ký nổi 3D & bảng ký tay Canvas HiDPI (`?s=` & Worker):** Nâng cấp khung ký `#svSignCard` thành thẻ 3D nổi bật hỗ trợ chuyển đổi 2 chế độ **Ký trực tiếp** trên Canvas HiDPI (`PointerEvent`, tỷ lệ `DPR 1..3`, làm mượt nét Bezier bậc hai, Hoàn tác/Xóa và xuất PNG nền trong suốt cắt sát vùng nét) và **Tải tệp lên** qua vùng kéo-thả 3D (`#svSignDropzone` hỗ trợ PDF/PNG/JPEG); đồng bộ kiểm tra 3 trạng thái ở cả trình duyệt lẫn API Worker (`400 SIGNATURE_DISABLED`, `400 SIGNATURE_REQUIRED`, khóa gửi khi thiếu chữ ký bắt buộc và chỉ rõ ô lỗi).
  - **Dấu xác nhận điện tử trung thực trên PDF (`@pmdk/shared/survey-pdf`):** Tự động bỏ trống khối chữ ký khi phiếu tắt thu thập (`collectSignature: false`), và hiển thị khung **Xác nhận nộp trực tuyến qua hệ thống** (gồm tên/đơn vị nộp, mã phiếu, thời điểm nộp và ghi chú xác nhận trực tuyến — tuyệt đối không ngụy tạo chữ ký tay) cho các phiếu có bật thu thập nhưng chưa đính kèm chữ ký tay/tệp.
  - **Thích ứng giao diện Desktop (Phản hồi / Dashboard / Xuất PDF):** `SurveyResponsesPage`, `SurveyDashboard` và `surveyPdfExporter` tự động ẩn cột **Chữ ký**, ẩn công tắc làm sạch nền giấy và không gọi API tải `/signature` khi phiếu tắt thu thập (vẫn hiển thị chữ ký lịch sử nếu dữ liệu cũ tồn tại), đồng thời cập nhật thẻ KPI thứ 2 (`Không thu thập` / `Có chữ ký (Bắt buộc)` / `Có chữ ký`) đồng bộ giữa Dashboard trực quan và tệp **Xuất PDF Biểu đồ**.

## [Version 4.0.12] - 2026-12-06
- Tái thiết kế giao diện và bố cục toàn diện cho cả 3 bề mặt hiển thị (bảo toàn 100% lớp API, D1 và cơ chế ký số/xuất tệp từ `v4.0.11`, 0 migration D1 mới):
  - **Ứng dụng Quản trị Desktop (`apps/desktop`):** Chuyển thanh bên 252px sang thanh điều hướng trên **Top Navigation Bar (`56px`, `TopNavHeader`)** tích hợp **User & Updater Popover** (`v4.0.12`, kiểm tra cập nhật, `Đổi mật khẩu`, `Đăng xuất`) qua `Single Leave Gate`; chuẩn hóa 3 màn hình danh sách (`Sự kiện`, `Phiếu khảo sát`, `Tài khoản`) thành 1 dải tab lọc trạng thái + tìm kiếm, danh sách 2 dòng gọn (`.clamp-2`) và khung **Quick Inspector** bên phải (mã QR sinh tại chỗ, sao chép liên kết, tải QR `.png`, mở trang, 2 nút hành động chính, menu `⋯`, chỉnh sửa nhanh tài khoản có bảo vệ Root Admin); mở rộng tối đa bề ngang các trang chi tiết và đồng bộ `<Preview>` trong `EventEditorPage` cho đủ 6 mẫu bố cục.
  - **Trang Web Sự kiện Công khai (`?e=`):** Giữ nguyên 4 mẫu cũ (`banner`, `twocol`, `poster`, `minimal`) và bổ sung 2 mẫu bố cục mới **`editorial`** (Split Hero 60/40 kèm thẻ trạng thái/QR nhanh, thanh neo bám dính theo khối hiển thị, lưới Bento và thanh CTA cố định trên di động) và **`workspace`** (Header gọn, bố cục 2 khung độc lập với tab chuyển khối, nút `"Xem tất cả"`, biểu mẫu thường trực bên phải và chuyển đổi phân đoạn trên di động), gắn sự kiện chuẩn CSP không dùng inline script.
  - **Trang Web Khảo sát Công khai (`?s=`):** Thu gọn phần đầu trang (`.sv-hero-slim` hiển thị pill hạn gửi và liên hệ), hợp nhất chế độ `[Điền phiếu mới]` / `[Tra cứu / Sửa phiếu đã nộp]`, bổ sung thanh nhảy phần (`#svSectionNav`) và bộ đếm tiến độ câu bắt buộc (`#svReqProgress`), đồng thời giữ nguyên quy trình chữ ký PDF, hộp thoại cảnh báo `#svSignWarnModal` kế thừa biến CSS chủ đề và kiểm tra phiên bản `409 SURVEY_CHANGED`.
- Ngăn ngừa trùng lặp câu hỏi khảo sát từ khâu bóc tách đến xuất bản và hỗ trợ gộp dữ liệu trực tiếp trên phiếu đã phát hành (`0` migration D1 mới):
  - **Phát hiện & chặn câu hỏi trùng (`@pmdk/shared/surveyDedupe`):** Bổ sung mô-đun thuần TypeScript không phụ thuộc `zod` (`INV-03`); nâng cấp `normalizeParsedSurvey` tự động loại câu hỏi trùng chính xác trong cùng phần (quét toàn cục, chuẩn hóa NFC/tiếng Việt/bỏ số thứ tự, nhận diện tương đương `single`/`scale` và ma trận) kèm cảnh báo rõ khi bóc tách `.docx`/PDF/ảnh; lọc câu trùng khi **Thêm vào cuối** (`filterAppendSurveyQuestions`); gắn huy hiệu & biểu ngữ cảnh báo trong `SurveyEditorPage` và chặn cứng **Xuất bản/Mở lại** (`validateSurveyConfig(cfg, true)`) nếu còn câu trùng cùng phần (vẫn cho lưu nháp và chỉ cảnh báo đối với câu trùng khác phần).
  - **Đối soát & gộp dữ liệu nguyên tử cho phiếu đang chạy (`POST /api/admin/surveys/:id/deduplicate` & `SurveyDeduplicateModal`):** Cho phép Quản trị viên xem trước bản đối soát (`dryRun`) và thực thi gộp dữ liệu qua 1 `db.batch` trên D1 có khóa phiên bản và chữ ký snapshot SHA-256 (`409 SURVEY_UPDATE_CONFLICT` nếu có thao tác song song); tự động điền bù từ câu bị gộp khi câu giữ lại còn trống, hỗ trợ chọn quy tắc mặc định (`prefer_keep` / `prefer_drop`) hoặc ghi đè theo từng `#STT` xung đột, bảo toàn khóa câu hỏi kế tiếp, mã phiếu, trạng thái, chữ ký `survey_signatures`, dấu thời gian `created_at`/`updated_at` và làm mới đồng bộ Bảng phản hồi, Dashboard thống kê, Excel, PDF và Sao lưu GitHub.

## [Version 4.0.11] - 2026-12-04
- Đưa phần nhập **Tên người/đơn vị ký** và tải lên/xem trước **Chữ ký** (`.sv-pdf-sign-box`, PDF/PNG/JPEG) vào trực tiếp trong biểu mẫu khảo sát `#svForm` trước khi gửi cho cả lượt nộp mới lẫn chế độ chỉnh sửa, kèm tự động gợi ý điền tên từ dữ liệu người trả lời (`suggestSignerName`).
- Bổ sung hộp thoại cảnh báo thiếu chữ ký/tên người ký chuẩn trợ năng (`#svSignWarnModal`, `role="alertdialog"`) hiển thị thông báo báo cáo Thành phố khi thiếu tên hoặc tệp chữ ký ở cả lúc gửi mới (`Tiếp tục gửi`) và lưu chỉnh sửa (`Tiếp tục lưu`), đồng thời đồng bộ biến CSS chủ đề phạm vi toàn cục (`:root` fallback cùng `--c`/`--cd`/`--cl`/`--cm`) cho cả giao diện mặc định và chủ đề tùy chỉnh.
- Lưu trữ nguyên tử **1 lần gọi (`db.batch`)** cả phản hồi khảo sát lẫn chữ ký đính kèm trên `POST /api/public/surveys/:id/responses` (`201`) và `PUT /api/public/surveys/:id/responses/:respId` (`200`) với giới hạn tải kép `64 KB` (JSON) / `704 KB` (kèm chữ ký) và `0` migration D1 mới.
- Tinh gọn màn hình xác nhận sau khi nộp phiếu (`.sv-done`) theo đúng chuẩn biên nhận: chỉ hiển thị Biểu ngữ khảo sát cùng biên nhận (`#STT`, `Mã phiếu`, `Thời gian nộp`, nút `Tải file PDF phiếu đã khảo sát`, nút `Chỉnh sửa khảo sát`); ẩn tóm tắt câu trả lời, khung chữ ký, phần giới thiệu và khu vực tra cứu cho đến khi bấm `Chỉnh sửa khảo sát`.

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
