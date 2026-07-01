# Dependencies + Plan B + Critical Path cho NOW Roadmap

Phạm vi NOW: giúp user hiểu CV yếu ở đâu, biết sửa gì trước, và thấy giá trị ngay trong phiên đầu tiên.

## 1. External Dependencies có thể giết dự án trong 30 ngày
| Dependency                                   | Worst-case scenario                                                                                                                          | Plan B deploy trong 7 ngày                                                                                                                                                      | Cost của Plan B                                                                                 |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **AI API access / rate limit / cost**        | API bị giới hạn, chi phí tăng, hoặc chất lượng phản hồi không ổn định khiến sản phẩm không thể trả feedback CV đủ nhanh và đủ tốt.           | Chuyển sang flow bán tự động: dùng prompt/rubric cố định, giới hạn số lượt phân tích miễn phí, cache kết quả, và có fallback sang model rẻ hơn cho phần phân loại lỗi đơn giản. | Feedback kém “thông minh” hơn, ít cá nhân hóa hơn, cần kiểm soát chất lượng thủ công nhiều hơn. |
| **CV parsing: PDF/DOCX extraction**          | CV upload lên nhưng hệ thống đọc sai layout, mất thông tin, sai thứ tự nội dung, làm kết quả phân tích không đáng tin.                       | Chỉ hỗ trợ 2 format ưu tiên: PDF text-based và DOCX. Nếu parse lỗi, yêu cầu user copy-paste nội dung CV vào form chuẩn.                                                         | UX xấu hơn, conversion upload → result có thể giảm, nhưng vẫn giữ được core value trong 7 ngày. |
| **Privacy / consent / data handling cho CV** | User hoặc đối tác không tin tưởng sản phẩm vì CV chứa dữ liệu cá nhân; thiếu consent rõ ràng có thể làm chậm launch hoặc gây rủi ro pháp lý. | Không lưu CV mặc định. Chỉ xử lý theo phiên, hiển thị thông báo consent ngắn, cho phép user xóa dữ liệu, và lưu tối thiểu metadata cần thiết.                                   | Khó cá nhân hóa dài hạn, khó tạo lịch sử cải thiện CV, analytics bị giới hạn.                   |

## 2. Critical Path cho NOW
| #     | Task                                                                         | Blocking task khác? | Ghi chú                                             |
| ----- | ---------------------------------------------------------------------------- | ------------------- | --------------------------------------------------- |
| **1** | Chốt rubric đánh giá CV: nội dung, cấu trúc, keyword, thành tích, độ rõ ràng | **Có**              | Block toàn bộ logic phân tích và lộ trình cải thiện |
| **2** | Thiết kế flow user đầu tiên: upload CV → nhận điểm yếu → nhận ưu tiên sửa    | **Có**              | Block UX và tracking activation                     |
| **3** | Xây dựng CV parsing tối thiểu cho PDF/DOCX/copy-paste                        | **Có**              | Block phân tích CV thực tế                          |
| **4** | Tạo logic phân tích CV dựa trên rubric                                       | **Có**              | Phụ thuộc task 1 và 3                               |
| **5** | Tạo logic xếp ưu tiên cải thiện: sửa gì trước, vì sao                        | **Có**              | Phụ thuộc task 4                                    |
| **6** | Hiển thị kết quả thành report dễ hiểu cho user                               | Không               | Phụ thuộc task 2 và 5                               |
| **7** | Tracking: completion rate, conversion, NPS/return trong 7 ngày               | Không               | Cần để đo OKR                                       |

## 3. Critical Path đơn giản
[1. Rubric đánh giá CV]
          ↓
[3. CV parsing tối thiểu]
          ↓
[4. Logic phân tích CV]
          ↓
[5. Logic ưu tiên cải thiện]
          ↓
[6. Report kết quả cho user]
          ↓
[7. Tracking OKR]