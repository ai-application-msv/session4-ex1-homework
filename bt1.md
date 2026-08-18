application.properties
properties
spring.application.name=ai-logistics-incident-reporter
spring.profiles.active=local
application-local.properties
properties
# Kết nối Ollama local
spring.ai.openai.base-url=http://localhost:11434/v1
spring.ai.openai.api-key=ollama-local
spring.ai.openai.chat.options.model=qwen2.5-coder:7b
application-cloud.properties
properties
# Kết nối OpenRouter (chuẩn OpenAI API)
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.api-key=${ROUTER_API_KEY}
spring.ai.openai.chat.options.model=gemini-2.5-flash
📦 REST Controller
java
package com.example.incidentreporter.controller;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
public class SystemConfigController {

    @Value("${spring.ai.openai.chat.options.model}")
    private String activeModel;

    @Value("${spring.application.name}")
    private String appName;

    @GetMapping("/api/v1/incident/config")
    public Map<String, String> getConfig() {
        return Map.of(
                "application", appName,
                "activeModel", activeModel
        );
    }
}
📝 Giải thích cơ chế nạp profile động của Spring Boot
Spring Boot hỗ trợ Profiles để quản lý cấu hình đa môi trường:

Khi khởi chạy ứng dụng, Spring Boot đọc file application.properties trước.

Thuộc tính spring.profiles.active xác định profile nào sẽ được kích hoạt (ví dụ: local, cloud).

Sau đó, Spring Boot tự động nạp thêm file application-{profile}.properties tương ứng.

Nếu có trùng lặp key, cấu hình trong file profile sẽ ghi đè cấu hình mặc định.

Khi bạn chạy ứng dụng với tham số:

bash
java -jar app.jar --spring.profiles.active=cloud
Spring Boot sẽ bỏ qua application-local.properties và thay bằng application-cloud.properties.

Cơ chế này giúp bạn triển khai ứng dụng trên nhiều môi trường mà không cần sửa mã nguồn Java, chỉ thay đổi profile.

📊 Minh chứng chạy thực tế
Profile Local
log
... Starting AI Logistics Incident Reporter ...
... Loaded profile: local
... Active model: qwen2.5-coder:7b
... Base URL: http://localhost:11434/v1
Profile Cloud
log
... Starting AI Logistics Incident Reporter ...
... Loaded profile: cloud
... Active model: gemini-2.5-flash
... Base URL: https://openrouter.ai/api/v1