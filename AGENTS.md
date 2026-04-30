# AGENTS.md

This repository is built for AI-assisted development.  
Codex should treat this file as the default operating manual.

---

## 0. Hard operating rules

These rules override convenience:

1. **Follow the docs before improvising.** Read the required docs before non-trivial changes.
2. **Do not expand scope silently.** Work milestone-by-milestone.
3. **Keep code scalable and readable.** Prefer clear boundaries, small modules, typed contracts, and explicit names.
4. **Do not commit or push unless the user explicitly asks.**
5. **All commits and pushes must use only the repository owner's GitHub account and Git identity.**
6. **Use Git Flow.** Do not push directly to `main` or `develop` unless the user explicitly asks.
7. **Use GitHub Actions for CI/CD.** Do not add another CI/CD platform unless explicitly requested.
8. **CI/CD changes must follow `docs/CI_CD.md`.** Never add deployment secrets, privileged PR workflows, or production deploys without explicit user approval.
9. **Never request or expose GitHub tokens, SSH keys, passwords, or secrets in chat.**

---

## 1. Read these files first

Before making non-trivial changes, read:
- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/ENGINEERING_GUIDELINES.md`
- `docs/MILESTONES.md`
- `docs/CODEX_WORKFLOW.md`
- `docs/GIT_WORKFLOW.md` when the task involves Git operations
- `docs/CI_CD.md` when the task involves GitHub Actions, CI, CD, deployment, environments, or release automation
- `docs/LLM_COMPLIANCE_CHECKLIST.md`

If those docs and the code disagree, prefer the code for current truth but update the docs in the same change when appropriate.

---

## 2. Project purpose

AIVillage is a persistent AI village simulation with a broadcaster interface.

The repo is optimized for:
- clean portfolio-grade architecture,
- incremental delivery,
- strong type safety,
- Codex-friendly iteration,
- safe GitHub ownership and CI/CD governance.

---

## 3. Required working style

For any complex task:
1. inspect the relevant docs and files,
2. make a short plan first,
3. implement only the requested milestone or sub-scope,
4. run verification commands,
5. review your own diff before finishing.

Do not silently expand scope.

---

## 4. Target repo layout

```text
.github/workflows      # GitHub Actions CI/CD workflows
apps/web               # Next.js App Router app
packages/config        # shared config and env parsing
packages/db            # Prisma client and DB helpers
packages/domain        # pure domain logic
packages/application   # use cases / orchestration
packages/infrastructure# Prisma, AI, logging adapters
packages/prompts       # versioned prompts
packages/schemas       # Zod contracts
packages/ui            # shared UI primitives
docs/                  # planning and architecture docs
```

If the repo is still being bootstrapped, create files and folders according to this layout unless the task explicitly says otherwise.

---

## 5. Architecture rules

- Keep route handlers thin.
- Validate all untrusted inputs with Zod.
- Do not access the database from React components.
- Put deterministic rules in `packages/domain`.
- Put orchestration in `packages/application`.
- Put Prisma and model-provider adapters in `packages/infrastructure`.
- Keep prompts versioned and centralized.
- Use TanStack Query for server state and Zustand only for ephemeral UI state.
- Prefer Server Components for route-level composition and Client Components for interactivity.

---

## 6. Commands Codex should use

These are the target standard commands for the repo:

```bash
pnpm install
pnpm dev
pnpm build
pnpm lint
pnpm format
pnpm typecheck
pnpm test
pnpm test:e2e
pnpm db:up
pnpm db:down
pnpm db:migrate
pnpm db:seed
```

If you introduce or rename commands, update the docs that mention them.

---

## 7. Testing and verification

Before declaring a task done:
- run `pnpm lint`,
- run `pnpm typecheck`,
- run relevant tests,
- run `pnpm test` unless the task is documentation-only and no code changed,
- run e2e or targeted integration tests when behavior changed.

If something cannot be run, explain exactly why.

Add tests for changed behavior whenever practical.

---

## 8. Coding rules

- TypeScript strict mode must remain enabled.
- Avoid `any`.
- Prefer small functions with explicit inputs/outputs.
- Prefer composition over giant files.
- Avoid circular imports.
- Use descriptive names over clever names.
- Do not add libraries without clear value.
- Do not bypass schemas because TypeScript types already exist.
- Do not let AI output directly mutate persistent state without validation and rule checks.

---

## 9. Definition of done

A task is done only when:
- behavior matches the request,
- architecture boundaries are respected,
- validation exists at boundaries,
- tests are updated when needed,
- checks pass,
- docs are updated if commands, structure, architecture, Git, or CI/CD behavior changed.

---

## 10. Milestone discipline

Implement one milestone at a time from `docs/MILESTONES.md`.

If the user asks for broad progress, complete the smallest coherent slice first and report what remains.

Do not jump ahead to:
- auth,
- payments,
- WebSockets,
- voice/avatar,
- deployment hardening,
unless the active milestone requires it.

---

## 11. GitHub provenance and Git Flow

Git operations are governed by `docs/GIT_WORKFLOW.md`.

Rules:
- Do not commit or push unless explicitly instructed by the user.
- Before committing, verify `git config --local user.name`, `git config --local user.email`, `git branch --show-current`, and `git remote -v`.
- Commits must be authored with the repository owner's Git identity only.
- Pushes must go only to the repository owner's GitHub remote.
- Do not add AI/bot co-author metadata unless explicitly requested.
- Commit messages must use Conventional Commit type prefixes in English, with the commit summary written in Korean (for example, `docs: 프로젝트 기획 문서와 디자인 참고 자료 추가`).
- Prefer local Git config; do not run `git config --global` unless explicitly requested.
- Use Git Flow branches: `main`, `develop`, `feature/*`, `bugfix/*`, `release/*`, `hotfix/*`, `chore/*`.
- Feature work starts from `develop` and is pushed to a short-lived branch.
- Never force push unless explicitly requested, and never force push `main` or `develop`.

If identity, branch, or remote ownership is unclear, stop and ask the user.

---

## 12. CI/CD and deployment rules

CI/CD is governed by `docs/CI_CD.md`.

Rules:
- Use GitHub Actions as the automation platform for CI/CD.
- Keep workflows under `.github/workflows/`.
- CI must run on pull requests into `develop` and `main`.
- Production deployment must be limited to `main`, release tags, or explicit manual dispatch.
- Production deployment must use a GitHub environment named `production` and should require manual approval.
- CI must run with mocked AI providers by default; do not call live LLM APIs in normal CI.
- Use PostgreSQL service containers for DB-dependent CI tests.
- Do not hardcode tokens, API keys, database URLs, or Vercel secrets in workflow files.
- Use explicit minimal workflow permissions and concurrency.
- Do not use `pull_request_target` for build/test/deploy workflows unless explicitly requested and justified.
- Do not expose deployment secrets to forked pull requests.
- If CI/CD commands differ from docs, update `docs/CI_CD.md`, `docs/CODEX_WORKFLOW.md`, and relevant package scripts.

If deployment target, secret names, or GitHub environment configuration is unclear, stop and ask the user.

---

## 13. Readability and extensibility expectations

Code should be easy for humans and future AI agents to extend.

Prefer:
- small files with one responsibility,
- explicit domain/application/infrastructure boundaries,
- clear function names over clever abstractions,
- typed inputs and outputs,
- reusable UI primitives for repeated patterns,
- predictable folder placement,
- minimal hidden side effects,
- tests that document behavior.

Avoid:
- giant route handlers,
- giant React components,
- one global store for unrelated state,
- premature microservices,
- undocumented architectural shortcuts,
- hidden coupling between UI, DB, prompts, and domain rules.

---

## 14. When in doubt

Prefer the simpler design that:
- preserves the documented boundaries,
- is easier to test,
- is easier for a future AI agent to continue.
