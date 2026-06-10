# Modules Implementation Order

Read this file by phases, not as a strict one-by-one sequence.

- A phase groups modules that can be advanced in parallel.
- If a submodule appears in a phase, its parent appears earlier in the same phase or in an earlier phase.
- Submodules are validated from their parent prototype, not as standalone deliverables.

## Phase 1 - Base roots

**Objective**

Establish the lowest-friction standalone technical roots that unlock most later prototypes.

**Modules included**

- `frontend-framework`
- `backend-framework`
- `orm`
- `design-system`
- `advanced-search`
- `i18n`

**What this unlocks**

Reusable proof patterns for frontend, backend, storage, UI, search, and localization roots.

## Phase 2 - App mechanics

**Objective**

Add the common application capabilities that many later modules can borrow conceptually without forcing integration.

**Modules included**

- `public-api`
- `file-upload`
- `notifications`
- `auth-basic`

**What this unlocks**

API-shaped flows, persistence-backed actions, and baseline authenticated interactions.

## Phase 3 - User extensions

**Objective**

Build the user-management roots that are often adjacent to authentication but still remain independent prototypes.

**Modules included**

- `oauth`
- `two-factor-auth`
- `permissions`
- `organizations`
- `activity-analytics`

**What this unlocks**

User identity variants, role handling, team structures, and tracked user behavior.

## Phase 4 - Realtime and interaction

**Objective**

Build the realtime branch, then extend the interaction root with its explicit submodule.

**Modules included**

- `realtime-core`
- `user-interaction`
- `user-interaction/advanced-chat`
- `collaborative-realtime`

**What this unlocks**

Messaging, profile/friend flows, richer chat behavior, and collaborative realtime patterns.

## Phase 5 - Game branch

**Objective**

Build the playable game root first, then grow the dependent game tree and keep `advanced-3d` as a separate root in the same phase.

**Modules included**

- `game-core`
- `game-core/remote-players`
- `game-core/multiplayer-3p`
- `game-core/tournament-system`
- `game-core/tournament-system/blockchain-tournament-scores`
- `game-core/game-customization`
- `game-core/spectator-mode`
- `game-core/game-stats-history`
- `game-core/ai-opponent`
- `game-core/second-game-matchmaking`
- `advanced-3d`

**What this unlocks**

The complete game prototype branch: remote play, larger multiplayer, tournaments, on-chain tournament scores, customization, spectating, history, AI play, and follow-on matchmaking.

## Phase 6 - Delivery and UX

**Objective**

Address delivery format, rendering mode, installability, accessibility, localization direction, and browser behavior.

**Modules included**

- `fullstack-framework`
- `ssr`
- `pwa`
- `accessibility-wcag`
- `rtl`
- `browser-compat`

**What this unlocks**

Alternative app delivery strategies and broader UX validation across devices, locales, and rendering constraints.

## Phase 7 - AI standalone features

**Objective**

Prototype the AI-oriented roots that do not need to be folded into the game or interaction trees to prove behavior.

**Modules included**

- `llm-interface`
- `rag`
- `moderation-ai`
- `sentiment-analysis`
- `voice-integration`
- `image-recognition`
- `recommendation-system`

**What this unlocks**

LLM workflows, retrieval flows, content analysis, multimodal input, and recommendation experiments.

## Phase 8 - Data and infrastructure

**Objective**

Prototype observability, data handling, compliance, and infrastructure-heavy branches once the simpler roots are already proven.

**Modules included**

- `analytics-dashboard`
- `data-export-import`
- `gdpr`
- `healthchecks-backups`
- `microservices`
- `elk`
- `prometheus-grafana`
- `waf-vault`

**What this unlocks**

Operational visibility, compliance flows, resilience checks, and infrastructure-scale validation.

## Phase 9 - Isolated late branches

**Objective**

Handle branches that are either intentionally isolated or entirely custom after the main prototype map is stable.

**Modules included**

- `icp-backend`
- `custom-minor`
- `custom-major`

**What this unlocks**

Late-stage exploration of isolated blockchain architecture and custom subject choices.

**Warning**

`icp-backend` must stay isolated from any implementation route that uses `ssr`.
