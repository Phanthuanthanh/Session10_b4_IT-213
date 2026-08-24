# BÀI 4: GIÁM SÁT CHI PHÍ & PHÂN TÍCH LATENCY

## 1. Cơ chế tính toán chi phí (Token & Cost Tracking) trên Langfuse

### a. Cơ chế Langfuse tự động đếm token từ cuộc gọi Spring AI
- Spring AI tích hợp với Micrometer Observation để thu thập thông tin telemetry từ mỗi cuộc gọi `ChatModel`. Khi nhận phản hồi từ LLM, Spring AI đóng gói thông tin token vào đối tượng `Usage` (gồm `promptTokens`, `completionTokens`, và `totalTokens`) nằm trong `ChatResponseMetadata`.
- Các dữ liệu này được tự động chuyển đổi sang các thuộc tính tiêu chuẩn của OpenTelemetry GenAI Semantic Conventions như `gen_ai.usage.input_tokens` và `gen_ai.usage.output_tokens`.
- Khi Langfuse nhận các span này từ OTel Exporter, nó phân tích và lưu trữ các trường dữ liệu token để hiển thị trên Dashboard.

### b. Thiết lập bảng giá Model tùy chỉnh (Custom Model Prices) trên Langfuse Dashboard
- Để Langfuse tự động tính toán chi phí và so sánh giữa Gemini-2.5-Flash và DeepSeek-V3, thực hiện cấu hình như sau trên Dashboard:
  1. Vào mục **Settings** -> chọn **Models**.
  2. Nhấn nút **+ Add Model** để tạo cấu hình giá mới.
  3. Nhập tên định danh chính xác của model nhận diện qua telemetry (ví dụ: `gemini-2.5-flash` hoặc `deepseek-v3`). Langfuse sử dụng trường này để khớp tên bằng Regex.
  4. Chọn đơn vị đo lường là **Tokens**.
  5. Thiết lập đơn giá cho **Input** và **Output** trên mỗi 1,000,000 tokens (hoặc 1,000 tokens tùy cấu hình hiển thị).
  6. Lưu cấu hình. Từ thời điểm này, mỗi trace tương ứng với model đó sẽ được nhân số token thực tế với đơn giá đã thiết lập để tính cột `Cost`.

---

## 2. Hướng dẫn phân tích biểu đồ Latency trên Langfuse để xác định bottleneck RAG

### a. Cấu trúc Trace của cuộc gọi RAG
- Một trace RAG bao gồm tổng thời gian thực thi (Latency) và được phân rã thành các span/generation con:
  - **Span (Retrieval)**: Thời gian truy vấn Vector DB để lấy dữ liệu ngữ cảnh.
  - **Generation (LLM Call)**: Thời gian LLM xử lý prompt và sinh nội dung phản hồi.

### b. Xác định Bottleneck trên biểu đồ Latency
- Khi quan sát dòng thời gian (Timeline View / Flame Graph) của một Trace trên Langfuse:
  - Nếu span **Retrieval** chiếm phần lớn tổng thời lượng Trace (ví dụ: Retrieval mất 3.5 giây trong khi LLM Generation chỉ mất 0.5 giây), bottleneck nằm ở bước Vector DB. Cần tối ưu hóa index, giảm số lượng metadata filtering phức tạp, hoặc kiểm tra kết nối mạng giữa ứng dụng và Vector DB.
  - Nếu span **Generation** chiếm phần lớn tổng thời lượng Trace (ví dụ: Retrieval chỉ mất 0.1 giây trong khi LLM Generation mất tới 5 giây), bottleneck nằm ở bước sinh văn bản của LLM. Cần bật tính năng streaming, tối ưu hóa giảm bớt số lượng Output token mong muốn, hoặc chuyển sang model có tốc độ sinh token nhanh hơn (như Gemini-2.5-Flash).

---

## 3. Mã nguồn Java gửi token usage thủ công sang Langfuse

### Cách 1: Tự động ghi nhận thông qua cơ chế Wrapper ChatModel của Spring AI
```java
package com.rikkeipay.ai.config;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.metadata.ChatResponseMetadata;
import org.springframework.ai.chat.metadata.DefaultUsage;
import org.springframework.ai.chat.metadata.Usage;

public class CustomModelChatModel implements ChatModel {

    private final ChatModel delegate;

    public CustomModelChatModel(ChatModel delegate) {
        this.delegate = delegate;
    }

    @Override
    public ChatResponse call(Prompt prompt) {
        ChatResponse originalResponse = delegate.call(prompt);

        int inputTokens = estimateInputTokens(prompt.getContents());
        int outputTokens = estimateOutputTokens(originalResponse.getResult().getOutput().getContent());
        int totalTokens = inputTokens + outputTokens;

        Usage customUsage = new DefaultUsage(inputTokens, outputTokens, totalTokens);

        ChatResponseMetadata customMetadata = ChatResponseMetadata.builder()
                .usage(customUsage)
                .build();

        return new ChatResponse(originalResponse.getResults(), customMetadata);
    }

    private int estimateInputTokens(String text) {
        return text == null ? 0 : text.length() / 4; 
    }

    private int estimateOutputTokens(String text) {
        return text == null ? 0 : text.length() / 4;
    }
}
```

### Cách 2: Sử dụng trực tiếp API OpenTelemetry để đẩy thủ công các Span thuộc tính sang Langfuse
```java
package com.rikkeipay.ai.telemetry;

import io.opentelemetry.api.GlobalOpenTelemetry;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.context.Scope;

public class ManualTelemetryLogger {

    private static final Tracer tracer = GlobalOpenTelemetry.getTracer("custom-llm-service");

    public String callCustomModel(String prompt) {
        Span span = tracer.spanBuilder("custom-llm-generation")
                .setAttribute("gen_ai.system", "custom_provider")
                .setAttribute("gen_ai.model", "my-custom-model-v1")
                .startSpan();

        try (Scope scope = span.makeCurrent()) {
            String response = executeHttpCall(prompt);

            int inputTokens = prompt.length() / 4;
            int outputTokens = response.length() / 4;

            span.setAttribute("gen_ai.usage.input_tokens", inputTokens);
            span.setAttribute("gen_ai.usage.output_tokens", outputTokens);
            span.setAttribute("gen_ai.usage.total_tokens", inputTokens + outputTokens);
            span.setAttribute("gen_ai.usage.cost", (inputTokens * 0.000002) + (outputTokens * 0.000008));

            return response;
        } catch (Exception e) {
            span.recordException(e);
            throw e;
        } finally {
            span.end();
        }
    }

    private String executeHttpCall(String prompt) {
        return "Kết quả trả về từ Custom LLM.";
    }
}
```
