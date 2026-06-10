# Modules Prototype Map

This document reorganizes the `ft_transcendence` modules for a prototype-first workflow.

The goal is not to build the final product yet, but to define which modules are independent prototype roots and which modules are real submodules inside a parent prototype tree.

## Core Rule

The default rule is still independence.

- If the subject does not require another module, build it as a standalone root module.
- It is acceptable to duplicate code, setup, or utilities across root modules.
- Reuse is not a priority right now; proof of behavior is.
- Only introduce nesting when the dependency is explicit and structural.

## Module Types

- **Root module**: an autonomous mini project that can be prototyped and validated on its own.
- **Submodule**: an extension that only exists inside the context of a parent module.

## Submodule Rules

- A root module must be executable and testable as its own prototype.
- A submodule must not be presented as a standalone prototype.
- A submodule may depend on the parent module's code, fixtures, mocks, and workflow.
- Validation of a submodule starts from the parent prototype.
- The valid prototype unit for a submodule is `parent + submodule`.
- Independence is still the default; nested folders are only for explicit and structural dependencies.

## How To Read This

- **Explicit dependency**: stated directly in the subject.
- **Practical dependency**: not mandatory in the subject wording, but recommended for a realistic prototype.
- **Root module**: a standalone prototype unit.
- **Submodule**: a parent-scoped extension that is validated inside the parent prototype.

## Prototype Strategy

Recommended approach:

1. Build the independent technical roots.
2. Build domain roots such as `user-interaction` and `game-core`.
3. Add submodules only after the parent root is already functional.
4. Keep incompatible branches isolated.

## Structural Dependency Trees

### Social and Realtime

**Root modules**

- `realtime-core`
- `user-interaction`
- `collaborative-realtime`

**Submodules**

- `user-interaction/advanced-chat`

**Notes**

- `advanced-chat` is a real submodule of `user-interaction`.
- `collaborative-realtime` stays a root module because it is not an explicit structural child of `user-interaction`.

### Gaming

**Root modules**

- `advanced-3d`
- `game-core`

**Submodules of `game-core`**

- `game-core/remote-players`
- `game-core/multiplayer-3p`
- `game-core/second-game-matchmaking`
- `game-core/tournament-system`
- `game-core/game-customization`
- `game-core/spectator-mode`
- `game-core/game-stats-history`
- `game-core/ai-opponent`

**Nested submodules**

- `game-core/tournament-system/blockchain-tournament-scores`

**Notes**

- `advanced-3d` remains a root module.
- `remote-players` is nested under `game-core` in the tree and should be validated as part of the `game-core` prototype branch.
- `blockchain-tournament-scores` is not a standalone blockchain root in this map; it is a tournament-scoped submodule.

### User Extensions That Stay Root Modules

These remain root modules even if they are easier to prototype near `auth-basic`:

- `oauth`
- `two-factor-auth`
- `permissions`
- `organizations`
- `activity-analytics`

They are intentionally not nested because the current rule is to nest only explicit and structural dependencies.

### Isolated Incompatibility Branch

- `icp-backend` remains a root module under `modules/08-blockchain/`.
- `icp-backend` must stay isolated from any prototype path that uses `ssr`.

## Root Modules

The current root modules are:

- `frontend-framework`
- `backend-framework`
- `fullstack-framework`
- `orm`
- `public-api`
- `notifications`
- `advanced-search`
- `file-upload`
- `design-system`
- `pwa`
- `accessibility-wcag`
- `i18n`
- `rtl`
- `browser-compat`
- `realtime-core`
- `ssr`
- `auth-basic`
- `oauth`
- `two-factor-auth`
- `permissions`
- `organizations`
- `activity-analytics`
- `user-interaction`
- `collaborative-realtime`
- `advanced-3d`
- `game-core`
- `rag`
- `llm-interface`
- `recommendation-system`
- `moderation-ai`
- `voice-integration`
- `sentiment-analysis`
- `image-recognition`
- `analytics-dashboard`
- `data-export-import`
- `gdpr`
- `microservices`
- `healthchecks-backups`
- `waf-vault`
- `elk`
- `prometheus-grafana`
- `icp-backend`
- `custom-major`
- `custom-minor`

