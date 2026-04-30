# AIVillage — Product Requirements Document

**Status:** Draft v1  
**Owner:** Product / Solo founder  
**Primary build partner:** Codex  
**Document purpose:** define the smallest product that is interesting enough to demo, coherent enough to ship, and bounded enough for an AI coding agent to implement incrementally.

---

## 1. Product summary

AIVillage is a persistent AI world simulation with a broadcast layer.

Users observe a small village where NPCs have memory, relationships, goals, and emotional state. Time advances in ticks. NPC actions generate world events. One NPC acts as a “broadcaster” who summarizes recent events and reacts to the user through a chat-like streaming interface.

The product is **not** a generic chatbot. Its value comes from:
- persistent world state
- agent-like NPC behavior
- user interventions that alter future events
- a broadcast/streamer presentation layer that makes the simulation legible and fun

---

## 2. Problem and opportunity

Most AI apps stop at “prompt in → text out.” They feel disposable because they do not accumulate state.

AIVillage aims to solve that by giving AI output:
1. a persistent world to act inside,
2. deterministic game rules around model output,
3. a visible event timeline,
4. a second interface layer (the broadcaster) that makes the world feel alive.

This creates a project that is:
- much more portfolio-worthy than a basic LLM wrapper,
- still feasible for a solo builder,
- extensible into game, simulation, and streamer experiments.

---

## 3. Product goals

### Primary goals
- Build a polished portfolio project that demonstrates full-stack product thinking.
- Showcase modern AI application patterns: structured generation, streaming, memory, and stateful interaction.
- Ship an MVP that a real user can open and understand within 60 seconds.
- Keep scope small enough that Codex can implement it milestone by milestone.

### Secondary goals
- Leave room for future monetization as a simulation platform, AI toy, or creator-facing interactive experience.
- Support future additions like voice, avatars, WebSocket chat, and multiplayer spectators.

### Non-goals for MVP
- Massive open world simulation
- Video/avatar rendering
- Payments, subscriptions, or marketplace
- Complex multiplayer synchronization
- User-generated world editors
- Full voice pipeline
- Mobile-native app

---

## 4. Target users

### Persona A — developer / recruiter audience
Wants to see architectural depth, clean code, and real interaction instead of a toy prompt demo.

### Persona B — curious consumer / tech friend
Wants something immediately entertaining: “What happens if I stir drama in this village?”

### Persona C — future creator / streamer audience
Wants a character or world that can react live, produce lore, and generate memorable moments.

---

## 5. Core product promise

> A small AI world you can watch, influence, and talk to through a living broadcaster.

---

## 6. Core experience loop

1. **Observe**  
   User opens the app and sees the village status, timeline, NPC list, and broadcaster panel.

2. **Understand**  
   User reads recent events, NPC moods, relationships, and broadcast summary.

3. **Influence**  
   User advances time or sends an intervention (question, suggestion, rumor, support, warning).

4. **Simulate**  
   System runs one or more ticks. NPCs take actions. Rules are applied. State changes are persisted.

5. **Broadcast**  
   Broadcaster summarizes what changed and reacts in-stream.

6. **Repeat**  
   User keeps shaping the village and discovering emergent stories.

---

## 7. MVP definition

### MVP scope
The first public-quality MVP is a **single-world web app** with:
- one default village world
- 5 NPCs
- 3–5 locations
- manual tick advancement
- event timeline
- NPC detail panel
- relationship state
- structured memory
- one broadcaster persona
- text streaming broadcaster chat
- persistent save state in PostgreSQL

### MVP success criteria
The MVP is done when a user can:
- open the app,
- inspect the current village state,
- advance the simulation,
- observe new events,
- ask the broadcaster about what happened,
- perform at least one intervention,
- see that intervention affect later events.

---

## 8. Functional requirements

### FR-01 World loading
The system shall load a default world with pre-seeded NPCs, locations, and relationships.

### FR-02 Timeline
The system shall display world events in reverse chronological order with tick number, title, type, and summary.

### FR-03 NPC directory
The system shall display a list of all NPCs with current mood, role, and location.

### FR-04 NPC detail view
The system shall show, for a selected NPC:
- role / description
- current mood
- goals
- important memories
- key relationships
- recent actions

### FR-05 Tick advancement
The system shall allow the user to advance the simulation by:
- 1 tick
- optionally 3 ticks in debug mode

### FR-06 Simulation engine
For each tick, the system shall:
- gather current world context,
- select active NPCs,
- request structured actions from the model for those NPCs,
- apply deterministic rules,
- create world events,
- update memories and relationships,
- persist the resulting state.

### FR-07 Broadcaster summary
After each successful tick, the system shall produce a broadcaster summary of recent changes.

### FR-08 Broadcaster chat
The user shall be able to chat with the broadcaster. The broadcaster shall:
- answer based on current world state,
- remember the current session context,
- stream text to the UI.

### FR-09 User intervention
The user shall be able to submit an intervention such as:
- “Tell Mina that Joon is hiding something”
- “Encourage Hana to trust the mayor”
- “Ask the broadcaster to investigate the cafe”

