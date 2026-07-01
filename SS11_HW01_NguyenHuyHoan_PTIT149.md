Bài Làm: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn
Đáp án lựa chọn: Phương án B

1. Lý do lựa chọn Phương án B (Phân tích theo cấu trúc 5 thành phần của Prompt)
   Phương án B là phương án tối ưu nhất vì cấu trúc prompt đã cung cấp đầy đủ và chi tiết các thành phần cần thiết để AI sinh mã nguồn chính xác theo chuẩn dự án:

Vai trò (Role): "Đóng vai Senior Java Developer" -> Giúp định hình phong cách viết code chuyên nghiệp, tối ưu, sạch sẽ và tuân thủ các best practices của một lập trình viên có kinh nghiệm.

Nhiệm vụ (Task): "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng" -> Mục tiêu rõ ràng, định danh chính xác tên class cần tạo theo đúng yêu cầu nghiệp vụ.

Ngữ cảnh (Context): "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán" -> Giúp AI hiểu được vị trí của đoạn code này trong luồng xử lý hệ thống, từ đó tối ưu hóa hiệu năng và độ an toàn bảo mật phù hợp cho mảng thương mại điện tử.

Ràng buộc (Constraints): "Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái" -> Đây là phần quan trọng nhất. Ràng buộc rõ ràng về phiên bản ngôn ngữ (Java 17), thuật toán cụ thể (Luhn) và cách xử lý các điều kiện biên/lỗi dữ liệu đầu vào. Điều này giúp code sinh ra tích hợp được ngay vào dự án mà không phải sửa đổi cấu trúc.

Định dạng đầu ra (Output Format): "Chỉ trả về mã nguồn Java trong một code block, không giải thích" -> Tiết kiệm thời gian, loại bỏ các phần văn bản giải thích rườm rà từ AI, giúp lập trình viên dễ dàng copy-paste trực tiếp vào IDE.

2. Phân tích giải thích các phương án bị loại trừ
   ❌ Phương án A:
   Lỗ hổng/Rủi ro: Prompt quá ngắn gọn và mơ hồ. Việc thiếu các ràng buộc công nghệ (như phiên bản Java) có thể khiến AI viết code theo các phiên bản cũ hoặc sử dụng thư viện không tương thích với dự án.

Rủi ro ảo tưởng (Hallucination): Cụm từ "Code ngắn gọn thôi nhé" dễ khiến AI cắt xén các bước kiểm tra điều kiện biên cần thiết (thẻ rỗng, thẻ chứa ký tự đặc biệt...), dẫn đến mã nguồn dễ phát sinh lỗi logic nghiêm trọng khi chạy thực tế.

❌ Phương án C:
Lỗ hổng/Rủi ro: Sai lệch hoàn toàn ngữ cảnh nghiệp vụ hiện tại. Yêu cầu của dự án chỉ cần một class PaymentValidator để kiểm tra tính hợp lệ của số thẻ trước khi gọi API, nhưng prompt lại yêu cầu sinh thêm cả database SQL, hướng dẫn cài đặt và kết nối JDBC.

Rủi ro ảo tưởng (Hallucination): Việc "nhồi nhét" quá nhiều yêu cầu không liên quan vào một prompt duy nhất làm AI bị loãng thông tin, dễ sinh ra các đoạn cấu trúc database hoặc mã nguồn kết nối JDBC giả định (ảo tưởng) không khớp với kiến trúc thực tế của hệ thống TechShop. Việc này vừa làm mất thời gian sàng lọc thông tin, vừa vi phạm nguyên tắc tập trung của kỹ thuật Prompt.
