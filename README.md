# 🩺 CDC Diabetes Health Indicators Analysis

[![Language](https://img.shields.io/badge/Language-R-blue.svg)](https://www.r-project.org/)
[![Topic](https://img.shields.io/badge/Domain-Data%20Science-green.svg)]()
[![Dataset](https://img.shields.io/badge/Dataset-CDC%20Health-orange.svg)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

## 📌 Tổng quan dự án
Dự án này thực hiện phân tích chuyên sâu trên bộ dữ liệu **CDC Diabetes Health Indicators** với quy mô **253,680 bản ghi**. Mục tiêu cốt lõi là khai phá các yếu tố hành vi và chỉ số sức khỏe (như BMI, hút thuốc, thói quen ăn uống) có ảnh hưởng mạnh nhất đến nguy cơ mắc bệnh tiểu đường, từ đó xây dựng các mô hình dự báo sơ bộ dựa trên nền tảng thống kê.

## 📊 Dữ liệu (Dataset)
Dữ liệu được trích xuất từ Hệ thống giám sát yếu tố rủi ro hành vi (BRFSS) của CDC năm 2015.
- **Quy mô:** 253,680 dòng, 22 biến số (biến mục tiêu: `Diabetes_012`).
- **Lưu ý:** Thư mục `data/` được đưa vào `.gitignore` do dung lượng lớn. - **Lưu ý:** Thư mục `data/` được đưa vào `.gitignore` do dung lượng lớn. Bạn có thể tải bộ dữ liệu gốc (253.680 bản ghi) trực tiếp tại đây: [Kaggle - CDC Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset).

## 🛠 Công cụ và Thư viện
Dự án được xây dựng hoàn toàn bằng ngôn ngữ **R** với các thư viện chuyên dụng cho khoa học dữ liệu:
- **Tidyverse (ggplot2, dplyr):** Xử lý dữ liệu và trực quan hóa sinh động.
- **Caret:** Thiết lập quy trình huấn luyện và đánh giá mô hình.
- **Corrplot:** Phân tích ma trận tương quan giữa các biến sức khỏe.
- **R Markdown:** Xuất báo cáo tự động định dạng PDF/HTML.

## 📁 Cấu trúc thư mục
```text
├── data/                    # Chứa tập dữ liệu thô (Local only)
├── scripts/                 # (Tùy chọn) Chứa các hàm hỗ trợ
├── CDC_Diabetes_Analysis.Rmd  # File mã nguồn chính chứa Code & Giải thích
├── CDC_Diabetes_Analysis.pdf  # Báo cáo kết quả phân tích hoàn chỉnh
├── requirements.txt         # Danh sách các thư viện cần cài đặt
└── README.md                # Tài liệu hướng dẫn dự án
