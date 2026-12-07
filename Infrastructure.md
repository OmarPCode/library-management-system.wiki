# Infrastructure

## Resources

| Resource | Name | Environment | Created with |
|---|---|---|---|
| Cloudflare D1 database | `biblioteca-db-dev` | Dev | Terraform |
| Cloudflare D1 database | `biblioteca-db-prod` | Prod | Terraform |
| Cloudflare Pages project | `biblioteca-frontend-dev` | Dev | Terraform |
| Cloudflare Pages project | `biblioteca-frontend-prod` | Prod | Terraform |
| Cloudflare Worker | `biblioteca-backend` | Dev | Wrangler (pipeline) |
| Cloudflare Worker | `biblioteca-backend-prod` | Prod | Wrangler (pipeline) |

The Terraform code is in the [`infra/`](https://github.com/OmarPCode/library-management-system/tree/main/infra) folder of the repository.

## Diagram

```mermaid
graph TB
    Dev["Developer"]

    subgraph GitHub
        Repo["library-management-system (monorepo)"]
        Actions["GitHub Actions CI/CD"]
        DockerHub["Docker Hub images"]
    end

    subgraph Terraform["infra/ (Terraform)"]
        TF["terraform apply - Cloudflare provider"]
    end

    subgraph CF_Dev["Cloudflare - Dev"]
        Pages_Dev["Pages Dev<br/>biblioteca-frontend-dev.pages.dev"]
        Worker_Dev["Worker Dev<br/>biblioteca-backend.omar-3b9.workers.dev"]
        D1_Dev["D1 Dev<br/>biblioteca-db-dev"]
    end

    subgraph CF_Prod["Cloudflare - Prod"]
        Pages_Prod["Pages Prod<br/>biblioteca-frontend-prod.pages.dev"]
        Worker_Prod["Worker Prod<br/>biblioteca-backend-prod.omar-3b9.workers.dev"]
        D1_Prod["D1 Prod<br/>biblioteca-db-prod"]
    end

    APM["Sentry APM"]

    Dev --> Repo
    Repo --> Actions
    Actions --> DockerHub
    Actions --> Pages_Dev
    Actions --> Worker_Dev
    Actions -->|"Approval required"| Pages_Prod
    Actions -->|"Approval required"| Worker_Prod
    TF --> D1_Dev
    TF --> Pages_Dev
    TF --> D1_Prod
    TF --> Pages_Prod
    Worker_Dev --> D1_Dev
    Worker_Prod --> D1_Prod
    Worker_Dev --> APM
    Worker_Prod --> APM
```
