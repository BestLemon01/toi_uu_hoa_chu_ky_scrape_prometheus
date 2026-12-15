# TỐI ƯU HÓA CHU KỲ SCRAPE PROMETHEUS (1s -> 15s)

## Phân tích sự cố
Đặt `scrape_interval: 1s` và `evaluation_interval: 1s` buộc Prometheus phải gửi HTTP request lấy toàn bộ metrics và tính toán lại toàn bộ rules mỗi giây, làm tăng đột biến CPU, RAM, disk I/O (TSDB compaction liên tục) và gây áp lực lên `backend:8080`.

## Cách khắc phục
- Chỉnh `scrape_interval: 15s` và `evaluation_interval: 15s` trong khối `global` của `prometheus.yml`.
- Nạp lại cấu hình bằng `curl -X POST http://localhost:9090/-/reload` (hoặc `docker restart prometheus`).
