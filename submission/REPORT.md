# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phùng Quang Trà · 2A202604094 |
| Cloud và cách triển khai | AWS · CLI + CloudFormation (`./aws/lab.sh deploy v1`) trên ECS Fargate |
| Tên lab và Region | `day16-2a202604094` · `ap-southeast-2` |
| Release, provider và model | v1 · gemini · gemini-3.1-flash-lite |
| Image digest | `sha256:ac53dd9ab45fb34deddf57107d9ec3de70ab6bc3c61c97aca8d9e476f2a21b3e` |

## Deploy và kiểm chứng API

Secret do học viên tự tạo trước khi deploy (`./aws/lab.sh create-secret`):

```text
arn:aws:secretsmanager:ap-southeast-2:<account-id>:secret:day16/day16-2a202604094/llm-api-key/gemini-rbotX2
```

Đầu ra `./aws/lab.sh deploy v1` (image push lên ECR, stack cập nhật task definition và service):

```text
#16 pushing manifest for <account-id>.dkr.ecr.ap-southeast-2.amazonaws.com/day16-2a202604094:v1@sha256:ac53dd9ab45fb34deddf57107d9ec3de70ab6bc3c61c97aca8d9e476f2a21b3e 0.8s done
Successfully created/updated stack - day16-2a202604094
Deployed v1 (sha256:ac53dd9ab45fb34deddf57107d9ec3de70ab6bc3c61c97aca8d9e476f2a21b3e). Run aws/lab.sh endpoint to get the task URL.
```

Service ECS chạy trên Fargate:

```text
$ aws ecs describe-services --cluster day16-2a202604094 --services chatbot \
    --query 'services[0].[status,runningCount,desiredCount,events[0].message]'
ACTIVE  1  1  (service chatbot) has reached a steady state.
```

`./aws/lab.sh verify` (health `/healthz`, `/version`, `/chat` gọi tới public IPv4 của task, `http://<task-ip>:8080`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "d10438dfa04e4b5fb48556f85bd3d6ff", "reply": "Theo ghi chú Day 16 cho AWS, quy trình triển khai chatbot trên cloud bao gồm các bước chính sau:\n\n1.  **ECR (Amazon Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2.  **ECS (Amazon Elastic Container Service):** Quản lý và điều phối service chạy container.\n3.  **Fargate:** Cung cấp hạ tầng tính toán serverless để chạy container.\n4.  **CloudWatch:** Thu thập và lưu trữ log của hệ thống để theo dõi."}
```

`status: ok` là giá trị `/healthz` trả về. `app/smoke.py` chỉ in dòng `DAY16_SMOKE` khi health đạt, `/chat` có `reply` và `request_id`, và `version`, `provider`, `model` của `/chat` khớp `/version`.

## Đối chiếu log

`./aws/lab.sh logs` đọc log group CloudWatch `/ecs/day16-2a202604094`. Dòng `chat_ok` khớp `request_id` của lượt verify:

```text
2026-11-30T10:22:13.984000+00:00 ecs/chatbot/0ae092ac8698443d908bae3e45826c6a INFO:     chat_ok request_id=d10438dfa04e4b5fb48556f85bd3d6ff version=v1 latency_ms=2083 tool_calls=1
```

- Release: `v1`, khớp `version` trong `DAY16_SMOKE`.
- `tool_calls=1`, `latency_ms=2083`.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-admin` trong AWS account cá nhân, dùng qua AWS CLI profile `day16`. Danh tính này gọi CloudFormation tạo stack (VPC, ECR, ECS, IAM role, log group), đăng nhập ECR bằng `ecr get-login-password` để push image, và tạo secret trong Secrets Manager. Không dùng access key của root user.
- **Danh tính runtime:** task execution role do stack tạo, chỉ cho `ecs-tasks.amazonaws.com` assume (điều kiện `aws:SourceAccount`). Role chỉ được kéo image từ đúng ECR repo của stack, ghi log vào log streams của `/ecs/day16-2a202604094` và `secretsmanager:GetSecretValue` trên đúng ARN secret ở trên. `ecr:GetAuthorizationToken` dùng `Resource: '*'` vì action không hỗ trợ giới hạn theo resource. Container không có task role vì code chỉ gọi provider LLM qua HTTPS, không gọi AWS API.
- **Đường request:** máy học viên → Internet → Internet Gateway của VPC lab → public subnet → ENI của task Fargate (public IPv4, cổng 8080) → container `chatbot`. Security group chỉ nhận TCP 8080 từ IPv4 `/32` của học viên (`STUDENT_CIDR`) và chỉ cho HTTPS (443) đi ra để gọi Gemini API. Không dùng load balancer, nên URL lấy lại bằng `./aws/lab.sh endpoint` khi task bị thay.
- **Key runtime:** key Gemini nằm trong secret `day16/day16-2a202604094/llm-api-key/gemini` do học viên tự tạo. Khi task khởi động, ECS dùng execution role đọc secret theo ARN và inject vào biến môi trường `LLM_API_KEY` qua trường `Secrets` của task definition. Key không nằm trong image, task definition hay log.

