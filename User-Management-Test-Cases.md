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
	white-space:normal;}
.et5
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	text-align:left;
	white-space:normal;}
-->
</style>
</head>
<body>
<!--StartFragment-->

STT | Test Case ID | Description | Step | Expected Result |  
-- | -- | -- | -- | -- | --
1 | UM-1 | Truy cập API user khi chưa login | Gọi API user | Trả lỗi 401 Unauthorized |  
2 | UM-2 | Đăng ký thiếu thông tin (VD: bỏ trống email) | Bỏ trống email → Submit | Hiện thông báo lỗi |  
3 | UM-3 | Đăng ký sai định dạng email | Nhập email “abc@xyz” | Báo lỗi email không hợp lệ |  
4 | UM-4 | Đăng ký mật khẩu < 6 ký tự | Nhập “12345” | Báo lỗi mật khẩu quá ngắn |  
5 | UM-5 | Đăng nhập đúng thông tin | Nhập email + mật khẩu chính xác | Vào hệ thống thành công |  
6 | UM-6 | Đăng nhập sai mật khẩu | Nhập mật khẩu sai | Báo lỗi đăng nhập thất bại |  
7 | UM-7 | Đăng nhập khi tài khoản chưa kích hoạt | Đăng nhập sau khi đăng ký nhưng chưa active | Báo lỗi “Tài khoản chưa kích hoạt” |  
8 | UM-8 | Đăng nhập nhiều lần sai → khóa tài khoản | Nhập sai 5 lần liên tiếp | Tài khoản bị khóa |  
9 | UM-09 | Đăng ký trùng email | Nhập email đã có → Submit | Báo lỗi “Email đã tồn tại” |  
10 | UM-10 | Đăng ký thiếu mật khẩu | Bỏ trống mật khẩu → Submit | Báo lỗi |  
11 | UM-11 | Đăng ký thành công + gửi email xác nhận | Đăng ký hợp lệ → Check email | Nhận mail xác nhận |  
12 | UM-12 | Đăng nhập thành công | Nhập đúng user/pass → Login | Thành công |  
13 | UM-13 | Đăng nhập tài khoản bị khóa | Dùng account bị khóa → Login | Báo lỗi |  
14 | UM-14 | Đăng xuất thành công | Nhấn Logout | Về màn hình login |  
15 | UM-15 | Cập nhật thông tin profile | Vào Profile → Update | Lưu thành công |  
16 | UM-16 | Upload avatar hợp lệ | Chọn ảnh .jpg → Upload | Lưu thành công |  
17 | UM-17 | Upload avatar sai định dạng | Chọn file .exe → Upload | Báo lỗi |  
18 | UM-18 | Xóa tài khoản user | Chọn Delete user | User bị xóa |  
19 | UM-19 | Reset mật khẩu user | Admin chọn Reset PW | User nhận mail reset |  
20 | UM-20 | Tìm kiếm user | Nhập tên/email vào search | Hiển thị đúng user |  
21 | UM-21 | Danh sách user phân trang | Truy cập trang 2 → Xem danh sách | Hiển thị đúng |  
22 | UM-22 | Phân quyền user role | Gán user = Admin → Save | User có quyền admin |  
23 | UM-23 | Phân quyền sai role | Gán role không hợp lệ → Save | Báo lỗi |  
24 | UM-24 | User bị logout khi session hết hạn | Để idle 30 phút | Hệ thống tự logout |  


<!--EndFragment-->
</body>

</html>
