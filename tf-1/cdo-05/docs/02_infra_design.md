# Infrastructure Design - Task force 1 · CDO 05

## 1. Architecture diagram

Mermaid or PNG - major components + AWS services + data flow.

## 2. Component table

| Component | Service | Reason | Cost note |
|---|---|---|---|

## 3. Differentiation angle deep-dive

### 3.1. Phân tích workload pattern → chọn compute model

| Đặc tính | Giá trị | Hàm ý cho infra |
|---|---|---|
| Alert volume trung bình | ~50/tuần ≈ ~7/ngày ≈ **0.3 alert/giờ** | Phần lớn thời gian hệ thống **nhàn rỗi** (idle) → trả tiền cho infra chạy 24/7 là lãng phí. |
| Alert spike (burst) | High-severity scenario → **hàng chục cascading alerts trong vài phút** | CloudWatch **Composite Alarms** gom nhiều alarm liên quan → fire 1 event duy nhất, giảm noise. Không cần SQS batch. |
| Execution duration per alert | ~10-60s (gather context + call AI + create ticket + notify) | **Ngắn hạn**, phù hợp Lambda (max 15 phút), không cần long-running process. |
| Workflow complexity | 4 bước tuần tự, linear, không có approval gate giữa chừng | Lambda đơn xử lý được toàn bộ flow, retry bằng application-level code (try/catch + backoff). Không cần orchestrator riêng. |
| Traffic pattern | **Unpredictable**, event-driven (không phải request-response liên tục) | Không phù hợp với mô hình server luôn chạy đợi request. |
| Số lượng integration | 5+ external systems (CloudWatch, Bedrock, Jira, Slack, EKS AI) | Mỗi integration có thể fail → cần retry/DLQ cho từng call. |

### 3.2. Mapping: Client requirement → AWS Service → Lý do chọn

**Pipeline flow**: `CloudWatch Alarm → EventBridge (native) → Lambda → AI Engine (EKS) → Jira + Slack`

| Client cần gì | AWS Service CDO chọn | Vai trò cụ thể | Tại sao service này (không phải alternative) |
|---|---|---|---|
| Thu thập metrics từ EKS (Prometheus) + AWS services | **CloudWatch Agent** | Scrape Prometheus metrics từ EKS pods → đẩy vào CloudWatch Metrics. AWS-native services (Lambda, API GW) tự emit vào CloudWatch. | Unified monitoring: tất cả metrics + logs ở 1 nơi. Không cần duy trì Prometheus TSDB riêng. |
| Phát hiện bất thường + fire alert | **CloudWatch Alarms** (Anomaly Detection + Composite) | **Anomaly Detection**: dùng ML học pattern bình thường, alert khi metric lệch band dự đoán — phát hiện creeping degradation (latency tăng dần, error rate nhích lên) mà threshold cố định bỏ lỡ. **Composite Alarms**: gom nhiều alarm liên quan (ví dụ: Service B latency + Service A error rate) → fire **1 alarm duy nhất** thay vì 20 alarm riêng lẻ → giảm noise, không cần SQS batch. Native EventBridge integration. | Thay thế Prometheus Alertmanager. Anomaly Detection giải quyết creeping issues trong microservice. Composite Alarms giảm cascading noise. |
| Định tuyến alert event theo severity/type | **Amazon EventBridge** | Nhận alarm events từ CloudWatch (native), filter + route theo severity/tenant, trigger Lambda | Content-based routing, built-in retry + DLQ, schema registry. CloudWatch Alarms → EventBridge là zero-config. |
| Nhận Slack interactive payload (1-click acknowledge) | **API Gateway** (REST) | HTTPS endpoint chỉ cho Slack button callbacks | Serverless, auto-scale. Không dùng để nhận alert nữa — chỉ Slack interactive. |
| Xử lý toàn bộ flow: gather context → sanitize PII → call AI → create ticket → notify | **AWS Lambda** | Stateless compute xử lý trọn pipeline trong 1 invocation (~15-40s). **Reserved concurrency** giới hạn concurrent calls → bảo vệ AI Engine khỏi burst overload. | Pay-per-invocation (idle = $0), auto-scale 0→1000. Concurrency limit = rate limiter tự nhiên, không cần SQS. |
| **Host AI Engine (inference)** | **Amazon EKS** | Kubernetes cluster chạy AI engine container do nhóm AI cung cấp. Expose internal endpoint (ClusterIP/ALB) để Lambda gọi. | AI model cần container runtime ổn định, model loading time dài (không phù hợp Lambda cold start), có thể cần GPU node (p3/g5). Nhóm AI deliver dạng Docker image → EKS deploy tự nhiên. |
| DLQ cho event thất bại | **Amazon SQS** | Dead Letter Queue — chỉ dùng làm DLQ target cho EventBridge khi Lambda fail | EventBridge DLQ target bắt buộc là SQS/SNS. Không dùng SQS làm primary queue. |
| Thông báo fallback / fan-out alert | **Amazon SNS** | Push notification tới nhiều subscriber (Slack fallback channel, email, etc.) | Fan-out pattern, cross-service notification khi DLQ trigger hoặc system error. |
| Lưu audit trail + ticket state | **DynamoDB** | NoSQL store — ghi audit record (AI decision + ticket link + tenant_id + trace_id) | Single-digit ms latency, pay-per-request mode. Partition key = `tenant_id`, sort key = `timestamp` → enforce tenant isolation ở data layer. |
| Lưu trữ dài hạn audit evidence | **S3 + Object Lock** | Immutable archive — retention 90+ ngày, SOC2 compliance | Object Lock (WORM) ngăn xoá/sửa audit log, lifecycle policy tự động chuyển sang Glacier. |
| Secrets (Jira API key, Slack token, Bedrock credentials) | **AWS Secrets Manager** | Centralised secret store + auto rotation | Tránh hardcode, IAM-controlled access, rotation policy cho SOC2. |
| Tracing end-to-end | **AWS X-Ray + CloudWatch** | Distributed tracing từ CloudWatch Alarm → EventBridge → Lambda → EKS AI → external calls | Đo p99 latency, trace bottleneck, evidence cho SLO reporting. Unified với CloudWatch Dashboard. |

