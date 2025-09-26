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
1 | CO-1 | Chọn 10 câu hỏi | Set số câu = 10 | Sinh ra đề 10 câu
2 | CO-2 | Chọn số câu > số có sẵn | Chọn 100 câu khi chỉ có 50 | Báo lỗi
3 | CO-3 | Chọn độ khó dễ | Set “Easy” | Đề toàn câu dễ
4 | CO-4 | Chọn độ khó trung bình | Set “Medium” | Đề toàn câu TB
5 | CO-5 | Chọn số mã đề = 5 | Set 5 | Sinh 5 mã khác nhau
6 | CO-6 | Chọn 0 mã đề | Set 0 | Báo lỗi
7 | CO-7 | Chọn cấu hình hợp lệ | Số câu 20, mã đề 3 | Sinh thành công
8 | CO-8 | Lưu cấu hình mặc định | Chọn save default | Cấu hình lưu thành công
9 | CO-9 | Chọn số câu = 20 | Config = 20 → Save | Đề có 20 câu
10 | CO-10 | Nhập số câu âm | -5 → Save | Báo lỗi
11 | CO-11 | Chọn chỉ lý thuyết | Save | Sinh đề toàn lý thuyết
12 | CO-12 | Chọn chỉ tính toán | Save | Sinh đề toàn tính toán
13 | CO-13 | Chọn trộn ngẫu nhiên | Save | Sinh đề random
14 | CO-14 | Bỏ trống config | Save | Báo lỗi
15 | CO-15 | Lưu config thành công | Save | Config lưu DB
16 | CO-16 | Load lại config | Refresh | Hiển thị config cũ
17 | CO-17 | Config không quyền | User thường → Save | Báo lỗi
18 | CO-18 | Config nhiều bộ đề | Save cho 3 bộ đề | Lưu thành công
19 | CO-19 | Đổi thời gian làm bài | Chọn 60p | Lưu thành công
20 | CO-20 | Đổi ngôn ngữ giao diện | VN → EN | Hiển thị tiếng Anh
21 | CO-21 | Bật chế độ shuffle đáp án | Save | Đáp án random
22 | CO-22 | Bật watermark | Save | File PDF có watermark
23 | CO-23 | Tắt watermark | Save | File PDF không có watermark
24 | CO-24 | Config auto save | Chỉnh → không bấm Save | Tự động lưu
25 | CO-25 | Reset config | Nhấn Reset | Về mặc định
26 | CO-26 | Export config | Nhấn Export | File config .json tạo thành công


<!--EndFragment-->
</body>

</html>
