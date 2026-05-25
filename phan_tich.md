
## Xác Định Lại Cấp Độ Log Đúng Cho Các Trường Hợp

| Tình huống nghiệp vụ | Hiện tại | Cấp độ đúng | Lý do & Ý nghĩa nghiệp vụ | hành động tương ứng |
| :--- | :--- | :--- | :--- | :--- |
| **Áp dụng thành công mã giảm giá cho user** | `INFO` | **`INFO`** | Đây là luồng xử lý thành công, bình thường của hệ thống. Ghi lại để phục vụ việc kiểm tra lịch sử giao dịch và thống kê hiệu suất. | **Không cần sửa đổi.** Chỉ lưu vết bình thường. |
| **Mã giảm giá đã hết hạn / Người dùng nhập sai mã** | `INFO` | **`WARN`** | Đây là lỗi nghiệp vụ (Business/User Error) do người dùng thao tác sai hoặc hết hạn ưu đãi. Hệ thống vẫn hoạt động tốt, không có lỗi logic/hạ tầng. | **Cần giám sát tần suất.** Nếu số lượng `WARN` tăng đột biến, có thể hệ thống đang bị spam hoặc chiến dịch marketing có vấn đề. |
| **Lỗi mất kết nối CSDL (Database) khi check mã** | `INFO` | **`ERROR`** | Đây là lỗi hệ thống nghiêm trọng (System/Infrastructure Error). Lỗi này ảnh hưởng trực tiếp tới tính khả dụng của dịch vụ, khiến khách hàng không thể mua sắm. | **Cần sửa chữa khẩn cấp!** Kích hoạt hệ thống cảnh báo tự động gửi thông báo cho đội trực sự cố (On-call) để khắc phục ngay lập tức. |
