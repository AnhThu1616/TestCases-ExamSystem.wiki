| STT | Test Case ID | Description                               | Step                                                       | Expected Result                          |
|-----|--------------|-------------------------------------------|------------------------------------------------------------|------------------------------------------|
| 1   | AS-01        | User thường không được truy cập trang Admin| Đăng nhập user → vào /admin                                | Báo lỗi “Không có quyền”                 |
| 2   | AS-02        | Admin có thể phân quyền cho user           | Admin gán role → Submit                                    | User có role mới                         |
| 3   | AS-03        | Người dùng hết session                     | Đăng nhập → chờ 30 phút không hoạt động                    | Hệ thống tự logout                       |
| 4   | AS-04        | Truy cập bằng URL trực tiếp không quyền    | Nhập URL /admin trực tiếp                                  | Báo lỗi 403                              |
| 5   | AS-05        | Reset mật khẩu hợp lệ                      | Nhấn “Quên mật khẩu” → nhập email                          | Gửi email reset                          |
| 6   | AS-06        | Đổi mật khẩu thành công                    | Nhập mật khẩu mới đúng yêu cầu                             | Cập nhật mật khẩu                        |
| 7   | AS-07        | Đổi mật khẩu yếu                           | Nhập mật khẩu yếu “123456”                                | Báo lỗi mật khẩu yếu                     |
| 8   | AS-08        | Lưu log đăng nhập                          | Đăng nhập user                                             | Log được ghi vào hệ thống                |
| 9   | AS-09        | Login với HTTPS                            | Mở https://...                                             | Kết nối an toàn                          |
| 10  | AS-10        | Login bằng HTTP                            | Mở http://...                                              | Tự động chuyển sang HTTPS                |
| 11  | AS-11        | SQL Injection vào login                    | Nhập `' OR 1=1 --`                                         | Hệ thống chặn                            |
| 12  | AS-12        | XSS vào ô tìm kiếm                         | Nhập `<script>alert(1)</script>`                           | Hệ thống chặn                            |
| 13  | AS-13        | Brute force login                          | Thử 20 lần login sai                                       | Khóa tài khoản tạm thời                  |
| 14  | AS-14        | Session timeout                            | Idle 30 phút                                               | Hệ thống logout                          |
| 15  | AS-15        | JWT token hợp lệ                           | Gửi request với token hợp lệ                               | API trả về thành công                    |
| 16  | AS-16        | JWT token sai                              | Gửi request với token giả                                  | Trả lỗi 401                              |
| 17  | AS-17        | Không gửi token                            | Gửi request API không token                                | Trả lỗi 401                              |
| 18  | AS-18        | Token hết hạn                              | Gửi request với expired token                              | Trả lỗi 401                              |
| 19  | AS-19        | CSRF Attack                                | Gửi request giả mạo                                        | Hệ thống chặn                            |
| 20  | AS-20        | Kiểm tra password lưu DB                   | Kiểm tra database                                          | Mật khẩu được hash, không lưu plain text |
| 21  | AS-21        | Đăng nhập 2FA thành công                   | Nhập đúng OTP sau pass                                     | Đăng nhập thành công                     |
| 22  | AS-22        | Đăng nhập 2FA sai OTP                      | Nhập sai OTP                                               | Báo lỗi OTP sai                          |
| 23  | AS-23        | Đăng nhập nhiều tab                        | Login tab A + tab B                                        | Hoạt động bình thường                    |
| 24  | AS-24        | Logout rồi gọi API                         | Logout → gọi API                                           | Trả lỗi 401                              |
| 25  | AS-25        | Tải file config hệ thống                   | Nhập trực tiếp URL config                                  | Báo lỗi 403                              |
