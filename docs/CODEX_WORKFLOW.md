# AIVillage — Codex Workflow

This document explains how to get the best results from Codex for this repo.

---

## 1. Core rule

Do not start by asking Codex:

> “Build the entire product from scratch.”

That produces oversized diffs, vague architecture decisions, and shallow verification.

Instead, use:

1. strong repo context,
2. milestone-scoped prompts,
3. explicit acceptance criteria,
4. review after each milestone.

---

## 2. Files Codex should read first

Always give Codex these as context:

- `AGENTS.md`
- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/ENGINEERING_GUIDELINES.md`
- `docs/MILESTONES.md`
- `docs/CODEX_WORKFLOW.md`
- `docs/LLM_COMPLIANCE_CHECKLIST.md`
- `docs/GIT_WORKFLOW.md` when the task involves commits, branches, remotes, PRs, or pushes
- `docs/CI_CD.md` when the task involves GitHub Actions, CI, CD, deployment, environments, branch protection, or secrets

If the task changes architecture, commands, Git rules, or CI/CD behavior, tell Codex to update the relevant docs.

---

## 3. Recommended Codex settings and mode

### For non-trivial work
Use **Plan mode first**.

### Reasoning effort
- **Medium** for bootstrap, scaffolding, normal feature work
- **High** for simulation engine, AI prompt plumbing, refactors, CI/CD security-sensitive changes
- **Low** for small fixes or isolated UI tweaks

### Working style
Ask Codex to:

- plan first,
- implement one milestone only,
- run checks,
- review its own diff,
- summarize what changed and what remains.

---

## 4. Prompt template that works well

Use this exact shape:

```text
Goal:
<what you want built>

Context:
Read AGENTS.md, docs/PRD.md, docs/ARCHITECTURE.md, docs/ENGINEERING_GUIDELINES.md, docs/MILESTONES.md, docs/CODEX_WORKFLOW.md, and docs/LLM_COMPLIANCE_CHECKLIST.md.
Use the repo architecture and coding rules from those files.
Only implement <milestone or sub-scope>.

Constraints:
- Keep the existing architecture.
- Do not add extra libraries unless necessary.
- Keep route handlers thin.
- Validate all external inputs with Zod.
- Add or update tests for the changed behavior.
- Update docs if commands or architecture change.
- Do not commit or push unless I explicitly ask.

Done when:
- <behavioral acceptance criteria>
- `pnpm lint` passes
- `pnpm typecheck` passes
- `pnpm test` passes
- relevant e2e or integration tests pass
- summarize the diff and any follow-up work
```

---

## 5. Best initial prompt

Use this for the very first coding pass:

```text
Goal:
Bootstrap the AIVillage monorepo foundation.

Context:
Read AGENTS.md, docs/PRD.md, docs/ARCHITECTURE.md, docs/ENGINEERING_GUIDELINES.md, docs/MILESTONES.md, docs/CODEX_WORKFLOW.md, docs/GIT_WORKFLOW.md, docs/CI_CD.md, and docs/LLM_COMPLIANCE_CHECKLIST.md.
Implement Milestone 0 only.

Constraints:
- Use pnpm workspaces and Turborepo.
- Create a Next.js App Router app in apps/web.
- Add packages skeletons for config, db, domain, application, infrastructure, prompts, schemas, and ui.
- Set up TypeScript strict mode, ESLint, Prettier, Vitest, Playwright, Tailwind, Prisma, and Docker Compose for PostgreSQL.
- Keep the codebase minimal but production-leaning.
- Do not implement product features yet beyond a smoke page and tooling.
- Add scripts for dev, build, lint, format, format:check, typecheck, test, test:e2e, db:up, db:down, db:generate, db:migrate, and db:seed.
- Add at least one smoke test and one e2e test.
- Add `.github/workflows/ci.yml` based on docs/CI_CD.md.
- Add preview and production workflow templates only if the repo is ready for deployment secrets.
- Update docs only if commands differ from the docs.
- Do not commit or push yet.

