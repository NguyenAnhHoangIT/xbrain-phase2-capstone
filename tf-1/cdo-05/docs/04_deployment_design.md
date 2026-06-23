# Deployment & CI/CD Design

## 1. IaC strategy
- Tool: Terraform / CDK / CloudFormation
- Module structure
- State management

## 2. CI/CD pipeline
- Build → Test → Scan → Deploy
- GitHub Actions / GitLab / Jenkins
- Quality gates

## 3. GitOps
- ArgoCD / Flux
- Sync waves
- Drift detection

## 4. Deployment strategy
- Canary / Blue-green / Rolling
- Abort criteria
- Rollback method + RTO

## 5. Environment separation
- Sandbox / Staging / Prod
- Promotion process

## 6. Secrets in pipeline
- How CI access secrets without leak