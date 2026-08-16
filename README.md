# BÀI 1: PHÂN TÍCH & LỰA CHỌN — CẤU HÌNH ĐA MÔI TRƯỜNG (PROFILES)

## 1. PHƯƠNG ÁN TỐI ƯU NHẤT

Phương án tối ưu nhất là: PHƯƠNG ÁN B

### Cấu hình chi tiết:

1. File application-local.properties:
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b

2. File application-cloud.properties:
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash

3. File application.properties:
spring.profiles.active=local

---

## 2. GIẢI THÍCH LÝ DO LỰA CHỌN PHƯƠNG ÁN B

### a. Cơ chế hoạt động chuẩn của Spring Profiles
- Spring Boot hỗ trợ cơ chế nạp file cấu hình theo profile dựa trên quy ước đặt tên: application-{profile}.properties.
- Khi một profile được kích hoạt (ví dụ active profile là "local" hoặc "cloud"), Spring Boot sẽ tự động nạp file application.properties gốc cùng với file cấu hình riêng tương ứng (application-local.properties hoặc application-cloud.properties).
- Nhờ cơ chế này, cấu hình của từng môi trường được cô lập hoàn toàn. Khi chạy profile local, các thuộc tính của OpenAI/Cloud hoàn toàn không được nạp vào Environment. Ngược lại, khi chạy profile cloud, các thuộc tính của Ollama/Local sẽ không được kích hoạt.

### b. Tính đóng gói và phân tách mối quan tâm (Encapsulation & Separation of Concerns)
- Mỗi môi trường (Local / Staging / Production) có mục đích sử dụng và các tham số kỹ thuật riêng biệt (URL, Model Name, API Key, Timeout, Retry).
- Tách thành các file độc lập giúp cấu hình rõ ràng, tránh nguy cơ ghi đè nhầm lẫn thông số giữa các môi trường, dễ dàng mở rộng thêm các profile khác (như test, staging, prod) mà không làm ảnh hưởng đến cấu hình hiện có.

### c. Tính dễ bảo trì và an toàn triển khai (Maintainability & Safety)
- Ở môi trường Local: Lập trình viên chạy ứng dụng hoàn toàn không cần biến môi trường OPENROUTER_API_KEY. Ứng dụng khởi động bình thường mà không phát sinh lỗi.
- Ở môi trường Cloud / CI/CD: DevOps chỉ cần truyền tham số kích hoạt profile (ví dụ: --spring.profiles.active=cloud hoặc biến môi trường SPRING_PROFILES_ACTIVE=cloud) và cung cấp biến OPENROUTER_API_KEY. Không cần chỉnh sửa bất kỳ dòng mã nguồn Java nào hay sửa đổi nội dung file cấu hình.

---

## 3. PHÂN TÍCH NHƯỢC ĐIỂM VÀ LỖI KỸ THUẬT CỦA CÁC PHƯƠNG ÁN CÒN LẠI

### a. Phương án A: Gộp chung toàn bộ cấu hình vào file application.properties

- Lỗi xung đột Bean (NoUniqueBeanDefinitionException / Bean Conflict):
  Khi cả hai nhóm thuộc tính "spring.ai.ollama.*" và "spring.ai.openai.*" cùng được khai báo đầy đủ trong một file application.properties, cơ chế Auto-Configuration của Spring AI sẽ phát hiện cả hai starter và tiến hành khởi tạo đồng thời cả 2 bean: OllamaChatModel và OpenAiChatModel. Nếu trong mã nguồn Java inject interface chung ChatModel hoặc ChatClient.Builder mà không chỉ định @Qualifier hoặc @Primary, ứng dụng sẽ báo lỗi xung đột bean ngay khi khởi động.

- Lỗi thiếu biến môi trường tại Local (Missing Environment Variable):
  File application.properties chứa placeholder "${OPENROUTER_API_KEY}". Khi lập trình viên chạy ứng dụng ở máy local mà chưa thiết lập biến môi trường này, Spring Boot sẽ ném ngoại lệ (IllegalArgumentException: Could not resolve placeholder 'OPENROUTER_API_KEY') và dừng khởi động ứng dụng, dù mục đích đang là chạy local với Ollama.

- Vi phạm nguyên tắc phân tách môi trường:
  Gộp chung tất cả thông số vào một file duy nhất làm mất đi tính linh hoạt của Spring Profiles, gây khó khăn cho việc quản lý cấu hình khi hệ thống mở rộng.

### b. Phương án C: Tự thiết lập key cấu hình riêng

- Cấu hình sai chuẩn Spring AI Auto-Configuration:
  Các key như "spring.ai.active-model-type", "spring.ai.ollama.url", "spring.ai.openai.url" là các key tự đặt, hoàn toàn không nằm trong danh mục thuộc tính chuẩn mà Spring AI hỗ trợ (chuẩn của Spring AI là: spring.ai.ollama.base-url, spring.ai.openai.base-url, spring.ai.openai.api-key,...).

- Mất khả năng tự động cấu hình (Auto-configuration failure):
  Do các key không khớp với cấu hình chuẩn, Spring AI sẽ không tự động nhận diện và không khởi tạo bất kỳ bean ChatModel nào.

- Vi phạm yêu cầu không sửa đổi mã nguồn Java:
  Để ứng dụng có thể chạy được với Phương án C, lập trình viên buộc phải viết mã nguồn Java thủ công (sử dụng @Configuration, @Value đọc từng key, tự viết logic if/else để khởi tạo bean ChatModel bằng tay). Điều này vi phạm trực tiếp yêu cầu đề bài: "chuyển đổi linh hoạt giữa hai môi trường thông qua cấu hình properties mà không cần sửa đổi bất kỳ dòng mã nguồn Java nào".
