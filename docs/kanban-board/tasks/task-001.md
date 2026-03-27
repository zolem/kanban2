# Task 001: Project Scaffold — Vite + React + TypeScript

**Type**: Foundation
**Phase**: 1
**Depends on**: none
**User Story**: N/A — foundational

## What to Build

Initialize the Vite 5 + React 18 + TypeScript project from scratch. This task produces a runnable development environment with all required npm dependencies installed, the entry HTML and TSX files in place, and a verified `npm run dev` and `npm run build` that both succeed. Every subsequent task builds on this scaffold — nothing else can start until this exists.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `package.json` | All runtime and dev dependencies; `dev`, `build`, `preview` scripts |
| Create | `vite.config.ts` | Vite 5 config with `@vitejs/plugin-react`; stays under 10 lines |
| Create | `tsconfig.json` | TypeScript config targeting ES2020, JSX preserve, strict mode |
| Create | `tsconfig.node.json` | Node-context TS config for `vite.config.ts` |
| Create | `index.html` | Entry HTML; mounts `<div id="root">`; loads `src/main.tsx` as a module |
| Create | `src/main.tsx` | React 18 `createRoot` mounting `<App />` into `#root` |
| Create | `src/App.tsx` | Stub component that renders `<h1>Kanban Board</h1>` — will be replaced in task-011 |
| Create | `src/vite-env.d.ts` | Vite client type reference (`/// <reference types="vite/client" />`) |

## Acceptance Criteria

- [ ] `npm install` completes without errors
- [ ] `npm run dev` starts the dev server and the browser shows the stub heading without console errors
- [ ] `npm run build` produces a `dist/` folder containing `dist/index.html`
- [ ] `npx serve dist` serves the built app and the stub heading loads from the static bundle
- [ ] All required runtime packages are present in `package.json`: `react`, `react-dom`, `@hello-pangea/dnd`, `framer-motion`, `idb`, `uuid`
- [ ] All required dev packages are present: `vite`, `@vitejs/plugin-react`, `typescript`, `@types/react`, `@types/react-dom`, `@types/uuid`
- [ ] TypeScript strict mode is enabled and `tsc --noEmit` passes on the stub files

## Tests to Write

- [ ] **TC-082** — Verify the built artifact (`dist/index.html`) loads without errors when served via `npx serve dist` (static-file portability check). Open the built URL, confirm no console errors and the root element renders.
- [ ] **TC-083** — Smoke-test in latest stable Chrome: load `npm run dev` URL and confirm no browser-compatibility console errors on the stub page.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
