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
	white-space:normal;}
-->
</style>
</head>
<body>
<!--StartFragment-->

STT | Test Case ID | Description | Step | Expected Result
-- | -- | -- | -- | --
1 | DL-1 | Download file đáp án | Không có nút chọn | Không tải về được
2 | DL-2 | Download file đề | Không có nút chọn | Không tải về được
3 | DL-3 | Download cả đề + đáp án | Click Download | File zip tải về
4 | DL-4 | Download nhiều mã đề | Sinh 3 đề → download | ZIP chứa 3 đề
5 | DL-5 | Lỗi khi tải file chưa sinh | Click download trước khi generate | Cần tải file lên
6 | DL-6 | File word download | Chỉ tải được file zip | save file zip
7 | DL-7 | Tải với tên file mặc định | Nhấn Download | File lưu dạng "De1.pdf"
8 | DL-8 | Tải file dung lượng lớn | Đề 100 câu, 10 mã | Tải thành công
9 | DL-9 | Tải nhiều đề cùng lúc (zip) | Chọn Đề 1-5 → Download | File zip chứa đủ 5 đề
10 | DL-10 | Đổi tên file khi tải | Không có chỗ đổi tên | File tải về với định dạng cho sẵn
11 | DL-11 | Tải khi mạng chậm | Click Download | File tải về chậm nhưng đủ dữ liệu
12 | DL-12 | Tải khi mất mạng giữa chừng | Tắt mạng → Download | Báo lỗi, không có file
<!--EndFragment-->
</body>

</html>
