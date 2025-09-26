Welcome to the TestCases-ExamSystem wiki!
| STT | Test Case ID | Description                                     | Step                                                                 | Expected Result                                    |
|-----|--------------|-------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------|
| 1   | UM-01        | Đăng ký tài khoản hợp lệ                        | Nhập đầy đủ thông tin đúng format → Submit                           | Đăng ký thành công                                |
| 2   | UM-02        | Đăng ký thiếu thông tin (email trống)           | Bỏ trống email → Submit                                              | Báo lỗi yêu cầu nhập email                        |
| 3   | UM-03        | Đăng ký sai định dạng email                     | Nhập email "abc@xyz" → Submit                                        | Báo lỗi email không hợp lệ                        |
| 4   | UM-04        | Đăng ký mật khẩu ngắn                           | Nhập pass 3 ký tự → Submit                                           | Báo lỗi mật khẩu quá ngắn                         |
| 5   | UM-05        | Đăng ký với mật khẩu không có ký tự đặc biệt     | Nhập pass chỉ chữ và số → Submit                                     | Báo lỗi mật khẩu yếu                              |
| 6   | UM-06        | Đăng ký email đã tồn tại                        | Nhập email trùng → Submit                                            | Báo lỗi email đã tồn tại                          |
| 7   | UM-07        | Đăng ký với tên dài quá 100 ký tự                | Nhập tên >100 ký tự → Submit                                         | Báo lỗi "Tên quá dài"                             |
| 8   | UM-08        | Đăng ký bỏ trống toàn bộ                        | Không nhập thông tin nào → Submit                                    | Báo lỗi yêu cầu nhập đầy đủ                       |
| 9   | UM-09        | Đăng nhập với tài khoản hợp lệ                   | Nhập user + pass đúng → Submit                                       | Đăng nhập thành công, vào Dashboard               |
| 10  | UM-10        | Đăng nhập sai mật khẩu                          | Nhập user đúng, pass sai → Submit                                    | Báo lỗi "Sai mật khẩu"                            |
| 11  | UM-11        | Đăng nhập sai username                          | Nhập username sai → Submit                                           | Báo lỗi "Không tồn tại tài khoản"                 |
| 12  | UM-12        | Đăng nhập bỏ trống                              | Không nhập user + pass → Submit                                      | Báo lỗi yêu cầu nhập đầy đủ                       |
| 13  | UM-13        | Đăng nhập sai 5 lần liên tiếp                    | Nhập sai pass 5 lần → Submit                                         | Khóa tài khoản tạm thời                           |
| 14  | UM-14        | Đăng xuất                                       | Đang đăng nhập → nhấn Logout                                         | Hệ thống thoát về trang login                     |
| 15  | UM-15        | Xem danh sách user (Admin)                      | Đăng nhập Admin → mở trang User List                                 | Hiển thị danh sách user đầy đủ                    |
| 16  | UM-16        | User thường không truy cập được trang User List | Login User thường → mở trang User List                               | Báo lỗi "Không có quyền"                          |
| 17  | UM-17        | Admin tạo user mới                              | Đăng nhập Admin → Create user → Submit                               | User mới được tạo thành công                      |
| 18  | UM-18        | Admin xóa user                                  | Đăng nhập Admin → Delete user → Confirm                              | User bị xóa                                       |
| 19  | UM-19        | Admin chỉnh sửa thông tin user                   | Đăng nhập Admin → Edit user → Submit                                 | Cập nhật thành công                               |
| 20  | UM-20        | User đổi mật khẩu                               | Login user → Change password → Submit                                | Mật khẩu được cập nhật thành công                 |
| 21  | UM-21        | User đổi mật khẩu yếu                           | Login user → nhập mật khẩu mới "123456" → Submit                     | Báo lỗi mật khẩu yếu                              |
| 22  | UM-22        | Reset mật khẩu qua email                        | Nhấn "Quên mật khẩu" → nhập email hợp lệ                             | Gửi email reset                                  |
| 23  | UM-23        | Reset mật khẩu email không tồn tại              | Nhập email không tồn tại → Submit                                    | Báo lỗi "Email không tồn tại"                     |
| 24  | UM-24        | Upload avatar hợp lệ                            | Chọn file ảnh <2MB → Submit                                          | Ảnh được cập nhật                                 |
| 25  | UM-25        | Upload avatar sai định dạng                     | Chọn file .exe → Submit                                              | Báo lỗi "Định dạng không hỗ trợ"                  |
