# AIVillage — Engineering Guidelines

**Purpose:** coding conventions for humans and Codex  
**Priority:** when in doubt, follow this file over ad-hoc habits

---

## 1. Reference philosophies

This repo intentionally applies ideas from several strong public references, but adapts them pragmatically rather than copying them literally.

### Frontend
- Bulletproof React: feature-based structure, app standards, testing, error handling, security mindset
- Feature-Sliced Design: explicit boundaries between app / features / entities / shared

### Backend
- Domain-driven / hexagonal recommendations: keep core logic independent from frameworks and adapters
- Node.js best practices: operational discipline, clarity, maintainability
- Node.js testing best practices: realistic tests, strong integration coverage

### Platform / tooling
- Turborepo: apps in `apps/*`, shared packages in `packages/*`
- Next.js App Router: server-first page shells, route handlers, server/client split
- TanStack Query: server state is not the same as local UI state
- Zod: parse untrusted inputs at boundaries
- Playwright: test user-visible behavior and keep tests isolated
- Conventional Commits: durable change history
- Git Flow: protected long-lived branches and milestone-scoped feature branches

---

## 2. Non-negotiable principles

1. **TypeScript strict mode stays on.**
2. **No `any` in production code** unless there is an explicit comment justifying it.
3. **All external inputs are parsed with Zod** before use.
4. **No direct database access from React components.**
5. **Route handlers stay thin.**
6. **Domain logic must be testable without a browser or a running Next server.**
7. **AI output is advisory, not authoritative.**
8. **Every merged change must pass lint, typecheck, and relevant tests.**

---

## 3. Repository conventions

### Folder meaning
- `apps/*` = deployable apps
- `packages/domain` = pure domain concepts and deterministic rules
- `packages/application` = use-case orchestration
- `packages/infrastructure` = adapters (Prisma, AI, logging)
- `packages/schemas` = shared contracts
- `packages/prompts` = versioned prompt builders
- `apps/web/features/*` = feature modules
- `apps/web/entities/*` = reusable domain-shaped UI pieces
- `apps/web/shared/*` = generic UI/helpers/config

### Import direction
Allowed direction is generally inward/downward:

- app → features → entities → shared
- route handlers → application → domain / infrastructure
- infrastructure may depend on domain contracts, not vice versa

Avoid circular imports. If a cycle appears, the boundary is wrong.

---

## 4. Naming rules

### Files
- kebab-case for file names
- `*.schema.ts` for Zod schemas
- `*.types.ts` for derived types only when needed
- `*.service.ts` for application services only
- `*.repository.ts` for repository interfaces
- `*.prisma-repository.ts` for Prisma adapters
- `*.prompt.ts` for prompt builders
- `*.spec.ts` or `*.test.ts` for tests

### Types / classes / components
- PascalCase for React components, classes, Zod object names
- camelCase for functions and variables
- UPPER_SNAKE_CASE for env-derived constants only

### API routes
Favor resource-based naming:
- `/api/world`
- `/api/world/events`
- `/api/simulation/tick`
- `/api/broadcast/chat`

---

## 5. Frontend guidelines

### 5.1 Component split
Prefer this split:
- **Server Components** for route-level data composition
- **Client Components** for interaction, state, browser APIs

Do not mark large trees with `'use client'` unless necessary.

### 5.2 Feature boundaries
A feature owns:
- view components
- local hooks
- query hooks
- actions/mutations
- tests

Do not place feature-specific logic in `shared/`.

### 5.3 State rules
- TanStack Query for async/server state
- Zustand for ephemeral cross-component UI state
- local state for component-only concerns
- no “one global store for everything”

### 5.4 Styling rules
- Tailwind for layout, spacing, and common UI
- extract repeated patterns into reusable UI primitives
- avoid huge utility strings when a component abstraction is clearer

### 5.5 Error handling
Every async feature should define:
- loading state
- empty state when relevant
- recoverable error state
- retry affordance when relevant

### 5.6 Accessibility
- semantic HTML first
- buttons must be buttons
- inputs must be labeled
- keyboard navigation should work for the main UI
- visible focus states are required

---

## 6. Backend guidelines

### 6.1 Route handler pattern
Each route handler should:
1. parse request
2. validate input
3. call one use case
4. map result to response

