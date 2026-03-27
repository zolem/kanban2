# Task 006: Task Service — `taskService.ts`

**Type**: Foundation
**Phase**: 3
**Depends on**: task-002, task-005
**User Story**: N/A — foundational

## What to Build

Implement all task CRUD operations as pure async functions with no React dependency. This service is the only module that writes to the `tasks` object store. It handles UUID generation, timestamp management, position assignment, midpoint-insertion reordering, and column-rebalance logic. The `useTasks` hook in task-008 wraps this service — all IndexedDB writes for tasks flow through here.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/services/taskService.ts` | `getAllTasks`, `createTask`, `updateTask`, `moveTask`, `deleteTask` implementations |

## Acceptance Criteria

- [ ] `getAllTasks(): Promise<Task[]>` — reads all records from the `tasks` store ordered by `[status, position]` using the `by_status_position` compound index; returns an empty array (not an error) when the store is empty
- [ ] `createTask(input: CreateTaskInput): Promise<Task>` — generates a UUID v4 `id`, sets `createdAt` and `updatedAt` to the current ISO timestamp, assigns `position` as `(maxPositionInTargetColumn + 1)` so the new card appears at the bottom of the column, writes to IndexedDB, and returns the complete `Task`
- [ ] `updateTask(id: string, patch: Partial<Omit<Task, 'id' | 'createdAt'>>): Promise<Task>` — reads the existing record, merges the patch, updates `updatedAt`, writes back, returns the updated `Task`; throws if the `id` does not exist
- [ ] `moveTask(id: string, status: Task['status'], position: number): Promise<Task>` — updates `status`, `position`, and `updatedAt`; when the new position would create a gap smaller than `0.001` between neighbours in the target column, triggers a full column rebalance (assigns sequential integer positions to all cards in that column) and then inserts at the correct slot
- [ ] `deleteTask(id: string): Promise<void>` — deletes the record from IndexedDB; is a no-op (does not throw) if the `id` does not exist
- [ ] All functions wrap their IndexedDB operations in a transaction of the appropriate mode (`"readonly"` for reads, `"readwrite"` for writes)
- [ ] No React imports anywhere in this file
- [ ] `tsc --noEmit` passes with no errors

## Tests to Write

- [ ] **TC-002** — Create task + verify in store: call `createTask({ title: 'Write unit tests', status: 'todo' })`, then call `getAllTasks()` and confirm the returned array contains exactly one record with the matching title and `status: 'todo'`.
- [ ] **TC-003** — Persistence integration: after `createTask`, query the raw `tasks` IndexedDB store directly (via `getDB`) and confirm the record exists.
- [ ] **TC-015** — Status persisted after move: call `moveTask(id, 'done', 0)` and verify the record in IndexedDB has `status: 'done'`.
- [ ] **TC-017** — Drop on same column: call `moveTask(id, currentStatus, currentPosition)` (no-op scenario) and confirm no new `updatedAt` timestamp is written (service should detect no-op and skip the write).
- [ ] **TC-088** — Resilience: simulate an IndexedDB write failure by wrapping the transaction in a try/catch; confirm the service rejects with an error and does not leave a partial record in the store.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
