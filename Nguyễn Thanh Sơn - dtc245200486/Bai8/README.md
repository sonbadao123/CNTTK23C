# Bài 8 – Vận hành hệ thống phân tán: Docker Compose, Quan sát và Xử lý lỗi

- **Sinh viên:** Nguyễn Thanh Sơn
- **MSSV:** `dtc245200486`
- **Học phần:** Phát triển ứng dụng phân tán (CNTT K23C)

---

## 1. Cấu trúc thư mục
- `OpsDemo/`: Hệ thống 2 dịch vụ (`WebApi`, `BackendWorker`, `Shared/StudentInfo.cs`) minh họa cấu hình phân lớp, `/health` & `/health/ready`, Dockerfile multi-stage, `compose.yaml`, retry với `Microsoft.Extensions.Http.Resilience`, `Idempotency-Key` và dừng êm (`SIGTERM`).
- `EduSubmitCompose/`: Đóng gói toàn bộ hệ thống EduSubmit từ Bài 7 (`Submission.Api`, `Notification.Api`, `Grading.Worker`, `Submission.RealtimeClient`, `rabbitmq`) vào `compose.yaml` với `/health` và 4 Dockerfile.
- `anh/`: Ảnh chụp thực tế từ Terminal cho các bước `B1`–`B6` và 4 ca phá thử `PT1a`–`PT4`.

---

## 2. Tổng hợp ảnh kiểm thử chính (`B1`–`B6`)
| Ảnh | Nội dung kiểm thử | Kết quả quan sát |
| :--- | :--- | :--- |
| `anh/B1.png` | `OpsDemo` chạy tay (`dotnet run` 2 terminal + `GET /api/status`) | `200 OK`, `elapsedMs: 108`, `"student":"dtc245200486"`, `webapi` và `backend` cùng tên máy thật. |
| `anh/B2.png` | `OpsDemo` chạy bằng Docker Compose (`docker compose ps` + `GET /api/config`) | 2 container `opsdemo-dtc245200486-*` đều `(healthy)`, `runMode: "docker-compose"`, `backendUrl: "http://backendworker:8080"`. |
| `anh/B3.png` | Retry khi bật lỗi `fail` x 2 lần (`GET /api/status` + `docker compose logs webapi`) | Vẫn trả `200 OK` sau `1562 ms`; log WebApi ghi `[dtc245200486] Thu lai lan 1 sau 667 ms. Ly do: HTTP 503` và `Thu lai lan 2 sau 769 ms. Ly do: HTTP 503`. |
| `anh/B4.png` | `EduSubmitCompose` chạy bằng `docker compose up -d` (`docker compose ps`) | 4 container `edusubmit-dtc245200486-*` đều `Up`, 3 container (`rabbitmq`, `submission-api`, `notification-api`) báo `(healthy)`. |
| `anh/B5.png` | Máy khách chạy trong container (`docker compose run --rm realtime-client`) | Kết nối SignalR tới `http://notification-api:8080/hubs/submissions`, nộp `48601`, nhận `score=8`; RabbitMQ node `rabbit@rmq-dtc245200486` có `Notification.Api-dtc245200486` và `Grading.Worker-dtc245200486`. |
| `anh/B6.png` | Kiểm thử `EduSubmitCompose` qua HTTP (`POST /api/submissions` + `GET /notifications`) | Ca 4 trả `202 Accepted` (`submissionId: 48602`, `Processing`); sau ~3 giây Ca 5 trả `200 OK` (`studentId: "dtc245200486"`, `status: "Graded"`, `score: 8`). |

---

## 3. Kết quả Phá thử có kiểm soát (`PT1`–`PT4`)

