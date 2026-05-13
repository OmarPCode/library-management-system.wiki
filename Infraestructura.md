# Diagrama de Infraestructura

## Recursos Creados con Terraform

| Recurso | Nombre | Ambiente |
|---|---|---|
| Cloudflare D1 Database | `biblioteca-db-dev` | Desarrollo |
| Cloudflare D1 Database | `biblioteca-db-prod` | Producción |
| Cloudflare Pages | `biblioteca-frontend-dev` | Desarrollo |
| Cloudflare Pages | `biblioteca-frontend-prod` | Producción |
| Cloudflare Workers | `biblioteca-backend` (env dev) | Desarrollo |
| Cloudflare Workers | `biblioteca-backend-prod` (env prod) | Producción |

## Diagrama

```mermaid
graph TB
    Dev["👨‍💻 Desarrollador"]

    subgraph GitHub
        Repo["biblioteca-sistema (monorepo)"]
        Actions["GitHub Actions CI/CD"]
        DockerHub["Docker Hub omarpcode/biblioteca-*"]
    end

    subgraph Terraform["infra-terraform"]
        TF["terraform apply - Cloudflare Provider"]
    end

    subgraph CF_Dev["Cloudflare — Dev"]
        Pages_Dev["Pages Dev\nbiblioteca-frontend-dev.pages.dev"]
        Worker_Dev["Worker Dev\nbiblioteca-backend.workers.dev"]
        D1_Dev["D1 Dev\nbiblioteca-db-dev"]
    end

    subgraph CF_Prod["Cloudflare — Prod"]
        Pages_Prod["Pages Prod\nbiblioteca-frontend-prod.pages.dev"]
        Worker_Prod["Worker Prod\nbiblioteca-backend-prod.workers.dev"]
        D1_Prod["D1 Prod\nbiblioteca-db-prod"]
    end

    APM["Sentry APM"]

    Dev --> Repo
    Repo --> Actions
    Actions --> DockerHub
    Actions --> Pages_Dev
    Actions --> Worker_Dev
    Actions -->|"Aprobación requerida"| Pages_Prod
    Actions -->|"Aprobación requerida"| Worker_Prod
    TF --> CF_Dev
    TF --> CF_Prod
    Worker_Dev --> D1_Dev
    Worker_Prod --> D1_Prod
    Worker_Dev --> APM
    Worker_Prod --> APM
```
