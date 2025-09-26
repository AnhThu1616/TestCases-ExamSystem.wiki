| STT | Test Case ID | Description                          | Step                                      | Expected Result                             |
|-----|--------------|--------------------------------------|-------------------------------------------|---------------------------------------------|
| 1   | UQ-01        | Upload file .docx hợp lệ             | Chọn file câu hỏi.docx → Submit           | Hệ thống import thành công                  |
| 2   | UQ-02        | Upload file .txt hợp lệ              | Chọn file.txt → Submit                    | Import thành công                           |
| 3   | UQ-03        | Upload file sai định dạng            | Chọn file.exe → Submit                    | Báo lỗi định dạng không hỗ trợ              |
| 4   | UQ-04        | Upload file dung lượng > 50MB        | Upload file lớn                           | Báo lỗi dung lượng vượt quá giới hạn        |
| 5   | UQ-05        | Upload file rỗng                     | Chọn file 0KB → Submit                    | Báo lỗi file trống                          |
| 6   | UQ-06        | Upload file chứa 1 câu hỏi           | Upload file có 1 câu hỏi                  | Import thành công                           |
| 7   | UQ-07        | Upload file chứa 100 câu hỏi         | Upload file 100 câu                       | Import thành công                           |
| 8   | UQ-08        | Upload file chứa câu hỏi trùng       | Upload file có 2 câu giống nhau           | Báo lỗi câu hỏi trùng                       |
| 9   | UQ-09        | Upload file thiếu đáp án đúng        | Upload file không đánh dấu đáp án          | Báo lỗi thiếu đáp án đúng                   |
| 10  | UQ-10        | Upload file nhiều đáp án đúng        | Upload file có 2 đáp án đều đúng           | Báo lỗi chỉ cho phép 1 đáp án đúng          |
| 11  | UQ-11        | Upload file ký tự đặc biệt           | Upload file chứa “@#$%^”                  | Import thành công, hiển thị chính xác       |
| 12  | UQ-12        | Upload file UTF-8 tiếng Việt         | Upload file có chữ “Đặng Văn A”            | Import thành công, giữ nguyên tiếng Việt    |
| 13  | UQ-13        | Upload file sai cấu trúc             | Upload file không đúng template            | Báo lỗi sai định dạng file                  |
| 14  | UQ-14        | Upload file bị lỗi đọc               | Upload file đang mở bị khóa                | Báo lỗi "File cannot be read"               |
| 15  | UQ-15        | Upload file virus                    | Upload file chứa mã độc                    | Hệ thống chặn, báo "File contains malware"  |
| 16  | UQ-16        | Upload file lớn trong thời gian dài  | Upload file >30MB, mất 2 phút              | Upload thành công hoặc timeout nếu lỗi      |
| 17  | UQ-17        | Upload nhiều file 1 lần              | Chọn 5 file → Submit                      | Import tất cả file thành công               |
| 18  | UQ-18        | Upload song song nhiều user          | 5 user cùng upload                        | Hệ thống xử lý ổn định                      |
| 19  | UQ-19        | Upload file có hình ảnh              | Upload file có câu hỏi kèm hình            | Import thành công, hiển thị đúng            |
| 20  | UQ-20        | Upload file khi server mất kết nối   | Upload file khi server down                | Báo lỗi "Server not responding"             |
