# AIVillage — Architecture

**Status:** Draft v1  
**Scope:** implementation architecture for the first production-quality MVP  
**Audience:** Codex, the builder, future reviewers

---

## 1. Architecture goals

This architecture is optimized for four things:

1. **Portfolio credibility** — the codebase should show deliberate module boundaries and modern full-stack practice.
2. **Codex-friendliness** — tasks should be small, explicit, and verifiable.
3. **Low-friction MVP delivery** — avoid unnecessary distributed systems until the product proves itself.
4. **Future extensibility** — keep the path open for a worker, WebSocket transport, voice, and multiple worlds.
5. **Readable growth** — keep modules small, boundaries explicit, and APIs/schema contracts clear enough for future humans and AI agents to extend safely.

---

## 2. Design inspirations

This repo intentionally borrows ideas from widely used OSS references:

- **Frontend structure:** Bulletproof React + Feature-Sliced Design  
  We adapt their emphasis on feature modules, shared app scaffolding, and clear boundaries to a Next.js App Router codebase.
- **Backend structure:** Domain-driven / hexagonal layering  
  We keep the domain model and use cases framework-light, while adapters handle DB, AI, and HTTP.
- **Monorepo structure:** Turborepo + pnpm workspaces  
  Shared types, schemas, UI primitives, and config live in packages, while deployable apps live in `apps/`.
- **State management:** separate server state and UI state  
  TanStack Query handles async/server state; Zustand handles ephemeral UI state.
- **Validation-first boundaries:** Zod  
  Every inbound and outbound boundary is schema-validated.
- **Testing:** Vitest for fast unit/component tests; Playwright for user-visible end-to-end flows.

---

## 3. Chosen stack

### Repository / tooling
- pnpm workspaces
- Turborepo
- TypeScript (strict mode)
- ESLint
- Prettier
- Husky + lint-staged (optional after bootstrap)
- Conventional Commits
- Git Flow branch strategy

### Web app
- Next.js App Router
- React
- Tailwind CSS
- TanStack Query
- Zustand
- Zod

### Backend inside the web app
- Next.js Route Handlers as the initial BFF/API layer
- service/use-case layer in shared packages
- AI adapter layer
- PostgreSQL + Prisma

### Testing
- Vitest + React Testing Library
- Playwright

### CI/CD
- GitHub Actions for CI and deployment automation
- GitHub environments for preview, staging, and production
- branch protection with required status checks
- Vercel deployment path for the Next.js web app

### AI layer
- Vercel AI SDK as the application-facing abstraction
- OpenAI provider as the default model backend
- structured generation for simulation actions
- streaming text for broadcaster chat

---

## 4. Why this architecture

### Why Next.js App Router
We want one product repo with:
- SSR/server-rendered shell for a polished first load
- safe server-side secret usage
- route handlers for API endpoints
- streaming-ready UI patterns

### Why not a separate NestJS API at the start
A separate API service is valid, but for MVP it increases bootstrap cost:
- more deployment units
- duplicated DTO/types handling
- more coordination for Codex

Instead, we begin with a **modular monorepo** where the HTTP adapter is Next.js route handlers. If scale requires it later, the same use cases can move behind a standalone API or worker.

### Why a monorepo
The product already has multiple concerns:
- UI
- domain logic
- database
- AI adapters
- shared schemas
- future worker

A monorepo keeps shared types and rules in one place.

### Why SSE/streaming before WebSockets
For the broadcaster experience, text streaming gets most of the “live” feeling without introducing a full realtime server. WebSockets stay a Phase 4 option.

---

## 5. High-level topology

```mermaid
flowchart TD
  U[Browser] --> W[Next.js Web App]
  W --> RH[Route Handlers / BFF]
  RH --> UC[Use Cases]
  UC --> DOM[Domain Layer]
  UC --> DB[(PostgreSQL)]
  UC --> AI[AI Adapter]
  UC --> MEM[Memory Selection]
  DB --> RH
  AI --> RH
  RH --> U
```

Future scale-out:

```mermaid
flowchart TD
  U[Browser] --> W[Next.js Web App]
  W --> RH[Route Handlers / BFF]
  RH --> Q[Job Queue]
  Q --> WK[Simulation Worker]
  WK --> DB[(PostgreSQL)]
  WK --> AI[AI Adapter]
  DB --> RH
  RH --> U
```

---

## 6. Repository layout

