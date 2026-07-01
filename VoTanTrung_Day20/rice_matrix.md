# RICE Matrix - Career Platform

## Bối cảnh

Career Platform là nền tảng trực tuyến hỗ trợ sinh viên năm cuối đại học hoặc mới ra trường trong việc tìm hiểu thị trường việc làm, cải thiện CV, tìm công việc phù hợp và luyện phỏng vấn.

## RICE Scoring

Ghi chú: Điểm RICE bên dưới là ước lượng sản phẩm dựa trên thông tin hiện có. Nếu cần nộp như dữ liệu thật, các con số cần được xác nhận bằng user research, analytics hoặc benchmark nội bộ.

Công thức:

`RICE = Reach x Impact x Confidence / Effort`

| # | Initiative | Reach | Impact | Confidence | Effort | RICE | Rationale |
|---|---|---:|---:|---:|---:|---:|---|
| 1 | Phân tích CV | 80 | 3 | 0.75 | 4 | 45.0 | CV là điểm đầu vào chính của sinh viên khi ứng tuyển. Tính năng này có thể tạo giá trị nhanh và làm nền dữ liệu cho các tính năng tiếp theo. |
| 2 | Auto matching công việc | 65 | 3 | 0.60 | 6 | 19.5 | Giá trị cao nhưng cần dữ liệu việc làm, mapping kỹ năng và logic matching tốt nên effort/rủi ro cao hơn. |
| 3 | Hướng dẫn phỏng vấn | 70 | 2 | 0.70 | 3 | 32.7 | Có thể triển khai nhanh với bộ câu hỏi phổ biến và hướng dẫn trả lời theo ngành/vị trí. |
| 4 | Đánh giá câu trả lời phỏng vấn | 55 | 3 | 0.65 | 5 | 21.5 | Là trọng tâm OKR quý này. Giá trị cao nhưng cần benchmark chất lượng để tránh phản hồi không sát thực tế. |
| 5 | Lộ trình cải thiện CV | 60 | 2 | 0.70 | 4 | 21.0 | Giúp biến phân tích CV thành kế hoạch hành động, nhưng cần liên kết với kỹ năng và mục tiêu nghề nghiệp của người dùng. |

## Thứ tự ưu tiên

1. Phân tích CV
2. Hướng dẫn phỏng vấn
3. Đánh giá câu trả lời phỏng vấn
4. Lộ trình cải thiện CV
5. Auto matching công việc

## 2x2 Value-Effort

| Nhóm | Tính năng |
|---|---|
| Giá trị cao / effort thấp | Phân tích CV; Hướng dẫn phỏng vấn |
| Giá trị cao / effort cao | Đánh giá câu trả lời phỏng vấn; Auto matching công việc |
| Giá trị trung bình / effort thấp-vừa | Lộ trình cải thiện CV |
| Giá trị thấp / effort cao | Chưa chọn cho MVP |

## Cần xác nhận thêm

- Reach hiện là ước lượng tương đối, chưa phải số user thật.
- Impact dùng thang 1-3.
- Confidence dùng tỉ lệ 0-1.
- Effort dùng thang tương đối theo độ phức tạp triển khai.