Route handlers should **not**:
- embed business rules
- construct massive prompts inline
- perform raw Prisma calls directly except tiny health/debug routes

### 6.2 Use case pattern
Use cases should:
- represent meaningful actions (`runSimulationTick`, `createIntervention`, `generateBroadcastReply`)
- receive explicit dependencies
- return typed results
- be easy to test in isolation

### 6.3 Domain pattern
Domain modules should:
- be deterministic
- contain bounded logic
- avoid framework imports
- avoid direct IO

### 6.4 Repository pattern
Use interfaces for repositories in the application layer, then implement them in infrastructure.
This makes simulation logic testable with fakes.

### 6.5 Validation pattern
Every boundary must parse:
- request body
- query params
- AI structured output
- environment config
- seed input

If it comes from outside the function, parse it.

### 6.6 Error pattern
Use typed application errors:
- `NotFoundError`
- `ValidationError`
- `ConflictError`
- `SimulationError`
- `ExternalServiceError`

Map them to HTTP responses centrally when possible.

---

## 7. AI-specific guidelines

### 7.1 Prompt management
Prompts must be versioned and colocated with their schemas.
Do not hardcode giant strings in route handlers.

### 7.2 Structured outputs first
For simulation actions, prefer structured JSON/object generation over free-form text.

### 7.3 Keep AI context small
Pass only:
- recent events
- top relevant memories
- bounded relationship summaries
- compact world snapshot

Avoid dumping full history.

### 7.4 Deterministic post-processing
After parsing model output:
- clamp numeric deltas
- validate referenced NPC ids / location ids
- reject illegal actions
- create canonical events through domain helpers

### 7.5 Logging
Log prompt/version ids and latency, not raw sensitive inputs unless explicitly safe in development.

---

## 8. Scalability and readability guidelines

The codebase should be easy to grow after the MVP without a rewrite.

### 8.1 Module design
- Prefer small modules with one clear reason to change.
- Keep public exports intentional; avoid dumping everything through broad barrel files.
- Make dependencies explicit through parameters or narrow interfaces.
- Avoid circular imports. If a cycle appears, split the boundary.
- Avoid hidden global state except approved UI state stores.

### 8.2 Function design
- Prefer functions with explicit input and output types.
- Keep functions short enough to scan quickly.
- Extract pure decision logic from IO-heavy orchestration.
- Use comments for why, not for restating what obvious code does.

### 8.3 UI design in code
- Repeated cards, badges, panels, layout shells, empty states, and buttons should become primitives or small shared components.
- Feature-specific components stay inside the feature.
- Avoid giant JSX files; compose widgets from smaller named components.
- Preserve accessibility: labels, roles, keyboard behavior, visible focus states.

### 8.4 API and domain growth
- Add schemas before adding endpoint behavior.
- Keep route contracts stable and version/refactor deliberately.
- Application use cases should stay independent of Next.js request/response objects.
- Domain rules must be testable without a database, browser, or model provider.

### 8.5 AI-agent maintainability
- Prefer predictable folder names and obvious file ownership.
- Keep prompts versioned and schema-bound.
- Write tests that make intended behavior obvious for future Codex sessions.
- Update docs when conventions change.

---

## 9. Testing guidelines

### 9.1 Testing pyramid for this repo
- many unit tests for domain/application logic
- a solid set of integration tests for route + DB flows
- a lean set of E2E tests for critical user journeys

### 9.2 What to test
Test:
- visible behavior
- world progression
- intervention effects
- schema parsing
- failure modes

Avoid testing implementation trivia such as private helper internals that can change without changing behavior.

### 9.3 Unit tests
Prefer fast, deterministic tests for:
- relationship updates
- memory ranking
- event creation
- prompt input builders
- Zod parse behavior

### 9.4 Integration tests
Use a test database or transactional DB strategy for:
- repositories
- simulation orchestration
- route handlers

### 9.5 E2E tests
Focus on:
- load home page
- select NPC
- advance tick
- see new timeline card
- send broadcaster chat
- submit intervention
- verify next tick reflects it

### 9.6 Mocking policy
- mock AI providers in most tests
- do not mock your own domain logic
- avoid over-mocking UI libraries

---

## 10. Git and review conventions

### Commit style
Use Conventional Commits:
- `feat: add simulation tick endpoint`
- `fix: clamp relationship deltas in tick engine`
- `refactor: extract npc memory ranking service`
- `test: add e2e coverage for broadcaster chat`

