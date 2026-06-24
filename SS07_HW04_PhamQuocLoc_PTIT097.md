# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## Đáp án lựa chọn

**Chọn: Phương án B**

---

# Phân tích tại sao phương án B là tối ưu nhất

Phương án B là prompt tốt nhất vì đáp ứng đầy đủ các nguyên tắc thiết kế prompt cho hoạt động kiểm thử phần mềm chuyên nghiệp.

## 1. Xác định rõ vai trò (Role)

Prompt quy định:

```text
Hãy đóng vai trò là một chuyên gia kiểm thử phần mềm (Senior QA Engineer)
```

Điều này giúp AI:

* Tư duy theo góc nhìn kiểm thử.
* Tập trung vào độ bao phủ test.
* Chủ động tìm các trường hợp biên (Edge Cases).
* Không chỉ viết test đơn giản cho các luồng thành công.

---

## 2. Xác định rõ mục tiêu (Goal)

Prompt yêu cầu:

```text
Viết class unit test cho PasswordValidator
```

và:

```text
Kiểm thử toàn diện
```

Điều này giúp AI hiểu rằng:

* Mục tiêu là chất lượng kiểm thử.
* Không phải sửa PasswordValidator.
* Không phải tối ưu regex.
* Không phải viết lại nghiệp vụ.

---

## 3. Xác định rõ công nghệ (Technical Constraints)

Prompt quy định:

```text
JUnit 5
Assertions
Parameterized Test
```

Cụ thể:

```java
@ParameterizedTest
@ValueSource
```

Điều này giúp:

* Test code hiện đại hơn.
* Giảm lặp code.
* Dễ mở rộng thêm dữ liệu kiểm thử.

---

## 4. Bao phủ đầy đủ Edge Cases

Prompt yêu cầu kiểm thử:

### Null

```java
null
```

### Chuỗi rỗng

```java
""
```

### Chứa khoảng trắng

```java
"Password 123@"
```

### Quá ngắn

```java
"Abc12@x"
```

(7 ký tự)

### Quá dài

```java
"Abc123@xxxxxxxxxxxxxx"
```

(21 ký tự)

### Thiếu chữ hoa

```java
"password123@"
```

### Thiếu chữ thường

```java
"PASSWORD123@"
```

### Thiếu số

```java
"Password@"
```

### Thiếu ký tự đặc biệt

```java
"Password123"
```

Đây chính là những trường hợp biên thường gây lỗi trong thực tế.

---

## 5. Định dạng đầu ra rõ ràng

Prompt yêu cầu:

```text
Mã nguồn Java JUnit 5 hoàn chỉnh
Kèm giải thích tiếng Việt
```

Giúp kết quả:

* Có thể chạy được ngay.
* Dễ hiểu.
* Dễ nộp bài.

---

# Phân tích kỹ năng đặt Prompt kiểm thử logic

Phương án B thể hiện đầy đủ các kỹ thuật kiểm thử chuyên nghiệp:

### Boundary Testing

Kiểm tra:

```text
7 ký tự
8 ký tự
20 ký tự
21 ký tự
```

---

### Negative Testing

Kiểm tra:

```text
null
empty
thiếu ký tự bắt buộc
```

---

### Positive Testing

Kiểm tra:

```text
Mật khẩu hợp lệ
```

---

### Parameterized Testing

Một test có thể chạy với nhiều dữ liệu:

```java
@ParameterizedTest
@ValueSource(...)
```

Giảm lặp code đáng kể.

---

# Phân tích lý do loại trừ các phương án còn lại

## Phương án A

Prompt:

```text
Hãy viết unit test cho class PasswordValidator của tôi
```

### Nhược điểm

Không chỉ rõ:

* Dùng JUnit mấy.
* Có dùng Parameterized Test hay không.
* Cần kiểm tra các trường hợp biên nào.
* Mức độ bao phủ mong muốn.

AI có thể chỉ viết:

```java
assertTrue(...)
assertFalse(...)
```

với vài test đơn giản.

Độ bao phủ thấp.

---

## Phương án C

Prompt:

```text
Viết lại PasswordValidator sử dụng regex ngắn hơn để tôi không phải viết unit test
```

### Nhược điểm nghiêm trọng

Đi ngược nguyên tắc kiểm thử phần mềm.

Unit Test là bắt buộc dù:

* Code dài.
* Code ngắn.
* Dùng regex.

Regex ngắn hơn không đảm bảo:

```text
Đúng nghiệp vụ
Không phát sinh bug
Không có lỗi biên
```

Đây là cách né tránh kiểm thử chứ không phải kiểm thử.

---

# Mã nguồn JUnit 5 Test Class do AI sinh ra

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Password123@",
            "Admin#2024",
            "Welcome1$",
            "StrongPass9%"
    })
    @DisplayName("Mật khẩu hợp lệ")
    void shouldAcceptValidPasswords(
            String password) {

        assertTrue(
                validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    @DisplayName("Null hoặc chuỗi rỗng")
    void shouldRejectNullOrEmpty(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@xyz"
    })
    @DisplayName("Mật khẩu quá ngắn")
    void shouldRejectShortPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc123@xxxxxxxxxxxxx"
    })
    @DisplayName("Mật khẩu quá dài")
    void shouldRejectLongPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password123@",
            "hello123#"
    })
    @DisplayName("Thiếu chữ hoa")
    void shouldRejectMissingUppercase(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD123@",
            "HELLO123#"
    })
    @DisplayName("Thiếu chữ thường")
    void shouldRejectMissingLowercase(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "Admin#Test"
    })
    @DisplayName("Thiếu chữ số")
    void shouldRejectMissingDigit(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password123",
            "Admin2024"
    })
    @DisplayName("Thiếu ký tự đặc biệt")
    void shouldRejectMissingSpecialCharacter(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password 123@",
            "Admin 2024#"
    })
    @DisplayName("Chứa khoảng trắng")
    void shouldRejectWhitespacePassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }
}
```

---

# Kết luận

**Phương án B là lựa chọn tối ưu nhất** vì:

* Xác định rõ vai trò QA Engineer.
* Chỉ định công nghệ JUnit 5.
* Bắt buộc sử dụng Parameterized Test.
* Bao phủ đầy đủ Edge Cases.
* Tạo ra bộ test có chất lượng cao, dễ bảo trì và phù hợp với quy trình kiểm thử chuyên nghiệp trong dự án thực tế.
