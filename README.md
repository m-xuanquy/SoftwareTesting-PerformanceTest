# Performance Testing cho OrangeHRM - Add Candidate Feature

## Tổng quan

Dự án này thực hiện Performance Testing cho chức năng **Add Candidate** trong hệ thống OrangeHRM sử dụng Apache JMeter. Bao gồm 3 loại test scripts:

1. **Load Testing** - Kiểm tra hiệu năng với tải bình thường
2. **Stress Testing** - Kiểm tra khả năng chịu tải tăng dần
3. **Spike Testing** - Kiểm tra phản ứng với tải đột ngột tăng cao

Tất cả test scripts đều sử dụng **Data-Driven Testing** từ file CSV và tạo ra 3 loại report viewers.

---

## Cấu trúc thư mục

```
performance-testing/
├── test-data/
│   └── candidates.csv          # Dữ liệu test (50 candidates)
├── test-plans/
│   ├── Load_Test_AddCandidate.jmx      # Load test script
│   ├── Stress_Test_AddCandidate.jmx    # Stress test script
│   └── Spike_Test_AddCandidate.jmx     # Spike test script
├── test-results/
│   └── (Chứa kết quả test - .jtl files và HTML reports)
└── README.md                    # File này
```

---

## Yêu cầu hệ thống

### 1. Phần mềm cần thiết
- **Apache JMeter 5.6.3** (hoặc mới hơn)
- **Java JDK 8** hoặc mới hơn
- **OrangeHRM** đã được cài đặt và chạy

### 2. Cài đặt JMeter
Bạn đã có JMeter tại: `c:\Users\quyma\Downloads\apache-jmeter-5.6.3\apache-jmeter-5.6.3`

---

## Chuẩn bị trước khi Test

### 1. Khởi động OrangeHRM
Đảm bảo OrangeHRM đang chạy tại `http://localhost:8080`

**Khởi động bằng Docker:**
```powershell
cd c:\Users\quyma\source\repos\orangehrm
docker-compose up -d
```

### 2. Tài khoản admin
- Username: `admin`
- Password: `adminpassword123A@`
- URL: http://localhost:8080

### 3. Tạo Vacancies (Công việc tuyển dụng)
Truy cập vào OrangeHRM và tạo ít nhất 4 vacancies với ID từ 1-4, vì file CSV sử dụng vacancyId từ 1-4.

**Cách tạo Vacancy:**
1. Login vào OrangeHRM
2. Vào menu **Recruitment** → **Vacancies**
3. Click **Add** và tạo các vacancy mới
4. Ghi nhớ các Vacancy ID đã tạo

