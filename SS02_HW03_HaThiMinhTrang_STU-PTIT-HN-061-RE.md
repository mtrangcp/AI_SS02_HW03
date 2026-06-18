## 1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination) của AI

Việc đưa một phương thức không có thật vào prompt dễ khiến AI bị ảo giác do các nguyên nhân cốt lõi sau:

- **Bản chất xác suất của LLM:** AI hoạt động dựa trên việc dự đoán từ tiếp theo (next-token prediction) có xác suất xuất hiện cao nhất dựa trên dữ liệu đã học. Khi prompt khẳng định chắc chắn phương thức `StringUtils.hasSpecialCharacters()` tồn tại, AI bị rơi vào bẫy "định hướng" (bias) và sẽ cố gắng sinh ra đoạn mã khớp với tiền đề mà người dùng cung cấp, thay vì phản biện lại.
- **Sự kết hợp các khái niệm tương đồng:** Trong tập dữ liệu lớn, thư viện `Apache Commons Lang` rất hay đi kèm với `StringUtils`, và từ khóa `hasSpecialCharacters` nghe rất logic và phổ biến trong lập trình. AI đã tự động "chắp vá" hai khái niệm quen thuộc này lại với nhau để tạo ra một câu trả lời vừa mắt người dùng, dù trên thực tế API đó không tồn tại.
- **Cơ chế làm hài lòng người dùng (Sycomphancy):** Các mô hình AI có xu hướng đồng thuận và làm theo chỉ thị của người dùng thay vì từ chối hoặc đính chính thông tin, đặc biệt là khi câu hỏi mang tính khẳng định ("hãy viết code sử dụng phương thức X...").

---

## 2. Prompt tối ưu mới chống ảo giác

**Prompt tối ưu:**

> "Tôi cần viết một hàm bằng Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không (ký tự đặc biệt được định nghĩa là các ký tự không phải là chữ cái hoặc chữ số).
> **Yêu cầu nghiêm ngặt:**
>
> 1. Chỉ được phép sử dụng các API chính thức, đã được kiểm chứng của thư viện chuẩn Java (Java Standard Library) hoặc các phương thức thực sự tồn tại trong các thư viện phổ biến (như Apache Commons Lang, Google Guava). Tuyệt đối không tự bịa ra tên phương thức không có thật.
> 2. Hãy giải thích rõ ràng cơ sở lý thuyết, tên phương thức và dẫn nguồn tài liệu chính thống (hoặc tài liệu đặc tả API) để chứng minh giải pháp đưa ra hoàn toàn chính xác và tồn tại.
> 3. Cung cấp đoạn mã nguồn Java hoàn chỉnh, tối ưu và sạch sẽ."

---

## 3. Đoạn mã nguồn Java an toàn (Do AI sinh ra dựa trên Prompt mới)

### Giải pháp sử dụng Biểu thức chính quy (Regex) của Java Standard Library

Để kiểm tra ký tự đặc biệt một cách chính thống và không phụ thuộc thư viện ngoài, chúng ta sử dụng lớp `java.util.regex.Pattern` thuộc bộ thư viện chuẩn của Java.

- **Cơ sở lý thuyết:** Sử dụng biểu thức chính quy `[^a-zA-Z0-9]` để tìm kiếm bất kỳ ký tự nào **không phải** là chữ cái (a-z, A-Z) hoặc chữ số (0-9). Phương thức `Matcher.find()` là API chính thức từ Java 1.0, dùng để quét chuỗi và trả về `true` ngay khi tìm thấy ký tự đặc biệt đầu tiên (tối ưu hiệu năng).
- **Nguồn tài liệu tham khảo:** [Oracle Java SE Documentation - Pattern Class](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class StringUtils {

    // Định nghĩa Pattern: ^ nghĩa là phủ định, chấp nhận các ký tự ngoài a-z, A-Z, 0-9
    private static final Pattern SPECIAL_CHAR_PATTERN = Pattern.compile("[^a-zA-Z0-9]");

    /**
     * Kiểm tra chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không.
     * * @param input Chuỗi văn bản cần kiểm tra
     * @return true nếu chứa ít nhất 1 ký tự đặc biệt, false nếu null, rỗng hoặc chỉ chứa chữ và số.
     */
    public static boolean hasSpecialCharacters(String input) {
        if (input == null || input.trim().isEmpty()) {
            return false;
        }

        Matcher matcher = SPECIAL_CHAR_PATTERN.matcher(input);
        // find() kiểm tra xem có bất kỳ đoạn nào khớp với pattern không
        return matcher.find();
    }

    public static void main(String[] args) {
        // Kiểm thử các trường hợp
        System.out.println(hasSpecialCharacters("Java2026"));  // Output: false (Chỉ có chữ và số)
        System.out.println(hasSpecialCharacters("Hello@123")); // Output: true  (Chứa ký tự '@')
        System.out.println(hasSpecialCharacters("Code_Java")); // Output: true  (Chứa ký tự '_')
        System.out.println(hasSpecialCharacters("   "));       // Output: false (Chuỗi trống)
    }
}
```
