# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)
## Vai trò:
Hãy đóng vai trò là một Java Debugger Senior Engineer có nhiều năm kinh nghiệm trong việc phân tích Stack Trace, tìm nguyên nhân gốc rễ (Root Cause Analysis) và sửa lỗi trong các ứng dụng Java/Spring Boot
## Bối cảnh:
Tôi đang chạy thử nghiệm lớp "PaymentProcessor" và chương trình bị sập với lỗi "NullPointerException"
## Mã nguồn gây lỗi:
    import java.util.Map;
    
    public class PaymentProcessor {
    
        private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)
    
     
    
        public double processPayment(String currency, double amount) {
    
            double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
    
            return amount * rate;
    
        }
    }
## Giải nghĩa stack trace
    Exception in thread "main" java.lang.NullPointerException:
    Cannot invoke "java.util.Map.get(Object)"
    because "this.exchangeRates" is null
    
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

### Nhiệm vụ:
- Phân tích Stack Trace theo từng dòng.
- Xác định chính xác nguyên nhân gốc rễ (Root Cause) của lỗi.
- Giải thích vì sao lỗi xảy ra dựa trên vòng đời đối tượng Java.
- Đề xuất cách sửa chữa an toàn nhất.
### Định dạng đầu ra:
- Phần 1: Phân tích Stack Trace.
- Phần 2: Root Cause Analysis.
- Phần 3: Giải pháp sửa lỗi.
- Phần 4: Mã nguồn Java hoàn chỉnh sau khi sửa.

## Mã nguồn Java đã sửa hoàn chỉnh và giải thích lỗi do AI gây ra
    import java.util.Map;
    import java.util.concurrent.ConcurrentHashMap;
    
    public class PaymentProcessor {
    
        // Vẫn giữ private để đảm bảo tính bao đóng
        private final Map<String, Double> exchangeRates;
    
        public PaymentProcessor() {
            this.exchangeRates = new ConcurrentHashMap<>();
        }
    
        public void addExchangeRate(String currency, double rate) {
            exchangeRates.put(currency, rate);
        }
    
        public double processPayment(String currency, double amount) {
    
            Double rate = exchangeRates.get(currency);
    
            if (rate == null) {
                throw new IllegalArgumentException(
                        "Exchange rate not found for currency: " + currency
                );
            }
    
            return amount * rate;
        }
    
        public static void main(String[] args) {
    
            PaymentProcessor processor = new PaymentProcessor();
    
            processor.addExchangeRate("USD", 1.0);
            processor.addExchangeRate("EUR", 0.92);
    
            double result = processor.processPayment("USD", 100);
    
            System.out.println("Converted amount = " + result);
        }
    }
### Giải thích lỗi
- Root Cause: "private Map<String, Double> exchangeRates;"
được khai báo nhưng chưa được khởi tạo đối tượng.
Do đó giá trị mặc định của nó là "null"
- Khi chương trình thực hiện: "exchangeRates.get(currency);"
thì JVM phát sinh là "NullPointerException"
