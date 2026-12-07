# Deployment

## Deployment flow

```mermaid
flowchart TD
    A["Developer creates<br/>a feature branch"] --> B["git push feature/new-feature"]
    B --> C["Open a pull request to develop"]
    C --> D{{"Code review - approval required"}}
    D -->|"Approved"| E["Merge into develop"]
    E --> F["GitHub Actions runs"]

    F --> G["Build and test"]
    G --> G1["npm ci"]
    G1 --> G2["npm run test:ci - Jest + coverage"]
    G2 --> G3["Docker build + push to Docker Hub"]

    G3 --> H["Deploy to Dev - automatic"]
    H --> H1["wrangler deploy"]
    H --> H2["wrangler pages deploy - Pages Dev"]

    H1 --> I["Dev environment ready<br/>biblioteca-frontend-dev.pages.dev"]

    I --> J["Pull request: develop to main"]
    J --> K{{"Manual approval required"}}
    K -->|"Approved"| L["Deploy to Prod"]

    L --> L1["wrangler deploy --env prod"]
    L --> L2["wrangler pages deploy - Pages Prod"]
    L1 --> M["Prod environment ready<br/>biblioteca-frontend-prod.pages.dev"]
```

## Environments

| Environment | Frontend URL | Backend URL | Trigger |
|---|---|---|---|
| **Dev** | `biblioteca-frontend-dev.pages.dev` | `biblioteca-backend.omar-3b9.workers.dev` | Push to `develop` |
| **Prod** | `biblioteca-frontend-prod.pages.dev` | `biblioteca-backend-prod.omar-3b9.workers.dev` | Push to `main` + approval |

## Pipelines

There are two workflows in `.github/workflows/`, one for the backend and one for the frontend. Each one runs only when files in its folder change, and it can also be started manually (`workflow_dispatch`).

| Job | Backend | Frontend |
|---|---|---|
| Build and test | `npm ci`, Jest tests with coverage, upload JUnit and coverage reports | `npm ci`, build the dev and prod bundles, upload them as artifacts |
| Docker | Build and push `biblioteca-backend` | Build and push `biblioteca-frontend` |
| Deploy to Dev | `wrangler deploy` on push to `develop` | `wrangler pages deploy` on push to `develop` |
| Deploy to Prod | `wrangler deploy --env prod` on push to `main`, with approval | `wrangler pages deploy` on push to `main`, with approval |
