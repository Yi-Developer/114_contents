# Chính sách quyền riêng tư

Cập nhật lần cuối: ngày 12 tháng 11 năm 2026

Chính sách này giải thích ứng dụng “114” (Kinh Qur'an với phần phân tích từng từ một) xử lý những dữ liệu nào, để làm gì và bạn có thể kiểm soát việc đó ra sao. Tôi tự mình phát triển và duy trì ứng dụng, vì vậy “tôi” trong văn bản này là nhà phát triển.

## Khi không có tài khoản

Ứng dụng hoạt động mà không cần đăng nhập. Dấu trang, từ đã lưu, vị trí và tiến độ đọc cùng các cài đặt chỉ được lưu trên thiết bị của bạn. Tôi không nhận được chúng.

## Đăng nhập bằng Google

Nếu bạn đăng nhập bằng Google, tôi nhận được tên, địa chỉ email, ảnh hồ sơ và mã tài khoản của bạn thông qua [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Tôi dùng chúng để hiển thị hồ sơ của bạn và đồng bộ dữ liệu giữa các thiết bị.

## Đồng bộ

Sau khi bạn đăng nhập, những mục sau được gửi lên và lưu trên máy chủ của tôi ([Cloudflare](https://www.cloudflare.com/privacypolicy/)): dấu trang, từ đã lưu, vị trí và tiến độ đọc, cùng các cuộc trò chuyện với trợ lý AI và lịch sử câu hỏi. Nhờ vậy dữ liệu của bạn được an toàn và dùng được trên mọi thiết bị của bạn. Khi bạn đăng xuất, dữ liệu trước hết được lưu lên máy chủ rồi mới bị xóa khỏi điện thoại.

## Trợ lý AI (Premium)

Câu hỏi của bạn, các tin nhắn trước đó trong cuộc trò chuyện ấy, nội dung câu kinh hoặc từ mà bạn hỏi và ngôn ngữ của ứng dụng được gửi đến máy chủ của tôi rồi từ đó đến một dịch vụ trí tuệ nhân tạo để nhận câu trả lời. Xin đừng đưa thông tin cá nhân vào câu hỏi. Số câu hỏi mỗi ngày được đếm để áp dụng giới hạn của gói đăng ký.

## Mua hàng

Các gói đăng ký do [Google Play](https://play.google.com/about/play-terms/) xử lý. [Google](https://policies.google.com/privacy) xử lý thông tin thanh toán của bạn; tôi không bao giờ nhìn thấy chúng. Máy chủ của tôi nhận thông tin mua hàng từ ứng dụng (mã sản phẩm và mã thông báo mua hàng) để xác minh gói đăng ký với Google và bật Premium.

## Học thuộc và chế độ “Đọc thuộc lòng”

Trong mục Học thuộc, tiến độ của bạn (bạn đang học những chương nào, chế độ và tỷ lệ phần trăm) chỉ được lưu trên thiết bị của bạn và không được gửi lên máy chủ. Chế độ “Ghép câu kinh” không truyền bất kỳ dữ liệu nào.

Trong chế độ “Đọc thuộc lòng”, ứng dụng nghe bạn đọc thuộc lòng một chương và đối chiếu với văn bản. Việc này cần micrô: ứng dụng xin quyền khi bạn bật chế độ lần đầu, và micrô chỉ hoạt động trong lúc kiểm tra. Giọng nói của bạn không được lưu và không được gửi cho tôi.

- Nếu bạn đã tải mô hình nhận dạng (nút trong chế độ “Đọc thuộc lòng”, khoảng 60 MB), việc đọc được nhận dạng ngay trên điện thoại của bạn, không cần internet. Mô hình là whisper-base-ar-quran của Tarteel AI (giấy phép Apache-2.0); mô hình được tải từ [Hugging Face](https://huggingface.co/privacy).
- Khi chưa tải mô hình, ứng dụng dùng bộ nhận dạng giọng nói có sẵn của điện thoại (Google trên Android, Apple trên iPhone). Bộ nhận dạng này có thể gửi âm thanh đến máy chủ của công ty mình theo quy định của công ty đó: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Văn bản và âm thanh được tải về

- Văn bản giao diện, bản dịch từ và tài liệu này được tải từ [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Âm thanh các câu kinh được tải từ [everyayah.com](https://everyayah.com); âm thanh các chương và danh sách người đọc lấy từ [mp3quran.net](https://mp3quran.net).
- Mô hình nhận dạng cho chế độ “Đọc thuộc lòng” lấy từ [Hugging Face](https://huggingface.co/privacy), chỉ khi bạn tải nó.

Các dịch vụ này nhìn thấy địa chỉ IP của bạn, giống như mọi trang web bạn mở. Tôi không chia sẻ với họ bất kỳ thông tin nào khác về bạn.

## Những điều tôi không làm

- Tôi không hiển thị quảng cáo và không dùng mã định danh quảng cáo.
- Tôi không bán dữ liệu của bạn và không chia sẻ dữ liệu để tiếp thị.
- Tôi không yêu cầu quyền truy cập danh bạ, máy ảnh hay vị trí của bạn. Micrô chỉ được dùng cho chế độ “Đọc thuộc lòng” và chỉ khi bạn cho phép.

## Lưu giữ và xóa

Dữ liệu trên máy chủ của tôi được giữ chừng nào bạn còn tài khoản. Bạn có thể xóa tài khoản trong hồ sơ: dữ liệu của bạn trên máy chủ (dữ liệu đồng bộ, trạng thái Premium, bộ đếm) và chính tài khoản sẽ bị xóa. Dữ liệu chỉ lưu trên thiết bị của bạn sẽ bị xóa khi bạn gỡ ứng dụng.

## Thay đổi

Nếu chính sách này thay đổi, phiên bản mới sẽ xuất hiện trong ứng dụng và ngày ở đầu trang sẽ được cập nhật.

## Liên hệ

Câu hỏi về dữ liệu của bạn: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Xem thêm [Điều khoản sử dụng](terms).
