# BÀI 4: Phân tích & Lựa chọn Prompt yêu cầu thêm Test Case, kiểm thử logic

# Đáp án lựa chọn: B

Phương án **B** là lựa chọn tối ưu nhất vì cung cấp đầy đủ ngữ cảnh, vai trò chuyên gia, công nghệ kiểm thử, các trường hợp biên cần bao phủ và yêu cầu rõ ràng về cách triển khai bằng JUnit 5 Parameterized Test.

---

# Phân tích theo kỹ năng đặt Prompt kiểm thử logic

## 1. Xác định vai trò chuyên gia

Phương án B yêu cầu:

```text
Hãy đóng vai trò là một Senior QA Engineer
```

Điều này giúp AI:

- Tư duy theo góc nhìn kiểm thử.
- Tập trung vào độ bao phủ (Test Coverage).
- Ưu tiên phát hiện lỗi biên (Edge Cases).

Trong khi đó:

- A không chỉ định vai trò.
- C không liên quan đến kiểm thử.

---

## 2. Chỉ định công nghệ kiểm thử

Prompt B quy định rõ:

```text
JUnit 5
Assertions
Parameterized Test
```

Giúp AI sinh đúng:

```java
@ParameterizedTest
@ValueSource
```

Thay vì:

```java
@Test
```

lặp lại nhiều lần.

---

## 3. Chỉ định đầy đủ Edge Cases

Prompt B yêu cầu kiểm thử:

### Null

```java
null
```

### Chuỗi rỗng

```java
""
```

### Khoảng trắng

```java
" "
```

### Quá ngắn

```java
7 ký tự
```

### Quá dài

```java
21 ký tự
```

### Thiếu chữ hoa

Ví dụ:

```java
password1@
```

### Thiếu chữ thường

Ví dụ:

```java
PASSWORD1@
```

### Thiếu số

Ví dụ:

```java
Password@
```

### Thiếu ký tự đặc biệt

Ví dụ:

```java
Password1
```

Đây chính là các trường hợp biên quan trọng nhất của PasswordValidator.

---

## 4. Tối ưu khả năng tái sử dụng

Parameterized Test cho phép:

```java
@ValueSource
```

hoặc

```java
@CsvSource
```

kiểm thử nhiều dữ liệu chỉ trong một phương thức.

Ưu điểm:

- Ít code hơn.
- Dễ mở rộng.
- Dễ bảo trì.

---

## 5. Định nghĩa đầu ra rõ ràng

Prompt B yêu cầu:

```text
Mã nguồn Java JUnit 5 hoàn chỉnh
```

và

```text
Giải thích bằng tiếng Việt
```

Giảm khả năng AI sinh thiếu mã nguồn hoặc thiếu giải thích.

---

# Lý do loại trừ phương án A

Prompt A:

```text
Hãy viết unit test cho class PasswordValidator của tôi, test các trường hợp mật khẩu hợp lệ và không hợp lệ.
```

## Nhược điểm

### Thiếu công nghệ

Không yêu cầu:

```java
JUnit 5
ParameterizedTest
Assertions
```

AI có thể sử dụng:

```java
JUnit 4
```

hoặc framework khác.

---

### Thiếu Edge Cases

Không đề cập:

- null
- chuỗi rỗng
- khoảng trắng
- độ dài biên
- thiếu từng thành phần

Dẫn đến độ bao phủ thấp.

---

### Đầu ra mơ hồ

Không quy định cấu trúc mã nguồn.

---

# Lý do loại trừ phương án C

Prompt C:

```text
Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn để tôi không phải viết unit test.
```

## Nhược điểm

### Sai mục tiêu bài toán

Đề bài yêu cầu:

```text
Viết unit test
```

Nhưng prompt lại:

```text
Sửa mã nguồn
```

---

### Tư duy nguy hiểm

Không có đoạn code nào nên được miễn kiểm thử.

Dù regex ngắn hay dài vẫn cần:

```java
Unit Test
```

---

### Không kiểm tra được lỗi biên

Có nguy cơ:

- Regex sai.
- Thiếu điều kiện.
- Không phát hiện lỗi hồi quy (Regression).

---

# Mã nguồn JUnit 5 hoàn chỉnh

Giả sử lớp cần kiểm thử:

```java
public class PasswordValidator {
    public boolean isValid(String password) {
        // implementation
    }
}
```

## PasswordValidatorTest.java

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

public class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1@",
            "Admin123#",
            "Java2025$",
            "StrongPass9%"
    })
    void shouldAcceptValidPasswords(String password) {

        assertTrue(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @NullAndEmptySource
    void shouldRejectNullOrEmptyPasswords(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "        ",
            "Pass 123@",
            " Admin1# "
    })
    void shouldRejectPasswordsContainingSpaces(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@xyz"
    })
    void shouldRejectTooShortPasswords(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefghijklmnopqr12@X"
    })
    void shouldRejectTooLongPasswords(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@",
            "admin123#"
    })
    void shouldRejectMissingUppercase(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@",
            "ADMIN123#"
    })
    void shouldRejectMissingLowercase(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "AdminTest#"
    })
    void shouldRejectMissingDigit(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1",
            "Admin123",
            "StrongPass9"
    })
    void shouldRejectMissingSpecialCharacter(
            String password
    ) {

        assertFalse(
                validator.isValid(password)
        );
    }

    @Test
    void shouldAcceptPasswordWithLengthExactlyEight() {

        assertTrue(
                validator.isValid("Abcd1@Ef")
        );
    }

    @Test
    void shouldAcceptPasswordWithLengthExactlyTwenty() {

        assertTrue(
                validator.isValid(
                        "Abcdefghijklmnop1@Xy"
                )
        );
    }
}
```

# Kết luận

Phương án **B** là prompt tối ưu nhất vì:

- Chỉ định đúng vai trò chuyên gia QA.
- Yêu cầu JUnit 5 và Parameterized Test.
- Bao phủ đầy đủ Edge Cases.
- Giảm khả năng AI bỏ sót trường hợp kiểm thử.
- Sinh ra bộ Unit Test có độ bao phủ và khả năng bảo trì cao hơn nhiều so với phương án A và C.
