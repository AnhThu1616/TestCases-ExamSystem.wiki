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
4 | DA-4 | Xóa đề thi | Chọn đề → Xóa | Đề bị xóa
5 | DA-5 | Sửa thông tin câu hỏi | Mở chi tiết câu hỏi → Update | Thay đổi được lưu
6 | DA-6 | Backup dữ liệu đề thi | Chạy backup | File backup tạo thành công
7 | DA-7 | Restore dữ liệu | Import backup | Dữ liệu khôi phục
8 | DA-8 | Lưu người dùng | Người dùng đăng ký mới | DB thêm user
9 | DA-9 | Lưu câu hỏi có ký tự đặc biệt | Nhập #@! → Save | Vẫn lưu đúng
10 | DA-10 | Lưu file bộ đề lớn | Upload file 10MB | Thành công
11 | DA-11 | Upload file quá 100MB | Upload file >100MB | Báo lỗi
12 | DA-12 | Lưu trữ nhiều bộ đề cùng lúc | Upload 10 file | Lưu đầy đủ
13 | DA-13 | Lưu dữ liệu khi mất kết nối | Ngắt mạng → Save | Báo lỗi
14 | DA-14 | Lưu dữ liệu UTF-8 | Câu hỏi tiếng Việt → Save | Lưu đúng tiếng Việt
15 | DA-15 | Lưu dữ liệu Unicode | Câu hỏi tiếng Trung → Save | Lưu đúng
16 | DA-16 | Truy xuất bộ đề theo ID | Gọi GET /exam/1 | Hiển thị đúng đề
17 | DA-17 | Xóa bộ đề không tồn tại | DELETE /exam/999 | Báo lỗi
18 | DA-18 | DB bị đầy | Upload thêm file | Báo lỗi
19 | DA-19 | DB index | Truy vấn theo email | Trả kết quả nhanh
20 | DA-20 | Versioning bộ đề | Lưu sửa đề → Version +1 | Thành công
21 | DA-21 | Rollback version | Chọn revert | Đề quay lại bản cũ
22 | DA-22 | Ghi log thay đổi | Sửa đề → Save | Log ghi lại
23 | DA-23 | Truy xuất nhiều người cùng lúc | 100 user cùng query | Hệ thống đáp ứng ổn định


<!--EndFragment-->
</body>

</html>