## Dọn tài nguyên

Lệnh `./aws/lab.sh destroy` với `LAB_NAME=day16-2a202604094`, `AWS_REGION=ap-southeast-2`, từ cùng checkout đã deploy:

```text
cleanup_ok lab=day16-2a202604094
```

Kiểm tra sau khi dọn:

```text
$ aws cloudformation describe-stacks --stack-name day16-2a202604094
An error occurred (ValidationError) when calling the DescribeStacks operation: Stack with id day16-2a202604094 does not exist
$ aws ecs describe-clusters --clusters day16-2a202604094 --query 'clusters[].[clusterName,status]'
day16-2a202604094  INACTIVE
$ aws ecr describe-repositories --repository-names day16-2a202604094
An error occurred (RepositoryNotFoundException) ... The repository with name 'day16-2a202604094' does not exist
$ aws logs describe-log-groups --log-group-name-prefix /ecs/day16-2a202604094 --query 'length(logGroups)'
0
```

Secret tự tạo được lên lịch xóa bằng `aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "$AWS_LLM_SECRET_ARN"`:

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:<account-id>:secret:day16/day16-2a202604094/llm-api-key/gemini-rbotX2",
    "Name": "day16/day16-2a202604094/llm-api-key/gemini",
    "DeletionDate": "2026-12-30T17:25:16.910000+07:00"
}
```

### Dọn lại sau lượt L4 (trạng thái cuối)

Sau phần L4 (secret được khôi phục để chạy lại), dọn lần nữa bằng cùng lệnh, tên lab, Region và checkout:

```text
$ ./aws/lab.sh destroy
cleanup_ok lab=day16-2a202604094
$ aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "$AWS_LLM_SECRET_ARN"
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:<account-id>:secret:day16/day16-2a202604094/llm-api-key/gemini-rbotX2",
    "Name": "day16/day16-2a202604094/llm-api-key/gemini",
    "DeletionDate": "2026-12-30T18:34:11.328000+07:00"
}
$ aws cloudformation describe-stacks --stack-name day16-2a202604094
An error occurred (ValidationError) when calling the DescribeStacks operation: Stack with id day16-2a202604094 does not exist
$ aws ecr describe-repositories --repository-names day16-2a202604094
An error occurred (RepositoryNotFoundException) ... The repository with name 'day16-2a202604094' does not exist
$ aws logs describe-log-groups --log-group-name-prefix /ecs/day16-2a202604094 --query 'length(logGroups)'
0
```

## Phần tự chọn hoặc lỗi còn gặp

### L4 · Phát hành và quay lui `v1 → v2 → v1`

Chạy lại lab với cùng `LAB_NAME` sau lượt đầu. Secret đang chờ xóa được khôi phục bằng `aws secretsmanager restore-secret` trước khi deploy. Trình tự lệnh: `deploy v1` → `verify` → `deploy v2` → `verify` → `deploy v1` → `verify`.

```text
Deployed v1 (sha256:ac53dd9ab45fb34deddf57107d9ec3de70ab6bc3c61c97aca8d9e476f2a21b3e). Run aws/lab.sh endpoint to get the task URL.
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "069eea07f83443fc990aab32c7998e4c", ...}
Deployed v2 (sha256:ac53dd9ab45fb34deddf57107d9ec3de70ab6bc3c61c97aca8d9e476f2a21b3e). Run aws/lab.sh endpoint to get the task URL.
DAY16_SMOKE {"status": "ok", "version": "v2", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "b7ff8686fb0e46b29afb06e82dfc8406", ...}
Deployed v1 (sha256:ac53dd9ab45fb34deddf57107d9ec3de70ab6bc3c61c97aca8d9e476f2a21b3e). Run aws/lab.sh endpoint to get the task URL.
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "df7b47e5c7644cef9f8b0017465b8045", ...}
```

CloudWatch (`aws logs tail /ecs/day16-2a202604094 --since 1h --filter-pattern chat_ok`). Mỗi lần deploy, ECS chạy một task mới (log stream khác nhau):

```text
2026-11-30T10:37:52.444000+00:00 ecs/chatbot/8def2f9d0b2b49a0b7f53b3ff84cb2b4 INFO:     chat_ok request_id=069eea07f83443fc990aab32c7998e4c version=v1 latency_ms=4809 tool_calls=1
2026-11-30T10:42:30.041000+00:00 ecs/chatbot/e46d7288b5444eed91267a14f6593f84 INFO:     chat_ok request_id=b7ff8686fb0e46b29afb06e82dfc8406 version=v2 latency_ms=8437 tool_calls=2
2026-11-30T11:31:39.466000+00:00 ecs/chatbot/1c1a58a5ff644053b696acb5a22e38e0 INFO:     chat_ok request_id=df7b47e5c7644cef9f8b0017465b8045 version=v1 latency_ms=5809 tool_calls=2
```

Nhận xét:

- Code không đổi nên `v1` và `v2` build ra cùng một image digest. ECR dùng tag bất biến: tag `v2` là tag mới trỏ cùng digest. Khác biệt giữa hai release nằm ở task definition, cụ thể là biến `APP_VERSION`. `/version` trả `v2` rồi quay lại `v1`.
- Lần quay về `v1` dùng lại tag `v1` đã có trong ECR, không build lại. Script đọc digest theo tag rồi cập nhật stack, ECS chạy task mới theo task definition mới, rồi drain task `v2`.
- Ngay sau `deploy v2`, lần `verify` đầu báo `API verification failed (URLError)` vì task mới vừa khởi động. Chạy lại thì đạt.
- Trong lúc quay về `v1`, IPv4 public của máy học viên đổi, nên security group (chỉ nhận `STUDENT_CIDR` `/32`) chặn request và `verify` timeout dù task vẫn trả `/healthz 200 OK` trong log. Đặt lại `STUDENT_CIDR` theo IP mới rồi chạy lại `./aws/lab.sh deploy v1`. Lần này chỉ cập nhật rule security group, image và task definition giữ nguyên, rồi `verify` đạt.

### Đổi từ Google Cloud sang AWS

Ban đầu chọn Google Cloud nhưng project cá nhân không bật được billing. Console báo *"Your free trial requires a prepayment"* và *"Your service requires a one-time payment of at least ₫650,000 to become active."*, trang Credits không có Free Trial credit, `gcloud billing projects describe` trả về `billingEnabled: false`. Không deploy được lên Cloud Run, nên lượt chạy chuyển sang AWS Free plan.

### Giới hạn Region của AWS Free plan

Ở `us-east-1`, các API của CloudFormation, ECS, ECR, EC2 và Secrets Manager trả lỗi *"... with an explicit deny in a service control policy"*. `aws iam simulate-principal-policy` với `aws:RequestedRegion=ap-southeast-2` cho kết quả `allowed` cho toàn bộ action của lab, nên lượt chạy dùng `AWS_REGION=ap-southeast-2`.

### Chạy trên Windows (Git Bash)

- Windows không có lệnh `python3`, nên `aws/lab.sh`, `gcp/lab.sh` và `scripts/lab_state.sh` được đổi `python3` thành `python` (commit `fix`). Ngoài thay đổi này, logic script giữ nguyên.
- `aws.exe` bản Windows không đọc được đường dẫn kiểu `file:///c/...` hoặc `file:///tmp/...` mà script tạo ra. Đã dùng một wrapper `aws` cục bộ (ngoài repo) để đổi đường dẫn sang dạng Windows bằng `cygpath`, không sửa thêm script.
- Lần `verify` đầu lỗi `UnicodeEncodeError` khi in câu trả lời tiếng Việt (console `cp1252`). Chạy lại với `PYTHONUTF8=1` thì thành công. Lần gọi đó vẫn tới được service, thể hiện ở dòng log `chat_ok request_id=ef46e888604b4c70b5e1106a6611256d version=v1 latency_ms=2826 tool_calls=3`.