### Pull request size
Prefer small, milestone-scoped PRs.
If a PR changes architecture, update docs in the same PR.



### Git Flow branch strategy
Use the workflow documented in `docs/GIT_WORKFLOW.md`.

Long-lived branches:
- `main` for production-quality releases
- `develop` for integration

Short-lived branches:
- `feature/<scope>` for new work
- `bugfix/<scope>` for normal fixes
- `chore/<scope>` for tooling/docs cleanup
- `release/<version>` for release stabilization
- `hotfix/<scope>` for urgent fixes from `main`

Do not commit directly on `main` or `develop` unless explicitly requested by the owner.

### GitHub identity rule
Every commit and push must use only the repository owner's GitHub account and Git author identity.

Before committing, verify:
- `git config --local user.name`
- `git config --local user.email`
- `git remote -v`
- `git branch --show-current`

Do not add AI co-author metadata unless the owner explicitly requests it.
Do not use `git config --global` unless explicitly requested.

### Push rule
Do not push unless explicitly instructed. Push short-lived branches to the owner's remote and open/prepare PRs into `develop`.

### Review checklist
Before marking work done:
- lint passes
- typecheck passes
- relevant tests pass
- no obvious dead code
- docs updated if architecture or commands changed
- names make sense without extra explanation

---

## 11. CI/CD guidelines

GitHub Actions is the standard CI/CD system for this repo. Detailed rules live in `docs/CI_CD.md`.

### 11.1 Required CI behavior

Every non-documentation PR into `develop` or `main` should run:
- dependency installation with a frozen lockfile,
- lint,
- typecheck,
- unit tests,
- build,
- e2e smoke tests when user-visible behavior changes.

CI must not depend on live LLM calls. Use mock AI providers in automated tests.

### 11.2 Workflow conventions

Workflows should:
- set explicit `permissions`,
- use dependency caching,
- use Turbo caching when available,
- use concurrency groups to cancel stale PR runs,
- upload Playwright reports on e2e failure,
- avoid secrets in pull request jobs from forks.

### 11.3 Deployment conventions

Use GitHub environments:
- `preview` for trusted PR previews,
- `staging` for `develop`,
- `production` for `main`.

Production deployment should be protected by environment approval. Production migrations should not be automatic until explicitly enabled by the user.

### 11.4 Codex behavior

If Codex changes workflows, it must update `docs/CI_CD.md` and summarize:
- triggers,
- environments,
- required secrets,
- permissions,
- commands run,
- branch protection assumptions.

---

## 12. Anti-patterns

Avoid these:
- giant God components
- giant God route handlers
- storing server state in Zustand
- bypassing Zod because “TypeScript already knows”
- free-form AI output used directly as truth
- leaking prompt/provider details into UI components
- adding libraries without a real need
- prematurely adding microservices

---

## 13. Definition of done

A task is done only when:
- code compiles
- lint and typecheck pass
- relevant tests exist and pass
- docs reflect new commands/architecture if changed
- the UI behavior matches the request
- the diff is reviewable

---

## 14. Source inspirations (snapshot references)

Use these as architectural references, not as rules to cargo-cult:
- Bulletproof React
- Feature-Sliced Design
- Turborepo best-practice structure
- TanStack Query
- Next.js App Router docs
- Sairyss domain-driven-hexagon
- Node.js best practices
- Node.js testing best practices
- Playwright best practices
- Zod docs


---

## 15. Reference links

- [Bulletproof React](https://github.com/alan2207/bulletproof-react)
- [Feature-Sliced Design](https://github.com/feature-sliced/documentation)
- [Sairyss / domain-driven-hexagon](https://github.com/Sairyss/domain-driven-hexagon)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [Node.js Testing Best Practices](https://github.com/goldbergyoni/nodejs-testing-best-practices)
- [Turborepo structure guidance](https://github.com/vercel/turborepo/blob/main/skills/turborepo/references/best-practices/structure.md)
- [Next.js App Router docs](https://nextjs.org/docs/app)
- [TanStack Query](https://github.com/tanstack/query)
- [Playwright Best Practices](https://playwright.dev/docs/best-practices)
- [Zod docs](https://zod.dev/)
- [Conventional Commits](https://www.conventionalcommits.org/)
