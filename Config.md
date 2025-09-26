| STT | Test Case ID | Description                         | Step                                       | Expected Result                       |
|-----|--------------|-------------------------------------|--------------------------------------------|---------------------------------------|
| 1   | CF-01        | Admin chỉnh số câu hỏi mỗi đề       | Mở config → nhập 20 câu/đề → Save          | Lưu thành công                        |
| 2   | CF-02        | User thường chỉnh config            | Login user thường → vào config             | Báo lỗi không có quyền                 |
| 3   | CF-03        | Nhập số câu hỏi âm                  | Config = -5 → Save                         | Báo lỗi giá trị không hợp lệ           |
| 4   | CF-04        | Nhập số câu hỏi > 200               | Config = 500 → Save                        | Báo lỗi vượt quá giới hạn              |
| 5   | CF-05        | Đổi thời gian làm bài hợp lệ        | Nhập 60 phút → Save                        | Lưu thành công                        |
| 6   | CF-06        | Nhập thời gian âm                   | Nhập -30 → Save                            | Báo lỗi                                |
| 7   | CF-07        | Nhập thời gian > 300                | Nhập 1000 phút → Save                      | Báo lỗi vượt giới hạn                  |
| 8   | CF-08        | Chỉnh shuffle câu hỏi ON            | Bật → Save                                 | Lưu thành công                        |
| 9   | CF-09        | Chỉnh shuffle OFF                   | Tắt → Save                                 | Lưu thành công                        |
| 10  | CF-10        | Nhập config rỗng                    | Không nhập gì → Save                       | Báo lỗi yêu cầu nhập                   |
| 11  | CF-11        | Nhập config sai kiểu dữ liệu        | Nhập chữ “abc”                             | Báo lỗi kiểu dữ liệu không hợp lệ      |
| 12  | CF-12        | Reset config về mặc định            | Nhấn Reset                                 | Config trở lại giá trị mặc định        |
| 13  | CF-13        | Kiểm tra config lưu DB              | Lưu config → mở DB                         | DB có dữ liệu config mới               |
| 14  | CF-14        | Tải config bằng file JSON hợp lệ    | Upload file config.json → Submit           | Import thành công                      |
| 15  | CF-15        | Upload file config sai định dạng    | Upload file config.txt                     | Báo lỗi                                |
| 16  | CF-16        | Admin xóa cấu hình                  | Nhấn Delete config                         | Config bị xóa                          |
| 17  | CF-17        | Đổi ngôn ngữ hệ thống               | Config language = “English”                | Hệ thống hiển thị tiếng Anh            |
| 18  | CF-18        | Nhập config max user concurrent     | Nhập 100 → Save                            | Lưu thành công                        |
| 19  | CF-19        | Nhập config max user sai            | Nhập -10                                   | Báo lỗi                                |
| 20  | CF-20        | Server mất kết nối khi lưu config   | Save config lúc server down                | Báo lỗi "Server not responding"        |