The system shall store the intervention and apply it in the next simulation step.

### FR-10 Persistence
The system shall persist:
- world state
- NPC state
- memories
- relationships
- events
- chat messages
- interventions
- broadcaster summaries

### FR-11 Reset / reseed
The system shall support resetting the development world to a known seed state.

### FR-12 Debug observability
The system shall provide a developer/debug view containing:
- current tick
- last simulation run
- prompt/input ids
- validation errors
- structured output payloads in development mode only

---

## 9. Non-functional requirements

### NFR-01 Clarity
A first-time visitor should understand the app structure in under 60 seconds.

### NFR-02 Responsiveness
- page shell should feel immediate
- chat responses should stream progressively
- single tick target latency: acceptable up to ~8 seconds in development
- UI must remain interactive while waiting

### NFR-03 Reliability
Simulation writes must be transactional enough that a failed tick does not partially corrupt the world.

### NFR-04 Type safety
All API inputs and outputs must be schema-validated.

### NFR-05 Testability
The project must include unit, integration, and end-to-end tests for core flows.

### NFR-06 Maintainability
The codebase must be structured for AI-assisted iteration:
- explicit architecture docs
- stable folders
- small functions
- narrow module responsibilities

### NFR-07 Cost awareness
Prompts, summaries, and memory retrieval must be bounded to avoid runaway token usage.

### NFR-08 Development provenance
The repository must preserve trustworthy authorship and review history. All commits and pushes must use only the repository owner's GitHub identity. The project uses Git Flow with milestone-scoped branches and Conventional Commits. AI agents must not commit or push unless explicitly instructed and must verify identity/remotes before doing so.

### NFR-09 Maintainable growth
The implementation should remain readable and extensible as the product grows. Prefer small modules, explicit interfaces, tested domain rules, reusable UI primitives, and clear application boundaries over one-off code paths.

---

## 10. User stories

### Discovery
- As a first-time visitor, I want to instantly grasp who the NPCs are, so I can care about the world.
- As a viewer, I want a readable timeline, so I can understand what just happened.

### Interaction
- As a player, I want to influence the village, so my actions feel meaningful.
- As a player, I want the broadcaster to explain the drama, so I can follow the story.

### Persistence
- As a returning user, I want the world to remember past events, so the simulation feels real.

### Development / portfolio
- As the builder, I want the codebase to reflect intentional architecture, so it demonstrates senior-level engineering judgment.

---

## 11. Out of scope for v1

- real voice synthesis
- animated avatar / Live2D
- multi-user shared rooms
- infinite world generation
- economy systems
- combat systems
- authentication and social login
- payments
- moderation dashboard
- full analytics pipeline

---

## 12. Risks and mitigation

### Risk: LLM output is too chaotic
**Mitigation:** use structured outputs, tight schemas, and deterministic rule application after generation.

### Risk: Simulation becomes slow
**Mitigation:** start with manual ticks and a tiny world; move heavy tick processing to a worker later.

### Risk: Codex overbuilds too early
**Mitigation:** implement milestone-by-milestone with strict acceptance criteria.

### Risk: UI becomes a dashboard with no charm
**Mitigation:** prioritize a clean broadcaster panel and concise event cards early.

### Risk: AI costs spike
**Mitigation:** keep world small, summarize memories, and cap tokens per use case.

---

## 13. Release roadmap

### Phase 0 — foundation
- monorepo
- Next.js app
- Postgres
- Prisma
- test/lint/typecheck
- GitHub Actions CI
- seeded world

### Phase 1 — simulation core
- world state viewer
- NPC list/detail
- tick endpoint
- event timeline
- deterministic simulation pipeline

### Phase 2 — broadcaster
- broadcaster persona
- streaming chat
- world-aware summaries
- intervention command

### Phase 3 — polish
- better UI
- developer debug panel
- stronger tests
- deployment
- GitHub Actions CD with preview/staging/production environments

### Phase 4 — optional expansion
- worker service
- voice
- WebSocket live chat
- multiple worlds
- replay mode

---

## 14. Product decisions for Codex implementation

To keep the first implementation tractable:
- Start with **one seeded world**, not world creation UI.
- Use **manual ticks**, not continuous background simulation.
- Use **SSE / text streaming** for broadcaster chat before WebSockets.
- Use **text-only broadcaster UI** before voice or avatars.
- Use **simple rule-based intervention types** before free-form tool ecosystems.
- Use **PostgreSQL + Prisma** for persistence before adding vector search.

---

## 15. MVP acceptance checklist

The MVP is acceptable only if all are true:
- A new developer can clone the repo and run the app locally from the docs.
- The seed script produces a usable demo world.
- Advancing one tick creates persistent events and NPC state updates.
- The broadcaster can explain recent events using live world state.
- Interventions influence later ticks in a visible way.
- Lint, typecheck, unit tests, and e2e tests pass locally and in GitHub Actions.
- Git Flow docs are followed for milestone work.
- Any committed/pushed work is authored and pushed only through the owner's GitHub identity.
- The UI looks intentional, not scaffold-quality.
