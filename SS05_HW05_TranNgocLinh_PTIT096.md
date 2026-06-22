# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

# 1. Ý đồ thiết kế quy trình 3 bước

Mục tiêu của quy trình là tránh việc AI nhảy thẳng vào viết code mà chưa đánh giá kiến trúc hệ thống.

Quy trình được chia thành 3 giai đoạn:

### Bước 1 – Multiple Options & Trade-offs

Yêu cầu AI phân tích nhiều thuật toán Rate Limiting khác nhau, so sánh ưu nhược điểm và lựa chọn giải pháp phù hợp.

Mục tiêu:

- Tránh chọn công nghệ theo cảm tính.
- Hiểu bản chất các thuật toán.
- Đưa ra quyết định có cơ sở.

---

### Bước 2 – What-if Distributed Scenario

Mô phỏng hệ thống thực tế chạy trên nhiều server.

Mục tiêu:

- Phát hiện vấn đề đồng bộ dữ liệu.
- Đánh giá khả năng mở rộng.
- Đề xuất Redis làm kho lưu trữ tập trung.

---

### Bước 3 – Chain-of-Thought Code Generation

Sau khi thống nhất kiến trúc, yêu cầu AI phân tích từng bước rồi mới sinh mã nguồn.

Mục tiêu:

- Giảm lỗi thiết kế.
- Tăng tính bảo trì.
- Bổ sung xử lý ngoại lệ và logging.

---

# 2. Prompt số 1 – Multiple Options & Trade-offs

```text
Hãy đóng vai trò Solution Architect chuyên thiết kế API Gateway quy mô lớn.

Bối cảnh:

Tôi đang xây dựng hệ thống SafePay API Gateway.

Yêu cầu nghiệp vụ:

- Mỗi API Key được phép tối đa 100 requests/phút.
- Nếu vượt giới hạn phải trả về HTTP 429.

Đừng viết code ngay.

Hãy thực hiện:

1. Đề xuất ít nhất 2 thuật toán Rate Limiting phổ biến:

   - Fixed Window Counter
   - Token Bucket

2. Mô tả nguyên lý hoạt động của từng thuật toán.

3. Tạo bảng Trade-offs so sánh:

   - Độ phức tạp
   - Hiệu năng
   - Độ chính xác
   - Khả năng mở rộng
   - Memory usage
   - Khả năng triển khai trong Java

4. Đề xuất thuật toán phù hợp nhất cho SafePay và giải thích lý do.
```

---

# Log Chat Bước 1

```text
AI:

Thuật toán 1: Fixed Window Counter

Nguyên lý:

- Chia thời gian thành các cửa sổ 1 phút.
- Mỗi request tăng biến đếm.
- Nếu vượt 100 thì từ chối.

Ưu điểm:

- Đơn giản.
- Nhanh.

Nhược điểm:

- Hiện tượng Burst ở ranh giới cửa sổ.

-----------------------------------

Thuật toán 2: Token Bucket

Nguyên lý:

- Bucket chứa tối đa 100 token.
- Request muốn đi qua phải lấy 1 token.
- Token được nạp dần theo thời gian.

Ưu điểm:

- Cho phép burst hợp lý.
- Mượt hơn Fixed Window.

Nhược điểm:

- Phức tạp hơn.

-----------------------------------

Bảng so sánh

+-------------------+---------------+--------------+
| Tiêu chí          | Fixed Window  | Token Bucket |
+-------------------+---------------+--------------+
| Dễ triển khai     | Cao           | Trung bình   |
| Hiệu năng         | Cao           | Cao          |
| Độ chính xác      | Trung bình    | Cao          |
| Chống Burst       | Kém           | Tốt          |
| Memory            | Thấp          | Thấp         |
| Scale             | Tốt           | Tốt          |
+-------------------+---------------+--------------+

Khuyến nghị:

Token Bucket phù hợp hơn cho SafePay.
```

---

# 3. Prompt số 2 – What-if Distributed Scenario

```text
Tiếp tục với phương án Token Bucket.

What-if Scenario:

Hệ thống hiện chạy trên 3 máy chủ:

Server A
Server B
Server C

Nếu mỗi server lưu biến đếm trong RAM cục bộ thì việc giới hạn tần suất sẽ sai lệch.

Hãy phân tích:

1. Tại sao Local Memory gây lỗi trong môi trường Distributed.

2. Những tình huống thực tế dẫn đến sai lệch.

3. Đề xuất thiết kế sử dụng Redis làm kho lưu trữ tập trung.

4. Mô tả kiến trúc bằng sơ đồ ASCII.

5. Giải thích Redis Atomic Operations giúp đảm bảo tính chính xác như thế nào.
```

