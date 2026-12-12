# 🫁 Chest X-Ray Pneumonia Screening Web App

Ứng dụng web hỗ trợ sàng lọc và phát hiện dấu hiệu **Viêm phổi (Pneumonia)** từ ảnh chụp X-quang, trực quan hóa vùng nghi ngờ tổn thương giúp hỗ trợ quan sát nhanh.

🔗 **Trải nghiệm trực tiếp (Live Demo):**  [![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://rsna-pneumonia-xai.streamlit.app/)

---

## ✨ Tính năng chính của giao diện Web
- **Hỗ trợ đa định dạng ảnh:** Cho phép tải lên trực tiếp ảnh X-quang định dạng `PNG`, `JPG/JPEG` hoặc ảnh y tế `DICOM` (`.dcm`).
- **Ảnh mẫu tích hợp:** Có sẵn ảnh mẫu (Normal & Pneumonia) để người dùng trải nghiệm ngay mà không cần chuẩn bị ảnh.
- **Tùy chỉnh ngưỡng sàng lọc:** Thanh trượt điều chỉnh ngưỡng quyết định linh hoạt theo nhu cầu ưu tiên độ nhạy hoặc độ chính xác.
- **Kết quả trực quan:**
  - Hiển thị phân loại dự đoán (**Normal** / **Pneumonia**) kèm xác suất.
  - Hiển thị bản đồ nhiệt (heatmap) khoanh vùng khu vực phổi có dấu hiệu bất thường.

---

## 🛠️ Công nghệ sử dụng
- **Ngôn ngữ lập trình:** Python
- **Giao diện & Triển khai Web:** Streamlit, Streamlit Community Cloud
- **Nền tảng Deep Learning:** PyTorch, TorchVision
- **Xử lý ảnh & Dữ liệu y tế:** Pillow (PIL), NumPy, pydicom (hỗ trợ đọc và xử lý ảnh chuẩn DICOM)
- **Kiểm thử phần mềm:** pytest

---

## 🚀 Hướng dẫn sử dụng nhanh
1. Truy cập đường dẫn Live Demo ở trên.
2. Tải lên ảnh X-quang phổi của bạn hoặc chọn một ảnh mẫu có sẵn trên giao diện.
3. Điều chỉnh thanh ngưỡng ở thanh bên trái (Sidebar) nếu muốn.
4. Xem kết quả dự đoán và bản đồ vùng nghi ngờ hiển thị ngay trên màn hình.

---

> ⚠️ **Lưu ý:** Ứng dụng được xây dựng phục vụ mục đích nghiên cứu và hỗ trợ tham khảo, **không thay thế** cho chẩn đoán chuyên môn của bác sĩ.
