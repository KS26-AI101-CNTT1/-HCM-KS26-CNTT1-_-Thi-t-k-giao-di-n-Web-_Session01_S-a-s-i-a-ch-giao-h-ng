# -HCM-KS26-CNTT1-_-Thi-t-k-giao-di-n-Web-_Session01_S-a-s-i-a-ch-giao-h-ng

1. 3 hạn chế của sơ đồ cũ

1. Vi phạm Heuristic #5: Không kiểm tra trạng thái đơn trước (tài xế lấy hàng rồi vẫn cho đổi).
2. Vi phạm Heuristic #3: Thiếu nút Hủy/Quay lại ở bước nhập địa chỉ mới.
3. Vi phạm Heuristic #9: Báo lỗi chung chung và chặn luôn luồng, không cho nhập lại.

2. Luồng User Flow chuẩn (4 ký hiệu)

• (Oval) Bắt đầu (Xem đơn hàng)
• [Chữ nhật] Bấm Đổi địa chỉ
• <Hình thoi> Tài xế đã lấy hàng chưa?
	• Nhánh Rồi: [Chữ nhật] Khóa nút đổi, gợi ý gọi Tài xế/Tổng đài \(\rightarrow \) (Oval) Kết thúc
	• Nhánh Chưa: Đi tiếp bước dưới
• [Chữ nhật] Nhập địa chỉ mới (Có nút Xác nhận & Hủy)
	• Nhánh Hủy: [Chữ nhật] Giữ nguyên địa chỉ cũ \(\rightarrow \) (Oval) Kết thúc
	• Nhánh Xác nhận: Đi tiếp bước dưới
• <Hình thoi> Khoảng cách \(\le 5\) km?
	• Nhánh Không: [Chữ nhật] Hiện thông báo lỗi \(\rightarrow \) Nối mũi tên quay lại bước Nhập địa chỉ mới
	• Nhánh Có: [Chữ nhật] Cập nhật địa chỉ thành công \(\rightarrow \) (Oval) Kết thúc

3. Câu thông báo lỗi (\(\le 80\) ký tự)

Địa chỉ cách quán 7,2 km (vượt mức giao 5 km). Vui lòng chọn địa chỉ gần hơn!
(Số ký tự: 79/80 ký tự)
