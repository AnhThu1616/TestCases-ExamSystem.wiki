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

STT | Test Case ID | Description | Step | Expected Result |  
-- | -- | -- | -- | -- | --
1 | UM-1 | Đăng ký thiếu thông tin (VD: bỏ trống email) | Bỏ trống email → Submit | Hiện thông báo lỗi |  
2 | UM-2 | Nhập email sai định dạng | Nhập email “abc@xyz” | Báo lỗi email không hợp lệ |  
3 | UM-3 | Đăng ký mật khẩu sai định dạng | Nhập “12345” | Báo lỗi mật khẩu sai định dạng |  
4 | UM-4 | Đăng nhập đúng thông tin | Nhập email + mật khẩu chính xác | Vào hệ thống thành công |  
5 | UM-5 | Đăng nhập sai mật khẩu | Nhập mật khẩu sai | Báo lỗi đăng nhập thất bại |  
6 | UM-6 | Đăng nhập khi tài khoản chưa kích hoạt | Đăng nhập sau khi đăng ký nhưng chưa active | Báo lỗi “Tài khoản chưa kích hoạt” |  
7 | UM-7 | Đăng ký trùng tên | Nhập tên đã có | Tên đã có trong tài khoản |  
8 | UM-8 | Đăng ký trùng email | Nhập email đã có → Submit | Đăng kí thành công |  
9 | UM-09 | Đăng ký thiếu mật khẩu | Bỏ trống mật khẩu → Submit | Báo lỗi |  
10 | UM-10 | Đăng nhập thành công | Nhập đúng user/pass → Login | Thành công |  
11 | UM-11 | Đăng xuất thành công | Nhấn Logout | Về màn hình login |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  


<!--EndFragment-->
</body>

</html>
