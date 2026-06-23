# Security Design

## 1. IAM model
- Roles: ... (least privilege)
- Cross-account assume-role pattern
- Service-to-service auth: IAM SigV4
- **Per-tenant IAM role + permission boundary** (tenant isolation)

## 2. Secrets management
- AWS Secrets Manager / Parameter Store
- Rotation policy

## 3. Network policy
- VPC topology
- Security groups + **inter-tenant communication blocked**
- WAF / Shield configuration

## 4. Audit trail
- Format (JSON schema)
- Storage (S3 Object Lock, retention 90+ days)
- Query interface

## 5. Compliance touch
- SOC2 controls touched
- Data residency considerations
- **GDPR-style tenant data deletion + retention policy**

## 6. Threat model (STRIDE)
| Threat | Component | Mitigation |
|---|---|---|
| Spoofing | API GW | JWT + IAM |
| Tampering | Audit log | Object Lock |
| ... | | |

## 7. Incident response runbook (high-level)
- Detection
- Containment
- Eradication
- Recovery
- Post-mortem