### 3.3. Why this angle (trục đánh giá)

| Trục đánh giá | Hybrid (Serverless + EKS) đáp ứng thế nào | Map với client requirement |
|---|---|---|
| **Cost** | Pipeline serverless: pay-per-use, **gần $0 khi idle**. CloudWatch Alarms + EventBridge + Lambda = ít service, ít chi phí. EKS: chi phí cố định cho cluster (control plane $0.10/hr + node group), nhưng AI engine cần always-on. Dùng **Karpenter** auto-scale node → tối ưu khi idle. | Startup nhạy cảm chi phí, nhưng AI inference cần compute ổn định. |
| **Burst scalability** | Composite Alarms gom cascading alerts → fire ít event hơn → ít Lambda concurrent. Lambda reserved concurrency giới hạn thêm → bảo vệ AI Engine. EKS HPA auto-scale AI pods. | Cascading alerts từ 1 root cause → Composite Alarm fire 1 event → 1 AI call → 1 Jira ticket. Không spam engineer. |
| **Ops complexity** | Pipeline: CloudWatch (native) + EventBridge + Lambda = rất ít ops, không cần maintain Prometheus Alertmanager riêng. EKS = cần quản lý cluster, nhưng CDO team có nền tảng DevOps/K8s. | Unified monitoring (CloudWatch) = 1 dashboard cho mọi thứ. |
| **Resilience** | Pipeline: EventBridge retry + DLQ (SQS) + Lambda application-level retry. EKS: pod restart policy, liveness/readiness probes, multi-AZ node group. | Bedrock/Slack/Jira down → graceful fallback. AI pod crash → K8s tự restart. |
| **Integration** | Lambda gọi AI endpoint trên EKS qua internal ALB/Service. Nhóm AI chỉ cần deliver Docker image → CDO deploy lên EKS. | Tách rõ responsibility: CDO own platform, AI team own model. |

### 3.4. Trade-off chấp nhận