```text
aivillage/
├─ AGENTS.md
├─ package.json
├─ pnpm-workspace.yaml
├─ turbo.json
├─ .github/
│  └─ workflows/
│     ├─ ci.yml
│     ├─ deploy-preview.yml
│     ├─ deploy-staging.yml
│     └─ deploy-production.yml
├─ docs/
│  ├─ PRD.md
│  ├─ ARCHITECTURE.md
│  ├─ ENGINEERING_GUIDELINES.md
│  ├─ MILESTONES.md
│  ├─ GIT_WORKFLOW.md
│  ├─ CI_CD.md
│  ├─ LLM_COMPLIANCE_CHECKLIST.md
│  └─ CODEX_WORKFLOW.md
├─ apps/
│  └─ web/
│     ├─ app/
│     │  ├─ (routes)/
│     │  ├─ api/
│     │  └─ layout.tsx
│     ├─ features/
│     ├─ entities/
│     ├─ widgets/
│     ├─ shared/
│     └─ tests/
├─ packages/
│  ├─ config/
│  ├─ db/
│  ├─ domain/
│  ├─ application/
│  ├─ infrastructure/
│  ├─ prompts/
│  ├─ schemas/
│  └─ ui/
└─ tooling/
   └─ scripts/
```

### Boundary intent
- `apps/web`: pages, route handlers, and app-specific UI composition.
- `packages/domain`: pure business entities, value objects, rules.
- `packages/application`: use cases / orchestrators.
- `packages/infrastructure`: Prisma repositories, AI adapters, logging adapters.
- `packages/schemas`: Zod contracts shared across client and server.
- `packages/prompts`: versioned AI prompt builders and response schemas.
- `packages/ui`: reusable design system primitives.

---

## 6A. Source control and delivery workflow

This repo uses Git Flow to keep AI-assisted changes reviewable.

### Branches
- `main`: production-quality released code
- `develop`: integration branch
- `feature/<scope>`: milestone or feature work
- `bugfix/<scope>`: normal fixes
- `chore/<scope>`: docs/tooling cleanup
- `release/<version>`: release stabilization
- `hotfix/<scope>`: urgent production fixes

### Delivery principle
Each milestone should be implemented on a short-lived branch and reviewed before merging into `develop`.

### GitHub identity constraint
All commits and pushes must use only the repository owner's GitHub account and Git author identity. AI agents must verify local Git config and remote ownership before committing or pushing. See `docs/GIT_WORKFLOW.md` for the exact rules.

### Why this matters
AIVillage is built with AI assistance, so clean branch history and trustworthy authorship are part of the architecture. Git Flow helps keep Codex-generated diffs small, reversible, and milestone-scoped.

---

## 7. Frontend architecture

### 7.1 Structure
Use a **Next App Router shell** with **feature-oriented modules**.

Inside `apps/web`, organize code like this:

```text
app/        -> routes, layouts, route handlers
features/   -> user-visible features (timeline, broadcaster-chat, tick-controls, npc-detail)
entities/   -> reusable domain-shaped UI modules (npc-card, event-card, relationship-badge)
widgets/    -> composed sections of a page (village-dashboard, broadcaster-panel)
shared/     -> design tokens, generic hooks, utils, API client, config
```

### 7.2 Server vs client rules
- `app/**/page.tsx` and data-heavy shells default to **Server Components**.
- Interactive panels use **Client Components**.
- No direct DB or secret access in client code.
- Client code calls route handlers or uses server-fetched props.
- Prefer server-rendered shells and client “islands” for interactivity.

### 7.3 State model
- **Server state:** world snapshot, NPC details, events, chat history → TanStack Query
- **Ephemeral UI state:** selected NPC, side panel tabs, local filters, pending input → Zustand
- **Form state:** local component state or react-hook-form if needed

### 7.4 UI composition
The home page should look like:

```text
+---------------------------------------------------------+
| Header / World Status                                   |
+-------------------+--------------------+----------------+
| NPC List          | Timeline           | Broadcaster    |
|                   |                    | Chat / Summary |
+-------------------+--------------------+----------------+
| Selected NPC Detail / Relationships / Debug             |
+---------------------------------------------------------+
```

---

## 8. Backend architecture

### 8.1 Layer model

```mermaid
flowchart TD
  HTTP[Route Handler] --> SCHEMA[Zod validation]
  SCHEMA --> USECASE[Application use case]
  USECASE --> DOMAIN[Domain entities + rules]
  USECASE --> REPO[Repository interfaces]
  USECASE --> AI[AI gateway interface]
  REPO --> PRISMA[Prisma adapter]
  AI --> OPENAI[OpenAI / AI SDK adapter]
```

