# OKRs - Career Platform

## Objective của quý

Benchmark được tính năng "Đánh giá câu trả lời phỏng vấn" và deploy được hệ thống Career Platform ban đầu.

## Key Results

| KR | Metric | Target | Vì sao quan trọng |
|---|---|---|---|
| KR1 | Benchmark dataset | Tạo bộ benchmark gồm tối thiểu 30 câu hỏi phỏng vấn và câu trả lời mẫu/kém/tốt | Cần có bộ test để đánh giá hệ thống có phản hồi ổn định và sát thực tế không |
| KR2 | Evaluation quality | Đạt tối thiểu 70% kết quả đánh giá được chấp nhận theo rubric nội bộ | Giảm rủi ro tính năng phản hồi sai hoặc không hữu ích cho người dùng |
| KR3 | Deployment | Deploy được phiên bản MVP có luồng CV -> phỏng vấn -> feedback | Đảm bảo sản phẩm có thể được demo và test end-to-end |

## Supporting Metrics

| Metric | Định nghĩa |
|---|---|
| Interview answer completion rate | Tỉ lệ user hoàn thành việc nhập câu trả lời phỏng vấn và nhận feedback |
| Feedback usefulness rate | Tỉ lệ feedback được user đánh giá là hữu ích |
| CV analysis completion rate | Tỉ lệ user hoàn thành luồng phân tích CV |
| Deploy stability | Hệ thống có thể truy cập và chạy luồng chính không lỗi nghiêm trọng |

## Rủi ro cần theo dõi

- Phản hồi phỏng vấn không sát với thực tế tuyển dụng.
- Chất lượng phụ thuộc vào provider bên ngoài.
- Chi phí duy trì tăng khi user sử dụng nhiều tính năng AI.

## Cần xác nhận thêm

- Cần xác nhận target chính thức cho KR2 nếu giảng viên yêu cầu số liệu khác.
- Cần xác nhận ngành/vai trò phỏng vấn ưu tiên để tạo benchmark sát hơn.
