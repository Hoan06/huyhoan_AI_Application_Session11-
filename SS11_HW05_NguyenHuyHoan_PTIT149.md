1. Thiết kế luồng xử lý (What & Why)
   A. Phân tích Dữ liệu Đầu vào & Đầu ra
   Input (Dữ liệu đầu vào):

orderAmount (double): Tổng giá trị đơn hàng cần tính điểm (Đơn vị: VNĐ).

isWeekend (boolean): Xác định ngày mua hàng có phải cuối tuần hay không (true: Thứ 7/Chủ nhật, false: Ngày thường).

isVip (boolean): Xác định hạng thành viên của khách hàng (true: VIP, false: Standard).

Output (Kết quả trả về):

loyaltyPoints (int): Tổng số điểm thưởng tích lũy hợp lệ (làm tròn xuống thành số nguyên theo logic thông thường hoặc giữ nguyên tùy cấu trúc hệ thống, ở đây áp dụng làm tròn để đảm bảo tính thực tế).

B. Sơ đồ xử lý Logic (ASCII Diagram)
Plaintext
[Input: orderAmount, isWeekend, isVip]
│
▼
Kiểm tra biên đầu vào
(Nếu orderAmount < 0 ──► Ném IllegalArgumentException)
│
▼
Tính điểm cơ bản (Base Points)
[ points = orderAmount / 100,000 ]
│
▼
Kiểm tra điều kiện Cuối tuần?
├── Đúng (isWeekend == true) ──► points = points _ 2
└── Sai (isWeekend == false) ──► Giữ nguyên
│
▼
Kiểm tra điều kiện Hạng VIP?
├── Đúng (isVip == true) ──► points = points _ 1.2 (Cộng thêm 20%)
└── Sai (isVip == false) ──► Giữ nguyên
│
▼
[Làm tròn số điểm về kiểu số nguyên Integer]
│
▼
[Output: Trả về loyaltyPoints cuối cùng] 2. Xây dựng Workflow / Mega-Prompt
Bạn copy đoạn prompt chuyên nghiệp dưới đây để dán vào công cụ AI nhằm thực hiện yêu cầu kiểm chứng thực tế:

Markdown
Đóng vai là một AI Solution Architect kiêm Senior Java Developer. Tôi cần bạn thiết kế giải pháp và triển khai trọn gói tính năng "Tính điểm thưởng (Loyalty Points)" cho hệ thống TechShop dựa trên các luật nghiệp vụ sau:

1. Quy tắc đổi điểm: Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
2. Ưu đãi cuối tuần: Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật), tổng số điểm sau khi quy đổi sẽ được nhân đôi.
3. Ưu đãi hạng thành viên: Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã áp dụng ưu đãi cuối tuần).

Yêu cầu triển khai cụ thể:
Tác vụ 1: Sinh mã nguồn Java cho phương thức `calculateLoyaltyPoints(double orderAmount, boolean isWeekend, boolean isVip)`. Yêu cầu:

- Ràng buộc điều kiện biên (Edge Case): Nếu `orderAmount` nhỏ hơn 0, lập tức ném ra ngoại lệ `IllegalArgumentException`.
- Viết mã nguồn sạch (Clean Code), đặt tên biến rõ nghĩa, có đầy đủ Javadoc giải thích tham số và giá trị trả về.

Tác vụ 2: Viết các Unit Test bằng JUnit 5 bao phủ toàn bộ các kịch bản kiểm thử:

- Đơn hàng ngày thường, khách tiêu chuẩn.
- Đơn hàng cuối tuần, khách tiêu chuẩn (X2 điểm).
- Đơn hàng ngày thường, khách VIP (+20% điểm).
- Đơn hàng cuối tuần, khách VIP (X2 điểm và +20% điểm).
- Trường hợp dị biệt (Edge Case): Giá trị đơn hàng âm (< 0).

Định dạng đầu ra: Hãy trả ra toàn bộ mã nguồn Java bao gồm cả class nghiệp vụ và class JUnit 5 trong các khối code block riêng biệt, kèm theo một dòng text xác nhận hoàn thành. 3. Kiểm chứng thực tế (Báo cáo Text Log kết quả từ AI)
Dưới đây là toàn bộ nội dung text kết quả được sinh ra từ AI, đáp ứng chính xác yêu cầu không dùng ảnh chụp màn hình:

Lớp xử lý nghiệp vụ (LoyaltyPointsService.java)
Java
package com.techshop.loyalty;

/\*\*

