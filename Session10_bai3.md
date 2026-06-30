Prompt thiết kế

Vai trò:
Act as a Senior System Analyst và Software Architect.

Mục tiêu:
Phân tích đoạn mã CartService.java đã được index trong workspace Antigravity, phát hiện các lỗ hổng logic nghiệp vụ và xây dựng danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ vá lỗi.

Ngữ cảnh:
Đây là module Cart của hệ thống Guai-api. Chức năng addToCart(Long userId, Long productId, int quantity) dùng để thêm sản phẩm vào giỏ hàng. Hệ thống đã index toàn bộ source code nên hãy phân tích cả ngữ cảnh liên quan nếu cần.

Ràng buộc:
- Không giải thích theo góc nhìn lập trình, hãy phân tích theo góc nhìn nghiệp vụ.
- Xác định các lỗ hổng logic hiện tại.
- Đặc biệt kiểm tra:
  + quantity bằng 0 hoặc nhỏ hơn 0.
  + quantity vượt quá số lượng tồn kho (Inventory).
  + Tổng số lượng sau khi cộng vào giỏ hàng vượt quá tồn kho.
  + Sản phẩm không tồn tại hoặc đã ngừng kinh doanh.
- Với mỗi lỗ hổng, đề xuất Business Rule tương ứng để khắc phục.
- Nếu cần, bổ sung các quy tắc kiểm tra dữ liệu đầu vào và thông báo lỗi phù hợp.
- Không sinh mã nguồn Java.

Định dạng:
1. Logic Issues Found.
2. Business Rules (SRS Format) gồm các cột:
Rule ID | Rule Name | Description | Trigger | Expected System Behavior

Business Rules do AI trả về

BR-01: Kiểm tra sự tồn tại của sản phẩm
Mô tả: Hệ thống chỉ cho phép thêm vào giỏ hàng khi sản phẩm tồn tại trong cơ sở dữ liệu.
Kích hoạt: Người dùng thêm sản phẩm vào giỏ.
Hành vi mong đợi: Nếu sản phẩm không tồn tại, hệ thống từ chối yêu cầu và trả thông báo "Product not found".

BR-02: Kiểm tra số lượng hợp lệ
Mô tả: Số lượng (quantity) phải là số nguyên dương lớn hơn 0.
Kích hoạt: Người dùng gửi yêu cầu thêm sản phẩm.
Hành vi mong đợi: Nếu quantity ≤ 0, hệ thống từ chối yêu cầu và thông báo "Quantity must be greater than zero".

BR-03: Kiểm tra tồn kho
Mô tả: Số lượng yêu cầu thêm không được vượt quá số lượng tồn kho hiện có.
Kích hoạt: Trước khi lưu dữ liệu vào giỏ hàng.
Hành vi mong đợi: Nếu quantity lớn hơn Inventory, hệ thống từ chối yêu cầu và thông báo số lượng tồn kho không đủ.

BR-04: Kiểm tra tổng số lượng trong giỏ
Mô tả: Khi sản phẩm đã tồn tại trong giỏ, tổng số lượng hiện có cộng với số lượng thêm mới không được vượt quá tồn kho.
Kích hoạt: Cập nhật CartItem.
Hành vi mong đợi: Nếu tổng số lượng vượt quá Inventory, hệ thống không cập nhật giỏ hàng và trả thông báo phù hợp.

BR-05: Kiểm tra trạng thái sản phẩm
Mô tả: Chỉ cho phép thêm sản phẩm đang ở trạng thái còn bán (Active/Available).
Kích hoạt: Trước khi thêm sản phẩm vào giỏ.
Hành vi mong đợi: Nếu sản phẩm đã ngừng kinh doanh hoặc bị khóa, hệ thống từ chối yêu cầu.

BR-06: Lưu dữ liệu sau khi vượt qua tất cả kiểm tra
Mô tả: Hệ thống chỉ được lưu hoặc cập nhật CartItem khi toàn bộ điều kiện nghiệp vụ đều hợp lệ.
Kích hoạt: Sau khi hoàn tất các bước kiểm tra.
Hành vi mong đợi: Dữ liệu giỏ hàng được lưu thành công và phản hồi kết quả thành công cho người dùng.
