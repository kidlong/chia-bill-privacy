# Chính sách quyền riêng tư — Chia Bill

Cập nhật lần cuối: 08/12/2026

Chia Bill là ứng dụng giúp chia hoá đơn ăn uống giữa bạn bè. Văn bản này giải thích ứng dụng xử lý dữ liệu của bạn như thế nào.

## 1. Dữ liệu ở lại trên máy của bạn

Các dữ liệu sau chỉ lưu trong bộ nhớ của điện thoại và không được gửi đến máy chủ của chúng tôi:

- Tên bạn bè, nhóm, chuyến đi, lịch sử các hoá đơn, số tiền mỗi người, trạng thái "đã trả".
- Số tài khoản ngân hàng và tên ngân hàng bạn nhập để tạo mã VietQR. Số tài khoản được mã hoá trên máy; khoá mã hoá nằm trong keychain/keystore của hệ điều hành.
- Lịch nhắc nợ (thông báo cục bộ trên máy).

## 2. Dữ liệu được gửi đi: ảnh hoá đơn

Khi bạn chọn quét hoá đơn, ảnh (tối đa 3 ảnh mỗi lần) được gửi qua kết nối mã hoá (HTTPS) đến máy chủ của Chia Bill. Máy chủ chuyển ảnh cho nhà cung cấp mô hình ngôn ngữ (LLM) để đọc các món, giá và tổng tiền, rồi trả kết quả về ứng dụng.

- Mục đích duy nhất: đọc nội dung hoá đơn để ứng dụng hoạt động.
- Máy chủ không lưu ảnh vào ổ đĩa hay cơ sở dữ liệu; ảnh chỉ nằm trong bộ nhớ trong lúc xử lý.
- Chỉ ảnh hoá đơn được gửi đi. Tên bạn bè, số tài khoản, số tiền từng người không rời khỏi máy.
- Ảnh được chia sẻ với nhà cung cấp LLM mà chúng tôi sử dụng để xử lý yêu cầu của bạn. Chúng tôi không bán dữ liệu và không dùng ảnh cho quảng cáo hay phân tích.

Hãy tránh chụp những thông tin không liên quan đến hoá đơn (ví dụ giấy tờ tuỳ thân, thẻ ngân hàng).

## 3. Dữ liệu kỹ thuật

Để chống lạm dụng, máy chủ tạm thời dùng địa chỉ IP để giới hạn số lượt gọi trong một khoảng thời gian. Máy chủ có thể ghi nhật ký lỗi kỹ thuật (mã lỗi), không chứa nội dung ảnh.

## 4. Những gì ứng dụng không làm

- Không có tài khoản hay đăng nhập.
- Không có quảng cáo, không dùng ID quảng cáo, không dùng SDK phân tích hay theo dõi.
- Không truy cập vị trí, danh bạ. Ứng dụng mở ứng dụng camera của hệ thống khi bạn chọn chụp và không xin quyền camera.

## 5. Chia sẻ và sao lưu do bạn chủ động

- Khi bạn bấm "Gửi Zalo" hoặc chia sẻ, nội dung (tin nhắn, ảnh tổng kết, mã QR) được chuyển sang ứng dụng bạn chọn. Việc xử lý ở đó tuân theo chính sách của ứng dụng đó.
- Tệp sao lưu JSON do bạn tự xuất và tự giữ. Bạn có thể tắt tuỳ chọn kèm số tài khoản.

## 6. Lưu trữ và xoá dữ liệu

Vì dữ liệu của bạn nằm trên máy, bạn xoá bằng cách xoá dữ liệu hoặc gỡ ứng dụng. Chúng tôi không giữ bản sao ảnh hoá đơn trên máy chủ nên không có gì để xoá thêm.

## 7. Trẻ em

Ứng dụng dành cho người từ 18 tuổi trở lên.

## 8. Thay đổi chính sách

Khi chính sách thay đổi, chúng tôi cập nhật ngày ở đầu văn bản này.

## 9. Liên hệ

Câu hỏi về quyền riêng tư: longlc7989@gmail.com