## Explicit Dependency Matrix

| Prototype path | Depends on | Type | Reason |
|---|---|---|---|
| `user-interaction/advanced-chat` | `user-interaction` | Explicit | Requires the basic chat functionality |
| `game-core/remote-players` | `game-core` | Structural | Reuses the implemented game loop with remote clients |
| `game-core/game-stats-history` | `game-core` | Explicit | Requires at least one implemented game |
| `game-core/ai-opponent` | `game-core` | Explicit | Requires at least one implemented game |
| `game-core/multiplayer-3p` | `game-core` | Explicit | Requires at least one implemented game |
| `game-core/second-game-matchmaking` | `game-core` | Explicit | Requires an already implemented first game |
| `game-core/tournament-system` | `game-core` | Explicit | Requires at least one implemented game |
| `game-core/game-customization` | `game-core` | Explicit | Requires at least one implemented game |
| `game-core/spectator-mode` | `game-core` | Explicit | Requires at least one implemented game |
| `game-core/tournament-system/blockchain-tournament-scores` | `game-core/tournament-system` | Structural | Only makes sense in a tournament result flow |
| `icp-backend` | `ssr` | Incompatibility | Cannot be combined with SSR |

## Practical Dependency Notes

These remain recommendations, not structural nesting rules:

| Root module | Recommended base |
|---|---|
| `oauth` | `auth-basic` |
| `two-factor-auth` | `auth-basic` |
| `permissions` | `auth-basic` |
| `organizations` | `auth-basic` |
| `activity-analytics` | `auth-basic` |
| `collaborative-realtime` | `realtime-core` |
| `notifications` | `auth-basic` or `user-interaction` |
| `public-api` | `backend-framework` + `orm` |
| `advanced-search` | `public-api` or a searchable dataset |
| `file-upload` | `backend-framework` + storage |
| `recommendation-system` | user/activity dataset |
| `moderation-ai` | user-generated content flow |
| `sentiment-analysis` | user-generated content flow |
| `voice-integration` | frontend UI plus media handling |

## Folder Layout

```text
modules/
  00-shared-foundations/
  01-user-management/
  02-social-and-realtime/
    user-interaction/
      advanced-chat/
  03-gaming-core/
    advanced-3d/
    game-core/
      remote-players/
      multiplayer-3p/
      second-game-matchmaking/
      tournament-system/
        blockchain-tournament-scores/
      game-customization/
      spectator-mode/
      game-stats-history/
      ai-opponent/
  05-ai/
  06-devops/
  07-data-and-analytics/
  08-blockchain/
  09-custom/
```

## Folder Intent

### `02-social-and-realtime`

- Root modules:
  - `user-interaction`
  - `collaborative-realtime`
- Real nested submodule:
  - `user-interaction/advanced-chat`

### `03-gaming-core`

- Root modules:
  - `advanced-3d`
  - `game-core`
- Real nested submodules under `game-core`:
  - `game-core/remote-players`
  - `game-core/multiplayer-3p`
  - `game-core/second-game-matchmaking`
  - `game-core/tournament-system`
  - `game-core/game-customization`
  - `game-core/spectator-mode`
  - `game-core/game-stats-history`
  - `game-core/ai-opponent`
- Nested submodule under `tournament-system`:
  - `game-core/tournament-system/blockchain-tournament-scores`

### `08-blockchain`

- Root module:
  - `icp-backend`
- This folder no longer carries `blockchain-tournament-scores` as a top-level prototype because that work is now nested under the tournament branch.

## Suggested Rule For Prototype Folders

Each root module or submodule folder should contain:

- `README.md`: what the prototype proves
- `scope.md`: boundaries and validation rules
- `notes.md`: technical decisions, risks, and blockers
- `src/`: implementation
- `assets/`: demo fixtures, mocks, screenshots, or sample payloads

## Working Rule

- Treat every root module folder as if it were its own repository.
- Treat every submodule folder as an extension inside the parent prototype tree.
- Do not try to abstract common pieces too early.
- The objective is proof of behavior per valid prototype unit, not elegance across the whole repo.
