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
1 | AS-1 | User thường không được truy cập trang Admin | Đăng nhập user → vào /admin | Báo lỗi “Không có quyền”
2 | AS-2 | Admin có thể phân quyền cho user | Admin gán role → Submit | User có role mới
3 | AS-3 | Người dùng hết session | Đăng nhập → chờ 30 phút không hoạt động | Hệ thống tự logout
4 | AS-4 | Truy cập bằng URL trực tiếp không có quyền | Nhập URL /admin trực tiếp | Báo lỗi 403
5 | AS-5 | Cơ chế reset mật khẩu | Nhấn “Quên mật khẩu” → nhập email | Gửi email reset
6 | AS-6 | Đổi mật khẩu thành công | Nhập mật khẩu mới đúng yêu cầu | Cập nhật mật khẩu
7 | AS-7 | Đổi mật khẩu yếu (vd: 123456) | Nhập mật khẩu yếu | Báo lỗi mật khẩu yếu
8 | AS-8 | Lưu log đăng nhập | Đăng nhập user | Log được lưu trong hệ thống
9 | AS-9 | Login với HTTPS | Mở https://... | Kết nối an toàn
10 | AS-10 | Login bằng http | Mở http://... | Chuyển hướng sang https
11 | AS-11 | SQL Injection vào login | Nhập ' OR 1=1 -- | Hệ thống chặn
12 | AS-12 | XSS vào ô tìm kiếm | Nhập <script>alert(1)</script> | Hệ thống chặn
13 | AS-13 | Brute force login | Thử 20 lần login sai | Khóa tài khoản tạm
14 | AS-14 | Session timeout | Để idle 30 phút | Tự logout
15 | AS-15 | JWT token hợp lệ | Gửi request với token valid | API trả về thành công
16 | AS-16 | JWT token sai | Gửi request token fake | Trả 401
17 | AS-17 | Không gửi token | Gửi request API không token | Trả 401
18 | AS-18 | Token hết hạn | Gửi request với expired token | Trả 401
19 | AS-19 | CSRF Attack | Gửi request giả mạo | Hệ thống chặn
20 | AS-20 | Kiểm tra password lưu DB | Xem DB | Mật khẩu được hash
21 | AS-21 | Đăng nhập 2FA | Nhập mã OTP hợp lệ | Đăng nhập thành công
22 | AS-22 | Đăng nhập 2FA sai OTP | Nhập sai OTP | Báo lỗi
23 | AS-24 | Đổi mật khẩu sai pass cũ | Nhập pass cũ sai | Báo lỗi
24 | AS-24 | Đăng nhập nhiều tab | Login tab A + tab B | Hoạt động bình thường
25 | AS-25 | Logout xong vẫn dùng API | Logout → Gọi API | Báo lỗi 401
26 | AS-26 | Truy cập admin page với user thường | Login user → /admin | Báo lỗi 403
27 | AS-27 | Thử tải file config hệ thống | Gõ URL trực tiếp | Báo lỗi 403


<!--EndFragment-->
</body>

</html>
