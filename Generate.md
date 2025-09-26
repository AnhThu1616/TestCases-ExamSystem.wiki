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
-->
</style>
</head>
<body>
<!--StartFragment-->

STT | Test Case ID | Description | Step | Expected Result
-- | -- | -- | -- | --
1 | GE-1 | Sinh 1 mã đề | Click Generate | Xuất đề 1
2 | GE-2 | Sinh nhiều mã đề (3) | Set 3 | Xuất 3 đề khác nhau
3 | GE-3 | Sinh đáp án kèm đề | Tick “Sinh đáp án” | Xuất thêm file đáp án
4 | GE-4 | Xáo trộn câu hỏi | Tick shuffle → Generate | Câu hỏi trộn thứ tự
5 | GE-5 | Xáo trộn đáp án | Tick shuffle answer | Đáp án thay đổi
6 | GE-6 | Sinh đề từ file pdf | Upload pdf | Sinh thành công
7 | GE-7 | Sinh đề khi file lỗi | Upload file sai format | Báo lỗi
8 | GE-8 | Kiểm tra sinh nhanh | Generate 10 đề | Hoàn tất < 10s
9 | GE-9 | Sinh đề thành công với số câu hợp lệ (10) | Nhập số câu = 10 → Nhấn Generate | Đề được sinh đủ 10 câu
10 | GE-10 | Sinh đề với số câu = 0 | Nhập số câu = 0 → Generate | Hiện thông báo lỗi
11 | GE-11 | Sinh đề vượt quá số câu tối đa (100) | Nhập số câu = 200 → Generate | Hiện cảnh báo và từ chối
12 | GE-12 | Sinh đề với số câu lẻ (ví dụ 13) | Nhập 13 → Generate | Đề được sinh ra đủ 13 câu
13 | GE-13 | Mỗi đề phải khác nhau | Sinh 2 đề liên tiếp | Nội dung câu hỏi khác nhau
14 | GE-14 | Sinh đề khi chưa upload dữ liệu | Chưa upload file → Generate | Hiện cảnh báo "chưa có dữ liệu"
15 | GE-15 | Sinh đề khi file câu hỏi rỗng | Upload file rỗng → Generate | Hiện thông báo lỗi
16 | GE-16 | Sinh đề có cả lý thuyết và tính toán | Upload data đủ → Generate | Đề sinh ra chứa mix 2 loại
17 | GE-17 | Sinh đề có đánh số tự động | Generate 3 đề | Các đề được đánh số "Đề 1, Đề 2, Đề 3"
18 | GE-18 | Sinh đề với cấu hình chỉ lý thuyết | Chọn type = "Theory" | Đề chỉ có câu lý thuyết
19 | GE-18 | Sinh đề với cấu hình chỉ bài toán | Chọn type = "Calculation" | Đề chỉ có bài toán
20 | GE-20 | Kiểm tra thời gian sinh đề nhanh | Generate 10 đề | Mất < 5 giây
21 | GE-21 | Sinh đề liên tục nhiều lần | Nhấn Generate 10 lần | Không bị crash
22 | GE-22 | Sinh đề trong tình trạng server bận | Server simulate overload | Vẫn trả về đề hoặc báo lỗi gọn gàng
23 | GE-23 | Sinh đề và preview trước khi tải | Generate → Preview | Hiện bản xem trước
24 | GE-24 | Sinh đề khi có 1 câu hỏi duy nhất | Upload file 1 câu → Generate | Đề sinh ra lặp lại/ báo lỗi
25 | GE-25 | Sinh đề với dữ liệu chứa ký tự đặc biệt | Upload file có ký tự lạ | Vẫn sinh đề chính xác
26 | GE-26 | Sinh đề khi user hủy giữa chừng | Nhấn Cancel khi đang generate | Dừng tiến trình, không lưu đề


<!--EndFragment-->
</body>

</html>
