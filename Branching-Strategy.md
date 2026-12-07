# Branching Strategy

## Simplified Git Flow

| Branch | Purpose | Deployment |
|---|---|---|
| `main` | Stable version, ready for production | Cloudflare Prod (with approval) |
| `develop` | Integrates features before they go to `main` | Cloudflare Dev (automatic) |
| `feature/*` | New features | No deployment |
| `hotfix/*` | Urgent fixes on `main` | Prod after a pull request |

## Protection rules

- **`main`** and **`develop`** require a pull request with one approval.
- Direct pushes to either branch are not allowed.
- Each feature is developed in its own `feature/name` branch.

## Branch examples

```
feature/auth
feature/books-crud
feature/categories-crud
feature/loans
feature/frontend-catalog
feature/sentry-apm
hotfix/fix-loan-validation
```

## Workflow

```
feature/my-change
      │
      │  Pull request + code review
      ▼
   develop ──────────────► Deploy to Dev (automatic)
      │
      │  Pull request + approval
      ▼
    main ────────────────► Deploy to Prod (manual approval)
```
