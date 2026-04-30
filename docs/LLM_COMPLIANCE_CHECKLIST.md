# AIVillage — LLM Compliance Checklist

**Purpose:** make AI agents follow the repo rules consistently  
**Audience:** Codex, ChatGPT, and any future coding agent

---

## 1. Mandatory reading order

For non-trivial work, read these files before editing code:

1. `AGENTS.md`
2. `docs/PRD.md`
3. `docs/ARCHITECTURE.md`
4. `docs/ENGINEERING_GUIDELINES.md`
5. `docs/MILESTONES.md`
6. `docs/CODEX_WORKFLOW.md`
7. `docs/GIT_WORKFLOW.md` if the task involves branches, commits, remotes, PRs, or pushes
8. `docs/CI_CD.md` if the task involves GitHub Actions, CI, CD, deployment, environments, or release automation
9. `docs/DESIGN.md` if the task involves UI

---

## 2. Pre-work gates

Before coding, answer these internally:

```text
[ ] What milestone or sub-scope is active?
[ ] Which files are likely to change?
[ ] Which architecture boundaries apply?
[ ] Which tests should be added or updated?
[ ] Does this task require Git operations?
[ ] Does this task require CI/CD or deployment changes?
```

If the task requires Git operations, identity verification is mandatory before committing.

---

## 3. Scope gate

Do not expand scope silently.

Allowed:
- small supporting changes required by the active task,
- docs updates required by changed commands or architecture,
- tests for changed behavior.

Not allowed without explicit request:
- auth,
- payments,
- deployment hardening,
- WebSockets,
- voice/avatar,
- microservices,
- unrelated refactors,
- visual redesign outside the requested screen.

---

## 4. Architecture gate

Before finishing, verify:

```text
[ ] Route handlers are thin.
[ ] External inputs are parsed with Zod.
[ ] Domain logic is not hidden in UI components.
[ ] Prisma access is not used directly from React components.
[ ] AI outputs are validated before use.
[ ] Feature code is not dumped into shared/.
[ ] Module imports respect the documented boundaries.
```

---

## 5. Readability and extensibility gate

Code should be easy for the next developer or AI agent to continue.

Check:

```text
[ ] Names explain intent without comments.
[ ] Functions are small and have explicit inputs/outputs.
[ ] Files have one clear responsibility.
[ ] Repeated UI patterns are extracted into primitives.
[ ] Public types and schemas are colocated with boundaries.
[ ] No clever abstractions were added before they were needed.
[ ] The implementation can grow without rewriting the whole feature.
```

---

## 6. Verification gate

Before declaring done:

```text
[ ] pnpm lint
[ ] pnpm typecheck
[ ] pnpm test
[ ] targeted integration tests when API/DB behavior changed
[ ] pnpm test:e2e when user-visible flows changed
```

If a command cannot be run, report the exact reason.

---

## 7. Git operation gate

If asked to commit or push:

```text
[ ] User explicitly requested commit/push.
[ ] docs/GIT_WORKFLOW.md was read.
[ ] Current branch follows Git Flow.
[ ] The branch is not main/develop unless explicitly requested.
[ ] Local git identity matches the owner account.
[ ] origin remote points to the owner repository.
[ ] Only intended files are staged.
[ ] No secrets are staged.
[ ] Commit message uses an English Conventional Commit type prefix with a Korean summary.
[ ] No AI co-author metadata is added unless user explicitly asks.
```

Stop and ask the user if identity or remote ownership is unclear.

---

## 8. CI/CD operation gate

If the task changes GitHub Actions, CI, CD, environments, or deployment behavior:

```text
[ ] docs/CI_CD.md was read.
[ ] Workflow permissions are explicit and least-privilege.
[ ] No secrets are committed.
[ ] PR workflows do not expose deployment secrets to forks.
[ ] `pull_request_target` is not used unless explicitly requested and justified.
[ ] CI runs lint, typecheck, tests, build, and relevant e2e checks.
[ ] CI uses mock AI providers by default.
[ ] GitHub environments are used for deployment workflows.
[ ] Production deployment is gated by the production environment.
[ ] Production migrations are not automatic unless explicitly requested.
[ ] docs/CI_CD.md and docs/CODEX_WORKFLOW.md were updated if workflow behavior changed.
```

---

## 9. Final response format for coding tasks

Use this format after implementation:

```text
Summary:
- <what changed>

Files changed:
- <important files>

Verification:
- <commands run and results>

Architecture notes:
- <any boundary or tradeoff notes>

Git:
- Branch: <branch or not committed>
- Commit: <hash or not committed>
- Push: <remote/branch or not pushed>

Next step:
- <smallest recommended next action>
```

---

## 10. Final response format after commit/push

```text
Summary:
- <what changed>

Git:
- Branch: <branch>
- Commit: <short hash> <message>
- Remote: <origin URL or owner/repo>
- Pushed: yes/no

Verification:
- <commands run>
- <failures, if any>

PR target:
- develop
```

---

## 11. Stop conditions

Stop and ask before proceeding if:

- Git identity does not match the owner,
- remote does not point to the owner repo,
- the task would require committing secrets,
- a requested push targets `main` or `develop` unexpectedly,
- a workflow would expose secrets to forked pull requests,
- a production deploy or migration would run without environment approval,
- tests fail for reasons that may indicate a design problem,
- the requested change conflicts with the architecture docs.
