BB Solver 1.1 - ghi chú sửa lỗi

1. Solver.kt: thay beam search giới hạn bằng tìm kiếm vét cạn cho 3 mảnh hiện tại,
   tránh loại nhầm phương án tốt do giới hạn beam và tránh va chạm khóa hash số nguyên.
2. Mô phỏng xóa hàng và cột cùng một lượt sau khi đặt mảnh.
3. CaptureService.kt: không tái sử dụng ảnh chụp cũ khi ImageReader chưa có frame mới.
   Đây là lỗi có thể khiến app đọc lại chính lớp phủ của lượt giải trước.
4. Thanh BB được chuyển xuống khoảng trống dưới bàn, hạn chế che ô và gợi ý.
5. CalibView.kt: dùng tọa độ chạm cục bộ của lớp phủ để căn chỉnh chính xác hơn.
6. Tăng version app lên 1.1 (versionCode 2).

Lưu ý: gói này là mã nguồn Android. Môi trường hiện tại không có Gradle/Android SDK,
nên chưa thể build APK hoặc xác nhận biên dịch trên máy này. Mở bằng Android Studio,
đồng bộ Gradle rồi Build > Build APK(s).