---

# Log Chat Bước 2

```text
AI:

Vấn đề:

Client gửi request luân phiên:

Request 1 -> Server A
Request 2 -> Server B
Request 3 -> Server C

Mỗi server đều thấy:

Counter = 1

Trong khi thực tế:

Counter = 3

=> Rate Limit bị vô hiệu.

------------------------------------

Giải pháp:

Dùng Redis làm Shared Storage.

Mọi server đều ghi vào cùng một key.

Ví dụ:

rate_limit:apikey123

------------------------------------

Kiến trúc:

          +------------+
          | API Client |
          +-----+------+
                |
                v

+--------+ +--------+ +--------+
|Server A| |Server B| |Server C|
+----+---+ +----+---+ +----+---+
     \         |         /
      \        |        /
       \       |       /
        v      v      v

          +----------+
          |  Redis   |
          +----------+

------------------------------------

Redis Atomic Operations:

INCR

EXPIRE

được thực hiện nguyên tử.

Không xảy ra race condition.
```

---

# 4. Prompt số 3 – Code Generation with CoT

```text
Hãy đóng vai Senior Java Developer và Redis Architect.

Bối cảnh:

Tôi đang xây dựng SafePay API Gateway.

Yêu cầu:

- Rate Limit: 100 requests/phút/API Key.
- Chạy trên nhiều server.
- Redis là kho lưu trữ tập trung.

Đừng viết code ngay.

Hãy suy nghĩ theo Chain-of-Thought:

Bước 1:
Phân tích luồng request đi qua Gateway.

Bước 2:
Thiết kế key Redis.

Ví dụ:

rate_limit:{apiKey}

Bước 3:
Mô tả thuật toán kiểm tra giới hạn.

Bước 4:
Thiết kế cơ chế xử lý ngoại lệ khi Redis bị sập.

What-if:

Redis không phản hồi.

Hãy đề xuất cơ chế Fallback để bảo vệ hệ thống:

- Local temporary cache
hoặc
- Fail Closed
hoặc
- Fail Open

và giải thích Trade-off.

Bước 5:
Sinh mã nguồn Spring Boot sử dụng:

- Spring Data Redis
- @Service
- @Slf4j
- RedisTemplate

Yêu cầu:

- Trả về true/false.
- Ghi log đầy đủ.
- Xử lý exception.
- Có comment tiếng Việt.
```

---

# Log Chat Bước 3

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class RateLimiterService {

    private final RedisTemplate<String, String> redisTemplate;

    private static final int LIMIT = 100;

    private static final long WINDOW_SECONDS = 60;

    public boolean allowRequest(String apiKey) {

        String key = "rate_limit:" + apiKey;

        try {

            Long count =
                    redisTemplate.opsForValue().increment(key);

            if (count != null && count == 1) {

                redisTemplate.expire(
                        key,
                        WINDOW_SECONDS,
                        TimeUnit.SECONDS);
            }

            boolean allowed =
                    count != null && count <= LIMIT;

            if (!allowed) {

                log.warn(
                        "Rate limit exceeded for apiKey={}",
                        apiKey);
            }

            return allowed;

        } catch (Exception ex) {

            log.error(
                    "Redis unavailable. apiKey={}",
                    apiKey,
                    ex);

            /*
             * Fallback Strategy
             *
             * Fail Closed:
             * Từ chối request để bảo vệ hệ thống.
             */

            return false;
        }
    }
}
```

---

# Kết luận

Quy trình 3 bước giúp AI:

1. Đánh giá nhiều thuật toán trước khi lựa chọn.
2. Phân tích rủi ro khi triển khai trên hệ thống phân tán.
3. Sinh mã nguồn Spring Boot + Redis dựa trên phân tích kiến trúc đã được xác nhận.

Kết quả cuối cùng là một Rate Limiter phân tán có:

- Redis Shared Storage.
- Logging bằng @Slf4j.
- Xử lý ngoại lệ Redis.
- Cơ chế Fallback bảo vệ API Gateway.
- Đủ khả năng triển khai cho hệ thống SafePay thực tế.
