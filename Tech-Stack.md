# Tech Stack

## Frontend
| Technology | Use |
|---|---|
| **React 18** | UI library |
| **Vite** | Build tool and dev server |
| **React Router v6** | Page navigation |
| **Cloudflare Pages** | Hosting and deployment |

## Backend
| Technology | Use |
|---|---|
| **Node.js 20** | JavaScript runtime |
| **Hono** | Web framework (similar to Express, optimized for Workers) |
| **Cloudflare Workers** | Serverless runtime for the API |
| **Cloudflare D1** | Serverless SQLite database |

## Testing
| Technology | Use |
|---|---|
| **Jest 29** | Unit testing framework |
| **jest-junit** | Test reports in JUnit format |
| **LCOV / Cobertura** | Code coverage reports |

## DevOps
| Technology | Use |
|---|---|
| **Docker** | Containerization |
| **Docker Hub** | Image registry (`biblioteca-backend`, `biblioteca-frontend`) |
| **GitHub Actions** | CI/CD pipeline |
| **GitHub Projects** | Backlog and Kanban board |
| **Terraform** | Infrastructure as code (Cloudflare provider) |
| **Wrangler** | Cloudflare CLI to deploy Workers and Pages |

## Monitoring
| Technology | Use |
|---|---|
| **Sentry** | APM: traces, errors and logs |
| **Cloudflare Analytics** | Metrics: requests, errors and CPU time |
