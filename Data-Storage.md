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
1 | DA-1 | Lưu câu hỏi hợp lệ | Upload file câu hỏi | Câu hỏi được lưu
2 | DA-2 | Lưu câu hỏi trùng | Upload file có câu trùng | Báo lỗi “Câu hỏi đã tồn tại”
3 | DA-3 | Truy vấn danh sách đề | Vào trang “Danh sách đề” | Hiển thị danh sách
4 | DA-4 | Xóa đề thi | Chọn đề | Chưa có chức năng này
5 | DA-5 | Sửa thông tin câu hỏi | Mở chi tiết câu hỏi | Chưa có chức năng này
6 | DA-6 | Backup dữ liệu đề thi | Chạy backup | File backup tạo thành công
7 | DA-7 | Restore dữ liệu | Import backup | Dữ liệu khôi phục
8 | DA-8 | Lưu người dùng | Người dùng đăng ký mới | DB thêm user
9 | DA-9 | Lưu câu hỏi có ký tự đặc biệt | Nhập #@! → Save | Lỗi
10 | DA-10 | Lưu file bộ đề lớn | Upload file 10MB | Lỗi
11 | DA-11 | Upload file quá 100MB | Upload file >100MB | Báo lỗi
12 | DA-12 | Lưu trữ nhiều bộ đề cùng lúc | Upload 10 file | Chỉ up được 1 file 1 lần
13 | DA-13 | Lưu dữ liệu khi mất kết nối | Ngắt mạng → Save | Báo lỗi
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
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
