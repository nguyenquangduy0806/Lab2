# SMART COLD STORAGE AIOT

## Hệ thống giám sát và dự báo rủi ro kho lạnh ứng dụng AIoT

---

## 1. Tổng quan đề tài

Dự án hướng tới việc xây dựng một nền tảng AIoT phục vụ quản lý kho lạnh thông minh. Hệ thống có khả năng thu thập dữ liệu từ các cảm biến IoT, phân tích trạng thái vận hành bằng mô hình trí tuệ nhân tạo và đưa ra cảnh báo sớm khi phát hiện dấu hiệu bất thường.

Các chức năng chính gồm:

* Thu thập dữ liệu môi trường kho lạnh theo thời gian thực.
* Phân tích và đánh giá mức độ an toàn của hệ thống làm lạnh.
* Dự báo nguy cơ suy giảm hiệu suất làm lạnh bằng mô hình AI.
* Ghi nhận lịch sử quyết định và cảnh báo để hỗ trợ quản lý.
* Triển khai mô hình dự đoán thông qua nền tảng FastAPI.

---

## Quy trình xử lý dữ liệu

```text
Data Collection
      ↓
Data Cleaning
      ↓
Feature Extraction
      ↓
Model Training
      ↓
Model Storage
      ↓
API Deployment
      ↓
Prediction & Alert Generation
```

---

## Cấu trúc thư mục dự án

```text
smart_cold_storage_aiot/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── src/
│   ├── app.py
│   ├── train_model.py
│   ├── data_utils.py
│   ├── test_api.py
│   └── check_outputs.py
│
├── models/
├── outputs/
├── docs/
├── README.md
└── requirements.txt
```

---

## 2. Nguồn dữ liệu

### Tập dữ liệu đầu vào

```text
data/raw/cold_storage_raw.csv
```

### Các thuộc tính được ghi nhận

* Temperature (Nhiệt độ)
* Humidity (Độ ẩm)
* CO2 (Nồng độ khí CO₂)
* DoorOpen (Trạng thái cửa kho)
* PowerConsumption (Mức tiêu thụ điện)
* CompressorVibration (Độ rung máy nén)
* CoolingRisk (Mức độ rủi ro làm lạnh)

---

## 3. Tiền xử lý dữ liệu

Để đảm bảo chất lượng dữ liệu phục vụ huấn luyện mô hình, hệ thống thực hiện các bước:

* Loại bỏ các bản ghi bị lặp.
* Xử lý giá trị bị thiếu hoặc không hợp lệ.
* Chuẩn hóa định dạng thời gian.
* Trích xuất các đặc trưng quan trọng.
* Xây dựng tập dữ liệu đặc trưng cho mô hình AI.

### Kết quả tạo ra

```text
data/processed/telemetry_clean.csv
data/processed/feature_dataset.csv
```

---

## 4. Xây dựng mô hình AI

### Thuật toán sử dụng

```text
Logistic Regression
```

### Phân chia dữ liệu

* 75% dùng cho huấn luyện.
* 25% dùng cho đánh giá mô hình.

### Kết quả đầu ra

```text
models/cold_storage_model.joblib
outputs/metrics.json
```

---

## 5. Phát hiện bất thường

Hệ thống tích hợp cơ chế giám sát nhằm phát hiện sớm các trạng thái bất thường có thể ảnh hưởng đến chất lượng bảo quản hàng hóa.

Các tiêu chí theo dõi gồm:

* Nhiệt độ vượt ngưỡng cho phép.
* Nồng độ CO₂ bất thường.
* Phân tích thống kê bằng phương pháp Z-score.

### Mục tiêu

* Nhận diện sự cố tiềm ẩn.
* Tăng cường độ an toàn của hệ thống.
* Hạn chế các quyết định điều khiển không chính xác.

---

## 6. Triển khai dịch vụ AI bằng FastAPI

### Khởi động API

```bash
uvicorn src.app:app --reload --port 8001
```

### Truy cập giao diện Swagger

```text
http://127.0.0.1:8001/docs
```

### Các API được cung cấp

| Endpoint    | Mô tả                        |
| ----------- | ---------------------------- |
| /health     | Kiểm tra trạng thái hệ thống |
| /model-info | Hiển thị thông tin mô hình   |
| /predict    | Thực hiện dự đoán rủi ro     |

---

## 7. Kết quả đầu ra

Sau khi hệ thống hoạt động, các tệp kết quả được lưu như sau:

```text
outputs/
├── metrics.json
├── decision_log.csv
└── predictions.csv

models/
└── cold_storage_model.joblib
```

---

## 8. Cơ chế ra quyết định

### Điều kiện 1

```text
anomaly_score > 2.5
```

Kết quả:

```text
STOP_AUTO_CONTROL
```

Ngừng điều khiển tự động để đảm bảo an toàn.

### Điều kiện 2

```text
probability >= 0.8
```

Kết quả:

```text
CHECK_COOLING
```

Yêu cầu kiểm tra hệ thống làm lạnh.

### Điều kiện 3

```text
Normal condition
```

Kết quả:

```text
NORMAL
```

Hệ thống tiếp tục vận hành bình thường.

---

## 9. Kết luận

Dự án đã xây dựng thành công một hệ thống AIoT phục vụ quản lý kho lạnh thông minh với đầy đủ các thành phần từ thu thập dữ liệu, xử lý dữ liệu, huấn luyện mô hình AI đến triển khai dịch vụ dự đoán.

Các kết quả đạt được bao gồm:

* Hoàn thiện quy trình AIoT từ đầu đến cuối.
* Huấn luyện và đánh giá mô hình dự đoán rủi ro.
* Triển khai API phục vụ dự đoán trực tuyến.
* Tự động ghi nhận lịch sử quyết định.
* Phát hiện và cảnh báo các bất thường trong quá trình vận hành.
* Nâng cao mức độ an toàn và độ tin cậy của hệ thống kho lạnh.
