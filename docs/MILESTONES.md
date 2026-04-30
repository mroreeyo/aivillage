# AIVillage — Implementation Milestones

Use this file to keep Codex scoped.  
Do **not** ask Codex to “build the whole product end-to-end” in one shot.

---

## Cross-milestone Git discipline

All implementation milestones should map to Git Flow branches.

Default branch flow:

```text
develop -> feature/<milestone-scope> -> PR -> develop
```

Rules:
- Do not commit or push unless explicitly requested by the user.
- If asked to commit/push, follow `docs/GIT_WORKFLOW.md`.
- Every milestone branch should use Conventional Commits.
- Each milestone should end with a short summary, verification commands, and PR target `develop`.
- Commits and pushes must use only the repository owner's configured GitHub identity.

Recommended milestone branch names:

```text
feature/m0-bootstrap
feature/m1-domain-persistence
feature/m2-simulation-engine
feature/m3-main-ui
feature/m4-storycast-interventions
feature/m5-polish-hardening
```

---

## Milestone 0 — Repository bootstrap

### Goal
Create a production-quality monorepo foundation.

### Deliverables
- `.node-version` pinned to the project Node.js major version
- pnpm workspace
- Turborepo config
- Next.js App Router app in `apps/web`
- shared `packages/*` skeleton
- Tailwind setup
- ESLint + Prettier
- TypeScript strict mode
- Vitest + RTL
- Playwright
- Docker Compose for PostgreSQL
- Prisma setup
- seed script command placeholders
- docs committed in `docs/`
- root `AGENTS.md`
- GitHub Actions CI workflow at `.github/workflows/ci.yml`
- `docs/CI_CD.md` committed with CI/CD rules
- `docs/GIT_WORKFLOW.md`
- `docs/LLM_COMPLIANCE_CHECKLIST.md`
- initial Git Flow branch plan documented

### Acceptance criteria
- `pnpm install` works
- `pnpm dev` boots the app
- `pnpm lint`, `pnpm typecheck`, `pnpm test` run
- `pnpm test:e2e` has at least one smoke test
- `pnpm db:up` starts PostgreSQL
- Prisma is wired to the DB
- GitHub Actions CI runs lint, typecheck, tests, build, and e2e smoke checks
- CI does not call live LLM providers
- Git identity/push rules are documented
- if commit/push is requested, initial work is pushed from the owner account to a Git Flow branch

---

## Milestone 1 — Domain and persistence

### Goal
Create the persistent village model.

### Deliverables
- Prisma schema for worlds, locations, npcs, relationships, memories, events, interventions, broadcast sessions, chat messages, simulation runs
- seed script for one demo village
- repository interfaces + Prisma implementations
- shared Zod schemas for core read models

### Acceptance criteria
- `pnpm db:migrate` succeeds
- `pnpm db:seed` creates a usable world
- repository tests pass
- the home page can render a world snapshot from the DB

---

## Milestone 2 — Simulation engine

### Goal
Implement the deterministic simulation pipeline.

### Deliverables
- `runSimulationTick` use case
- active NPC selection
- memory selection
- structured action schema
- fake/mock AI adapter for tests
- domain rule application
- event creation
- relationship updates
- simulation run logging
- `POST /api/simulation/tick`

### Acceptance criteria
- one tick mutates persistent state
- world events are created
- relationship and memory updates are visible
- integration tests cover success and failure cases

---

## Milestone 3 — Main UI

### Goal
Ship the first coherent product surface.

### Deliverables
- village dashboard layout
- NPC list
- NPC detail panel
- event timeline
- tick controls
- world status header
- loading / empty / error states

### Acceptance criteria
- selecting an NPC updates the side panel
- pressing “Advance Tick” updates the UI from persisted data
- e2e test covers the basic observe → tick → observe loop

---

## Milestone 4 — Broadcaster and interventions

### Goal
Add the entertainment layer.

### Deliverables
- broadcaster session model
- summary generation use case
- chat endpoint with streaming response
- broadcaster panel UI
- intervention submission flow
- intervention application in next tick
- prompt modules and schemas

### Acceptance criteria
- broadcaster summary appears after a tick
- user can send a chat message and see streamed text
- user can create an intervention and see later events reflect it
- e2e test covers intervention flow

---

## Milestone 5 — Polish and hardening

### Goal
Turn the demo into a strong portfolio project.

### Deliverables
- debug panel
- structured logging
- nicer styling and empty states
- stronger test coverage
- README runbook
- architecture docs updated with final commands
- deployment notes
- GitHub Actions deployment workflow templates reviewed/adapted
- staging and production GitHub environments documented
- branch protection and required checks documented

### Acceptance criteria
- local onboarding is smooth
- critical flows are tested
- lint/typecheck/test/e2e all pass
- a reviewer can understand the repo from the docs alone
- CI/CD workflow behavior is documented and reproducible
- production deploy path is gated by GitHub environment approval

---

## Stretch milestone — Worker split

### Goal
Prepare for continuous simulation or heavier loads.

### Deliverables
- optional `apps/worker`
- queued simulation jobs
- route handlers become command/query shell only

### Acceptance criteria
- same domain/application code is reused
- simulation no longer blocks request/response path


---

## Milestone completion report template

Each milestone should end with:

```text
Milestone: <name>
Branch: <feature/... or not committed>
Commit: <hash or not committed>
Push: <remote/branch or not pushed>
Checks:
- pnpm lint: <pass/fail/not run>
- pnpm typecheck: <pass/fail/not run>
- pnpm test: <pass/fail/not run>
- pnpm test:e2e: <pass/fail/not applicable>
PR target: develop
Follow-up: <next smallest milestone>
```