### 8.2 Rules
- Route handlers are thin.
- Validation happens at the boundary.
- Use cases orchestrate work.
- Domain code is pure and framework-agnostic where possible.
- Infrastructure implements interfaces.
- No Prisma calls in React components.
- No prompt strings scattered through random files.

### 8.3 Initial runtime responsibilities
- `apps/web/app/api/*`: HTTP endpoints
- `packages/application/*`: simulation orchestration
- `packages/domain/*`: deterministic rules
- `packages/infrastructure/*`: DB and AI adapters

### 8.4 Future worker split
When tick time or concurrency becomes a problem:
- add `apps/worker`
- move simulation execution into queued jobs
- keep route handlers as command/query adapters

---

## 9. Core data model

### 9.1 Main tables

#### `worlds`
- id
- slug
- name
- description
- current_tick
- status
- seed
- created_at
- updated_at

#### `locations`
- id
- world_id
- name
- description
- tags (json/text[])

#### `npcs`
- id
- world_id
- name
- role
- archetype
- description
- mood
- energy
- current_location_id
- goals_json
- traits_json
- created_at
- updated_at

#### `relationships`
- id
- world_id
- source_npc_id
- target_npc_id
- trust
- affection
- fear
- rivalry
- notes_json
- updated_at

#### `memories`
- id
- world_id
- npc_id
- event_id nullable
- tick
- type
- content
- importance
- related_npc_ids_json
- created_at

#### `world_events`
- id
- world_id
- tick
- type
- title
- summary
- payload_json
- created_at

#### `interventions`
- id
- world_id
- session_id nullable
- type
- content
- status
- requested_tick
- applied_tick nullable
- created_at

#### `broadcast_sessions`
- id
- world_id
- title
- status
- created_at
- updated_at

#### `chat_messages`
- id
- broadcast_session_id
- role
- author
- content
- metadata_json
- created_at

#### `simulation_runs`
- id
- world_id
- from_tick
- to_tick
- status
- input_snapshot_json
- output_summary_json
- error_json nullable
- created_at
- completed_at nullable

---

## 10. API surface

### Query endpoints
- `GET /api/world`
- `GET /api/world/events`
- `GET /api/world/npcs`
- `GET /api/world/npcs/:id`
- `GET /api/broadcast/session`
- `GET /api/broadcast/messages`

### Command endpoints
- `POST /api/simulation/tick`
- `POST /api/interventions`
- `POST /api/broadcast/chat`
- `POST /api/dev/reset-world` (dev only)

### Transport decisions
- standard JSON for query/mutation endpoints
- streaming response for broadcaster chat
- no WebSocket dependency in MVP

---

## 11. Simulation pipeline

### 11.1 Tick pipeline
For each tick:

1. Load world snapshot.
2. Resolve pending interventions that should affect this tick.
3. Select active NPCs.
4. Build compact context per NPC:
   - world summary
   - relationships
   - top memories
   - nearby actors
   - recent events
5. Request **structured action proposals** from the model.
6. Validate the response against Zod schemas.
7. Apply deterministic domain rules:
   - legal move checks
   - relationship bounds
   - memory creation
   - event creation
8. Persist everything in a transaction.
9. Generate broadcaster summary.
10. Return updated state.

### 11.2 Deterministic-over-generative principle
The model proposes; the engine decides.

Example:
- LLM: “Mina accuses Joon publicly in the square.”
- Engine checks:
  - Are both NPCs present?
  - Is the location valid?
  - Does relationship context permit this?
  - What bounded stat changes follow?

This keeps the simulation legible and testable.

---

## 12. AI integration architecture

### 12.1 AI responsibilities
Use AI for:
- structured NPC action proposals
- broadcaster summaries
- broadcaster conversational responses

Do **not** use AI for:
- direct DB writes
- trust/relationship math
- authorization
- final rule application

### 12.2 Prompt layering
Store prompts under `packages/prompts` with versioned builders:
- `npc-action.v1.ts`
- `broadcast-summary.v1.ts`
- `broadcast-chat.v1.ts`

Each prompt module should export:
- input schema
- output schema
- prompt builder
- model config
- retry policy

### 12.3 Memory retrieval
For MVP, memory selection is heuristic:
- recent memories
- high-importance memories
- memories tied to related NPCs
- memories tied to current location or active intervention

No vector DB is required initially.

---

## 13. Testing architecture

