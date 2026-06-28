## BÀI 3: Refactor Clean Code - Refinement Process

## 1. Phân tích lỗi Clean Code trong mã nguồn ban đầu

Đoạn code ban đầu vi phạm nhiều nguyên tắc Clean Code:

* Tên hàm `calc` quá ngắn, không thể hiện rõ mục đích.
* Biến `list`, `a` đặt tên mơ hồ, khó hiểu.
* Có quá nhiều `if` lồng nhau, làm code khó đọc và khó bảo trì.
* So sánh chuỗi `"ACTIVE"` trực tiếp, dễ sai nếu thay đổi trạng thái.
* Không kiểm tra null an toàn cho `a.getBranch()` và `a.getStatus()`.
* Không có logging để theo dõi số lượng tài khoản xử lý và kết quả tính toán.
* Logic lọc dữ liệu và logic tính tổng đang bị viết lẫn trong một khối code.
* Chưa phù hợp chuẩn production-ready trong môi trường Spring Boot.

---

## 2. Refinement Chain gồm 3 vòng Prompt

### Vòng 1: Robustness & Clean Code

```text
Hãy đóng vai trò là Senior Java Developer chuyên về Clean Code.

Tôi có class Java sau dùng để tính tổng số dư tài khoản theo chi nhánh ngân hàng:

[ Dán mã nguồn LedgerBalanceCalculator ban đầu vào đây ]

Yêu cầu refactor vòng 1:
1. Loại bỏ các khối if-else lồng nhau sâu.
2. Sử dụng kỹ thuật Guard Clauses hoặc Return Early.
3. Đổi tên biến và tên hàm rõ nghĩa hơn.
4. Giữ nguyên logic nghiệp vụ:
   - Chỉ tính tài khoản thuộc đúng branch.
   - Nếu activeOnly = true thì chỉ tính tài khoản có status = "ACTIVE".
   - Chỉ cộng balance > 0.
5. Không dùng Stream API ở vòng này.
6. Trả về code Java sau khi refactor và giải thích ngắn gọn các thay đổi.
```

### Vòng 2: Maintainability & OOP

```text
Tiếp tục cải tiến từ phiên bản refactor vòng 1.

Hãy đóng vai trò là Java 17 Backend Developer làm việc trong môi trường Spring Boot.

Yêu cầu refactor vòng 2:
1. Tối ưu code bằng Java 17 Stream API.
2. Tách các điều kiện lọc thành các method riêng để dễ đọc và dễ test.
3. Bổ sung annotation @Transactional(readOnly = true) cho method tính toán vì đây là thao tác chỉ đọc.
4. Có thể dùng @Service nếu phù hợp với Spring Boot.
5. Giữ nguyên logic nghiệp vụ ban đầu.
6. Trả về mã nguồn Java hoàn chỉnh.
```

### Vòng 3: Logging & Context Tuning

```text
Tiếp tục cải tiến từ phiên bản vòng 2.

Hãy đóng vai trò là Senior Java Developer đang refactor code đạt chuẩn production-ready cho hệ thống ngân hàng SecureBank.

Yêu cầu refactor vòng 3:
1. Tích hợp Lombok @Slf4j để ghi log.
2. Log ở cấp độ log.info các thông tin:
   - Tên chi nhánh đang tính toán.
   - Giá trị activeOnly.
   - Số lượng tài khoản đầu vào được duyệt qua.
   - Tổng số dư cuối cùng tính được.
3. Xử lý trường hợp danh sách account bị null bằng Collections.emptyList().
4. Dùng Java 17 Stream API.
5. Dùng @Service và @Transactional(readOnly = true) trong môi trường Spring Boot.
6. Giữ nguyên logic nghiệp vụ:
   - Chỉ tính tài khoản thuộc branch truyền vào.
   - Nếu activeOnly = true thì chỉ tính tài khoản ACTIVE.
   - Chỉ cộng balance > 0.
7. Trả về toàn bộ mã nguồn Java hoàn chỉnh của LedgerBalanceCalculator.
8. Sau code, giải thích ngắn gọn vì sao phiên bản này đạt chuẩn Clean Code và production-ready.
```

---

## 3. Minh chứng chạy thực tế: Log phản hồi AI ở lượt cuối

### AI Response Log - Vòng 3

Dưới đây là phiên bản `LedgerBalanceCalculator` đã được tối ưu theo hướng production-ready cho hệ thống ngân hàng SecureBank.

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Collections;
import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalanceByBranch(List<Account> accounts, String branch, boolean activeOnly) {
        List<Account> safeAccounts = accounts == null ? Collections.emptyList() : accounts;

        log.info(
            "Starting ledger balance calculation. branch={}, activeOnly={}, inputAccountCount={}",
            branch,
            activeOnly,
            safeAccounts.size()
        );

        double totalBalance = safeAccounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> belongsToBranch(account, branch))
                .filter(account -> shouldIncludeByStatus(account, activeOnly))
                .filter(this::hasPositiveBalance)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
            "Finished ledger balance calculation. branch={}, activeOnly={}, totalBalance={}",
            branch,
            activeOnly,
            totalBalance
        );

        return totalBalance;
    }

    private boolean belongsToBranch(Account account, String branch) {
        return Objects.equals(account.getBranch(), branch);
    }

    private boolean shouldIncludeByStatus(Account account, boolean activeOnly) {
        if (!activeOnly) {
            return true;
        }

        return ACTIVE_STATUS.equals(account.getStatus());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() > 0;
    }
}
```

### Giải thích kết quả refactor

Phiên bản cuối cùng tốt hơn mã nguồn ban đầu vì:

* Tên hàm `calculateTotalBalanceByBranch` rõ nghĩa hơn `calc`.
* Biến `accounts`, `branch`, `activeOnly`, `totalBalance` dễ hiểu hơn.
* Không còn `if-else` lồng nhau sâu.
* Dùng `Stream API` giúp luồng xử lý đọc theo từng bước lọc dữ liệu.
* Dùng `Objects.equals()` để tránh lỗi `NullPointerException`.
* Dùng hằng số `ACTIVE_STATUS` thay vì hard-code trực tiếp nhiều lần.
* Dùng `Collections.emptyList()` để xử lý danh sách null an toàn.
* Có `@Transactional(readOnly = true)` phù hợp với thao tác chỉ đọc.
* Có `@Slf4j` và `log.info()` để theo dõi quá trình tính toán.