| Trade-off | Mức độ ảnh hưởng | Mitigation | Tại sao chấp nhận được |
|---|---|---|---|
| **Cold start latency** (Lambda) | +1-3s cho invocation đầu tiên sau idle | Provisioned Concurrency cho critical path nếu cần; SLO routing < 1s chỉ tính event routing (API GW → EventBridge). | Quy trình hiện tại tốn 30-60 phút/alert. Thêm 2s cold start = không đáng kể. |
| **Không có orchestrator** (bỏ Step Functions) | Retry/error handling phải viết trong Lambda code | Application-level try/catch + exponential backoff. Nếu Jira fail sau khi AI đã response → lưu AI result vào DynamoDB, retry tạo ticket riêng. | Flow linear, không có approval gate → orchestrator là over-engineering. Volume thấp, dễ debug từ CloudWatch Logs. |
| **EKS ops overhead** | Cần quản lý cluster, node group, networking, helm charts | Dùng EKS managed node group + Karpenter auto-scaling. Terraform module hóa toàn bộ. Team có nền tảng DevOps/K8s. | CDO team 10 người DevOps → EKS là core competency, không phải overhead. |
| **EKS cost (always-on)** | EKS control plane $0.10/hr + node group EC2 cost 24/7 | Karpenter scale-to-zero node khi không có request. Dùng Spot instances cho non-critical workload. Graviton (ARM) instances cho cost-saving. | AI engine cần model loaded in memory → cold start model quá lâu nếu scale-to-zero hoàn toàn. Chấp nhận min 1 node. |
| **Vendor lock-in** (all AWS) | Không portable sang cloud khác | Client đã chốt AWS-only, us-east-1. Kubernetes workload (EKS) vẫn portable hơn pure serverless. | Hard constraint từ Client. EKS ít lock-in hơn Lambda. |
| **Lambda payload limit** (6MB sync / 256KB async) | Alert payload lớn có thể vượt limit | Store payload trong S3, pass S3 reference qua Lambda. | Alert payload thường < 100KB. |
| **Anomaly Detection learning period** | Cần 2 tuần data để ML model học pattern bình thường | Giai đoạn đầu dùng threshold alarms song song. Sau 2 tuần data → chuyển sang Anomaly Detection. | Demo 2 tuần đủ để có baseline. Production sẽ chính xác hơn theo thời gian. |

## 4. Multi-tenant approach

- Tenant model: tenant_id format · X-Tenant-Id header · subscription tier
- Isolation pattern: silo / pool / bridge - justify
- Tenant onboarding flow + SLA (target < 30 min)
- Noisy neighbor mitigation (quota / rate-limit / reservation)

## 5. Alternatives considered

- Option A: ... (pros/cons)
- Option B: ... (pros/cons)
- Chosen: <which> - Reason: ...

## 6. Scaling strategy

- Vertical scale: ...
- Horizontal scale: ...
- Auto-scaling triggers: ...

## 7. Failure modes + recovery

| Failure | Detection | Recovery | RTO/RPO |
|---|---|---|---|

## 8. CDO-05 Deliverables (vai trò DevOps/Platform)

Dựa trên yêu cầu Client, CDO-05 chịu trách nhiệm:

| Deliverable | Mô tả | Output cụ thể |
|---|---|---|
| **Platform infra (Serverless)** | Event pipeline serverless | Terraform modules cho API GW, EventBridge, Lambda, SNS, SQS (DLQ only), DynamoDB, S3. |
| **Platform infra (EKS)** | Kubernetes cluster host AI engine | EKS cluster + managed node group + Karpenter + ALB Ingress + ECR. Nhóm AI deliver Docker image → CDO deploy. |
| **IaC** | Infrastructure as Code, reproducible | Terraform modules + Helm charts + state management (S3 backend + DynamoDB lock). |
| **CI/CD pipeline** | Build → Test → Scan → Deploy | GitHub Actions: lint → test → scan → terraform plan → deploy (Lambda + EKS). Helm chart deploy cho AI engine. |
| **Observability** | Monitoring + tracing + alerting | CloudWatch unified: Agent scrape Prometheus metrics + native AWS metrics + X-Ray tracing. **Anomaly Detection** phát hiện creeping degradation. **Composite Alarms** gom noise. CloudWatch Dashboard hiển thị tất cả. Custom metrics (MTTA/MTTR). |
| **AI endpoint integration** | Integrate AI engine trên EKS | Lambda gọi AI endpoint (EKS internal ALB/Service), handle response, retry + DLQ. |
| **E2E test** | signal → AI → ticket → notify chạy thật | 3 scenario test: high-severity + medium-severity + ambiguous signal. |
| **Demo video** | E2E 3 scenarios | Video chạy thật từ alert → ticket → Slack notify. |
| **Curveball readiness** | Respond 3 lần inject scope change | Infra phải flexible: thêm severity tier, thay schema, scale AI pods, v.v. |