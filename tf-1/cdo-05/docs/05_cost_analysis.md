# Cost Analysis

## 1. Cost model per tenant
| Component | Unit cost | Tenant avg usage | $/tenant/month |
|---|---|---|---|
| Compute | $X/hr | Y hr | $Z |
| Storage | $X/GB | Y GB | $Z |
| AI inference | $X/call | Y calls | $Z |
| **Total** | | | **$N** |

## 2. Cost at scale
- 10 tenants: $N × 10 = $...
- 50 tenants: ...
- 200 tenants: ...

## 3. Cost optimization applied
- Spot instances
- Reserved capacity
- Prompt caching
- Storage tiering

## 4. Cost vs alternatives (cùng task force)
- Nhóm khác A: ước tính $X/tenant
- Nhóm khác B: ước tính $Y/tenant
- Mình: $Z/tenant - lý giải trade-off

## 5. Measured actual (capstone)
$ spent over 2-week build period - split by service.