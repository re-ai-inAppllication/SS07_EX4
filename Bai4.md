# Bai 4: Phan tich va lua chon prompt tao JUnit 5 test case

## 1. Dap an lua chon

Chon **phuong an B**.

## 2. Vi sao phuong an B toi uu nhat

Phuong an B phu hop nhat vi no chi ro vai tro Senior QA Engineer, framework JUnit 5, cach viet test bang `@ParameterizedTest`, va danh sach edge cases can bao phu. Prompt nay giup AI sinh test co muc tieu ro rang thay vi chi tao vai case mau.

Ve ky nang dat prompt kiem thu logic, phuong an B dap ung cac diem quan trong:

- Neu ro logic can kiem thu: do dai 8-20 ky tu, co chu hoa, chu thuong, chu so, ky tu dac biet.
- Yeu cau dung cong cu cu the: JUnit 5, Assertions, Parameterized Test.
- Bao phu bien: `null`, chuoi rong, co khoang trang, 7 ky tu, 21 ky tu, thieu tung thanh phan bat buoc.
- Yeu cau dau ra la class test hoan chinh, giup giam thieu code thieu import hoac thieu annotation.

## 3. Ly do loai tru cac phuong an con lai

### Phuong an A

Qua chung chung. AI co the chi viet 2-3 test case hop le/khong hop le ma bo sot bien quan trong nhu `null`, password dai 21 ky tu, thieu chu hoa hoac thieu ky tu dac biet.

### Phuong an C

Sai muc tieu. De bai yeu cau viet unit test, khong phai viet lai validator. Viec viet regex ngan hon khong thay the duoc kiem thu logic va co the lam phat sinh loi moi.

## 4. Ma nguon JUnit 5 test class

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "StrongPass9#",
            "A1bcdefghijklmnopq$",
            "ValidPass2026%"
    })
    @DisplayName("Should accept valid passwords")
    void shouldAcceptValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {
            "       ",
            "Abc 123@",
            "Abc12@",
            "Abcdefghijklmnopqr1@",
            "abcdef1@",
            "ABCDEFG1@",
            "Abcdefgh@",
            "Abcdefg1",
            "Abcdefg1&"
    })
    @DisplayName("Should reject invalid passwords and edge cases")
    void shouldRejectInvalidPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @Test
    @DisplayName("Should accept password with exactly 8 characters")
    void shouldAcceptPasswordWithMinimumLength() {
        assertTrue(validator.isValid("Abcde1@2"));
    }

    @Test
    @DisplayName("Should accept password with exactly 20 characters")
    void shouldAcceptPasswordWithMaximumLength() {
        assertTrue(validator.isValid("Abcdefghijklmnop12@#"));
    }

    @Test
    @DisplayName("Should reject password with 7 characters")
    void shouldRejectPasswordShorterThanMinimumLength() {
        assertFalse(validator.isValid("Abc1@xy"));
    }

    @Test
    @DisplayName("Should reject password with 21 characters")
    void shouldRejectPasswordLongerThanMaximumLength() {
        assertFalse(validator.isValid("Abcdefghijklmno123@#x"));
    }
}
```

> Ghi chu: test tren gia dinh `PasswordValidator` co phuong thuc `boolean isValid(String password)` va chi chap nhan cac ky tu dac biet duoc mo ta trong de bai nhu `@`, `#`, `$`, `%`.
