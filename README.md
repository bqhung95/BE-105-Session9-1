stages:

&#x20; build\_app



build\_job:

&#x20; stage: build\_app

&#x20; script:

&#x20;   - ./gradlew clean build -x test





❌ Lỗi 1: Sai cú pháp khai báo mảng stages

stages phải là một mảng (array) các chuỗi, nhưng file đang khai báo

như một giá trị đơn (scalar). Thiếu dấu gạch ngang -.



→ GitLab CI báo lỗi: stages config should be an array of strings



❌ Lỗi 2: Thiếu khai báo image

GitLab Runner mặc định không có Java/JDK 17 và Gradle. Khi chạy

./gradlew clean build -x test sẽ báo:



text

./gradlew: not found

JAVA\_HOME is not set

❌ Lỗi 3 (bổ sung): Thiếu quyền thực thi cho gradlew

File gradlew thường không có quyền +x trong repo → cần chmod +x gradlew.

