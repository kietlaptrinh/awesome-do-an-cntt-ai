# Awesome Đồ Án CNTT & Hệ Thống AI Thực Tế

Tổng hợp kiến trúc mẫu, tech stack chuẩn sản xuất và tài liệu tham khảo dành cho sinh viên CNTT khi xây dựng Đồ án Tốt nghiệp (ĐATN), Khóa luận và Nghiên cứu khoa học.

---

## 1. Kiến trúc hệ thống phổ biến cho Đồ án Tốt nghiệp

### A. Web Thương mại điện tử & Gợi ý AI (Python / Django / Next.js)
- **Backend:** FastAPI hoặc Django REST Framework, PostgreSQL, Redis cache.
- **AI Module:** Gợi ý thực đơn / sản phẩm theo chỉ số người dùng (BMI, TDEE, lịch sử tương tác) bằng Content-based & Collaborative Filtering.
- **Tham khảo:** Hệ thống Eat Clean tích hợp AI tính calo & gợi ý thực đơn thông minh — xem thêm tại [danh sách mã nguồn tham khảo](https://kietlaptrinh.com/san-pham/) hoặc chi tiết [Website Eat Clean AI](https://kietlaptrinh.com/san-pham/code-do-an-website-eat-clean-ai/).

### B. Hệ thống Quản lý Doanh nghiệp / Bán hàng (Java Spring Boot)
- **Backend:** Spring Boot 3, Spring Security (JWT), Spring Data JPA, MySQL.
- **Frontend:** React / Thymeleaf, phân quyền RBAC (Admin, Nhân viên, Khách hàng), xuất hóa đơn PDF & báo cáo doanh thu.
- **Tham khảo:** [Website bán thực phẩm sạch Java](https://kietlaptrinh.com/san-pham/do-an-website-ban-thuc-pham-sach-java/).

### C. Ứng dụng Di động đa nền tảng + Computer Vision (Flutter + FastAPI)
- **Mobile:** Flutter (BLoC / Riverpod), tích hợp thông báo đẩy Firebase.
- **Backend AI:** FastAPI phục vụ mô hình nhận diện khuôn mặt / trích xuất đặc trưng ảnh (InsightFace / YOLOv8) và tìm kiếm vector tương đồng.
- **Tham khảo:** [App tìm kiếm đồ thất lạc Flutter & FastAPI](https://kietlaptrinh.com/san-pham/app-quan-ly-do-that-lac-flutter-fastapi/) và [Hệ thống quản lý phòng Gym FaceID](https://kietlaptrinh.com/san-pham/he-thong-quan-ly-phong-gym-nhan-dien-khuon-mat-faceid/).

### D. Chatbot RAG Chống Ảo Giác (LLM + Vector DB)
- **Pipeline:** Chunking tài liệu PDF/báo cáo theo ngữ nghĩa -> Embedding -> Hybrid Search (BM25 + Dense Vector) -> Reranking -> Trả lời kèm trích dẫn nguồn.
- **Tham khảo:** [Chatbot RAG phân tích báo cáo](https://kietlaptrinh.com/san-pham/do-an-chatbot-phan-tich-bao-cao-rag-ai/).

---

## 2. Checklist chuẩn bị bảo vệ Đồ án
1. **Kiến trúc rõ ràng:** Có sơ đồ Use Case, ERD, Sequence Diagram và sơ đồ triển khai.
2. **Dữ liệu kiểm thử thực tế:** Dataset sạch, có kịch bản test API (Postman/Pytest) và đánh giá độ chính xác mô hình (Precision, Recall, F1, Latency).
3. **Báo cáo & Slide mạch lạc:** Tập trung vào bài toán, phương pháp giải quyết và kết quả thực nghiệm đo được.
4. Nếu cần tư vấn lộ trình kỹ thuật hoặc tối ưu mô hình, bạn có thể tham khảo thêm dịch vụ [hướng dẫn làm đồ án tốt nghiệp CNTT](https://kietlaptrinh.com/thue-lam-do-an-tot-nghiep-cntt-uy-tin/) và [bảng giá train mô hình AI](https://kietlaptrinh.com/bang-gia-train-mo-hinh-ai/).

---

## License
MIT
