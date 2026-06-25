# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## Nội dung Prompt sau khi tối ưu

```
Bạn hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger).

Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:

[Mã nguồn]
import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

[Stack Trace]
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

Yêu cầu:
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi bằng tiếng Việt, chỉ rõ tại sao exchangeRates bị null.
2. Đề xuất cách sửa chữa an toàn nhất:
   - Khởi tạo Map bằng ConcurrentHashMap để đảm bảo thread-safe.
   - Không phá vỡ tính bao đóng (Encapsulation) của OOP: khởi tạo trong constructor hoặc ngay tại vị trí khai báo với private final.
3. Cung cấp mã nguồn Java đã sửa hoàn chỉnh.
4. Giải thích tại sao cách sửa này an toàn hơn các cách khác (ví dụ: thêm if (exchangeRates == null) kiểm tra thủ công).
```

---

## Mã nguồn Java đã sửa hoàn chỉnh & Giải thích lỗi (do AI sinh ra)

### Giải thích nguyên nhân gốc rễ (Root Cause)

Lỗi `NullPointerException` xảy ra tại dòng `exchangeRates.get(currency)` vì biến `exchangeRates` kiểu `Map<String, Double>` **chưa được khởi tạo** (mặc định là `null` trong Java). Khi gọi phương thức `.get()` trên một đối tượng `null`, JVM ném ra `NullPointerException` với thông báo: *"Cannot invoke 'java.util.Map.get(Object)' because 'this.exchangeRates' is null"*.

Nguyên nhân sâu xa: Lập trình viên khai báo trường `exchangeRates` nhưng quên cấp phát đối tượng `Map` cụ thể (ví dụ: `HashMap`, `ConcurrentHashMap`).

### Mã nguồn đã sửa

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    public PaymentProcessor(Map<String, Double> initialRates) {
        this.exchangeRates = new ConcurrentHashMap<>();
        if (initialRates != null) {
            this.exchangeRates.putAll(initialRates);
        }
    }

    public double processPayment(String currency, double amount) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or empty");
        }

        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException("No exchange rate found for currency: " + currency);
        }

        return amount * rate;
    }
}
```

### Tại sao cách sửa này an toàn hơn?

| Cách sửa | Nhược điểm |
|---|---|
| `if (exchangeRates == null) return 0;` | Chỉ che giấu lỗi, không giải quyết gốc; mọi lời gọi sau đó vẫn null |
| Khởi tạo `= new HashMap<>()` tại khai báo | Tốt, nhưng `HashMap` không thread-safe; nếu nhiều luồng cùng truy cập sẽ gây lỗi đồng bộ |
| **Dùng `ConcurrentHashMap` + `private final`** (cách chọn) | Thread-safe, bất biến về tham chiếu (`final`), khởi tạo trong constructor đảm bảo encapsulation |
