# Task 021: IndexedDB Error Banner and Graceful Degradation (NFR — Resilience)

**Type**: Feature
**Phase**: 8
**Depends on**: task-005, task-011
**User Story**: N/A — NFR resilience requirement

## What to Build

Wrap the `getDB()` call at app startup in a try/catch. If IndexedDB is unavailable (throws on open — common in certain private-browsing modes, or when storage is blocked by a browser policy), render a full-screen `DBErrorBanner` component instead of the board. The banner must show a human-readable explanation, not a technical stack trace. The app must not throw an unhandled promise rejection or render a blank screen.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/DBErrorBanner/DBErrorBanner.tsx` | Full-screen centered message explaining IndexedDB is unavailable; includes a retry button |
| Create | `src/components/DBErrorBanner/DBErrorBanner.css` | Centered layout, uses design tokens, readable on the dark background |
| Modify | `src/App.tsx` | Wrap initial `getDB()` / `useTasks` load in error boundary or try/catch; conditionally render `DBErrorBanner` when `error` indicates a DB failure |

## Acceptance Criteria

- [ ] When `getDB()` rejects (simulated by overriding `window.indexedDB = undefined` or by monkey-patching `openDB`), the app renders `DBErrorBanner` instead of the board
- [ ] `DBErrorBanner` displays a user-friendly message such as: "Task storage is unavailable. This can happen in private browsing mode. Please try opening the app in a regular browser window."
- [ ] The banner includes a "Retry" button that attempts to call `getDB()` again; if it succeeds, the board renders normally
- [ ] No unhandled promise rejection appears in the browser console when IndexedDB is unavailable
- [ ] No blank screen is shown at any point during the error path — the banner renders promptly
- [ ] The banner uses design tokens (`--color-bg`, `--color-text-primary`, etc.) for consistent styling
- [ ] If IndexedDB becomes available after initially failing (e.g., user switches from private to regular browsing and retries), the retry path works correctly
- [ ] `tsc --noEmit` passes; no console errors in the normal (non-error) path

## Tests to Write

- [ ] **TC-087** — Graceful degradation: override `window.indexedDB` to simulate failure; confirm `DBErrorBanner` renders with a human-readable message; confirm no unhandled rejection in the console.
- [ ] **TC-088** — No data corruption on write failure: simulate a write failure after DB opens; confirm the app shows an error state and does not leave a partial record in IndexedDB.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
