# Task 005: IndexedDB Layer — `db.ts`

**Type**: Foundation
**Phase**: 2
**Depends on**: task-001, task-002
**User Story**: N/A — foundational

## What to Build

Implement the IndexedDB database singleton using the `idb` library. This module opens (or creates) the `kanban-db` database at version 1, defines both object stores (`tasks` and `users`) with all required indexes in the `upgrade` callback, and exports a `getDB()` function that returns the typed database handle. All service modules import this singleton — it is the sole interface to IndexedDB for the entire application.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/db/db.ts` | `KanbanDB` schema interface, `getDB()` singleton, `upgrade` callback with both stores and all indexes |

## Acceptance Criteria

- [ ] Database name is `"kanban-db"`, version is `1`
- [ ] `tasks` object store uses `id` as `keyPath` with `autoIncrement: false`
- [ ] `tasks` store has these three indexes:
  - `by_status` on field `"status"` (non-unique)
  - `by_assignee` on field `"assigneeId"` (non-unique)
  - `by_status_position` as a compound index on `["status", "position"]` (non-unique)
- [ ] `users` object store uses `id` as `keyPath` with `autoIncrement: false`
- [ ] `getDB()` returns a cached promise — calling it multiple times in the same session never re-opens the database
- [ ] `getDB()` throws (rejects) if `window.indexedDB` is unavailable, propagating the error up to the caller (graceful degradation is handled at the App level in task-021, not here)
- [ ] The `KanbanDB` interface satisfies `idb`'s `DBSchema` generic, providing full TypeScript type safety on all store and index operations
- [ ] `tsc --noEmit` passes with no type errors
- [ ] The module is verified to work by opening the app in a browser and confirming `kanban-db` appears in DevTools → Application → IndexedDB with both stores

## Tests to Write

- [ ] **TC-003** — Integration: after `taskService.createTask(...)` is called (tested in task-006), query `getDB()` directly and confirm the record exists in the `tasks` store with the correct `status` field.
- [ ] **TC-081** — No data outside IndexedDB: after performing several operations, confirm no task/user data appears in `localStorage` or `sessionStorage`. This test is anchored here and verified end-to-end in task-022.
- [ ] **TC-087** — Graceful degradation: simulate `window.indexedDB = undefined` before app load; confirm `getDB()` rejects and the app renders the error banner (coordinated with task-021).

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
