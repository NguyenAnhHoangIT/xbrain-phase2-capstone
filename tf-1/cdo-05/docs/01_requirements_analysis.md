# Requirements Analysis - Task force 1 · CDO 05

<!-- Doc owner: CDO-05 Leader
     Status: Draft (W11 T2-T3) → Final (W11 T6 Pack #1) → Refined (W12 T4 Pack #2)
     Word target: 800-1500 từ -->

## 1. Đề tài context

Client là **CTO của một SaaS startup B2B** (~20.000 active user, ~50 microservices production). On-call team gồm **8 engineer** đang burnout nặng do mỗi tuần phải xử lý thủ công **~50+ alert**, mỗi alert tốn 30-60 phút (dig log → query metric → mở Jira ticket viết tay → ping team owner). 80% công việc là lặp đi lặp lại, MTTR tăng dần mà Board hỏi mỗi quý CTO không trả lời được vì không có data đo lường.

**Triage Hub** sẽ tự động hóa quy trình này theo 4 bước khi alert fire:

1. **Gather context** — logs + metrics + recent deploys + alert metadata.
2. **AI diagnose** — gọi AI Engine để chẩn đoán root cause + đề xuất remediation steps/commands cụ thể (actionable, không generic) kèm confidence score.
3. **Tạo Jira ticket** — có structure đầy đủ, audit trail link ticket field.
4. **Ping team owner qua Slack** — 1-click acknowledge.

Engineer chỉ **confirm + act**, không dig from zero. **KHÔNG auto-remediation** — AI chỉ diagnose + suggest, human-in-the-loop luôn giữ.

## 2. Infra non-functional requirements

| NFR | Target | Justification |
|---|---|---|
| Tenant Data Isolation | 100% strict — không leak cross-tenant | Mọi data path (queue, DB, storage, logs) phải gắn `tenant_id`; IAM policy enforce isolation. |
| Auditability & Traceability | 100% AI decisions logged | Immutable audit store, mỗi record gắn `trace_id` ↔ `ticket_id` ↔ `tenant_id`. |
| Burst Handling | Xử lý alert spike khi critical service down | High-severity = cascading alerts → infra phải auto-scale tức thì, không nghẽn pipeline. |
| SLO p99 latency (routing) | < 1000ms cho event routing | CloudWatch Alarm → EventBridge → Lambda trigger < 1s (native integration). LLM latency nằm ngoài (10-30s). |
| Security baseline | IAM least-priv + Data sanitization | Regex masking PII trước khi gửi AI, encryption at rest/in-transit, no hardcoded secrets. |
| Resilience / Fallback | Graceful degradation | Retry + exponential backoff + DLQ cho mọi external call; fallback khi Jira/Slack/Bedrock down. |
| Observability | Metrics + logs cho mọi AI invocation | Emit latency, confidence, error rate per invocation → tracing end-to-end. |

## 3. Differentiation angle (KEY)

- **Angle chọn**: Event-driven Hybrid (Serverless pipeline + EKS AI Engine)
- **Why this angle**: **Cost + Burst scalability** — CloudWatch Alarms fire → EventBridge route (native) → Lambda xử lý pay-per-use (gần $0 khi idle). Lambda concurrency limit bảo vệ AI Engine khi burst. EKS cho AI engine cần container runtime ổn định, model always loaded.
- **Trade-off chấp nhận**: Cold start latency Lambda (+1-3s) — chấp nhận được vì quy trình hiện tại tốn 30-60 phút/alert. EKS ops overhead — team có nền tảng DevOps/K8s.
- **Locked T3 W11**: `23/06/2026`

## 4. Comparison với 2 nhóm cùng task force

| Aspect | CDO-05: Hybrid (Serverless + EKS) | Nhóm khác |
|---|---|---|
| Compute pattern | EKS (AI engine) | `[Điền sau]` |
| Storage | DynamoDB (Audit/State) + S3 (Archive) + ECR (AI images) | `[Điền sau]` |
| Cost profile | Pipeline near-zero idle. EKS min 1 node always-on + Karpenter auto-scale. | `[Điền sau]` |
| Ops complexity | Pipeline: thấp (serverless). EKS: trung bình (cluster mgmt, helm, networking). | `[Điền sau]` |
| Latency profile | Lambda cold start + EKS AI inference (model always loaded = fast). | `[Điền sau]` |
| **Win axis** | **Stable AI runtime (EKS) + K8s portability** | `[Điền sau]` |

## 5. Constraints

- **Cloud Provider**: AWS only (no multi-cloud) — hard constraint từ Client.
- **Region**: **us-east-1** only (single-region, không multi-region).
- **Timeline**: 2-week build, **Code freeze T4 W12 18h**. Contracts với nhóm AI freeze T5 W11.
- **Budget**: $X / 2 tuần (giới hạn AWS resources + Bedrock invocation cost).
- **Data**: Synthetic / sanitized data only — không dùng real production data.
- **Scope limitation (Out of Scope — Client đã confirm)**:
  - ❌ Auto-remediation (chỉ diagnose + suggest, giữ human-in-the-loop).
  - ❌ Multi-region deployment.
  - ❌ ServiceNow integration build (Jira-first; ServiceNow design-only).
  - ❌ PagerDuty integration (Slack là kênh notify duy nhất).
  - ❌ Historical ticket migration / backfill (forward-process new tickets only).
  - ❌ Auto-retrain pipeline (collect feedback + design retrain trigger OK, build pipeline thì không).
  - ❌ Custom UI / dashboard (dùng Jira + Slack interactive đủ).
  - ❌ Cost forecasting / capacity prediction / self-heal (scope của TF2/TF3/TF4).
  - ❌ GDPR Article 17 erasure API build (design-only).

## 6. Open questions (cần clarify với Client / Nhóm AI)

### Hỏi Nhóm AI (Contract negotiation):
- [x] **Q9 — AI API Contract (Sync vs Async)**: ~~Sync hay Async?~~ **Đã chốt: Sync**. `POST /v1/triage` — request-response đồng bộ. P99 latency target < 2s. Lambda gọi sync, chờ response rồi tạo Jira + Slack. Response trả sẵn `ticket_payload` + `slack_payload` + `audit_id`. *(Nguồn: ai-api-contract.md)*
- [x] **Q10 — AI Engine deployment**: ~~Engine sống ở đâu?~~ **AI team chọn: ECS Fargate** (behind internal ALB), KHÔNG phải EKS. ⚠️ CDO-05 đang thiết kế theo EKS → **cần thống nhất lại**. Cluster: `tf-1-aiops-cluster`, service: `tf1-ai-triage-engine`, image: ECR `tf1/ai-triage-engine`. *(Nguồn: deployment-contract.md)*
- [x] **Q10a — Compute specs**: ~~CPU/RAM/GPU?~~ **Đã chốt**: CPU 512 (skeleton) / 1024 (khi bật LLM). RAM 1024MB / 2048MB. **Không cần GPU**. Replicas min 2, max 6. Autoscale: CPU 70% hoặc 100 req/task. Port: 8080. *(Nguồn: deployment-contract.md)*
- [x] **Q10b — Health check**: ~~Endpoint gì?~~ **Đã chốt**: `GET /healthz` → `200 {"status":"ok"}`. Interval 30s, healthy threshold 2, unhealthy threshold 3. *(Nguồn: deployment-contract.md)*
- [x] **Q11 — Telemetry contract**: ~~Platform cần gì?~~ **Đã chốt**: Platform cung cấp bounded query by `tenant_id + service + env + time_window`. Metrics (latency p50/p95/p99, error rate, RPS, saturation). Logs (max 50 lines/service/incident, PII redacted). Recent deploys. Ownership + runbooks. Time window: 15min trước + 5min sau alert. Freshness: metrics < 60s, logs < 120s. *(Nguồn: observability-data-contract.md + telemetry-contract.md)*