Done when:
- Milestone 0 acceptance criteria are satisfied.
- All checks pass.
- GitHub Actions workflow files are present or explicitly deferred with rationale.
- Summarize what was created, what commands to run, and what remains for Milestone 1.
```

---

## 6. Recommended prompt sequence

### Prompt 1 — bootstrap
Ask Codex to implement **Milestone 0** only.

### Prompt 2 — data layer
Ask Codex to implement **Milestone 1** only:
- Prisma schema
- seed world
- repositories
- world snapshot query

### Prompt 3 — simulation
Ask Codex to implement **Milestone 2** only:
- tick use case
- structured action schema
- deterministic rule application
- tests

### Prompt 4 — main UI
Ask Codex to implement **Milestone 3** only:
- dashboard
- NPC list/detail
- timeline
- tick button wired to API

### Prompt 5 — broadcaster
Ask Codex to implement **Milestone 4** only:
- broadcaster summary
- streaming chat
- intervention flow

### Prompt 6 — hardening
Ask Codex to implement **Milestone 5** only:
- debug panel
- logs
- polish
- README and docs consistency
- CI/CD workflow verification

---

## 7. How to ask Codex for planning first

Use one of these:

```text
Use Plan mode first. Read the docs, inspect the repo, and produce a concrete implementation plan for Milestone 2. Do not write code yet. Call out risks, missing files, commands you expect to run, and the tests you will add.
```

```text
Before coding, interview me on any truly blocking ambiguity. Otherwise make reasonable assumptions consistent with the docs and produce a step-by-step plan.
```

---

## 8. How to keep Codex from drifting

If Codex starts inventing extra scope, say:

```text
Stay within the current milestone only. Do not add WebSockets, auth, voice, or deployment changes unless they are required by the milestone.
```

If Codex starts violating conventions, say:

```text
Re-read AGENTS.md and docs/ENGINEERING_GUIDELINES.md. Refactor the changes to match the documented boundaries, especially thin route handlers, Zod validation, and feature-oriented UI structure.
```

If Codex forgets verification, say:

```text
Run the relevant checks, fix any failures, then review your own diff for architecture or testing gaps before marking the task complete.
```

---

## 9. CI/CD prompt template

Use this when asking Codex to implement GitHub Actions:

```text
Goal:
Add GitHub Actions CI/CD for AIVillage.

Context:
Read AGENTS.md, docs/GIT_WORKFLOW.md, docs/CI_CD.md, docs/ENGINEERING_GUIDELINES.md, docs/MILESTONES.md, and docs/LLM_COMPLIANCE_CHECKLIST.md first.

Constraints:
- Use GitHub Actions.
- Respect Git Flow.
- CI must run on PRs into develop/main and pushes to develop/main.
- Use pnpm and Turborepo.
- Use PostgreSQL service container for DB-dependent tests.
- Mock AI provider calls in CI.
- Add preview deployment workflow for PRs using Vercel CLI.
- Add production deployment workflow for main using GitHub Environment `production`.
- Use least practical workflow permissions and concurrency.
- Do not use `pull_request_target`.
- Do not hardcode secrets.
- Do not commit or push unless I explicitly ask.

Done when:
- `.github/workflows/ci.yml` exists.
- `.github/workflows/preview.yml` exists.
- `.github/workflows/deploy-production.yml` exists.
- `docs/CI_CD.md` matches the actual workflows.
- required GitHub secrets and environments are documented.
- final response lists commands, workflow files, and remaining setup steps in GitHub UI.
```

---

## 10. Commit/push prompt template

Use this only after reviewing the work and deciding to push:

```text
Goal:
Commit and push the completed changes for <scope>.

Context:
Read AGENTS.md, docs/GIT_WORKFLOW.md, docs/CI_CD.md, and docs/ENGINEERING_GUIDELINES.md first.
Use Git Flow. Commit and push only from my GitHub identity.

Constraints:
- Verify local git user.name and user.email before committing.
- Verify origin points to my GitHub repository.
- Use branch <feature/short-scope> from develop unless already on the correct branch.
- Use a Conventional Commit message.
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

## 11. Good follow-up prompts

### After implementation

```text
Review your last diff against AGENTS.md and docs/ENGINEERING_GUIDELINES.md. Point out any architecture violations, weak tests, naming problems, Git/CI/CD risks, then fix them.
```

### For bug fixing

```text
Goal:
Fix the bug without changing unrelated architecture.

Context:
Read AGENTS.md and the relevant feature files. Reproduce the issue, identify the root cause, add a regression test, and keep the fix minimal.

Done when:
- the bug no longer reproduces
- the regression test fails before the fix and passes after
- lint/typecheck/tests pass
```

### For refactoring

```text
Goal:
Refactor for clarity without changing behavior.

Constraints:
- preserve public behavior
- preserve route contracts
- improve naming and boundaries
- add tests only if needed to lock behavior
- summarize the before/after architecture impact
```

---

## 12. Review loop to use every time

After each milestone, ask Codex to:

1. summarize created files,
2. list commands run,
3. report any failing checks,
4. explain tradeoffs,
5. report Git status if relevant,
6. list CI/CD changes if any,
7. propose the next smallest step.

That keeps the repo healthy and makes your own review much faster.

---

## 13. What not to outsource blindly

Even with strong docs, manually review:

- data model changes
- architecture boundary changes
- prompt wording that affects product tone
- migrations
- destructive scripts
- environment variable handling
- GitHub Actions permissions
- deployment workflow triggers
- production environment and secret configuration

---

## 14. Official Codex references

These are worth keeping open while you work:

- [Codex best practices](https://developers.openai.com/codex/learn/best-practices)
- [Codex quickstart](https://developers.openai.com/codex/quickstart)
- [Codex config basics](https://developers.openai.com/codex/config-basic)
- [Codex CLI](https://developers.openai.com/codex/cli)
- [Codex prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)
