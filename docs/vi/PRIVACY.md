# HiberCat · Chính sách quyền riêng tư

Cập nhật lần cuối ngày 11 tháng 12 năm 2026

Chính sách này áp dụng cho ứng dụng HiberCat trên Android (`app.hibercat`) do Seoki Apps cung cấp.

## Thông tin được xử lý trên thiết bị

- **Ứng dụng và bộ nhớ** — HiberCat kiểm tra tên, biểu tượng, tên gói và trạng thái chạy của ứng dụng đã cài, mã nhận dạng bộ nhớ, đường dẫn và kích thước tệp. Thông tin này dùng để hiển thị danh sách ứng dụng và dung lượng sử dụng, mở ứng dụng và chuyển bộ nhớ theo yêu cầu của bạn.
- **Tệp được chuyển** — Khi bạn yêu cầu chuyển, HiberCat đọc và sao chép tệp. Giá trị băm của tệp và trạng thái tác vụ được lưu trên thiết bị để xác minh bản sao và tiếp tục tác vụ bị gián đoạn. Trình quản lý gói của Android phụ trách chuyển bản thân ứng dụng và dữ liệu riêng của ứng dụng.
- **Gỡ lỗi không dây và Shizuku** — Nếu bạn chọn gỡ lỗi không dây, HiberCat kết nối với dịch vụ Android trên thiết bị. Mã ghép nối được dùng để kết nối, còn khóa xác thực được lưu trong Android Keystore. Nếu bạn chọn Shizuku, HiberCat sử dụng dịch vụ Shizuku trên thiết bị mà bạn đã cấp quyền.

## Truyền và cung cấp thông tin ra ngoài thiết bị

Bạn không cần đăng ký tài khoản HiberCat. Chức năng quản lý tệp không gửi ra ngoài thiết bị danh sách ứng dụng đã cài, lịch sử mở hoặc chuyển có thể nhận diện trò chơi, nội dung, đường dẫn hay giá trị băm của tệp hoặc mã ghép nối. Liên kết đến tài liệu công khai sẽ mở trang GitHub trong trình duyệt mặc định. Chúng tôi nhận câu hỏi qua phương thức liên hệ bạn chọn.

**Quảng cáo và lựa chọn quyền riêng tư** — Các phiên bản bật quảng cáo sử dụng Google AdMob. Để phân phát quảng cáo, phân tích và ngăn chặn gian lận, Google Mobile Ads SDK có thể xử lý địa chỉ IP và vị trí gần đúng suy ra từ đó, tương tác với quảng cáo và ứng dụng, dữ liệu chẩn đoán và mã nhận dạng thiết bị hoặc tài khoản như mã quảng cáo. Dữ liệu truyền qua kết nối mã hóa. Ở khu vực yêu cầu chọn tùy chọn riêng tư cho quảng cáo, bạn có thể chọn trên màn hình do Google hiển thị và thay đổi tại **Ủng hộ nhà phát triển · Gỡ quảng cáo / Cao cấp → Quyền riêng tư của quảng cáo** khi áp dụng. [Quyền riêng tư và Điều khoản của Google](https://policies.google.com/technologies/partner-sites)

**Mua tính năng gỡ quảng cáo** — Google Play xử lý khoản thanh toán một lần. HiberCat xác minh thông tin sản phẩm và trạng thái mua do Play cung cấp rồi lưu trên thiết bị việc gỡ quảng cáo có hiệu lực hay chưa. Bạn không cần nhập số thẻ hoặc mật khẩu thanh toán trong HiberCat. Bạn có thể khôi phục tính năng gỡ quảng cáo từ lịch sử mua của cùng tài khoản Google Play.

**Báo lỗi bản thử nghiệm** — Khi bạn gửi báo cáo hoặc chủ động đồng ý gửi tự động, phiên bản ứng dụng, cấp API Android, mẫu thiết bị chung, các bước gần đây của HiberCat, mã lỗi và vị trí trong mã nội bộ được gửi qua HTTPS tới seokiapps.com để khắc phục lỗi. Bạn có thể rút lại sự đồng ý trong **Báo lỗi**. Các báo cáo tự động chờ gửi cũng sẽ bị hủy. Chỉ quản trị viên trang web mới đọc được bản gốc. Kết nối mạng đi qua quy trình bảo mật và vận hành của nhà cung cấp dịch vụ lưu trữ trang web.

## Lưu giữ và xóa

Cài đặt ứng dụng, vị trí khởi chạy và lịch sử chuyển được lưu trên thiết bị. Khi chuyển xong, bản sao tạm và giá trị băm của tác vụ đó được dọn. Tệp tạm của tác vụ bị gián đoạn có thể được giữ để tiếp tục. Xem các tệp có thể dọn trong **Quản lý bộ nhớ → Quản lý bản sao tạm**.

Xóa dữ liệu HiberCat trong cài đặt Android sẽ xóa cài đặt ứng dụng và lịch sử chuyển. Trước khi xóa, hãy hoàn tất việc chuyển bị gián đoạn hoặc dọn bản sao tạm. Các tệp trò chơi đã chuyển và thư mục làm việc được lưu riêng với cài đặt ứng dụng. Bạn có thể hủy ghép nối trong cài đặt gỡ lỗi không dây của Android và thu hồi quyền Shizuku trong cài đặt Shizuku.

Nếu bạn đồng ý báo cáo tự động trong thử nghiệm mở, trạng thái ghi nhận khi mất kết nối ADB và dữ liệu chẩn đoán ngay trước lỗi được lưu trên thiết bị trước khi gửi. Nếu ứng dụng đóng trong khi thiết lập thẻ SD hoặc chuyển dữ liệu, lần mở kế tiếp sẽ ghi bước cuối và tiến độ của bước đó. Khi bạn thử lại cùng tác vụ, một số ngẫu nhiên riêng cho từng tác vụ liên kết bản ghi gián đoạn với kết quả.

Dữ liệu chẩn đoán trên thiết bị chỉ gồm 7 ngày gần nhất, mỗi báo cáo tối đa 96 bản ghi. Việc xóa dữ liệu ứng dụng cũng xóa các bản ghi này. Trang web hiển thị báo cáo gốc trong 30 ngày gần nhất. Bản gốc hết hạn được dọn khi có báo cáo mới hoặc khi quản trị viên mở danh sách. Mã tiếp nhận, ứng dụng, thời điểm và giá trị băm của báo cáo được lưu riêng với bản gốc để tránh tiếp nhận trùng và thống kê số báo cáo. Bạn có thể yêu cầu xóa báo cáo đã nhận qua trung tâm hỗ trợ bên dưới.

## Thắc mắc về quyền riêng tư

Dùng biểu mẫu hỗ trợ của Seoki Apps hoặc thông tin liên hệ hỗ trợ ứng dụng HiberCat trên Google Play.

- [Hỗ trợ Seoki Apps](https://seokiapps.com/ko/support/)