| Ca | Dự đoán trước khi chạy | Kết quả thật & Giải thích | Ảnh |
| :--- | :--- | :--- | :--- |
| **PT1a** (`OpsDemo`: `lose-reply` x 1, `POST /api/jobs` **không** có `Idempotency-Key`) | Backend nhận và tạo task ở lần gọi đầu rồi trả `500`; WebApi thấy `500` nên tự retry và gửi lại `POST /api/tasks` lần 2 -> sẽ tạo ra **2 task trùng nhau** cho cùng 1 `jobId`. | **Đúng như dự đoán.** Client nhận `201 Created` với `jobId: 48601`, `replay: false`, `elapsedMs: 1164`, nhưng `GET /api/tasks` cho thấy `count: 2` với 2 bản ghi `taskNo: 1` và `taskNo: 2` cùng `jobId: 48601`. Đây là lỗi **bỏ sót khi gửi (send-omission)**: việc đã làm xong nhưng phản hồi bị mất. Vì `StandardResilienceHandler` mặc định retry cả `POST` và không có khóa chống trùng, lần thử lại tạo thêm task thứ 2. | `anh/PT1a.png` |
| **PT1b** (`OpsDemo`: `lose-reply` x 1, `POST /api/jobs` **có** `Idempotency-Key: dtc245200486-bai-01`) | Lần 1 tạo task mới rồi trả `500`; lần retry vẫn mang cùng `Idempotency-Key` nên Backend nhận ra khóa cũ, không tạo thêm task mà trả lại kết quả cũ (`replay: true`). | **Đúng như dự đoán.** Client nhận `200 OK` với `jobId: 48602`, `backend.replay: true`, `taskNo: 3`, `elapsedMs: 1049`. Kiểm tra `GET /api/tasks` chỉ tăng đúng **1 task mới** (`count: 3`). Nhờ tính **lũy đẳng (idempotency)** qua `Idempotency-Key`, việc retry trở nên an toàn dù phản hồi bị mất. | `anh/PT1b.png` |
| **PT2a** (`EduSubmit`: dừng `grading-worker`, chạy `realtime-client --no-deps` + nộp thêm 2 bài) | `Submission.Api` vẫn nhận bài bình thường và đẩy job vào RabbitMQ, nhưng không có worker chấm nên `realtime-client` sẽ hết giờ chờ (15s) và các job nằm chờ trong hàng đợi `edusubmit.grading.jobs`. | **Đúng như dự đoán.** `realtime-client` nộp `48603` (`Processing`) rồi báo `Qua thoi gian cho thong bao SubmissionGraded.` sau 15s. Hai bài tiếp theo `48604` và `48605` vẫn nhận `Processing`. Lệnh `rabbitmqctl list_queues` ghi nhận `edusubmit.grading.jobs` có `messages_ready: 3`, `consumers: 0`. Đây là **lỗi một phần (partial failure)**: API vẫn hoạt động, job được giữ an toàn trong hàng đợi bền (`durable: true`). | `anh/PT2a.png` |
| **PT2b** (`EduSubmit`: bật lại `grading-worker`) | Khi `grading-worker` chạy lại, nó kết nối tới RabbitMQ và lần lượt lấy 3 job đang tồn (`48603`, `48604`, `48605`) ra chấm theo đúng thứ tự FIFO. | **Đúng như dự đoán.** Ngay sau `docker compose start grading-worker`, log của worker ghi nhận chấm bù liên tiếp 3 bài theo đúng thứ tự `48603` (`score=8`, `08:43:31`), `48604` (`score=6`, `08:43:33`), `48605` (`score=6`, `08:43:35`), không mất bài nào. | `anh/PT2b.png` |
| **PT3a** (`EduSubmit`: dừng `rabbitmq`, gửi `POST /api/submissions` và `GET /health`) | Vì `rabbitmq` là phụ thuộc chung, `POST /api/submissions` không publish được job nên trả lỗi `500`, trong khi `GET /health` của API chỉ kiểm tra tiến trình còn sống nên vẫn trả `200 Healthy`. | **Đúng như dự đoán.** `POST /api/submissions` trả `500 Internal Server Error`, nhưng `GET /health` vẫn trả `200 OK Healthy`, và `docker compose ps -a` cho thấy `rabbitmq-1` ở trạng thái `Exited (0)` còn `submission-api-1` và `notification-api-1` vẫn `Up (healthy)`. Điều này cho thấy `/health` (liveness) không phát hiện được lỗi phụ thuộc chung như RabbitMQ bị tắt. | `anh/PT3a.png` |
| **PT3b** (`EduSubmit`: bật lại `rabbitmq`, nộp bài mới qua `realtime-client`) | Sau khi RabbitMQ khỏe lại, `Submission.Api` tạo kết nối mới khi nhận request nên nộp bài mới thành công; `Notification.Api` có `AutorecoveringConnection` tự kết nối lại. | **Đúng như dự đoán.** Sau khi `rabbitmq` lên `(healthy)`, chạy `docker compose run --rm realtime-client` nộp bài `48607` thành công và nhận ngay `score=8` qua SignalR. | `anh/PT3b.png` |
| **PT4** (`EduSubmit`: đổi `RabbitMq__HostName` của `grading-worker` thành `localhost`) | Trong container Linux, `localhost` trỏ vào chính container `grading-worker` chứ không phải container `rabbitmq`, nên worker sẽ không kết nối được cổng `5672` (`Connection refused`) và tự thoát. | **Đúng như dự đoán.** `docker compose ps -a` báo `edusubmit-dtc245200486-grading-worker-1` ở trạng thái `Exited (1)`. Log worker văng `RabbitMQ.Client.Exceptions.BrokerUnreachableException` -> `SocketException (111): Connection refused` tại `127.0.0.1:5672`. Ở Bài 7 chạy tay trên cùng máy thật thì `localhost` chạy được; khi vào Docker Compose bắt buộc phải dùng **tên service (`rabbitmq`)** trong mạng nội bộ Compose. *(Đã sửa lại `RabbitMq__HostName: rabbitmq` và kiểm tra container `Up` bình thường sau thí nghiệm.)* | `anh/PT4.png` |
