# Base image JRE 17 gọn nhẹ (Alpine)
FROM eclipse-temurin:17-jre-alpine

# Thư mục làm việc mặc định trong container
WORKDIR /app

# Sao chép file JAR đã build sẵn (./gradlew bootJar) vào container với tên app.jar
COPY build/libs/notification-service-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8084

# Khởi chạy ứng dụng bằng Exec Form
ENTRYPOINT ["java", "-jar", "app.jar"]
