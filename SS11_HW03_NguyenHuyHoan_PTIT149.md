1. Giải thích lý do thất bại của prompt cũ
   Cách tiếp cận "giao phó hoàn toàn cho AI tìm lỗi" bằng prompt thô sơ như "Tìm lỗi và sửa code giúp tôi" thất bại vì những lý do sau:

Thiếu ngữ cảnh nghiệp vụ (Context): AI chỉ có khả năng quét và phát hiện các lỗi cú pháp (Syntax error) khiến code không biên dịch được. Về mặt lập trình, câu lệnh if (order.getTotalAmount() > 500000) là hoàn toàn đúng cú pháp. AI không thể tự biết được quy định nội bộ của TechShop là lấy dấu lớn hơn hoặc bằng (>=) nếu chúng ta không cung cấp luật nghiệp vụ (Business Rule).

Hiệu ứng ảo tưởng và tối ưu mù: Khi thấy mã nguồn không có lỗi cú pháp, AI sẽ tự động hiểu sai mục đích của người dùng là muốn rút gọn code. Do đó, nó sẽ tập trung vào việc tối ưu cấu trúc (như chuyển if-else thành toán tử 3 ngôi ? :) mà bỏ qua hoàn toàn lỗi sai toán tử logic ẩn bên trong, khiến lỗi nghiệp vụ vẫn bị giữ nguyên.

2. Thiết kế Prompt nâng cao (Áp dụng 5 thành phần)
   Markdown
   Đóng vai là một Senior Fullstack Developer và Chuyên gia Kiểm thử cấu trúc mã nguồn. Tôi cần bạn rà soát lỗi logic nghiệp vụ và tái cấu trúc (Refactor) một hàm kiểm tra điều kiện Freeship trong hệ thống TechShop.

Ngữ cảnh & Luật nghiệp vụ (Business Rule):

- Khách hàng đang khiếu nại vì các đơn hàng có tổng giá trị tròn 500.000 VNĐ vẫn bị hệ thống tính phí vận chuyển.
- Quy định chính xác của hệ thống: "Đơn hàng từ 500.000 VNĐ trở lên (>=) mới được freeship".

Mã nguồn hiện tại đang bị lỗi:
public boolean checkFreeship(Order order) {
if (order.getTotalAmount() > 500000) {
return true;
} else {
return false;
}
}

Ràng buộc thực hiện:

1. Hãy đối chiếu mã nguồn hiện tại với Luật nghiệp vụ để chỉ ra chính xác lỗi sai toán tử logic (chênh lệch biên).
2. Tái cấu trúc (Refactor) lại hàm này theo tiêu chuẩn Clean Code: Loại bỏ hoàn toàn khối `if-else` thừa và trả về trực tiếp kết quả của biểu thức điều kiện (Boolean expression).

Định dạng đầu ra:

- Trình bày một dòng giải thích ngắn gọn về lỗi sai toán tử logic đã tìm thấy.
- Dán đoạn code kết quả sau khi Refactor vào khối code block định dạng Java duy nhất, không giải thích dông dài ở ngoài.

3. Mã nguồn kết quả sau khi Refactor (Dán vào bài làm)
   Phân tích lỗi từ AI: Mã nguồn cũ sử dụng toán tử so sánh lớn hơn > thay vì lớn hơn hoặc bằng >=, dẫn đến việc bỏ sót trường hợp giá trị đơn hàng bằng đúng 500,000 VNĐ.

Java
/\*\*

- Kiểm tra điều kiện miễn phí vận chuyển (Freeship) cho đơn hàng.
- Áp dụng Luật nghiệp vụ: Đơn hàng từ 500.000 VNĐ trở lên (>=) được freeship.
-
- @param order Đối tượng đơn hàng cần kiểm tra
- @return true nếu đơn hàng đủ điều kiện freeship, ngược lại trả về false
  \*/
  public boolean checkFreeship(Order order) {
  return order != null && order.getTotalAmount() >= 500000;
  }
