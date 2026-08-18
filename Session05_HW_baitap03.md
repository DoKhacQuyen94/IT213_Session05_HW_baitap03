# BÀI 3: Đọc hiểu & Dò lỗi - Lập trình phòng thủ chống ảo tưởng tham số

**1. Phân tích các lỗi logic và điểm yếu**

Dưới góc độ Lập trình phòng thủ (Defensive Programming), đoạn mã của lập trình viên tập sự có các lỗ hổng chí mạng sau khi tích hợp với LLM:
- **Lỗ hổng NullPointerException (NPE):** LLM hoàn toàn có thể không thu thập đủ thông tin từ người dùng (ví dụ: khách chỉ nói "Tôi muốn đặt phòng") nhưng vẫn cố tình kích hoạt Tool do thiết lập prompt chưa đủ chặt. Lúc này, các tham số `checkIn`, `checkOut` truyền vào sẽ nhận giá trị `null`. Việc gọi `LocalDate.parse(null)` lập tức quăng NullPointerException.
- **Lỗ hổng định dạng (DateTimeParseException):** Không có bất kỳ bước kiểm tra chuỗi đầu vào nào trước khi parse. Nếu LLM bị "ảo tưởng" hoặc khách hàng dùng sai format, LLM có thể truyền chuỗi ngày sai chuẩn (ví dụ "15/07/2026"). Hàm `LocalDate.parse()` sẽ ném DateTimeParseException và gây sập luồng.
- **Thiết kế chữ ký phương thức rời rạc:** Dùng các tham số kiểu `String` thô, rời rạc khiến Spring AI sinh ra một JSON Schema cho LLM thiếu chặt chẽ. Cấu trúc này làm LLM khó nắm bắt tính kết dính (cohesion) của một request đặt phòng toàn vẹn.
- **Xử lý ngoại lệ (Exception Handling) làm gián đoạn hội thoại:** Ném `IllegalArgumentException` khi dữ liệu sai logic (start > end) là một sai lầm nghiêm trọng trong bối cảnh AI. Khi Exception xảy ra ở tầng Tool, framework sẽ ném lỗi thẳng lên HTTP response, ngắt kết nối với AI (HTTP 500). AI sẽ không có cơ hội nhận thông báo lỗi để hiểu rằng nó truyền sai tham số và cần phải phản hồi lại, hỏi lại người dùng để sửa chữa.

**2. Giải trình giải pháp validate dữ liệu phòng thủ**

Để khắc phục, chúng ta thay đổi tư duy: "Lỗi dữ liệu đầu vào của Tool không phải là System Exception, mà là Message phản hồi cho LLM".
- **Gói gọn tham số bằng Record:** Thay thế các tham số rời rạc bằng một class Java Record `RoomCheckRequest` và `RoomCheckResponse`. Điều này giúp Spring AI đọc cấu trúc thông qua Reflection và tự động build một chuẩn JSON Schema đẹp, rõ ràng để cấu hình cho LLM.
- **Validate phòng thủ nhiều lớp không sinh Exception (Fail-Safe):** 
  - *Kiểm tra rỗng (Null/Blank):* Chặn ngay từ cửa. Nếu tham số thiếu, trả về object Response kèm `isSuccess = false` và lời nhắn "Bạn truyền thiếu thông tin...".
  - *Kiểm tra Regex:* Sử dụng Regex (ví dụ `^\d{4}-\d{2}-\d{2}$`) để xác thực cú pháp chuỗi ngày trước khi parse. Bước này giúp chặn đứng 100% rủi ro từ DateTimeParseException.
  - *Kiểm tra logic nghiệp vụ:* Nếu vượt qua parse an toàn, tiếp tục kiểm tra `isAfter()`. Nếu sai, cũng chỉ trả về thông báo mô tả lỗi cho LLM.
- LLM sẽ nhận được message trả về (báo lỗi format, thiếu ngày...), từ đó tự động phản hồi lại người dùng: "Dạ, anh/chị cung cấp giúp em ngày trả phòng ạ..." thay vì ứng dụng bị crash.

**3. Mã nguồn Java sau khi refactor thành công**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Description;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.function.Function;

@Service
public class BookingService {

    // Record Request đóng gói dữ liệu đầu vào để sinh JSON Schema chặt chẽ
    public record RoomCheckRequest(
            String checkIn,
            String checkOut,
            String roomType
    ) {}

    // Record Response đóng gói dữ liệu đầu ra an toàn
    public record RoomCheckResponse(
            boolean isSuccess,
            boolean isAvailable,
            double pricePerNight,
            String message
    ) {}

    @Bean
    @Description("Kiểm tra phòng trống khách sạn. Tham số checkIn và checkOut bắt buộc định dạng yyyy-MM-dd.")
    public Function<RoomCheckRequest, RoomCheckResponse> getRoomAvailability() {
        return request -> {
            // 1. Kiểm tra Null hoặc chuỗi rỗng
            if (request.checkIn() == null || request.checkIn().trim().isEmpty() ||
                request.checkOut() == null || request.checkOut().trim().isEmpty() ||
                request.roomType() == null || request.roomType().trim().isEmpty()) {
                return new RoomCheckResponse(false, false, 0.0,
                        "Lỗi: Thiếu thông tin bắt buộc. Hãy yêu cầu khách hàng cung cấp đầy đủ ngày nhận, ngày trả và loại phòng.");
            }

            // 2. Phân tích phòng thủ bằng Regex (Chặn lỗi Format)
            String dateRegex = "^\\d{4}-\\d{2}-\\d{2}$";
            if (!request.checkIn().matches(dateRegex) || !request.checkOut().matches(dateRegex)) {
                return new RoomCheckResponse(false, false, 0.0,
                        "Lỗi: Định dạng ngày không hợp lệ. Hãy chuyển đổi ngày sang đúng định dạng yyyy-MM-dd.");
            }

            try {
                // 3. Parse ngày an toàn 
                LocalDate start = LocalDate.parse(request.checkIn());
                LocalDate end = LocalDate.parse(request.checkOut());

                // 4. Kiểm tra logic nghiệp vụ thời gian
                if (start.isAfter(end)) {
                    return new RoomCheckResponse(false, false, 0.0,
                            "Lỗi: Ngày nhận phòng đang ở sau ngày trả phòng. Hãy kiểm tra lại lịch trình với khách.");
                }

                // 5. Logic xử lý nghiệp vụ thành công
                boolean isAvailable = "Deluxe".equalsIgnoreCase(request.roomType());
                double price = isAvailable ? 1500000.0 : 0.0;
                String msg = isAvailable ? "Tuyệt vời, vẫn còn phòng trống!" : "Rất tiếc, loại phòng này đã hết.";

                return new RoomCheckResponse(true, isAvailable, price, msg);

            } catch (DateTimeParseException e) {
                // Đề phòng trường hợp Regex qua lọt ngày không tồn tại (vd: 30-02)
                return new RoomCheckResponse(false, false, 0.0,
                        "Lỗi: Ngày tháng không hợp lệ hoặc không tồn tại. Hãy hỏi lại khách hàng.");
            }
        };
    }
}
```
