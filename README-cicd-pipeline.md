# CI/CD Pipeline — Multi-Service GitHub Actions Workflow

A production-grade GitHub Actions workflow that addresses the most common CI/CD failure modes: slow pipelines, config drift between environments, and deployments that can't recover from a bad release without manual intervention.

Built to be dropped into any Python/Docker-based service with minimal changes.

---

## The Problem This Solves

Most CI/CD pipelines start simple and accumulate debt fast. Tests run sequentially when they could be parallel. Artifacts get rebuilt at deploy time instead of being pinned to the exact commit that passed tests. Staging and production run the same deploy logic with no gate between them. And when something breaks in production, rollback is a manual fire drill.

This pipeline fixes all four:

- Tests run in parallel — unit, integration, and lint/security scan all start simultaneously after build
- Artifacts are pinned to the commit SHA — the exact image that passed tests is the one that gets deployed, no rebuilds
- Staging and production are separate jobs with different trigger conditions — `staging` branch deploys to staging, `main` branch deploys to production
- Rollback is automated — if smoke tests or health checks fail post-deploy, the previous version is restored without human intervention

---

## Architecture

```
Push to branch
      │
      ▼
  ┌─────────┐
  │  Build  │  ← Docker image built, saved as gzip artifact pinned to commit SHA
  └────┬────┘
       │
       ▼ (parallel)
┌──────┴──────┬───────────────┐
│ Unit Tests  │  Integration  │  Lint & Security
│             │  Tests        │  (ruff + bandit)
└──────┬──────┴───────────────┘
       │ all must pass
       ▼
  Branch check
  ┌─────────────────────────────┐
  │ staging branch?             │──► Deploy to Staging
  │                             │    └─► Smoke test → auto-rollback on fail
  │ main branch?                │──► Manual approval gate (GitHub Environment)
  │                             │    └─► Deploy to Production
  │                             │        └─► Health check → auto-rollback on fail
  └─────────────────────────────┘         └─► Slack alert on failure
```

---

## File Structure

```
your-repo/
└── .github/
    └── workflows/
        └── cicd-pipeline.yml    ← this file
```

That's it. One file, no extra tooling.

---

## Setup

### 1. Copy the workflow file

```bash
mkdir -p .github/workflows
cp cicd-pipeline.yml .github/workflows/cicd-pipeline.yml
```

### 2. Create GitHub Environments

Go to your repo → **Settings** → **Environments** → **New environment**

Create two environments:

**`staging`**
- No required reviewers needed
- Optionally add environment URL: `https://staging.yourdomain.com`

**`production`**
- Add required reviewers (yourself, or your team lead) — this is the manual approval gate
- Optionally set a wait timer (e.g. 5 minutes) for extra caution
- Add environment URL: `https://yourdomain.com`

### 3. Add secrets

Go to **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret name | Value |
|---|---|
| `AWS_ACCESS_KEY_ID_STAGING` | IAM key for staging deploys |
| `AWS_SECRET_ACCESS_KEY_STAGING` | IAM secret for staging deploys |
| `AWS_ACCESS_KEY_ID_PROD` | IAM key for production deploys |
| `AWS_SECRET_ACCESS_KEY_PROD` | IAM secret for production deploys |
| `SLACK_WEBHOOK_URL` | Incoming webhook URL for failure alerts (optional) |

Use separate IAM users for staging and production with least-privilege policies — staging keys should not have access to production resources.

### 4. Add your deploy commands

The workflow has commented-out `aws ecs update-service` commands. Replace these with your actual deploy command. Common patterns:

**ECS:**
```yaml
- name: Deploy to production
  run: |
    aws ecs update-service \
      --cluster prod \
      --service your-service \
      --force-new-deployment
```

**EC2 / SSM:**
```yaml
- name: Deploy to production
  run: |
    aws ssm send-command \
      --instance-ids i-xxxxxxxxxx \
      --document-name "AWS-RunShellScript" \
      --parameters commands=["cd /app && ./deploy.sh ${{ env.ARTIFACT_VERSION }}"]
```