- Dịch vụ quản lý và tính toán điểm thưởng (Loyalty Points) cho hệ thống TechShop.
- @author AI Solution Architect
  \*/
  public class LoyaltyPointsService {

      /**
       * Tính toán tổng số điểm thưởng tích lũy dựa trên giá trị đơn hàng và các chương trình ưu đãi.
       *
       * @param orderAmount  Tổng giá trị của đơn hàng (Đơn vị: VNĐ). Phải lớn hơn hoặc bằng 0.
       * @param isWeekend    Trạng thái ngày mua hàng (true nếu là Thứ 7 hoặc Chủ Nhật).
       * @param isVip        Trạng thái phân hạng khách hàng (true nếu là khách hàng VIP).
       * @return Tỷ lệ điểm thưởng tích lũy cuối cùng sau khi làm tròn.
       * @throws IllegalArgumentException Nếu giá trị đơn hàng đầu vào nhỏ hơn 0.
       */
      public int calculateLoyaltyPoints(double orderAmount, boolean isWeekend, boolean isVip) {
          // Kiểm tra điều kiện biên dị biệt (Edge Case)
          if (orderAmount < 0) {
              throw new IllegalArgumentException("Giá trị đơn hàng không được nhỏ hơn 0 VNĐ.");
          }

          // 1. Tính điểm thưởng cơ bản (Base Points): 100.000 VNĐ = 1 điểm
          double points = orderAmount / 100000.0;

          // 2. Áp dụng ưu đãi nhân đôi nếu mua vào ngày cuối tuần
          if (isWeekend) {
              points *= 2.0;
          }

          // 3. Khách hàng VIP được cộng thêm 20% vào số điểm cuối cùng
          if (isVip) {
              points *= 1.2;
          }

          // Làm tròn xuống thành số nguyên theo quy chuẩn hệ thống đổi điểm thưởng
          return (int) Math.floor(points);
      }

  }
  Lớp kiểm thử đơn vị (LoyaltyPointsServiceTest.java)
  Java
  package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.\*;

/\*\*

- Lớp kiểm thử JUnit 5 bao phủ các trường hợp logic tính điểm thưởng của TechShop.
  \*/
  public class LoyaltyPointsServiceTest {

      private LoyaltyPointsService pointsService;

      @BeforeEach
      void setUp() {
          pointsService = new LoyaltyPointsService();
      }

      @Test
      @DisplayName("Kịch bản 1: Đơn hàng ngày thường, khách Standard")
      void testCalculatePoints_NormalDayStandardCustomer() {
          // Tiêu 500.000 VNĐ ngày thường -> 5 điểm
          int points = pointsService.calculateLoyaltyPoints(500000, false, false);
          assertEquals(5, points, "Ngày thường, khách thường tiêu 500k phải được 5 điểm.");
      }

      @Test
      @DisplayName("Kịch bản 2: Đơn hàng ngày cuối tuần, khách Standard (Nhân đôi điểm)")
      void testCalculatePoints_WeekendStandardCustomer() {
          // Tiêu 500.000 VNĐ ngày cuối tuần -> 5 điểm * 2 = 10 điểm
          int points = pointsService.calculateLoyaltyPoints(500000, true, false);
          assertEquals(10, points, "Cuối tuần, khách thường tiêu 500k phải được nhân đôi thành 10 điểm.");
      }

      @Test
      @DisplayName("Kịch bản 3: Đơn hàng ngày thường, khách VIP (Cộng thêm 20%)")
      void testCalculatePoints_NormalDayVipCustomer() {
          // Tiêu 500.000 VNĐ ngày thường, khách VIP -> 5 điểm * 1.2 = 6 điểm
          int points = pointsService.calculateLoyaltyPoints(500000, false, true);
          assertEquals(6, points, "Ngày thường, khách VIP tiêu 500k phải được cộng 20% thành 6 điểm.");
      }

      @Test
      @DisplayName("Kịch bản 4: Đơn hàng ngày cuối tuần, khách VIP (Tích hợp cả hai ưu đãi)")
      void testCalculatePoints_WeekendVipCustomer() {
          // Tiêu 500.000 VNĐ cuối tuần, khách VIP -> (5 điểm * 2) * 1.2 = 12 điểm
          int points = pointsService.calculateLoyaltyPoints(500000, true, true);
          assertEquals(12, points, "Cuối tuần, khách VIP tiêu 500k phải được hưởng cả 2 ưu đãi thành 12 điểm.");
      }

      @Test
      @DisplayName("Kịch bản 5 (Edge Case): Giá trị đơn hàng âm, hệ thống phải ném ngoại lệ")
      void testCalculatePoints_NegativeAmountThrowsException() {
          // Đơn hàng có giá trị âm (-150.000 VNĐ)
          assertThrows(IllegalArgumentException.class, () -> {
              pointsService.calculateLoyaltyPoints(-150000, false, false);
          }, "Giá trị đơn hàng âm bắt buộc phải ném ra ngoại lệ IllegalArgumentException.");
      }

  }
