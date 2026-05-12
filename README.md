# Big Data Lab — PySpark với Docker

> **Môn học:** Khai phá Dữ liệu
> **Công nghệ:** Apache Spark · PySpark · Jupyter Notebook · Docker

---

## 📋 Mục lục

- [Giới thiệu](#-giới-thiệu)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)
- [Cấu trúc dự án](#-cấu-trúc-dự-án)
- [Hướng dẫn cài đặt](#-hướng-dẫn-cài-đặt)
- [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)
- [Mô tả bài tập](#-mô-tả-bài-tập)
- [Mô tả dữ liệu](#-mô-tả-dữ-liệu)
- [Xử lý sự cố](#-xử-lý-sự-cố)
- [Tham khảo](#-tham-khảo)

---

## 📖 Giới thiệu

Dự án **Big Data Lab** cung cấp môi trường thực hành xử lý dữ liệu lớn sử dụng **Apache PySpark** chạy trên **Docker**. Sinh viên sẽ thực hiện các bài tập phân tích dữ liệu trên 3 bộ dataset mô phỏng thực tế:

| # | Chủ đề | Dataset | Notebook |
|---|--------|---------|----------|
| 1 | Phân tích giao dịch bán lẻ | `retail_transactions.csv` | `baitap1.ipynb` |
| 2 | Phân tích log truy cập web | `web_logs.csv` | `baitap2.ipynb` |
| 3 | Phân tích dữ liệu cảm biến IoT | `iot_sensors.csv` | `baitap3.ipynb` |

---

## 💻 Yêu cầu hệ thống

| Thành phần | Yêu cầu tối thiểu |
|------------|-------------------|
| **Hệ điều hành** | Windows 10/11, macOS, hoặc Linux |
| **Docker Desktop** | Phiên bản ≥ 4.0 |
| **RAM** | ≥ 4 GB (khuyến nghị 8 GB) |
| **Ổ đĩa trống** | ≥ 5 GB |
| **Trình duyệt** | Chrome, Firefox, Edge (phiên bản mới nhất) |

> [!IMPORTANT]
> Đảm bảo **Docker Desktop** đã được cài đặt và đang chạy trước khi thực hiện các bước tiếp theo.  
> Tải Docker Desktop tại: https://www.docker.com/products/docker-desktop

---

## 📁 Cấu trúc dự án

```
bigdata-lab/
│
├── compose.yaml              # File cấu hình Docker Compose
├── README.md                 # Tài liệu hướng dẫn (file này)
├── .gitignore                # Danh sách file/thư mục bị bỏ qua bởi Git
├── .env                      # Biến môi trường (cấu hình port, token...)
│
└── work/                     # Thư mục làm việc (mount vào container)
    │
    ├── data/                 # 📊 Dữ liệu đầu vào
    │   ├── retail_transactions.csv   # Dữ liệu giao dịch bán lẻ (100 dòng)
    │   ├── web_logs.csv              # Dữ liệu log truy cập web (100 dòng)
    │   └── iot_sensors.csv           # Dữ liệu cảm biến IoT (100 dòng)
    │
    ├── notebooks/            # 📓 Jupyter Notebooks
    │   ├── data-gen-1.ipynb          # Script tạo dữ liệu retail
    │   ├── data-gen-2.ipynb          # Script tạo dữ liệu web logs
    │   ├── data-gen-3.ipynb          # Script tạo dữ liệu IoT sensors
    │   ├── baitap1.ipynb             # Bài tập 1: Phân tích bán lẻ
    │   ├── baitap2.ipynb             # Bài tập 2: Phân tích web logs
    │   └── baitap3.ipynb             # Bài tập 3: Phân tích IoT
    │
    └── output/               # 📤 Kết quả xuất ra (nếu có)
```

---

## 🚀 Hướng dẫn cài đặt

### Bước 1 — Clone dự án

```bash
git clone <repository-url>
cd bigdata-lab
```

### Bước 2 — Khởi động Docker container

```bash
docker compose up -d
```

> Container sẽ tải image `jupyter/pyspark-notebook` từ Docker Hub (lần đầu có thể mất vài phút).

### Bước 3 — Lấy URL truy cập Jupyter

```bash
docker logs pyspark-jupyter
```

Tìm dòng có dạng:

```
http://127.0.0.1:8888/lab?token=<TOKEN>
```

Mở đường link này trong trình duyệt để truy cập Jupyter Lab.

### Bước 4 — Mở notebook và bắt đầu làm việc

Trong Jupyter Lab, điều hướng đến thư mục `work/notebooks/` và mở notebook bài tập tương ứng.

---

## 📝 Hướng dẫn sử dụng

### Chạy container

```bash
# Khởi động
docker compose up -d

# Kiểm tra trạng thái
docker compose ps

# Xem logs
docker logs pyspark-jupyter

# Dừng container
docker compose down
```

### Truy cập giao diện

| Giao diện | URL | Mô tả |
|-----------|-----|-------|
| **Jupyter Lab** | `http://localhost:8888` | Môi trường notebook chính |
| **Spark UI** | `http://localhost:4040` | Dashboard giám sát Spark jobs |

> [!NOTE]
> **Spark UI** (`port 4040`) chỉ khả dụng khi có một SparkSession đang hoạt động (sau khi chạy cell khởi tạo Spark trong notebook).

### Quy trình thực hành

```
1. Khởi động container       →  docker compose up -d
2. Mở Jupyter Lab            →  http://localhost:8888?token=...
3. Chạy notebook data-gen    →  Tạo dữ liệu mẫu (nếu cần tạo lại)
4. Chạy notebook bài tập     →  Phân tích dữ liệu với PySpark
5. Xem Spark UI              →  http://localhost:4040
6. Dừng khi xong             →  docker compose down
```

---

## 📚 Mô tả bài tập

### Bài tập 1 — Phân tích giao dịch bán lẻ (`baitap1.ipynb`)

Sử dụng PySpark để phân tích dữ liệu giao dịch từ chuỗi cửa hàng bán lẻ.

**Các bước thực hiện:**
1. Đọc file CSV và kiểm tra schema
2. Làm sạch dữ liệu (loại bỏ null, quantity/price ≤ 0)
3. Tính cột `revenue = quantity × price`
4. Tính tổng doanh thu toàn bộ
5. Thống kê doanh thu theo cửa hàng (`store_id`)
6. Thống kê doanh thu theo danh mục (`category`)
7. Xếp hạng sản phẩm theo doanh thu giảm dần

---

### Bài tập 2 — Phân tích log truy cập web (`baitap2.ipynb`)

Phân tích hành vi người dùng trên website thương mại điện tử.

**Các bước thực hiện:**
1. Đọc dữ liệu và kiểm tra schema, tổng số bản ghi
2. Đếm lượt truy cập theo trang (`page`)
3. Xếp hạng các trang phổ biến nhất
4. Thống kê theo thiết bị (`device`)
5. Phân bố người dùng theo quốc gia (`country`)
6. Đếm số người dùng duy nhất (distinct users)
7. Top 10 người dùng hoạt động nhiều nhất
8. Thống kê truy cập theo ngày

---

### Bài tập 3 — Phân tích dữ liệu cảm biến IoT (`baitap3.ipynb`)

Giám sát và phát hiện bất thường từ dữ liệu cảm biến công nghiệp.

**Các bước thực hiện:**
1. Đọc dữ liệu và kiểm tra schema, tổng số bản ghi
2. Tính nhiệt độ trung bình, lớn nhất, nhỏ nhất
3. Tính độ rung trung bình theo từng cảm biến
4. Lọc bản ghi bất thường (temperature > 80 hoặc vibration > 50)
5. Thống kê số lần cảnh báo theo cảm biến
6. Tính nhiệt độ trung bình theo ngày
7. Phân bố trạng thái `normal` / `warning`

---

## 📊 Mô tả dữ liệu

### `retail_transactions.csv`

| Cột | Kiểu dữ liệu | Mô tả |
|-----|--------------|-------|
| `transaction_id` | Integer | Mã giao dịch |
| `store_id` | String | Mã cửa hàng (S01–S05) |
| `product_id` | String | Mã sản phẩm (P100–P104) |
| `category` | String | Danh mục: Drink, Snack, Fruit, Cleaning, Personal Care |
| `quantity` | Integer | Số lượng mua (1–10) |
| `price` | Double | Đơn giá |
| `transaction_date` | Date | Ngày giao dịch |

### `web_logs.csv`

| Cột | Kiểu dữ liệu | Mô tả |
|-----|--------------|-------|
| `timestamp` | Timestamp | Thời điểm truy cập |
| `user_id` | String | Mã người dùng (U001–U020) |
| `page` | String | Trang: home, product, cart, checkout, search |
| `action` | String | Hành động: view, click, scroll, purchase |
| `device` | String | Thiết bị: mobile, desktop, tablet |
| `country` | String | Quốc gia: Vietnam, Thailand, Singapore, Indonesia, Malaysia |

### `iot_sensors.csv`

| Cột | Kiểu dữ liệu | Mô tả |
|-----|--------------|-------|
| `sensor_id` | String | Mã cảm biến (S001–S004) |
| `timestamp` | Timestamp | Thời điểm ghi nhận (cách nhau 1 phút) |
| `temperature` | Double | Nhiệt độ (°C), phạm vi 25–85 |
| `humidity` | Integer | Độ ẩm (%), phạm vi 40–80 |
| `vibration` | Double | Độ rung, phạm vi 5–60 |
| `status` | String | Trạng thái: `normal` / `warning` |

> [!TIP]
> Các file `data-gen-*.ipynb` chứa script Python tạo dữ liệu mẫu. Chạy lại các notebook này nếu muốn tái tạo dữ liệu với giá trị ngẫu nhiên khác.

---

## 🔧 Xử lý sự cố

<details>
<summary><b>❌ Không tải được image Docker</b></summary>

```bash
# Kiểm tra kết nối mạng
docker pull jupyter/pyspark-notebook

# Nếu lỗi timeout, thử dùng VPN hoặc đổi DNS sang 8.8.8.8
```
</details>

<details>
<summary><b>❌ Port 8888 đã bị sử dụng</b></summary>

Sửa port mapping trong `compose.yaml`:
```yaml
ports:
  - "8889:8888"   # Đổi sang port 8889
  - "4040:4040"
```
Sau đó truy cập: `http://localhost:8889`
</details>

<details>
<summary><b>❌ Spark UI (port 4040) không truy cập được</b></summary>

Spark UI chỉ hoạt động khi có SparkSession đang chạy. Hãy chạy cell khởi tạo Spark trong notebook trước:
```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("MyApp").getOrCreate()
```
</details>

<details>
<summary><b>❌ Lỗi "file not found" khi đọc CSV</b></summary>

Kiểm tra đường dẫn tương đối trong notebook. Từ thư mục `notebooks/`, đường dẫn đến data phải là:
```python
df = spark.read.csv("../data/ten_file.csv", header=True, inferSchema=True)
```
</details>

<details>
<summary><b>❌ Container bị crash hoặc hết RAM</b></summary>

Tăng bộ nhớ cho Docker Desktop:
- **Windows/Mac:** Docker Desktop → Settings → Resources → Memory → Đặt ≥ 4GB
- **Linux:** Kiểm tra Docker daemon config
</details>

---

## 📎 Tham khảo

- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [PySpark API Reference](https://spark.apache.org/docs/latest/api/python/)
- [Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

---

<div align="center">

**Được xây dựng với** ❤️ **bằng Docker & PySpark**

</div>
