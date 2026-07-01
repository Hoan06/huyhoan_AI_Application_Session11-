Promt :
Đóng vai là một Senior Java Developer kiêm Chuyên gia Kiểm thử (QA Engineer). Hệ thống của tôi đang phát triển tính năng xác thực và sở hữu class `UserAuthentication` với phương thức `login(String username, String password)`. Hiện tại hệ thống chưa có sẵn Database test, tôi cần bạn tự động hóa việc chuẩn bị dữ liệu giả lập và viết Unit Test.

Hãy thực hiện chuỗi tác vụ sau:

Tác vụ 1: Sinh một bộ dữ liệu giả lập (Mock Data) định dạng JSON gồm đúng 5 user để phục vụ cho 5 kịch bản kiểm thử sau:

1. Kịch bản 1 (Thông tin đúng): Tài khoản hợp lệ, đăng nhập thành công.
2. Kịch bản 2 (Sai mật khẩu): Tài khoản tồn tại nhưng nhập sai mật khẩu.
3. Kịch bản 3 (Tài khoản bị khóa): Tài khoản hợp lệ nhưng trạng thái đang bị khóa hệ thống.
4. Kịch bản 4 (Chứa mã độc SQL Injection): Username hoặc password chứa ký tự nguy hiểm hòng tấn công DB.
5. Kịch bản 5 (Mật khẩu rỗng): Trường password bị để trống.

Tác vụ 2: Sinh mã nguồn JUnit 5 Test Case bằng Java.

- Hãy tự giả định logic xử lý của hàm `login()` dựa trên 5 kịch bản trên (ví dụ: trả về true/false hoặc ném ra exception tương ứng như `IllegalArgumentException`, `LockedAccountException`...).
- Viết code JUnit 5 để đọc/duyệt qua bộ dữ liệu JSON mock ở trên (hoặc giả lập nạp bộ dữ liệu đó vào danh sách kiểm thử) và thực hiện `@ParameterizedTest` hoặc các hàm `@Test` riêng biệt để test phương thức `login()`.

Định dạng đầu ra:

- Khối 1: Định dạng Code block JSON chứa bộ dữ liệu giả lập.
- Khối 2: Định dạng Code block Java chứa mã nguồn JUnit 5 hoàn chỉnh, sạch, có comment rõ ràng và không giải thích dông dài ở ngoài.

2. Kết quả Mock Data (Code block JSON)
   JSON
   [
   {
   "scenario": "Thông tin đúng",
   "username": "valid_user_01",
   "password": "SecurePassword123!",
   "expectedResult": "SUCCESS",
   "expectedException": null
   },
   {
   "scenario": "Sai mật khẩu",
   "username": "valid_user_01",
   "password": "WrongPassword999",
   "expectedResult": "FAIL_CREDENTIALS",
   "expectedException": null
   },
   {
   "scenario": "Tài khoản bị khóa",
   "username": "locked_user_02",
   "password": "PasswordReset555!",
   "expectedResult": "FAIL_LOCKED",
   "expectedException": "AccountLockedException"
   },
   {
   "scenario": "Chứa mã độc SQL Injection",
   "username": "admin' --",
   "password": "' OR '1'='1",
   "expectedResult": "FAIL_SECURITY",
   "expectedException": "SecurityException"
   },
   {
   "scenario": "Mật khẩu rỗng",
   "username": "valid_user_01",
   "password": "",
   "expectedResult": "FAIL_INVALID_INPUT",
   "expectedException": "IllegalArgumentException"
   }
   ]
3. Mã nguồn JUnit 5 Test Case (Code block Java)
   Java
   import org.junit.jupiter.api.BeforeEach;
   import org.junit.jupiter.api.DisplayName;
   import org.junit.jupiter.api.Test;
   import static org.junit.jupiter.api.Assertions.\*;

/\*\*

- Lớp giả định cấu trúc ngoại lệ cho hệ thống bảo mật và tài khoản
  \*/
  class AccountLockedException extends RuntimeException {
  public AccountLockedException(String message) { super(message); }
  }

class SecurityException extends RuntimeException {
public SecurityException(String message) { super(message); }
}

/\*\*

- Lớp giả định Logic hàm UserAuthentication để Mock tính năng login
  \*/
  class UserAuthentication {
  public boolean login(String username, String password) {
  // 1. Kiểm tra ràng buộc đầu vào (Mật khẩu rỗng)
  if (password == null || password.trim().isEmpty()) {
  throw new IllegalArgumentException("Password không được để trống.");
  }

          // 2. Kiểm tra dấu hiệu tấn công độc hại SQL Injection
          if (username.contains("'") || username.contains("--") || password.contains("'")) {
              throw new SecurityException("Phát hiện hành vi tấn công hệ thống!");
          }

          // 3. Kiểm tra kịch bản tài khoản bị khóa
          if ("locked_user_02".equals(username)) {
              throw new AccountLockedException("Tài khoản này đã bị khóa.");
          }

          // 4. Kiểm tra thông tin đăng nhập đúng/sai
          if ("valid_user_01".equals(username) && "SecurePassword123!".equals(password)) {
              return true;
          }

          return false; // Sai mật khẩu hoặc sai tài khoản thông thường
      }

  }

/\*\*

- Lớp Unit Test kiểm thử 5 kịch bản tương ứng với Mock Data cấu trúc JSON
  \*/
  public class UserAuthenticationTest {

      private UserAuthentication authService;

      @BeforeEach
      void setUp() {
          authService = new UserAuthentication();
      }

      @Test
      @DisplayName("Kịch bản 1: Đăng nhập thành công với thông tin chính xác")
      void testLogin_Success() {
          boolean result = authService.login("valid_user_01", "SecurePassword123!");
          assertTrue(result, "Đăng nhập thành công phải trả về true.");
      }

      @Test
      @DisplayName("Kịch bản 2: Đăng nhập thất bại do sai mật khẩu")
      void testLogin_WrongPassword() {
          boolean result = authService.login("valid_user_01", "WrongPassword999");
          assertFalse(result, "Sai mật khẩu hệ thống phải trả về false.");
      }

      @Test
      @DisplayName("Kịch bản 3: Hệ thống ném ra ngoại lệ khi tài khoản bị khóa")
      void testLogin_AccountLocked() {
          assertThrows(AccountLockedException.class, () -> {
              authService.login("locked_user_02", "PasswordReset555!");
          }, "Tài khoản bị khóa phải ném ra AccountLockedException.");
      }

      @Test
      @DisplayName("Kịch bản 4: Ngăn chặn và ném ngoại lệ bảo mật khi phát hiện SQL Injection")
      void testLogin_SQLInjectionDetection() {
          assertThrows(SecurityException.class, () -> {
              authService.login("admin' --", "' OR '1'='1");
          }, "Dữ liệu chứa mã độc SQL Injection phải bị SecurityException chặn lại.");
      }

      @Test
      @DisplayName("Kịch bản 5: Ném ngoại lệ IllegalArgumentException khi mật khẩu rỗng")
      void testLogin_EmptyPassword() {
          assertThrows(IllegalArgumentException.class, () -> {
              authService.login("valid_user_01", "");
          }, "Mật khẩu rỗng phải ném ra IllegalArgumentException.");
      }

  }
