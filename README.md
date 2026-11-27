# -HCM-KS26-CNTT1-_-Thi-t-k-giao-di-n-Web-_Session01_S-a-s-i-a-ch-giao-h-ng

Bước 1: Phân tích 3 điểm hạn chế của sơ đồ cũ

• Thiếu kiểm tra trạng thái đơn hàng (Vi phạm Heuristic #5 - Phòng ngừa lỗi): Hệ thống cho phép người dùng bấm đổi địa chỉ bất kể tài xế đã lấy món và đang trên đường giao hay chưa, dễ gây xung đột vận hành.
• Thiếu lối thoát / nút quay lại (Vi phạm Heuristic #3 - Quyền kiểm soát và tự do): Tại màn hình nhập địa chỉ mới, người dùng không có nút Hủy hoặc Quay lại nếu đổi ý muốn giữ nguyên địa chỉ ban đầu.
• Nhánh báo lỗi bị cụt và thông tin mờ nhạt (Vi phạm Heuristic #9 - Nhận diện và khắc phục lỗi): Khi địa chỉ vượt quá 5 km, hệ thống chỉ báo "Địa chỉ không hợp lệ" mà không nêu rõ lý do khoảng cách, đồng thời chặn đứng luồng thao tác khiến người dùng không thể nhập lại.

Bước 2: Thiết kế lại User Flow hoàn chỉnh (Hướng dẫn vẽ trên FigJam)

Bạn hãy sử dụng đúng 4 ký hiệu chuẩn dưới đây để vẽ sơ đồ trên FigJam và gắn nhãn đầy đủ trên các mũi tên rẽ nhánh:
• Hình Oval (Bắt đầu / Kết thúc): Điểm khởi đầu và các điểm kết thúc luồng.
• Hình chữ nhật (Hành động / Màn hình): Các bước thao tác của người dùng hoặc phản hồi của hệ thống.
• Hình thoi (Điều kiện / Rẽ nhánh): Các điểm kiểm tra logic (Yes/No).
• Mũi tên (Luồng đi): Nối các bước và luôn có nhãn chỉ dẫn rõ ràng.

Cấu trúc luồng chi tiết:

1. [Oval] Bắt đầu: Khách hàng ở màn hình Chi tiết đơn hàng.
2. [Hình chữ nhật] Khách bấm nút Đổi địa chỉ.
3. [Hình thoi] Điều kiện 1: Tài xế đã lấy hàng chưa?
	• Nhánh "Rồi" (Có): → [Hình chữ nhật] Khóa thao tác đổi, hiển thị thông báo hướng dẫn khách liên hệ trực tiếp tài xế hoặc tổng đài hỗ trợ → [Oval] Kết thúc.
	• Nhánh "Chưa" (Không - Đơn đang chờ xác nhận / đang chuẩn bị): → [Hình chữ nhật] Hiển thị màn hình Nhập địa chỉ mới.
4. [Hình thoi] Điều kiện 2 (Tại màn hình nhập): Khách chọn Hủy / Quay lại?
	• Nhánh "Có" (Bấm Hủy): → [Hình chữ nhật] Hủy thao tác, giữ nguyên địa chỉ cũ → [Oval] Kết thúc.
	• Nhánh "Không" (Nhập địa chỉ & bấm Xác nhận): → Chuyển sang bước kiểm tra khoảng cách.
5. [Hình thoi] Điều kiện 3: Khoảng cách từ quán ≤ 5 km?
	• Nhánh "Không" (> 5 km): → [Hình chữ nhật] Hiển thị thông báo lỗi thân thiện (nêu rõ khoảng cách thực tế và giới hạn 5 km) → Mũi tên vòng ngược lại bước [Hình chữ nhật] Nhập địa chỉ mới để khách chọn lại.
	• Nhánh "Có" (≤ 5 km): → [Hình chữ nhật] Hệ thống cập nhật địa chỉ mới & phí giao hàng (nếu có) → [Hình chữ nhật] Hiển thị thông báo Cập nhật thành công → [Oval] Kết thúc.

Bước 3: Thông báo lỗi thân thiện (Áp dụng Heuristic #9)

• Câu thông báo gợi ý:"Vị trí cách quán 7,2 km (tối đa 5 km). Vui lòng chọn địa chỉ gần hơn."
• Độ dài: 69 ký tự (đã tính cả dấu câu và khoảng trắng, đạt chuẩn ≤ 80 ký tự).
• Giải thích tiêu chí Heuristic #9:
	• Nêu rõ vấn đề & số liệu thực tế: Báo chính xác khoảng cách là 7,2 km.
	• Giải thích nguyên nhân: Chỉ rõ giới hạn phục vụ của quán là tối đa 5 km.
	• Gợi ý lối ra (hành động khắc phục): Hướng dẫn người dùng chọn địa chỉ gần hơn thay vì chặn đứng màn hình.
