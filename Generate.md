| STT | Test Case ID | Description                              | Step                                            | Expected Result                                |
|-----|--------------|------------------------------------------|-------------------------------------------------|------------------------------------------------|
| 1   | GN-01        | Sinh đề với 10 câu hợp lệ                | Chọn 10 → Generate                              | Sinh ra đề có 10 câu                           |
| 2   | GN-02        | Sinh đề với 20 câu hợp lệ                | Chọn 20 → Generate                              | Sinh ra đề có 20 câu                           |
| 3   | GN-03        | Sinh đề với số câu vượt giới hạn         | Chọn 500 → Generate                             | Báo lỗi vượt quá số câu tối đa                 |
| 4   | GN-04        | Sinh đề với 0 câu                        | Chọn 0 → Generate                               | Báo lỗi không hợp lệ                           |
| 5   | GN-05        | Sinh 2 đề khác nhau                      | Generate 2 lần                                  | Hai đề khác nhau thứ tự câu hỏi                |
| 6   | GN-06        | Sinh nhiều đề cùng lúc                   | Chọn 5 → Generate                               | Hệ thống tạo đủ 5 đề khác nhau                 |
| 7   | GN-07        | Sinh đề khi không có câu hỏi trong DB    | DB rỗng → Generate                              | Báo lỗi “Không có dữ liệu”                     |
| 8   | GN-08        | Sinh đề có shuffle câu hỏi               | Config shuffle = ON → Generate                  | Đề được trộn thứ tự câu                        |
| 9   | GN-09        | Sinh đề không shuffle                    | Config shuffle = OFF → Generate                 | Đề giữ nguyên thứ tự câu                       |
| 10  | GN-10        | Sinh đề có shuffle đáp án                | Config shuffleAnswer = ON → Generate            | Đáp án được trộn ngẫu nhiên                    |
| 11  | GN-11        | Sinh đề có số lượng lớn (100 đề)         | Chọn 100 → Generate                             | Hệ thống tạo 100 đề thành công                 |
| 12  | GN-12        | Sinh đề đồng thời nhiều user             | 10 user Generate cùng lúc                       | Hệ thống xử lý ổn định                         |
| 13  | GN-13        | Sinh đề với nhiều loại câu hỏi (LT+TH)   | DB có 2 loại câu → Generate                     | Đề có cả lý thuyết và thực hành                |
| 14  | GN-14        | Sinh đề khi server mất kết nối           | Generate lúc server down                        | Báo lỗi "Server not responding"                |
| 15  | GN-15        | Sinh đề khi DB lỗi                       | DB lỗi → Generate                               | Báo lỗi "Database error"                       |
| 16  | GN-16        | Sinh đề với thời gian config             | Config time = 60 phút → Generate                | Đề hiển thị 60 phút                            |
| 17  | GN-17        | Sinh đề với cấu hình mặc định            | Không chỉnh config → Generate                   | Sinh đề theo mặc định                          |
| 18  | GN-18        | Sinh đề xong kiểm tra log                | Generate → kiểm tra log                         | Log ghi lại hành động Generate                 |
| 19  | GN-19        | Sinh đề có ID duy nhất                   | Generate 2 đề                                   | Mỗi đề có ID khác nhau                         |
| 20  | GN-20        | Sinh đề khi kết nối mạng chập chờn        | Generate khi mạng yếu                           | Có thể timeout, hiển thị lỗi kết nối           |