### Unit tests
Target:
- domain rules
- memory selection
- intervention application
- event synthesis helpers
- prompt builders and schema validation

### Integration tests
Target:
- route handlers with test DB
- Prisma repositories
- simulation orchestration
- streaming endpoint basics

### E2E tests
Target:
- app loads seeded world
- selecting an NPC updates detail view
- advancing a tick updates the timeline
- broadcaster chat streams a response
- intervention affects future tick output

### Test boundaries
- mock model outputs at unit/integration level
- keep at least one “happy path” AI adapter integration test optional behind env flags
- do not make CI depend on live model calls

---

## 14. Observability and debugging

### Required logs
- route name
- world id
- tick number
- prompt id / prompt version
- model name
- latency
- token usage if available
- validation failures

### Developer-only debug UI
- last simulation payload
- validated action proposal
- world diff summary
- failed response parse details

### Error strategy
- user-safe errors on UI
- structured logs on server
- never expose secrets or raw provider credentials

---

## 15. Security and guardrails

- Secrets remain server-side only.
- All API inputs are Zod-validated.
- Development-only mutation routes are disabled in production.
- AI outputs never bypass schema validation.
- Prompt/context logging must avoid personal secrets or raw environment variables.
- If auth is added later, world mutation endpoints become session-scoped.

---

## 16. Deployment target

### Local dev
- Docker Compose for PostgreSQL
- Next.js app locally
- Prisma migrations + seed

### Initial deploy
- web app on Vercel or equivalent
- managed PostgreSQL
- environment variables for model provider

### Scale path
- add worker + queue
- add cache layer
- move long ticks off request path

---

## 17. Tradeoffs summary

### Chosen
- Next.js route handlers first
- monorepo first
- text streaming first
- single world first
- deterministic rules around AI
- structured outputs everywhere

### Deferred
- standalone API service
- worker queue
- WebSockets
- voice/avatar
- embeddings/vector memory
- multiplayer


---

## 18. CI/CD architecture

CI/CD is implemented through GitHub Actions. Detailed rules live in `docs/CI_CD.md`.

### 18.1 CI topology

```mermaid
flowchart TD
  PR[Pull Request] --> CI[GitHub Actions CI]
  CI --> Lint[Lint]
  CI --> Typecheck[Typecheck]
  CI --> Unit[Unit Tests]
  CI --> Build[Build]
  CI --> E2E[E2E + Test Postgres]
  E2E --> Report[Playwright Report Artifact]
```

### 18.2 Deployment topology

```mermaid
flowchart TD
  Develop[develop] --> Staging[GitHub Actions: staging environment]
  PR[Trusted PR] --> Preview[GitHub Actions: preview environment]
  Main[main] --> ProdGate[GitHub production environment approval]
  ProdGate --> Production[Production deploy]
```

### 18.3 Deployment principles

- CI is required before merge.
- Deployment secrets are scoped to GitHub environments.
- Pull request previews must not expose secrets to forked PRs.
- Production deploys run from `main` and should require environment approval.
- Production migrations remain manual/protected until explicitly enabled.

---

## Appendix A — Reference inspirations

These are the public references this architecture intentionally draws from.

### Frontend / web architecture
- [Bulletproof React](https://github.com/alan2207/bulletproof-react)
- [Feature-Sliced Design](https://github.com/feature-sliced/documentation)
- [Next.js App Router docs](https://nextjs.org/docs/app)
- [Next.js Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [TanStack Query](https://github.com/tanstack/query)
- [Zustand](https://github.com/pmndrs/zustand)

### Backend / domain architecture
- [Domain-Driven Hexagon](https://github.com/Sairyss/domain-driven-hexagon)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [Node.js Testing Best Practices](https://github.com/goldbergyoni/nodejs-testing-best-practices)
- [Zod](https://zod.dev/)

### Repo / tooling
- [Turborepo](https://github.com/vercel/turborepo)
- [Turborepo structure guidance](https://github.com/vercel/turborepo/blob/main/skills/turborepo/references/best-practices/structure.md)
- [Playwright best practices](https://playwright.dev/docs/best-practices)
- [Conventional Commits](https://www.conventionalcommits.org/)

### AI app implementation
- [Vercel AI SDK](https://vercel.com/docs/ai-sdk)
- [AI SDK streamText docs](https://ai-sdk.dev/cookbook/next/stream-text)
- [OpenAI Responses API overview](https://developers.openai.com/api/reference/responses/overview/)
- [OpenAI streaming responses guide](https://developers.openai.com/api/docs/guides/streaming-responses)
