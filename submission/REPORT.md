# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | Google Cloud · CLI (`./gcp/lab.sh deploy v1`) |
| Tên lab và Region | |
| Release, provider và model | v1 · gemini · gemini-3.1-flash-lite |
| Image digest | |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

## Danh tính, đường request và secret

Ghi ngắn gọn ai deploy, runtime dùng danh tính nào, request tới container bằng đường nào và runtime nhận key từ đâu.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất.

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.

### Bước bị chặn: billing Google Cloud (30/11/2026)

- **Bước:** CP1 · Deploy lên Cloud Run.
- **Thông báo lỗi:** project cá nhân không bật được billing. Console báo *"Your service requires a one-time payment of at least ₫650,000 to become active."* `gcloud billing projects describe` trả về `billingEnabled: false`. Đang chờ sandbox Google Cloud do lớp cấp.

### Phần đã xác minh: chạy local bằng Docker

Image build từ `app/` và chạy bằng `docker run` với cấu hình từ `.env` (key được truyền qua biến môi trường, không in ra).

```text
DAY16_SMOKE {"status": "ok", "version": "local", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "ae03049bf73f4afd8f11b29144244882", "reply": "Theo ghi chú Day 16 (trên AWS), các bước triển khai chatbot gồm: 1. Lưu trữ: Đẩy Docker image lên ECR ... 4. Giám sát: Cấu hình CloudWatch để thu thập và theo dõi logs của chatbot."}
```

Log container có cùng `request_id`:

```text
INFO:     chat_ok request_id=ae03049bf73f4afd8f11b29144244882 version=local latency_ms=5595 tool_calls=1
```
