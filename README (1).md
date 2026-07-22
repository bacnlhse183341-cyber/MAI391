# Ứng Dụng Phân Tích Thành Phần Chính (PCA) Trong Nhận Dạng Khuôn Mặt

![PCA Banner](https://img.shields.io/badge/Machine_Learning-PCA-blue.svg) ![Dataset](https://img.shields.io/badge/Dataset-Olivetti_Faces-brightgreen.svg) ![Algorithm](https://img.shields.io/badge/Algorithm-SVM-orange.svg)

Đồ án môn học **MAI391**
**Sinh viên thực hiện:** Nguyễn Lê Hoài Bắc (MSSV: SE183341)

---

## 📖 Giới thiệu
Phân tích thành phần chính (Principal Component Analysis – PCA) là một kỹ thuật thống kê giúp giảm số chiều của dữ liệu bằng cách tìm ra các trục (thành phần chính) mà theo đó dữ liệu có phương sai lớn nhất. Trong lĩnh vực xử lý ảnh khuôn mặt, kỹ thuật này được biết đến rộng rãi qua phương pháp **Eigenfaces** (Turk & Pentland, 1991).

Dự án này sử dụng PCA để giảm thiểu số chiều của dữ liệu hình ảnh khuôn mặt trong khi vẫn giữ lại các thông tin quan trọng nhất. Sau đó, một mô hình phân loại SVM (Support Vector Machine) được huấn luyện để nhận dạng khuôn mặt.

### Mục tiêu dự án
*   Tiền xử lý và phân tích bộ dữ liệu **Olivetti Faces**.
*   Áp dụng PCA để giảm chiều dữ liệu và trực quan hóa các "Khuôn mặt riêng" (Eigenfaces).
*   Đánh giá khả năng tái tạo ảnh (Reconstruction) dựa trên số lượng thành phần chính.
*   Ứng dụng PCA vào bài toán nhận dạng khuôn mặt, so sánh độ chính xác và thời gian huấn luyện so với dữ liệu gốc.

---

## 🗂️ Bộ dữ liệu (Olivetti Faces)
Dự án sử dụng bộ dữ liệu khuôn mặt Olivetti (AT&T Laboratories Cambridge). File dữ liệu đính kèm trong repository có định dạng `.npy`.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Tổng số ảnh** | 400 |
| **Số người (Classes)** | 40 |
| **Số ảnh mỗi người** | 10 (các góc độ, biểu cảm, ánh sáng khác nhau) |
| **Kích thước ảnh** | 64 × 64 pixel (Ảnh grayscale) |
| **Số chiều dữ liệu/ảnh**| 4096 (sau khi flatten thành vector) |
| **Giá trị pixel** | Chuẩn hóa trong khoảng `[0, 1]` |

---

## ⚙️ Phương pháp thực hiện

### 1. Tiền xử lý dữ liệu
*   Mỗi ảnh `64x64` được chuyển đổi (flatten) thành một vector `4096` chiều.
*   Dữ liệu được chia thành 2 tập: **Train (75%)** và **Test (25%)** - tương đương 300 ảnh train và 100 ảnh test. 
*   Việc chia dữ liệu sử dụng phương pháp phân tầng (stratify) để đảm bảo mỗi người đều có mặt trong cả 2 tập.

### 2. Phân Tích Thành Phần Chính (PCA)
*   Huấn luyện PCA trên tập Train để tìm ra các `eigenfaces`.
*   Tính toán **Mean face** (ảnh trung bình) làm gốc tọa độ.
*   Mỗi ảnh được biểu diễn xấp xỉ bằng tổ hợp tuyến tính của `k` eigenfaces đầu tiên cộng với `Mean face`.

### 3. Nhận dạng khuôn mặt với SVM
Mô hình SVM (kernel RBF) được huấn luyện và đánh giá trên 2 kịch bản:
1.  Sử dụng toàn bộ `4096` pixel gốc.
2.  Sử dụng đặc trưng đã giảm chiều qua PCA với các giá trị `k` khác nhau (10, 20, 30, 50, 75, 100, 150, 200).

---

## 📊 Kết quả & Phân tích

### Tỷ lệ phương sai giải thích
PCA chứng minh được sự dư thừa dữ liệu (redundancy) rất lớn trong ảnh khuôn mặt:
*   Chỉ cần **61** thành phần chính (giảm 98.5% số chiều) để giữ lại **90%** thông tin.
*   Chỉ cần **108** thành phần chính (giảm 97.4% số chiều) để giữ lại **95%** thông tin.

### Hiệu năng nhận dạng (PCA + SVM)
So sánh độ chính xác trên tập Test và thời gian huấn luyện:

| Phương pháp | Số chiều đặc trưng | Accuracy (Tập Test) | Thời gian Train (s) |
| :--- | :---: | :---: | :---: |
| Không dùng PCA (Raw pixel)| 4096 | 97.0% | 0.659 |
| PCA, k = 10 | 10 | 62.0% | 0.015 |
| PCA, k = 50 | 50 | 98.0% | 0.021 |
| **PCA, k = 150 (Tốt nhất)**| **150** | **99.0%** | **0.027** |

**Kết luận từ thực nghiệm:**
*   **Tối ưu độ chính xác:** PCA không chỉ giúp giảm chiều mà còn đóng vai trò loại bỏ nhiễu (noise) và tránh hiện tượng "lời nguyền số chiều" (curse of dimensionality). Mô hình đạt độ chính xác cao nhất (99%) tại `k=150`, cao hơn so với dùng ảnh gốc (97%).
*   **Tối ưu thời gian:** Thời gian huấn luyện với dữ liệu đã qua PCA nhanh hơn từ **20 đến 40 lần**.

---

## 💡 Hạn chế và Hướng phát triển
*   **Hạn chế:** PCA là phương pháp tuyến tính nên khó nắm bắt các quan hệ phi tuyến tạp. Phương pháp này cũng nhạy cảm với sự thay đổi quá lớn về ánh sáng và góc chụp.
*   **Hướng phát triển:** Kết hợp PCA với LDA (Linear Discriminant Analysis - Fisherfaces) để tăng cường độ phân biệt giữa các lớp, hoặc sử dụng các kỹ thuật trích xuất đặc trưng hiện đại từ mạng nơ-ron tích chập (CNN embeddings).

---
*Dự án được thực hiện trong khuôn khổ đồ án môn học Ứng Dụng Phân Tích Thành Phần Chính.*
