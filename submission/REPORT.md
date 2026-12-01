# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Đỗ Quốc Khánh - 2A202603823 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`, CloudFormation + ECS Fargate) |
| Tên lab và Region | `day16-2a202603823` · `ap-southeast-2` |
| Release, provider và model | `v1`, `gemini`, `gemini-3.6-flash` |
| Image digest | `sha256:d063eb4932d550e4ece001ec87a71e981da1be956fd6de47dd1abc179e46fe21` |

## Deploy và kiểm chứng API

- **Deploy (CP1)**:
```text
Successfully created/updated stack - day16-2a202603823
Deployed v1 (sha256:d063eb4932d550e4ece001ec87a71e981da1be956fd6de47dd1abc179e46fe21). Run aws/lab.sh endpoint to get the task URL.
```

- **Kiểm chứng API (CP2)**:
```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.6-flash", "provider": "gemini", "request_id": "981c4b704e694f1e848ef2b9a1b945fe", "reply": "Theo ghi chú Day 16, quy trình triển khai chatbot trên cloud gồm các bước chính sau:\n\n1. **Lưu trữ Container Image:** Đẩy và lưu trữ image vào registry (**ECR** trên AWS hoặc **Artifact Registry** trên GCP).\n2. **Quản lý Cấu hình & Bảo mật (Secrets):** Cung cấp credentials khi container khởi chạy (tuyệt đối không để thông tin bảo mật trong image hoặc log).\n3. **Triển khai Dịch vụ (Compute & Scheduling):** \n   - **AWS:** Dùng **ECS** để lập lịch dịch vụ và **Fargate** cung cấp hạ tầng tính toán.\n   - **GCP:** Dùng **Cloud Run** để chạy và phục vụ container.\n4. **Giám sát & Ghi log:** Chuyển log ứng dụng về **CloudWatch** (AWS) hoặc **Cloud Logging** (GCP)."}
```

## Đối chiếu log

```text
2026-12-01T04:29:07.460000+00:00 ecs/chatbot/15bcb24358ad494e8ccbb2b8bfcd4b52 INFO:     chat_ok request_id=981c4b704e694f1e848ef2b9a1b945fe version=v1 latency_ms=6766 tool_calls=3
```

- `request_id`: `981c4b704e694f1e848ef2b9a1b945fe` (khớp với response `DAY16_SMOKE`)
- Release (`version`): `v1`
- `latency_ms`: `6766`
- `tool_calls`: `3`

## Danh tính, đường request và secret

- **Danh tính deploy**: IAM user (`day16-2A202603823`, profile `day16` trong AWS Account `<AWS_ACCOUNT_ID>`) chạy `./aws/lab.sh deploy v1` để tạo/cập nhật CloudFormation stack, build và push image lên ECR, tạo ECS service.
- **Danh tính runtime**: ECS Task Execution Role do CloudFormation tạo cho stack `day16-2a202603823`, chỉ có quyền kéo image từ ECR repo của stack, ghi log vào CloudWatch log group `/ecs/day16-2a202603823` và đọc đúng ARN của secret trong Secrets Manager. Container không cần ECS Task Role riêng vì chỉ gọi HTTPS ra Gemini API.
- **Đường request**: Request đi từ máy gọi (`STUDENT_CIDR` `/32`) → Internet Gateway → VPC public subnet → Security Group (chỉ cho phép TCP cổng `8080` từ IPv4 `/32` của học viên) → Public IPv4 của task ECS Fargate → container Uvicorn lắng nghe tại `0.0.0.0:8080`.
- **Nơi lưu và cách nhận secret**: `LLM_API_KEY` được lưu trong AWS Secrets Manager dưới dạng secret do học viên tự tạo bằng `./aws/lab.sh create-secret` (`day16/day16-2a202603823/llm-api-key/gemini`). Khi task khởi động, ECS Task Execution Role đọc secret theo ARN và inject vào biến môi trường `LLM_API_KEY` của container qua trường `Secrets` trong Task Definition.

## Dọn tài nguyên

- **Lệnh thu hồi stack & hạ tầng (`./aws/lab.sh destroy`)** — tên lab: `day16-2a202603823`:
```text
cleanup_ok lab=day16-2a202603823
```

- **Xóa AWS Secrets Manager secret (`aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"`)**:
```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-2a202603823/llm-api-key/gemini-WsYF0p",
    "Name": "day16/day16-2a202603823/llm-api-key/gemini",
    "DeletionDate": "2026-12-31T11:38:02.979000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

- Lần thử đầu với `gemini-3.1-flash-lite` gặp `502` (`GraphRecursionError` do vượt quá `recursion_limit=8`); lần thử với `gemini-2.5-flash` gặp `502` (`GoogleModelNotFoundError` do API key mới trả `HTTP 404` cho model này). Sau khi chuyển sang `gemini-3.6-flash`, deploy và verify thành công (`status: ok`, `tool_calls=3`).
