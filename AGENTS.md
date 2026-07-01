# CodexBridge Agent Notes

## Project Shape

- This repository is centered on the WeChat-to-Codex bridge. Keep `codex-gateway`, `mission-control`, and `codex-native-api` scoped as package workstreams unless the user explicitly reactivates them.
- Main runtime entrypoints are `npm run weixin:login`, `npm run weixin:serve`, and `src/cli.ts`.
- Persistent bridge state is file-backed under the configured state directory; session-scoped settings live in `runtime/session_settings.json`.

## Development Rules

- Use TypeScript/ESM style already present in `src/` and tests.
- Prefer focused tests with `node --import tsx --test <file>` before broader checks.
- Run `npm run typecheck` after TypeScript behavior changes.
- Do not commit, branch, or push unless the user asks.
- On Windows, use Python UTF-8 file I/O for Chinese text; PowerShell output may render Chinese as mojibake even when files are valid UTF-8.

## WeChat Runtime

- `/model default` and `/model reset` clear session overrides; default Codex model selection must remain delegated to the global Codex config/provider.
- When no explicit session/profile model is selected, Codex app-server turn payloads must still include `model: null` in the top-level payload, `settings.model`, and `collaborationMode.settings.model`.
- `/roles` and `/role` are session-scoped role presets. Switching roles preserves the existing bridge session and Codex thread, storing the stable id at `session_settings.metadata.rolePreset`.
- `/role` is independent from `/personality`: role changes task framing; personality changes tone.

## Windows Service

- `CodexBridge-Weixin` is the long-running scheduled task for `weixin serve`.
- `CodexBridge-Weixin-Watchdog` is a one-minute scheduled task that checks the service wrapper and child `weixin serve` process and restarts the service if the task/processes look missing or stale.
- Service logs for this workspace are under `logs/`, including `weixin-bridge.err.log`, `weixin-bridge.out.log`, and `weixin-watchdog.log`.
