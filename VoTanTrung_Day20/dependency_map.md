# Dependency Map + Critical Path - Career Platform

## Phạm vi sản phẩm

Career Platform là nền tảng trực tuyến giúp sinh viên năm cuối hoặc mới ra trường:

- Phân tích CV.
- Hiểu thị trường việc làm và kỹ năng cần thiết.
- Tìm công việc phù hợp.
- Luyện và cải thiện cách trả lời phỏng vấn.

## Các dependency chính

| Dependency | Type | Impact | Risk | Mitigation |
|---|---|---|---|---|
| AI/provider bên ngoài | Technical / Vendor | Ảnh hưởng đến phân tích CV, hướng dẫn phỏng vấn và đánh giá câu trả lời | Hệ thống phụ thuộc vào chất lượng, giá và độ ổn định của provider | Thiết kế provider abstraction, log kết quả, có fallback prompt/model khi cần |
| Chất lượng benchmark phỏng vấn | Product / Quality | Quyết định việc feedback có sát thực tế hay không | Nếu benchmark yếu, tính năng đánh giá câu trả lời có thể đưa lời khuyên sai | Tạo rubric nội bộ, test trên nhiều loại câu trả lời, review thủ công một phần kết quả |
| Chi phí duy trì | Business / Operations | Ảnh hưởng khả năng deploy và scale | Chi phí AI tăng khi user dùng nhiều CV/interview feedback | Giới hạn số lần sử dụng ở MVP, cache kết quả, ưu tiên luồng có giá trị cao |

## Dependency Map

```mermaid
flowchart LR
    A[User CV/Profile] --> B[CV Analysis]
    B --> C[Skill Gap]
    C --> D[Interview Guidance]
    D --> E[Interview Answer Evaluation]
    E --> F[Improvement Roadmap]
    C --> G[Job Matching]

    H[AI Provider] --> B
    H --> D
    H --> E

    I[Interview Benchmark] --> E
    J[Cost Control] --> H
```

## Critical Path

1. Xác định rubric đánh giá câu trả lời phỏng vấn.
2. Tạo benchmark gồm câu hỏi, câu trả lời mẫu và tiêu chí chấm.
3. Xây luồng MVP: CV/profile -> câu hỏi phỏng vấn -> user answer -> feedback.
4. Chạy benchmark và điều chỉnh prompt/rubric.
5. Deploy hệ thống ban đầu.
6. Theo dõi chi phí và chất lượng provider.

## Plan B

Nếu phần đánh giá câu trả lời phỏng vấn chưa đủ chất lượng để deploy rộng:

- Deploy bản MVP với chế độ guided interview: hệ thống gợi ý cấu trúc trả lời và câu hỏi tiếp theo.
- Giới hạn phần chấm điểm thành feedback định tính thay vì score tuyệt đối.
- Thu thập thêm câu trả lời thật để cải thiện benchmark.

## Rủi ro chính

Rủi ro lớn nhất là tính năng phỏng vấn không sát với thực tế. Vì vậy, critical path cần đặt benchmark và rubric trước khi scale tính năng đánh giá.
