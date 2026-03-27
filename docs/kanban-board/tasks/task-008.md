# Task 008: `useTasks` React Hook

**Type**: Foundation
**Phase**: 4
**Depends on**: task-006
**User Story**: N/A — foundational

## What to Build

Implement the `useTasks` custom React hook that is the single data-layer interface for all task UI components. The hook loads all tasks from IndexedDB on mount (once), stores them in React state, and exposes optimistic mutating functions that write to IndexedDB and immediately update local state without waiting for a round-trip read. This keeps every interaction under the 100 ms visibility threshold.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/hooks/useTasks.ts` | Hook implementation: `tasks`, `isLoading`, `error`, `createTask`, `updateTask`, `moveTask`, `deleteTask` |

## Acceptance Criteria

- [ ] On mount, calls `taskService.getAllTasks()` and stores the result; sets `isLoading: true` while the promise is pending, `false` once resolved
- [ ] If `getAllTasks()` rejects, sets `error` to the caught `Error` object and leaves `tasks` as an empty array
- [ ] `createTask(input)` calls `taskService.createTask(input)`, then appends the returned `Task` to the local `tasks` state (optimistic update — no re-fetch)
- [ ] `updateTask(id, patch)` calls `taskService.updateTask(id, patch)`, then replaces the matching record in local `tasks` state
- [ ] `moveTask(id, status, position)` calls `taskService.moveTask(id, status, position)`, then updates the matching record in local `tasks` state
- [ ] `deleteTask(id)` calls `taskService.deleteTask(id)`, then removes the matching record from local `tasks` state
- [ ] If any mutating call rejects, the hook does **not** apply the optimistic update (or rolls it back), and re-throws the error so the caller can handle it
- [ ] The hook is a singleton at the module level via a shared state store pattern — all consumers of `useTasks()` in the same app instance see the same `tasks` array (important: `Board` and other components must not each maintain their own independent copy)
- [ ] `tsc --noEmit` passes with no errors

## Tests to Write

- [ ] **TC-031** — All tasks reappear after reload: seed IndexedDB with tasks spanning all three columns, then re-mount a component that calls `useTasks()` (simulating a fresh load), and confirm `tasks` contains all records in correct columns.
- [ ] **TC-032** — Data integrity after reload: seed a task with title, description, and assigneeId, reload, and confirm the returned task object has all fields intact.
- [ ] **TC-035** — Load performance: seed 500 task records, measure time from hook mount to `isLoading: false`, confirm it is under 500 ms.
- [ ] **TC-080** — Interaction feedback within 100 ms: call `createTask`, confirm the returned `tasks` state update is applied synchronously (optimistic update) within the same event loop tick.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
