# AIVillage — Git Workflow and GitHub Provenance

**Purpose:** source-control rules for humans, Codex, and any other AI coding agent  
**Priority:** this file is mandatory whenever a task includes commits, branches, remotes, pull requests, or pushes

---

## 1. Non-negotiable GitHub account rule

All commits and pushes for this project must be made **only under the repository owner's GitHub account**.

AI agents must never commit or push using:
- an AI/bot identity,
- a shared machine identity,
- a contractor identity,
- a different GitHub account,
- an unknown or unverified Git author identity.

Before any commit or push, the local Git identity must match the owner identity configured for this repo.

Fill these values before the first commit:

```text
GITHUB_USERNAME=<owner-github-username>
GIT_AUTHOR_NAME=<owner-git-display-name>
GIT_AUTHOR_EMAIL=<owner-verified-github-email-or-noreply-email>
REPOSITORY_NAME=aivillage
```

Recommended GitHub noreply format if the owner uses private email:

```text
<ID>+<GITHUB_USERNAME>@users.noreply.github.com
```

The exact email should be copied from the owner's GitHub email settings.

---

## 2. Commit and push permission rule

Codex must not commit or push just because code changed.

Commit/push actions require an explicit user instruction such as:

```text
Commit these changes and push the feature branch to my GitHub repo.
```

Without explicit instruction, Codex should stop after implementation, verification, and summary.

---

## 3. Identity verification before committing

Before creating a commit, run:

```bash
git status --short
git branch --show-current
git config --local user.name
git config --local user.email
git remote -v
```

If GitHub CLI is available, also run:

```bash
gh auth status
```

Codex must verify:
- `user.name` matches the owner identity,
- `user.email` matches the owner's verified GitHub email or noreply email,
- `origin` points to the owner's repository,
- the current branch is a Git Flow branch, not an accidental branch,
- the diff contains only intended files.

If any identity or remote value is missing, unknown, or mismatched, Codex must stop and ask the user to configure it.

Prefer local repo config over global config:

```bash
git config --local user.name "<GIT_AUTHOR_NAME>"
git config --local user.email "<GIT_AUTHOR_EMAIL>"
```

Do not run `git config --global ...` unless the user explicitly asks for a global machine-wide configuration.

---

## 4. Secret and credential rule

Codex must not ask the user to paste GitHub tokens, SSH keys, or passwords into chat.

The user should authenticate locally through one of these safe approaches:
- SSH key already installed on the machine,
- GitHub CLI login performed by the user,
- credential manager already configured by the user,
- repository remote already configured and tested by the user.

Codex can inspect whether authentication appears available, but it must not expose secrets or store credentials in the repo.

---

## 5. Git Flow branch strategy

This project uses Git Flow.

### Long-lived branches

| Branch | Purpose | Push rule |
|---|---|---|
| `main` | production-quality released code | no direct push by Codex unless explicitly requested for initial setup or release merge |
| `develop` | integration branch for completed features | no direct feature work; merge through PR or explicit merge task |

### Short-lived branches

| Branch pattern | Base branch | Purpose |
|---|---|---|
| `feature/<short-scope>` | `develop` | new product/code/docs work |
| `bugfix/<short-scope>` | `develop` | non-production bug fixes |
| `release/<version>` | `develop` | release stabilization |
| `hotfix/<short-scope>` | `main` | urgent production fixes |
| `chore/<short-scope>` | `develop` | tooling, docs, cleanup |

Examples:

```text
feature/m0-bootstrap
feature/simulation-tick
feature/storycast-ui
bugfix/intervention-validation
chore/gitflow-docs
release/v0.1.0
hotfix/env-config
```

---

## 6. Git Flow operating procedure

### Start a feature branch

```bash
git checkout develop
git pull --ff-only origin develop
git checkout -b feature/<short-scope>
```

### Work locally

```bash
pnpm lint
pnpm typecheck
pnpm test
```

Run relevant integration or e2e checks when behavior changes.

### Commit

```bash
git status --short
git add <intended-files-only>
git commit -m "feat: 시뮬레이션 틱 유스케이스 추가"
```

### Push feature branch

```bash
git push -u origin feature/<short-scope>
```

### Merge rule

Prefer a pull request into `develop`. If the user explicitly asks Codex to merge locally, Codex must:
1. confirm target branch,
2. verify checks,
3. perform a non-destructive merge,
4. never force-push protected branches.

---

## 7. Initial repository setup

If the repository is new, use this sequence after the owner identity is configured:

```bash
git init
git config --local user.name "<GIT_AUTHOR_NAME>"
git config --local user.email "<GIT_AUTHOR_EMAIL>"
git checkout -b main
git add .
git commit -m "chore: AIVillage 프로젝트 초기화"
git remote add origin git@github.com:<GITHUB_USERNAME>/aivillage.git
git push -u origin main
git checkout -b develop
git push -u origin develop
```

If the remote already exists, do not overwrite it without explicit user confirmation.

---

## 8. Commit conventions

Use Conventional Commits with type prefixes in English and commit summaries in Korean:

```text
docs: 프로젝트 기획 문서와 디자인 참고 자료 추가
chore: 모노레포 초기 설정 추가
feat: 마을 대시보드 화면 구현
fix: NPC 상세 패널 상태 갱신 오류 수정
test: 시뮬레이션 틱 테스트 추가
ci: GitHub Actions 기본 검증 워크플로우 추가
refactor: 메모리 우선순위 계산 서비스 분리
```

Rules:
- use the Conventional Commit type prefix in English (`feat`, `fix`, `docs`, `chore`, `test`, `ci`, `refactor`, etc.),
- write the commit summary after the colon in Korean,
- one commit should represent one coherent change,
- avoid giant mixed commits,
- do not include generated artifacts unless they are required,
- do not include secrets, `.env`, local DB files, or private keys,
- do not add `Co-authored-by` lines for AI tools unless the user explicitly requests it.

---

## 9. Push safety checklist

Before pushing, Codex must confirm:

```text
[ ] The user explicitly asked for commit/push.
[ ] Current branch follows Git Flow naming.
[ ] Current branch is not main or develop unless explicitly requested.
[ ] git config --local user.name matches the owner.
[ ] git config --local user.email matches the owner GitHub email/noreply email.
[ ] origin remote points to the owner repository.
[ ] git status contains only intended changes.
[ ] lint/typecheck/tests were run or the reason they were not run is documented.
[ ] No secrets or local-only files are staged.
[ ] Commit message uses an English Conventional Commit type prefix with a Korean summary.
```

---

## 10. GitHub Actions and branch protection

GitHub Actions behavior is governed by `docs/CI_CD.md`.

Git Flow branch rules must be reinforced with branch protection:

- PRs into `develop` and `main` should require CI checks.
- `main` and `develop` should reject force pushes.
- Direct pushes to `main` should be blocked except for explicitly approved initial setup or release operations.
- Production deployment should be gated by the `production` GitHub environment.
- Deployment secrets must be environment-scoped, not repository-wide by default.

Codex must not bypass failing GitHub Actions checks by pushing directly to a protected branch.

---

## 11. Force push policy

Default: **no force push**.

Allowed only when all are true:
- the user explicitly requests it,
- the branch is a short-lived feature/bugfix/chore branch,
- the branch is not `main` or `develop`,
- the command uses `--force-with-lease`, not plain `--force`.

Example:

```bash
git push --force-with-lease origin feature/<short-scope>
```

---

## 12. Release flow

For a release candidate:

```bash
git checkout develop
git pull --ff-only origin develop
git checkout -b release/v0.1.0
```

On release approval:
1. merge `release/v0.1.0` into `main`,
2. tag the release,
3. merge `main` back into `develop`,
4. push tags only from the owner account.

```bash
git checkout main
git merge --no-ff release/v0.1.0
git tag -a v0.1.0 -m "release: v0.1.0"
git push origin main --tags

git checkout develop
git merge --no-ff main
git push origin develop
```

---

## 13. Codex commit/push prompt template

Use this when you want Codex to commit and push after reviewing its work:

```text
Goal:
Commit and push the completed changes for <scope>.

Context:
Read AGENTS.md, docs/GIT_WORKFLOW.md, and docs/ENGINEERING_GUIDELINES.md first.
Use Git Flow. Commit and push only from my GitHub identity.

Constraints:
- Verify local git user.name and user.email before committing.
- Verify origin points to my GitHub repository.
- Use branch <feature/short-scope> from develop unless already on the correct branch.
- Use a Conventional Commit message with an English type prefix and Korean summary.
- Do not push to main or develop directly.
- Do not force push.
- Do not include AI co-author metadata.
- Do not stage unrelated files.

Done when:
- checks have passed or failures are reported clearly,
- commit is created under my configured Git identity,
- branch is pushed to origin,
- final response includes branch name, commit hash, commands run, and push destination.
```

---

## 14. What Codex must report after pushing

After push, Codex must report:

```text
Branch: feature/<scope>
Commit: <short-hash> <message>
Remote: origin <owner>/<repo>
Checks run: <commands>
Checks failed: <none or details>
Files changed: <summary>
Next step: open PR into develop
```
