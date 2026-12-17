# Bài tập 1 (SS06): Thiết lập Eureka Server (Trạm điều hướng y tế)

## Nội dung chính
- Khởi tạo dự án `medical-discovery-server` sử dụng `spring-cloud-starter-netflix-eureka-server` và annotation `@EnableEurekaServer`.
- Cấu hình chạy độc lập trên port `8761` (`register-with-eureka=false`, `fetch-registry=false`).

## Cách chạy và kiểm tra
```bash
cd medical-discovery-server
mvn spring-boot:run
```
Mở trình duyệt truy cập http://localhost:8761 để kiểm tra giao diện Eureka Dashboard sẵn sàng nhận đăng ký từ các dịch vụ y tế (`patient-service`, `doctor-service`, `appointment-service`).
