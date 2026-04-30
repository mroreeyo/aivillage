# AIVillage — CI/CD with GitHub Actions

**Purpose:** define the repository CI/CD system for humans, Codex, and future AI coding agents  
**Priority:** mandatory whenever a task changes workflows, deployment, environments, release policy, or verification commands

---

## 1. CI/CD goals

AIVillage uses **GitHub Actions** for continuous integration and deployment automation.

The pipeline must prove three things before code is merged or released:

1. **Correctness** — lint, typecheck, tests, e2e, and build succeed.
2. **Safety** — secrets are protected, jobs use least privilege, and deploys are environment-gated.
3. **Traceability** — every deploy is tied to a Git Flow branch, commit, workflow run, and GitHub environment.

This project favors a common production-style workflow:

```text
feature/* → PR → develop → staging/preview validation → release/main → production
```

---

## 2. Branch and environment model

This file extends `docs/GIT_WORKFLOW.md`.

| Branch / event | Purpose | GitHub Actions behavior |
|---|---|---|
| `feature/*`, `bugfix/*`, `chore/*` PR → `develop` | feature validation | CI only; optional preview deploy for trusted same-repo PRs |
| push to `develop` | integration branch | CI + staging deployment |
| `release/*` | release candidate stabilization | full CI + optional staging deployment |
| push to `main` | production release | CI + production deployment through protected environment |
| `hotfix/*` PR → `main` | urgent fix validation | full CI, then production after merge |

GitHub environments:

| Environment | Trigger | Approval policy |
|---|---|---|
| `preview` | same-repo pull requests | usually automatic |
| `staging` | push to `develop` or `release/*` | automatic or lightweight approval |
| `production` | push to `main` or manual dispatch | manual approval recommended |

---

## 3. Required workflows

The target workflows live in `.github/workflows/`.

### Required from Milestone 0

```text
.github/workflows/ci.yml
```

Runs on:
- pull requests into `develop` and `main`
- pushes to `develop` and `main`

Required checks:
- use the Node.js version from `.node-version`
- install dependencies with frozen lockfile
- lint
- typecheck
- unit tests
- build
- e2e smoke tests with a test PostgreSQL service
- upload Playwright reports on failure

### Required once deployment is configured

```text
.github/workflows/deploy-preview.yml
.github/workflows/deploy-staging.yml
.github/workflows/deploy-production.yml
```

Deployment workflows may be added during Milestone 5 or earlier if explicitly requested.

---

## 4. Standard CI checks

The canonical commands are:

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm test:e2e
```

Rules:
- CI must not depend on live LLM provider calls.
- AI adapters must be mocked in CI by default.
- E2E tests should seed a deterministic demo world.
- Playwright reports should be uploaded as artifacts when e2e fails.
- `DATABASE_URL` in CI must point to the CI PostgreSQL service, not a real staging or production database.

---

## 5. GitHub Actions security rules

### 5.1 Least privilege

Every workflow must set top-level or job-level permissions explicitly.

Default for CI:

```yaml
permissions:
  contents: read
```

Deployment workflows may add only the specific permissions they need, such as:

```yaml
permissions:
  contents: read
  deployments: write
  pull-requests: write
```

### 5.2 Secrets

Rules:
- Never commit secrets to the repository.
- Never echo secrets in workflow logs.
- Use GitHub environment secrets for deployment credentials.
- Keep `preview`, `staging`, and `production` secrets separated.
- Never use production secrets in pull request CI.
- Do not expose secrets to forked pull requests.

### 5.3 Pull request safety

Default rule:

```text
Use pull_request for PR CI.
Do not use pull_request_target for build/test/deploy jobs unless the user explicitly approves the security tradeoff.
```

Preview deployments that require secrets must be guarded to run only for same-repository branches:

```yaml
if: github.event.pull_request.head.repo.full_name == github.repository
```

### 5.4 Action versions

Default template uses stable major versions, for example:

```yaml
actions/checkout@v4
actions/setup-node@v4
actions/cache@v4
actions/upload-artifact@v4
pnpm/action-setup@v4
```

For a higher-security release process, pin actions to commit SHAs after the workflow is stable.

### 5.5 Concurrency

Workflows should cancel stale runs for the same branch or PR:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Production deploys should not run concurrently:

```yaml
concurrency:
  group: production
  cancel-in-progress: false
