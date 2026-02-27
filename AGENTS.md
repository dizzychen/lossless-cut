# AGENTS.md

Guidance for coding agents working in this repository.

## Project at a glance

- **Project**: LosslessCut (Electron desktop app)
- **Stack**: TypeScript, React, Electron, Vitest, ESLint
- **Package manager**: Yarn 4 (repo-pinned via `.yarn/releases/yarn-4.11.0.cjs`)
- **Node version for CI parity**: Node 22 (see `.github/workflows/test.yml`)

## Repository map

- `src/main/`: Electron main-process code
- `src/renderer/src/`: React renderer/UI code
- `src/common/`: Shared types/utilities between main and renderer
- `script/`: Build/release helper scripts
- `docs.md`, `issues.md`, `CONTRIBUTING.md`: Contributor and behavior docs

## Setup

```bash
yarn install --immutable
```

If a change requires local ffmpeg binaries, use one of:

```bash
yarn download-ffmpeg-darwin-x64
yarn download-ffmpeg-darwin-arm64
yarn download-ffmpeg-linux-x64
yarn download-ffmpeg-win32-x64
```

## Validation checklist (before finishing)

Run the same core checks as CI when your change can affect behavior broadly:

```bash
yarn test
yarn tsc
yarn lint
```

For small, isolated changes, run the most relevant targeted tests first, then expand as needed.

## Change guidelines for agents

1. Keep changes focused; avoid unrelated refactors.
2. Prefer minimal, readable solutions that match existing style (TypeScript + semicolons + single quotes).
3. Do not commit build outputs (`dist/`, `out/`) unless explicitly required.
4. Preserve existing public behavior unless the task explicitly requests behavior changes.
5. If touching parsing/export logic or time/segment math, add or update tests in `src/renderer/src/**/*.test.ts` where applicable.
6. When modifying shared contracts, update both sides (`src/common` and consumers in `src/main` / `src/renderer`).
7. Prefer `yarn` commands over `npm`/`pnpm` in this repository.

## Long-running commands

- `yarn dev` is interactive and long-running; use it only when explicitly needed.
- Prefer non-interactive checks (`test`, `tsc`, `lint`) in automated runs.
