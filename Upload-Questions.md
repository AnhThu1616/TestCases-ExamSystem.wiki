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
1 | UQ-1 | Upload file Word hợp lệ | Chọn file .docx | Upload thành công
2 | UQ-2 | Upload file PDF hợp lệ | Chọn file .pdf | Báo lỗi
3 | UQ-3 | Upload file không hợp lệ (jpg) | Chọn file .jpg | Báo lỗi định dạng
4 | UQ-4 | Upload file quá dung lượng | File > 10MB | Báo lỗi dung lượng
5 | UQ-5 | Upload file rỗng | File không có nội dung | Báo lỗi rỗng
6 | UQ-6 | Upload file có lỗi font | File word lỗi font | Cảnh báo font
7 | UQ-7 | Upload nhiều file 1 lần | Chọn nhiều file | Upload thành công tất cả
8 | UQ-8 | Kiểm tra parse câu hỏi | Upload file chuẩn | Câu hỏi hiển thị đúng
9 | UQ-9 | Upload sai định dạng | Chọn file sai định dạng | Báo lỗi
10 | UQ-10 | Upload bị gián đoạn | Tắt mạng khi upload | Báo lỗi
11 | UQ-11 | Upload nội dung có dấu * | File có đáp án | Parse chính xác
12 | UQ-12 | Upload nội dung có công thức toán | File chứa latex | Hiển thị đúng
13 | UQ-13 | Upload file tiếng Việt | Có dấu | Hiển thị đúng
14 | UQ-14 | Upload file tiếng Anh | Nội dung | Báo lỗi
15 | UQ-15 | Upload file tiếng Trung | Nội dung | Báo lỗi
16 | UQ-16 | Upload cùng tên file | Upload 2 file giống tên | Bình thường
17 | UQ-17 | Upload qua drag & drop | Kéo file vào form | Thành công
18 | UQ-18 | Upload qua API | Gửi POST /upload | Thành công
  |   |   |   |  
  |   |   |   |  


<!--EndFragment-->
</body>

</html>