### 4. Cấu hình Test Parameters (Đã được cấu hình sẵn)
Các file `.jmx` đã được cấu hình với:
- `BASE_URL`: `localhost` (chỉ domain name, không bao gồm http://)
- `PORT`: `8080`
- `USERNAME`: `admin`
- `PASSWORD`: `adminpassword123A@`

**Routes quan trọng:**
- Add Candidate Page: http://localhost:8080/web/index.php/recruitment/addCandidate
- API Endpoint: http://localhost:8080/web/index.php/api/v2/recruitment/candidates

---

## Chi tiết các Test Scripts

### 1. Load Test (Load_Test_AddCandidate.jmx)
**Mục đích:** Kiểm tra hiệu năng hệ thống với tải bình thường trong thời gian dài

**Cấu hình:**
- **Số lượng users:** 50 concurrent users
- **Ramp-up time:** 60 giây (tăng dần từ 0 → 50 users)
- **Duration:** 300 giây (5 phút)
- **Scenario:** Login → Navigate to Recruitment → Add Candidate
- **Think time:** 2 giây giữa các requests

**Chạy test:**
```powershell
cd c:\Users\quyma\Downloads\apache-jmeter-5.6.3\apache-jmeter-5.6.3\bin
.\jmeter.bat -n -t "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-plans\Load_Test_AddCandidate.jmx" -l "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\load_test_results.jtl"
```

---

### 2. Stress Test (Stress_Test_AddCandidate.jmx)
**Mục đích:** Tìm điểm giới hạn của hệ thống bằng cách tăng tải dần dần

**Cấu hình:**
- **Số lượng users:** 200 concurrent users (tối đa)
- **Ramp-up time:** 600 giây (10 phút) - tăng tải dần dần trong 10 phút
- **Duration:** 900 giây (600s ramp-up + 300s hold tại mức tối đa)
- **Think time:** 1 giây
- **Lưu ý:** Không dùng ConcurrencyThreadGroup (cần plugin), thay vào đó dùng ThreadGroup chuẩn với ramp-up dài để tăng tải dần dần

**Chạy test:**
```powershell
cd c:\Users\quyma\Downloads\apache-jmeter-5.6.3\apache-jmeter-5.6.3\bin
.\jmeter.bat -n -t "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-plans\Stress_Test_AddCandidate.jmx" -l "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\stress_test_results.jtl"
```

**Lưu ý:** Stress test yêu cầu plugin **Concurrency Thread Group**. Nếu chưa có:
1. Download **JMeter Plugins Manager**
2. Cài đặt plugin **Custom Thread Groups**

---

### 3. Spike Test (Spike_Test_AddCandidate.jmx)
**Mục đích:** Kiểm tra khả năng phục hồi khi có tải đột ngột tăng cao

**Cấu hình (3 Phases tuần tự):**
- **Phase 1 - Normal Load:** 
  - 20 users
  - Ramp-up: 30 giây
  - Duration: 60 giây
  
- **Phase 2 - Spike Load:** 
  - 200 users (tăng đột ngột)
  - Ramp-up: 10 giây  
  - Duration: 120 giây
  
- **Phase 3 - Recovery:** 
  - Quay lại 20 users
  - Ramp-up: 30 giây
  - Duration: 60 giây
  
- **Think time:** 2s (normal), 0.5s (spike), 2s (recovery)
- **Serialization:** Các phase chạy tuần tự (không song song)

**Chạy test:**
```powershell
cd c:\Users\quyma\Downloads\apache-jmeter-5.6.3\apache-jmeter-5.6.3\bin
.\jmeter.bat -n -t "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-plans\Spike_Test_AddCandidate.jmx" -l "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\spike_test_results.jtl"
```

---

## Chạy Tests với GUI Mode (Khuyến nghị cho Development)

### Mở JMeter GUI:
```powershell
cd c:\Users\quyma\Downloads\apache-jmeter-5.6.3\apache-jmeter-5.6.3\bin
.\jmeter.bat
```

### Mở test plan:
1. File → Open
2. Chọn một trong các file `.jmx` trong thư mục `test-plans`
3. Click nút ▶️ (Start) để chạy test
4. Xem kết quả real-time trong các Listeners:
   - **View Results Tree** - Chi tiết từng request
   - **Summary Report** - Tổng hợp số liệu
   - **View Results in Table** - Dạng bảng
   - **Graph Results** - Biểu đồ

---

## Generate HTML Reports (3 Types of Report Viewers)

JMeter cung cấp 3 loại report viewers:

### 1. View Results Tree (Chi tiết từng request)
Đã được cấu hình sẵn trong test plans, xem trong GUI mode.

### 2. Summary Report (Tổng hợp thống kê)
Đã được cấu hình sẵn trong test plans, xem trong GUI mode.

### 3. HTML Dashboard Report (Professional Report)
Tạo HTML report từ file `.jtl`:

**Sau khi chạy Load Test:**
```powershell
cd c:\Users\quyma\Downloads\apache-jmeter-5.6.3\apache-jmeter-5.6.3\bin
.\jmeter.bat -g "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\load_test_results.jtl" -o "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\load_test_html_report"
```

**Sau khi chạy Stress Test:**
```powershell
.\jmeter.bat -g "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\stress_test_results.jtl" -o "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\stress_test_html_report"
```

**Sau khi chạy Spike Test:**
```powershell
.\jmeter.bat -g "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\spike_test_results.jtl" -o "c:\Users\quyma\source\repos\orangehrm\performance-testing\test-results\spike_test_html_report"
```

**Mở HTML Report:**
Mở file `index.html` trong thư mục report tương ứng bằng trình duyệt.

---

## Data-Driven Testing

### File CSV: candidates.csv
Chứa 50 bộ dữ liệu test với các trường:
- `firstName`: Tên
- `middleName`: Tên đệm
- `lastName`: Họ
- `email`: Email (unique)
- `contactNumber`: Số điện thoại
- `keywords`: Từ khóa kỹ năng
- `vacancyId`: ID công việc (1-4)
- `dateOfApplication`: Ngày ứng tuyển

### Cách CSV được sử dụng:
- **CSV Data Set Config** trong JMeter đọc file CSV
- Mỗi thread/user sẽ lấy một dòng dữ liệu
- Khi hết dữ liệu, sẽ **recycle** (đọc lại từ đầu)
- Các biến được sử dụng trong HTTP Request body

---

## Các Metrics cần theo dõi

### Performance Metrics:
1. **Response Time (Thời gian phản hồi)**
   - Average: Trung bình
   - 90th Percentile: 90% requests nhanh hơn giá trị này
   - 95th Percentile
   - Max: Tối đa

2. **Throughput (Thông lượng)**
   - Requests/second
   - Transactions/second

3. **Error Rate (Tỷ lệ lỗi)**
   - Phần trăm requests bị lỗi
   - Mục tiêu: < 1%

4. **Concurrent Users (Số users đồng thời)**
   - Active threads theo thời gian

### Success Criteria (Tiêu chí thành công):
- ✅ Response time < 3 giây (ở load bình thường)
- ✅ Error rate < 1%
- ✅ Throughput ổn định
- ✅ System không crash dưới high load

---

## Troubleshooting

### Vấn đề: Connection refused
**Giải pháp:**
- Kiểm tra OrangeHRM đang chạy: `docker ps`
- Kiểm tra BASE_URL (http://localhost) và PORT (8080)
- Thử truy cập http://localhost:8080 bằng trình duyệt
- Kiểm tra firewall

### Vấn đề: Authentication failed
**Giải pháp:**
- Kiểm tra username/password
- Thử login thủ công qua browser
- Kiểm tra API endpoint: `/web/index.php/auth/validate`

### Vấn đề: vacancyId không tồn tại
**Giải pháp:**
- Tạo vacancies trong OrangeHRM
- Cập nhật file `candidates.csv` với vacancyId hợp lệ

### Vấn đề: Email duplicate
**Giải pháp:**
- Xóa dữ liệu test cũ trong database
- Hoặc chỉnh sửa file CSV với email mới

### Vấn đề: OutOfMemoryError
**Giải pháp:**
Tăng heap size cho JMeter:
```powershell
# Edit file jmeter.bat
# Tìm dòng: set HEAP=-Xms1g -Xmx1g
# Đổi thành: set HEAP=-Xms2g -Xmx4g
```

---

## Best Practices

### 1. Trước khi chạy Production Test:
- ✅ Chạy thử với số users ít trước (ví dụ: 5-10)
- ✅ Kiểm tra kết nối và authentication
- ✅ Xác nhận dữ liệu CSV hợp lệ
- ✅ Backup database

### 2. Trong quá trình Test:
- ✅ Monitor server resources (CPU, Memory, Disk)
- ✅ Monitor database connections
- ✅ Monitor application logs
- ✅ Ghi chép các vấn đề phát sinh

### 3. Sau khi Test:
- ✅ Generate và lưu HTML reports
- ✅ So sánh kết quả các test runs
- ✅ Phân tích bottlenecks
- ✅ Clean up test data nếu cần

---

## Kết quả mong đợi

### Load Test Results:
- Hệ thống xử lý 50 concurrent users ổn định
- Response time trung bình < 2 giây
- Error rate < 1%

### Stress Test Results:
- Xác định số lượng users tối đa hệ thống có thể xử lý
- Tìm điểm mà response time tăng đột ngột
- Tìm điểm mà error rate tăng đáng kể

### Spike Test Results:
- Hệ thống phản ứng như thế nào với tải đột ngột
- Thời gian recovery về trạng thái bình thường
- Có requests bị timeout hay không

---

## Tài liệu tham khảo

- [JMeter Official Documentation](https://jmeter.apache.org/usermanual/index.html)
- [JMeter Best Practices](https://jmeter.apache.org/usermanual/best-practices.html)
- [OrangeHRM API Documentation](https://orangehrm.github.io/orangehrm-api-doc/)

---

## Liên hệ

Nếu có vấn đề hoặc câu hỏi, vui lòng tạo issue hoặc liên hệ team.

---

## License

Dự án này được tạo cho mục đích học tập và testing.
