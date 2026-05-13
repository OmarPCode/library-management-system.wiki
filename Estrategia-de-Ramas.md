# Estrategia de Ramas

## Modelo Git Flow Simplificado

| Rama | Propósito | Deploy |
|---|---|---|
| `main` | Versión estable lista para producción | Cloudflare Prod (con aprobación) |
| `develop` | Integración de features antes de pasar a main | Cloudflare Dev (automático) |
| `feature/*` | Nuevas funcionalidades | Sin deploy |
| `hotfix/*` | Correcciones urgentes sobre main | Prod después de PR |

## Reglas de Protección

- **`main`** y **`develop`**: requieren Pull Request con 1 aprobador
- No se permite push directo a ninguna de las dos ramas
- Cada feature se desarrolla en su propia rama `feature/nombre`

## Ejemplos de Ramas

```
feature/auth
feature/books-crud
feature/categories-crud
feature/loans
feature/frontend-catalog
feature/sentry-apm
hotfix/fix-loan-validation
```

## Flujo de Trabajo

```
feature/mi-cambio
      │
      │  Pull Request + Code Review
      ▼
   develop ──────────────► Deploy Dev (automático)
      │
      │  Pull Request + Aprobación
      ▼
    main ────────────────► Deploy Prod (con aprobación manual)
```
