# Getting Started

This page explains how to run the project on your computer and how to deploy it to your own Cloudflare account.

## Requirements

- [Node.js 20](https://nodejs.org/) or later
- [Git](https://git-scm.com/)
- A free [Cloudflare](https://dash.cloudflare.com/sign-up) account
- To deploy: [Terraform 1.5+](https://developer.hashicorp.com/terraform/install) and a free [Docker Hub](https://hub.docker.com/) account

## Run it locally

### 1. Clone the repository

```bash
git clone https://github.com/OmarPCode/library-management-system.git
cd library-management-system
```

### 2. Start the backend

```bash
cd backend
npm install
npx wrangler d1 execute biblioteca-db-dev --local --file=src/db/schema.sql
npx wrangler d1 execute biblioteca-db-dev --local --file=src/db/seed.sql
npm run dev
```

The second and third commands create the tables and load sample data in a local copy of the database, so you do not need a cloud database to develop. The API runs at `http://localhost:8787`. Check it with:

```bash
curl http://localhost:8787/health
```

### 3. Start the frontend

In another terminal:

```bash
cd frontend
npm install
VITE_API_URL=http://localhost:8787 npm run dev
```

On Windows PowerShell, set the variable first:

```powershell
$env:VITE_API_URL = "http://localhost:8787"
npm run dev
```

Open the URL that Vite prints (usually `http://localhost:5173`).

### 4. Run the tests

```bash
cd backend
npm test
```

Jest runs the unit tests for the books, categories and loans services and prints a coverage report.

## Deploy to your own Cloudflare account

### 1. Create the infrastructure with Terraform

The D1 databases and the Pages projects are defined in the [`library-management-infra`](https://github.com/OmarPCode/library-management-infra) repository.

```bash
git clone https://github.com/OmarPCode/library-management-infra.git
cd library-management-infra
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` with your Cloudflare API token and account ID (never commit this file), then run:

```bash
terraform init
terraform apply
```

Terraform creates:

| Resource | Name |
|---|---|
| D1 database (dev) | `biblioteca-db-dev` |
| D1 database (prod) | `biblioteca-db-prod` |
| Pages project (dev) | `biblioteca-frontend-dev` |
| Pages project (prod) | `biblioteca-frontend-prod` |

The output shows the IDs of the two databases.

### 2. Connect the backend to the databases

In `backend/wrangler.toml`, replace the two `database_id` values with the IDs from the Terraform output. Then create the tables in each database:

```bash
cd backend
npx wrangler d1 execute biblioteca-db-dev  --remote --file=src/db/schema.sql
npx wrangler d1 execute biblioteca-db-prod --remote --file=src/db/schema.sql
```

Add `--file=src/db/seed.sql` in a second run if you want sample data.

### 3. Point the frontend to your backend

The first deployment of the Worker prints its URL (`https://biblioteca-backend.<your-subdomain>.workers.dev`). Update the two `VITE_API_URL` values in `.github/workflows/frontend.yml` with your dev and prod URLs.

### 4. Configure GitHub

In your fork, go to **Settings → Secrets and variables → Actions** and add:

| Secret | Where to get it |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare → My Profile → API Tokens → Create Token. Use the *Edit Cloudflare Workers* template and add **Cloudflare Pages: Edit** and **D1: Edit**. |
| `CLOUDFLARE_ACCOUNT_ID` | The ID in your Cloudflare dashboard URL (`dash.cloudflare.com/<account-id>/home`) |
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_PASSWORD` | A Docker Hub personal access token with **Read & Write** permission |

Then go to **Settings → Environments** and create:

- `dev`, with no rules.
- `prod`, with **Required reviewers** enabled, so production deployments wait for approval.

### 5. Deploy

- Push to `develop` to deploy to the dev environment.
- Push to (or merge into) `main` to deploy to production. Open the run in the **Actions** tab and click **Review deployments → Approve and deploy**.

See [Deployment](Deployment) for the full pipeline.

## Troubleshooting

| Problem | Solution |
|---|---|
| The frontend shows `Error 404` or a network error | Check that `VITE_API_URL` points to a running backend |
| `no such table: books` | The schema was not loaded. Run the `schema.sql` command for that database |
| The Docker step fails in the pipeline | Check `DOCKER_USERNAME` and `DOCKER_PASSWORD`, and that the token has Read & Write permission |
| The deploy step fails with an authentication error | Check `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`, and that the token includes Pages and D1 permissions |
| The production deploy never starts | It is waiting for approval in the **Actions** tab |
