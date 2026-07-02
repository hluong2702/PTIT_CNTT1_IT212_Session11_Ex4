````markdown
# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
Đóng vai Senior Java QA Engineer kiêm Test Automation Engineer.

Mục tiêu:
Tự động sinh dữ liệu giả lập (Mock Data) và mã nguồn Unit Test cho phương thức login(String username, String password) của class UserAuthentication.

Ngữ cảnh:
Đây là module đăng nhập của hệ thống E-commerce. Hiện chưa có Database test nên cần sử dụng Mock Data dưới dạng JSON. Không có source code của phương thức login(), hãy tự giả định logic hợp lý dựa trên tên hàm và các kịch bản kiểm thử.

Ràng buộc:
- Chỉ sinh đúng 5 user đại diện cho 5 trường hợp:
  1. Đăng nhập thành công (username và password đúng).
  2. Sai mật khẩu.
  3. Tài khoản bị khóa.
  4. Username chứa chuỗi SQL Injection.
  5. Mật khẩu rỗng.
- Mock Data phải ở định dạng JSON hợp lệ.
- Mỗi user gồm các trường:
  - username
  - password
  - accountStatus
  - expectedResult
- Tự giả định:
  - login() trả về boolean.
  - true nếu đăng nhập thành công.
  - false cho các trường hợp còn lại.
- Sinh mã nguồn Unit Test bằng Java sử dụng:
  - JUnit 5
  - Jackson ObjectMapper để đọc file JSON
- Viết đầy đủ các test case tương ứng với dữ liệu JSON.
- Có comment giải thích các đoạn quan trọng.
- Không sử dụng Database thật.
- Không sử dụng Mockito.
- Mã nguồn phải có thể mở rộng để thêm test case sau này.

Định dạng đầu ra:
1. Giải thích ngắn gọn giả định về hàm login().
2. Bộ Mock Data trong code block JSON.
3. Mã nguồn JUnit 5 trong code block Java.
4. Không giải thích thêm ngoài các nội dung trên.
```

---

# 2. Bộ Mock Data (JSON)

```json
[
  {
    "username": "john",
    "password": "Password123",
    "accountStatus": "ACTIVE",
    "expectedResult": true
  },
  {
    "username": "john",
    "password": "WrongPassword",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  },
  {
    "username": "lockedUser",
    "password": "Password123",
    "accountStatus": "LOCKED",
    "expectedResult": false
  },
  {
    "username": "' OR '1'='1",
    "password": "hack123",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  },
  {
    "username": "emptyPasswordUser",
    "password": "",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  }
]
```

---

# 3. Mã nguồn JUnit 5

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.io.File;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class UserAuthenticationTest {

    private UserAuthentication authentication;
    private List<TestUser> users;

    @BeforeEach
    void setUp() throws Exception {

        // Khởi tạo đối tượng cần kiểm thử
        authentication = new UserAuthentication();

        // Đọc dữ liệu Mock từ file JSON
        ObjectMapper mapper = new ObjectMapper();
        users = mapper.readValue(
                new File("users.json"),
                new TypeReference<List<TestUser>>() {}
        );
    }

    @Test
    void testLoginWithMockData() {

        // Duyệt toàn bộ dữ liệu kiểm thử
        for (TestUser user : users) {

            // Giả định login(username, password) trả về boolean
            boolean actual =
                    authentication.login(user.getUsername(), user.getPassword());

            // So sánh kết quả thực tế với kết quả mong đợi
            assertEquals(user.isExpectedResult(), actual,
                    "Failed for user: " + user.getUsername());
        }
    }
}

class TestUser {

    private String username;
    private String password;
    private String accountStatus;
    private boolean expectedResult;

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getAccountStatus() {
        return accountStatus;
    }

    public void setAccountStatus(String accountStatus) {
        this.accountStatus = accountStatus;
    }

    public boolean isExpectedResult() {
        return expectedResult;
    }

    public void setExpectedResult(boolean expectedResult) {
        this.expectedResult = expectedResult;
    }
}
```

### Giả định về hàm `login()`

- `login(username, password)` trả về `true` nếu:
  - Username tồn tại.
  - Password đúng.
  - Tài khoản ở trạng thái `ACTIVE`.
- Trả về `false` nếu:
  - Sai mật khẩu.
  - Tài khoản bị khóa (`LOCKED`).
  - Username chứa chuỗi SQL Injection.
  - Mật khẩu rỗng.
````
