<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:11.0pt;
	font-family:Calibri;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#000000;
	font-size:11.0pt;
	font-family:Calibri;
	font-weight:700;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:middle;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et2
	{font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	text-align:center;
	white-space:normal;}
.et3
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	text-align:center;
	white-space:normal;}
.et4
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	text-align:left;
	white-space:normal;}
.et5
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	white-space:normal;}
.et6
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;}
-->
</style>
</head>
<body>
<!--StartFragment-->

STT | Test Case ID | Description | Step | Expected Result
-- | -- | -- | -- | --
1 | GE-1 | Sinh 1 mã đề | Click Generate | Xuất đề 1
2 | GE-2 | Sinh nhiều mã đề (3) | Set 3 | Xuất 3 đề khác nhau
3 | GE-3 | Sinh đáp án kèm đề | Tick "Tạo đề" | Xuất thêm file đáp án
4 | GE-4 | Xáo trộn câu hỏi | Web tự chạy | Câu hỏi trộn thứ tự
5 | GE-5 | Xáo trộn đáp án | Web tự chạy | Đáp án thay đổi
6 | GE-6 | Sinh đề từ file pdf | Upload pdf | Báo lỗi
7 | GE-7 | Sinh đề khi file lỗi | Upload file sai format | Báo lỗi
8 | GE-8 | Kiểm tra sinh nhanh | Generate 10 đề | Lỗi vì số lượng đề nhiều
9 | GE-9 | Sinh đề thành công với số câu hợp lệ (10) | Nhập số câu = 10 | Đề được sinh đủ 10 câu
10 | GE-10 | Sinh đề với số câu = 0 | Nhập số câu = 0 | Hiện thông báo lỗi
11 | GE-11 | Sinh đề vượt quá số câu tối đa (100) | Nhập số câu = 200 | Hiện cảnh báo và từ chối
12 | GE-12 | Sinh đề với số câu lẻ (ví dụ 13) | Nhập 13 | Đề được sinh ra đủ 13 câu
13 | GE-13 | Mỗi đề phải khác nhau | Sinh 2 đề liên tiếp | Nội dung câu hỏi khác nhau
14 | GE-14 | Sinh đề khi chưa upload dữ liệu | Chưa upload file | Hiện cảnh báo "chưa có dữ liệu"
15 | GE-15 | Sinh đề khi file câu hỏi rỗng | Upload file rỗng | Hiện thông báo lỗi
16 | GE-16 | Sinh đề có cả lý thuyết và tính toán | Upload data đủ | Đề sinh ra chứa mix 2 loại
17 | GE-17 | Sinh đề có đánh số tự động | Generate 3 đề | Các đề được đánh số "Đề 1, Đề 2, Đề 3"
18 | GE-18 | Sinh đề với cấu hình chỉ lý thuyết | Không có nút chọn | lỗi
19 | GE-18 | Sinh đề với cấu hình chỉ tính toán | Không có nút chọn | Lỗi
20 | GE-20 | Sinh đề khi có 1 câu hỏi duy nhất | Upload file 1 câu → Generate | Đề sinh ra lặp lại/ báo lỗi
21 | GE-21 | Sinh đề với dữ liệu chứa ký tự đặc biệt | Upload file có ký tự lạ | Lỗi
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  


<!--EndFragment-->
</body>

</html>
