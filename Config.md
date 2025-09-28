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
	text-align:center;
	white-space:normal;}
.et7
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
1 | CO-1 | Chọn 10 câu hỏi | Set số câu = 10 | Sinh ra đề 10 câu
2 | CO-2 | Chọn số câu > số có sẵn | Chọn 100 câu khi chỉ có 50 | Vẫn tải được (lỗi)
3 | CO-3 | Chọn độ khó dễ | Chọn mức độ khó dễ | Đề toàn câu dễ
4 | CO-4 | Chọn độ khó trung bình | Chọn mức độ khó | Đề toàn câu TB
5 | CO-5 | Chọn số mã đề = 5 | Set 5 | Sinh 5 mã khác nhau
6 | CO-6 | Chọn 0 mã đề | Set 0 | Không set được(mặc định <=1)
7 | CO-7 | Chọn cấu hình hợp lệ | Số câu 20, mã đề 3 | Sinh thành công
8 | CO-8 | Lưu cấu hình mặc định | Không có nút chỉnh cấu hình | Không set được
9 | CO-9 | Chọn số câu = 20 | Config = 20 → Save | Đề có 20 câu
10 | CO-10 | Nhập số câu âm | -5 → Save | Báo lỗi
11 | CO-11 | Chọn chỉ lý thuyết | Không có nút chọn | Sinh đề không được
12 | CO-12 | Chọn chỉ tính toán | Không có nút chọn | Sinh đề không được
13 | CO-13 | Chọn trộn ngẫu nhiên | Không có nút chọn | Sinh đề không được
14 | CO-14 | Đổi ngôn ngữ giao diện | VN → EN | Không có nút chọn
  
<!--EndFragment-->
</body>

</html>