```

---

## 6. Deployment target

The first recommended deployment target is **Vercel for the Next.js web app** and managed PostgreSQL for persistence.

This repo should support either of these approaches:

### Option A — Vercel Git integration

Vercel handles preview and production deployments automatically from GitHub.

GitHub Actions still runs CI and branch protection.

Use this when you want the simplest deployment system.

### Option B — Vercel CLI through GitHub Actions

GitHub Actions explicitly deploys using Vercel CLI.

Required secrets:

```text
VERCEL_TOKEN
VERCEL_ORG_ID
VERCEL_PROJECT_ID
```

Optional environment-specific secrets:

```text
DATABASE_URL
DIRECT_URL
OPENAI_API_KEY
NEXT_PUBLIC_APP_URL
```

Use GitHub environments to scope the secrets.

---

## 7. Deployment policy

### Preview deploys

Preview deploys are allowed for same-repo pull requests only.

Rules:
- Must run after or alongside CI checks.
- Must not deploy forked PRs with secrets.
- Must not use production database or production AI keys.

### Staging deploys

Staging deploys are triggered by push to `develop`.

Rules:
- Use `staging` GitHub environment.
- Use staging database and staging model-provider keys.
- Do not use production secrets.

### Production deploys

Production deploys are triggered by push to `main` or manual `workflow_dispatch`.

Rules:
- Use `production` GitHub environment.
- Require manual approval through GitHub environment protection before production deployment.
- Never deploy production from feature branches.
- Never deploy if CI failed.

---

## 8. Database migration policy

Migrations are sensitive.

### Development and CI

Allowed:

```bash
pnpm db:migrate
pnpm db:seed
```

against local or CI databases only.

### Staging

Allowed through staging deployment job once reviewed.

### Production

Default rule:

```text
Do not run production migrations automatically until the user explicitly enables that workflow.
```

When enabled, production migrations should run in a separate protected job or workflow with manual approval.

Recommended command later:

```bash
pnpm prisma migrate deploy
```

Only run against the production database through the `production` environment.

---

## 9. Branch protection recommendations

Protect `main` and `develop`.

Recommended required checks:
- `ci / quality`
- `ci / e2e`
- `ci / build` if separated

Recommended rules:
- require pull request before merging,
- require status checks to pass,
- require branches to be up to date before merging,
- block force pushes,
- block branch deletion,
- restrict direct pushes to `main`,
- require production environment approval for deploys.

---

## 10. Codex rules for CI/CD changes

Codex must not silently create or alter CI/CD behavior.

Before editing workflows, Codex must read:

```text
AGENTS.md
docs/GIT_WORKFLOW.md
docs/CI_CD.md
docs/ENGINEERING_GUIDELINES.md
docs/LLM_COMPLIANCE_CHECKLIST.md
```

Rules:
- Do not add deployment workflows unless explicitly asked.
- Do not add secrets to YAML files.
- Do not change environment names without updating this file.
- Do not use production deployment from any branch except `main` unless explicitly requested.
- Do not add `pull_request_target` unless explicitly requested and justified.
- Do not skip CI checks to make deploys faster.
- If workflow commands differ from repo scripts, update docs and explain why.

---

## 11. Workflow file templates

This docs package includes workflow templates:

```text
.github/workflows/ci.yml
.github/workflows/deploy-preview.yml
.github/workflows/deploy-staging.yml
.github/workflows/deploy-production.yml
```

Codex should adapt them to the actual generated repo only after Milestone 0 scripts exist.

---

## 12. Definition of done for CI/CD work

CI/CD work is done only when:

```text
[ ] workflows are committed under .github/workflows/
[ ] ci.yml runs lint, typecheck, tests, build, and e2e
[ ] workflow permissions are explicit and least-privilege
[ ] dependency and Turbo caching are configured
[ ] Playwright reports upload on failure
[ ] deployment jobs use GitHub environments
[ ] preview deploys do not expose secrets to fork PRs
[ ] production deploy uses a protected environment
[ ] docs/CI_CD.md and docs/CODEX_WORKFLOW.md match actual commands
[ ] no secrets are committed
```
