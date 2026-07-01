1. Phân tích lỗ hổng của prompt thô sơ cũ
   Prompt cũ: "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]" có các lỗ hổng nghiêm trọng sau:

Thiếu vai trò (Role): Không định hình được phong cách làm việc của một chuyên gia/senior để cấu trúc code chuẩn chỉnh.

Thiếu ngữ cảnh nghiệp vụ (Context): AI không biết các ký tự a, b, c là gì nên sẽ giải thích chung chung theo toán học/logic lập trình thuần túy thay vì gắn liền với nghiệp vụ của dự án (hệ thống chiết khấu, phân hạng thành viên, voucher).

Thiếu ràng buộc (Constraints): Không chỉ định chuẩn tài liệu (Javadoc) và cách viết comment inline, dẫn đến kết quả trả về có thể rườm rà hoặc không đúng chuẩn của ngôn ngữ Java.

Thiếu định dạng đầu ra (Output format): AI sẽ giải thích dông dài bằng văn bản thay vì tập trung trả ra khối mã nguồn sạch để copy-paste trực tiếp.

2. Prompt tối ưu mới (Áp dụng cấu trúc 5 thành phần)
   Markdown
   Đóng vai là một Senior Java Developer. Nhiệm vụ của bạn là đọc hiểu, giải thích nghiệp vụ và tối ưu hóa tài liệu cho hàm `cD` dưới đây.

Ngữ cảnh dự án: Đây là hàm tính toán số tiền chiết khấu trong hệ thống quản lý bán hàng. Do người cũ viết, các biến đang bị đặt tên vô nghĩa và thiếu tài liệu. Qua rà soát nghiệp vụ, chúng tôi đã xác định được ý nghĩa các biến như sau:

- Biến a: Tổng giá trị đơn hàng (đơn vị: VNĐ).
- Biến b: Hạng thành viên của khách hàng (b = 1 là Silver, b = 2 là Gold, các giá trị khác là Standard).
- Biến c: Mã giảm giá vận chuyển (c = 1 là voucher freeship toàn quốc, c = 2 là voucher freeship nội thành).

Ràng buộc thực hiện:

1. Hãy đổi tên các biến `a`, `b`, `c` và tên hàm `cD` thành tên tiếng Anh có nghĩa, tuân thủ đúng quy tắc CamelCase của Java.
2. Sinh Javadoc chuẩn chỉnh cho hàm (bao gồm mô tả hàm, ý nghĩa `@param`, giá trị `@return`).
3. Thêm các dòng comment inline giải thích ngắn gọn tại các khối điều kiện logic phức tạp.
4. Chỉ viết lại mã nguồn chạy bằng ngôn ngữ Java.

Định dạng đầu ra: Trả về kết quả hoàn chỉnh duy nhất trong một khối code Java (markdown block), không giải thích gì thêm ở bên ngoài khối code.

[Đoạn code cũ của bạn ở đây] 3. Kết quả mã nguồn Java do AI sinh ra (Demo mẫu)
Java
/\*\*

- Hệ thống quản lý bán hàng - Tính toán giá trị chiết khấu đơn hàng.
  \*/
  public class DiscountService {

      /**
       * Tính toán tổng số tiền được chiết khấu dựa trên giá trị đơn hàng,
       * hạng thành viên của khách hàng và loại voucher miễn phí vận chuyển.
       *
       * @param orderAmount      Tổng giá trị của đơn hàng (đơn vị: VNĐ).
       * @param membershipGroup  Hạng thành viên (1: Silver, 2: Gold, còn lại: Standard).
       * @param shippingVoucher  Loại voucher freeship (1: Toàn quốc, 2: Nội thành).
       * @return Tổng số tiền được giảm trừ/chiết khấu (đơn vị: VNĐ).
       */
      public double calculateDiscount(double orderAmount, int membershipGroup, int shippingVoucher) {
          double totalDiscount = 0;

          // Bước 1: Tính toán chiết khấu theo hạng thành viên của khách hàng
          if (membershipGroup == 2) {
              totalDiscount += orderAmount * 0.10; // Thành viên Gold được giảm 10%
          } else if (membershipGroup == 1) {
              totalDiscount += orderAmount * 0.05; // Thành viên Silver được giảm 5%
          }

          // Bước 2: Tính toán ưu đãi cộng thêm từ voucher miễn phí vận chuyển
          if (shippingVoucher == 1) {
              totalDiscount += 30000; // Voucher Freeship toàn quốc: Cộng thêm 30,000 VNĐ vào tiền giảm giá
          } else if (shippingVoucher == 2) {
              totalDiscount += 15000; // Voucher Freeship nội thành: Cộng thêm 15,000 VNĐ vào tiền giảm giá
          }

          // Bước 3: Đảm bảo số tiền chiết khấu không vượt quá giá trị đơn hàng gốc
          if (totalDiscount > orderAmount) {
              return orderAmount;
          }

          return totalDiscount;
      }

  }
