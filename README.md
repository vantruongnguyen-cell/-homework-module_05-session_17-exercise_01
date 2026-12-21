# Bài tập 1: Khởi tạo môi trường EFK Stack với Docker Compose

## Nguyên nhân lỗi ban đầu
- Biến môi trường `ELASTICSEARCH_HOSTS` của Kibana cấu hình sai sang cổng `9300` (transport port nội bộ) thay vì cổng `9200` (HTTP REST API), gây lỗi `Elasticsearch is unreachable`.

## Cách khắc phục & xử lý môi trường thực tế
1. Cập nhật `ELASTICSEARCH_HOSTS=http://elasticsearch:9200` và mở cổng `9200:9200`, `5601:5601` trong `docker-compose.yml`.
2. Trên môi trường Windows/WSL2 của máy thực hành, image `7.17.0` gặp lỗi `NullPointerException` ở `CgroupV2Subsystem` và lần pull trước bị lỗi `exec format error` (`Exited 255`), nên đã chuyển sang `7.17.24`, dọn ổ đĩa C và pull lại sạch.

## Cách chạy & kiểm tra
```bash
docker compose up -d
docker compose ps