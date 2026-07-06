

Hãy kiểm tra đoạn code Java dưới đây theo góc nhìn logic nghiệp vụ tính thuế VAT 10%. Đặc biệt chú ý trường hợp `amount <= 0`, vì hóa đơn không hợp lệ nếu số tiền bằng 0 hoặc âm; hãy giải thích lỗi và sửa lại code để chặn trường hợp này bằng cách ném ra ngoại lệ phù hợp.

**Đoạn code Java đã được AI sửa đổi:**

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }

        return amount * 0.1;
    }
}
```
