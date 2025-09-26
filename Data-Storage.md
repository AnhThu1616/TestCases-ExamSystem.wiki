| STT | Test Case ID | Description                            | Step                                              | Expected Result                                |
|-----|--------------|----------------------------------------|---------------------------------------------------|------------------------------------------------|
| 1   | DS-01        | Lưu câu hỏi hợp lệ vào DB              | Nhập câu hỏi + đáp án → Submit                    | Dữ liệu được lưu vào DB                        |
| 2   | DS-02        | Lưu câu hỏi thiếu đáp án               | Nhập câu hỏi nhưng không nhập đáp án              | Báo lỗi yêu cầu nhập đáp án                    |
| 3   | DS-03        | Lưu câu hỏi trùng                      | Nhập câu hỏi giống trong DB → Submit              | Báo lỗi câu hỏi đã tồn tại                     |
| 4   | DS-04        | Xóa câu hỏi hợp lệ                     | Chọn câu hỏi → Delete                             | Xóa khỏi DB                                    |
| 5   | DS-05        | Sửa câu hỏi                            | Chọn câu hỏi → Edit → Submit                      | DB cập nhật thông tin mới                      |
| 6   | DS-06        | Lưu dữ liệu UTF-8                      | Nhập câu hỏi có ký tự đặc biệt (â, ê, ă) → Submit | Lưu đúng UTF-8                                 |
| 7   | DS-07        | Lưu dữ liệu SQL Injection              | Nhập `' DROP TABLE --`                            | Hệ thống chặn                                  |
| 8   | DS-08        | Lưu dữ liệu XSS                        | Nhập `<script>alert(1)</script>`                  | Hệ thống chặn                                  |
| 9   | DS-09        | Kiểm tra index tối ưu                  | Truy vấn câu hỏi nhiều dữ liệu                    | Trả kết quả nhanh                              |
| 10  | DS-10        | Lưu trữ số lượng câu hỏi lớn            | Nhập 10.000 câu hỏi                               | DB vẫn lưu thành công                          |
| 11  | DS-11        | Tìm kiếm câu hỏi nhanh                 | Search câu hỏi từ DB                              | Kết quả trả về chính xác                       |
| 12  | DS-12        | Sao lưu DB                             | Chạy backup DB                                    | Tạo file backup thành công                     |
| 13  | DS-13        | Khôi phục DB từ backup                 | Restore từ file backup                            | DB trở lại trạng thái backup                   |
| 14  | DS-14        | Kiểm tra phân quyền DB                 | User thường query trực tiếp                       | Bị chặn truy cập                               |
| 15  | DS-15        | Ghi log khi xóa câu hỏi                | Admin xóa câu hỏi                                 | Log hành động được lưu                         |
| 16  | DS-16        | Kiểm tra mã hóa dữ liệu nhạy cảm        | Xem dữ liệu tài khoản                             | Mật khẩu, token được mã hóa                    |
| 17  | DS-17        | Kiểm tra unique key đáp án đúng         | Lưu 2 đáp án đều đánh dấu đúng                    | Báo lỗi chỉ được 1 đáp án đúng                 |
| 18  | DS-18        | Export dữ liệu DB                      | Chạy chức năng export                             | Xuất file Excel/CSV thành công                 |
| 19  | DS-19        | Import dữ liệu DB                      | Upload file dữ liệu                               | Import thành công                              |
| 20  | DS-20        | DB mất kết nối                         | Tắt kết nối DB → Submit câu hỏi                   | Hiện lỗi "Database connection failed"          |
