# Module Difficulty Map

This file classifies the subject modules by prototype difficulty.

For root modules, the difficulty assumes the module is built as its own prototype.

For submodules, the difficulty assumes the parent prototype already exists and is functional.

The scale is:

- `easy`
- `medium`
- `hard`
- `extreme`

Criteria used:

- amount of setup required
- technical breadth
- need for infrastructure
- complexity of validation
- external system pressure

## Root Modules By Difficulty

### Easy

- `frontend-framework`
- `backend-framework`
- `orm`
- `advanced-search`
- `design-system`
- `i18n`
- `browser-compat`
- `activity-analytics`
- `data-export-import`
- `sentiment-analysis`

### Medium

- `fullstack-framework`
- `notifications`
- `file-upload`
- `pwa`
- `rtl`
- `auth-basic`
- `oauth`
- `two-factor-auth`
- `permissions`
- `organizations`
- `user-interaction`
- `collaborative-realtime`
- `game-core`
- `llm-interface`
- `moderation-ai`
- `voice-integration`
- `image-recognition`
- `analytics-dashboard`
- `gdpr`
- `healthchecks-backups`
- `custom-minor`

### Hard

- `public-api`
- `accessibility-wcag`
- `realtime-core`
- `ssr`
- `advanced-3d`
- `recommendation-system`
- `rag`
- `elk`
- `prometheus-grafana`
- `microservices`
- `custom-major`

### Extreme

- `waf-vault`
- `icp-backend`

## Submodules By Parent

### `user-interaction`

- `user-interaction/advanced-chat`: `hard` difficulty assuming the parent exists.

### `game-core`

- `game-core/remote-players`: `medium` difficulty assuming the parent exists.
- `game-core/multiplayer-3p`: `medium` difficulty assuming the parent exists.
- `game-core/second-game-matchmaking`: `hard` difficulty assuming the parent exists.
- `game-core/tournament-system`: `medium` difficulty assuming the parent exists.
- `game-core/game-customization`: `medium` difficulty assuming the parent exists.
- `game-core/spectator-mode`: `medium` difficulty assuming the parent exists.
- `game-core/game-stats-history`: `easy` difficulty assuming the parent exists.
- `game-core/ai-opponent`: `hard` difficulty assuming the parent exists.

### `game-core/tournament-system`

- `game-core/tournament-system/blockchain-tournament-scores`: `hard` difficulty assuming the parent exists.

## Incompatibility Note

- `icp-backend` must not be mixed into an implementation route that uses `ssr`.

## Notes

- Root-module difficulty assumes independence is the default prototype rule.
- Submodule difficulty assumes the parent prototype is already available for validation.
- A submodule is never meant to be scheduled or described as a standalone prototype.
