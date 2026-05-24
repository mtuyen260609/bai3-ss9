Parameterized logging dùng cú pháp `{}` tối ưu hơn nối chuỗi bằng toán tử `+` vì chuỗi log chỉ được định dạng khi level log tương ứng được bật.

Nếu dùng:

```java
logger.info("Bắt đầu cập nhật kho cho SP: " + productId + ", SL: " + qty);
```

Java vẫn phải thực hiện phép nối chuỗi trước khi gọi `info()`, dù log level `INFO` có thể đang bị tắt. Điều này làm tốn CPU và tạo thêm object không cần thiết.

Khi dùng:

```java
log.info("Bắt đầu cập nhật kho cho SP: {}, SL: {}", productId, qty);
```

Logger nhận message template và tham số riêng biệt. Nếu log level không được bật, logger có thể bỏ qua việc format message, nhờ đó giảm chi phí xử lý và cấp phát bộ nhớ. Kết hợp `@Slf4j` của Lombok cũng giúp tự động sinh logger đúng class, tránh copy-paste sai nguồn log và làm code gọn hơn.
