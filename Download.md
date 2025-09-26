| STT | Test Case ID | Description                             | Step                                        | Expected Result                           |
|-----|--------------|-----------------------------------------|---------------------------------------------|-------------------------------------------|
| 1   | DL-01        | Download đề PDF                         | Chọn Export PDF → Download                  | File PDF tải về thành công                |
| 2   | DL-02        | Download đề DOCX                        | Chọn Export DOCX → Download                 | File DOCX tải về thành công               |
| 3   | DL-03        | Download đề CSV                         | Chọn Export CSV → Download                  | File CSV tải về thành công                |
| 4   | DL-04        | Download đáp án riêng                   | Chọn Export Answer Key → Download           | File đáp án tải về                        |
| 5   | DL-05        | Download nhiều đề                       | Chọn 5 đề → Export                          | 5 file tải về hoặc file zip               |
| 6   | DL-06        | Download file dung lượng lớn            | Export 100 đề                               | File zip tải về thành công                |
| 7   | DL-07        | Download file khi server mất kết nối    | Nhấn Export khi server down                 | Báo lỗi "Server not responding"           |
| 8   | DL-08        | Download file khi không có đề           | Không có đề → Export                        | Báo lỗi "Không có dữ liệu"                |
| 9   | DL-09        | Download khi user chưa login            | Logout → Export                             | Báo lỗi "Vui lòng đăng nhập"              |
| 10  | DL-10        | Download đề trùng                       | Export 2 lần                                | 2 file khác nhau                          |
| 11  | DL-11        | Download file zip giải nén được         | Export nhiều đề                             | File zip mở bình thường                   |
| 12  | DL-12        | Download file hỏng                      | Server lỗi khi generate file                | Báo lỗi, không tải file hỏng              |
| 13  | DL-13        | Download nhiều user cùng lúc            | 5 user cùng Export                          | Hệ thống hoạt động ổn định                |
| 14  | DL-14        | Download qua mobile                     | Dùng điện thoại Export                       | File tải về thành công                    |
| 15  | DL-15        | Download file tên chứa ký tự đặc biệt   | Export đề tên “Đề kiểm tra 1”               | File tên giữ nguyên UTF-8                 |
| 16  | DL-16        | Download file nhiều trang               | Export đề 50 câu                            | File PDF có đủ 50 câu                     |
| 17  | DL-17        | Download kèm watermark                  | Config watermark = ON → Export              | File có watermark                         |
| 18  | DL-18        | Download không watermark                | Config watermark = OFF → Export             | File không có watermark                   |
| 19  | DL-19        | Download tốc độ mạng chậm               | Export 1 đề khi mạng yếu                    | File tải về lâu hơn nhưng thành công       |
| 20  | DL-20        | Download khi token hết hạn              | Token expired → Export                      | Báo lỗi 401                               |
