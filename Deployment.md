# Diagrama de Deployment

## Flujo de Despliegue

```mermaid
flowchart TD
    A["Desarrollador\ncrea feature branch"] --> B["git push feature/nueva-funcionalidad"]
    B --> C["Abrir Pull Request hacia develop"]
    C --> D{{"Code Review - aprobación requerida"}}
    D -->|"Aprobado"| E["Merge a develop"]
    E --> F["GitHub Actions se dispara"]

    F --> G["Build y Test"]
    G --> G1["npm ci"]
    G1 --> G2["npm run test:ci - Jest + Coverage"]
    G2 --> G3["Docker build + push Docker Hub"]

    G3 --> H["Deploy Dev - automático"]
    H --> H1["wrangler deploy --env dev"]
    H --> H2["wrangler pages deploy - Pages Dev"]

    H1 --> I["Ambiente Dev listo\nbiblioteca-frontend-dev.pages.dev"]

    I --> J["PR: develop hacia main"]
    J --> K{{"Aprobación manual requerida"}}
    K -->|"Aprobado"| L["Deploy Prod"]

    L --> L1["wrangler deploy --env prod"]
    L --> L2["wrangler pages deploy - Pages Prod"]
    L1 --> M["Ambiente Prod listo\nbiblioteca-frontend-prod.pages.dev"]
```

## Ambientes

| Ambiente | Frontend URL | Backend URL | Trigger |
|---|---|---|---|
| **Dev** | `biblioteca-frontend-dev.pages.dev` | `biblioteca-backend.workers.dev` | Push a `develop` |
| **Prod** | `biblioteca-frontend-prod.pages.dev` | `biblioteca-backend-prod.workers.dev` | Push a `main` + aprobación |