**kubectl:**
```yaml
- name: Deploy to production
  run: |
    kubectl set image deployment/your-app \
      app=${{ env.REGISTRY }}/app:${{ env.ARTIFACT_VERSION }}
```

### 5. Update health check URLs

Replace `https://example.com/health` and `https://staging.example.com/health` with your actual health check endpoints. The endpoint should return HTTP 200 when the service is healthy.

---

## How Each Part Works

### Build job

Builds a Docker image tagged with the full commit SHA (`ghcr.io/owner/app:abc1234...`) and saves it as a gzip artifact. Every downstream job downloads this exact artifact — nothing is rebuilt later. This is what prevents "works on my machine" deploy failures where the image built at test time differs from the image deployed.

Artifact retention is set to 7 days, which covers any reasonable deploy window.

### Parallel test jobs

Three jobs run simultaneously after build completes:

**`test-unit`** — runs `pytest tests/unit`. Fast, no external dependencies.

**`test-integration`** — spins up a Postgres 15 service container and runs `pytest tests/integration` against it. The service container is health-checked before tests start, so you never hit a race condition where tests begin before the database is ready.

**`test-lint`** — runs `ruff` for style/import checking and `bandit` for security scanning (`-ll` flag = medium and high severity only, ignores low-severity noise).

All three must pass before any deploy job is allowed to run.

### Deploy: staging

Triggers only on pushes to the `staging` branch. Downloads the pinned artifact, runs the deploy command, then waits 15 seconds and hits the `/health` endpoint. If the health check returns anything other than 200, the rollback step fires.

The rollback step has `if: failure() && steps.smoke.conclusion == 'failure'` — it only runs if the smoke test specifically failed, not if the deploy command itself errored. This prevents a double-failure where a bad deploy command triggers a rollback that also can't run.

### Deploy: production

Triggers only on pushes to `main`. Uses the `production` GitHub Environment, which adds the manual approval gate — the workflow pauses and waits for an authorized reviewer to click "Approve" before the deploy job starts. No custom tooling needed; this is built into GitHub.

Post-deploy, the health check retries 5 times with 10-second intervals before giving up. This handles slow ECS task replacements or container startup times without false-positive rollbacks.

If all 5 attempts fail, rollback runs and Slack gets notified.

---

## Customization

### Different test framework

Replace `pytest` with your framework:

```yaml
- run: npm test                    # Jest / Mocha
- run: go test ./...               # Go
- run: mvn test                    # Maven
```

### Different registry

The workflow uses GitHub Container Registry (`ghcr.io`) by default. For ECR:

```yaml
env:
  REGISTRY: ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com

# Add login step before docker build:
- name: Log in to ECR
  run: |
    aws ecr get-login-password --region us-east-1 | \
    docker login --username AWS --password-stdin ${{ env.REGISTRY }}
```

### Add more services to the parallel test stage

```yaml
test-e2e:
  name: E2E Tests
  runs-on: ubuntu-latest
  needs: build
  steps:
    - uses: actions/checkout@v4
    - run: npm run test:e2e
```

Just add it to the `needs` list on both deploy jobs so it's required before deploy.

---

## Why Pinned Artifacts Matter

The most common CI/CD failure pattern that looks like an infrastructure problem is actually an artifact consistency problem. Without pinned artifacts:

1. Tests run against the image built at `git push` time
2. Deploy runs and rebuilds the image from the same commit
3. If any dependency changed between those two builds (a base image update, a transitive package bump), the deployed image is not what was tested

Pinning the artifact to the commit SHA and passing it between jobs using `upload-artifact` / `download-artifact` closes this gap entirely. The image that passed tests is the image that gets deployed.

---

## Pipeline Performance

On a typical Python service with ~200 unit tests and ~50 integration tests:

| Before (sequential) | After (parallel) |
|---|---|
| ~28 min end-to-end | ~11 min end-to-end |

The main gains come from running the three test jobs in parallel and eliminating redundant builds.
