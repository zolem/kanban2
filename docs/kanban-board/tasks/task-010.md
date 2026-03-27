# Task 010: UI State Stores — `useFilterStore` and `useUIStore`

**Type**: Foundation
**Phase**: 4
**Depends on**: task-002
**User Story**: N/A — foundational

## What to Build

Implement two lightweight module-level singleton state stores without any external state management library. `useFilterStore` holds the active assignee filter ID shared between `FilterBar` and `Board`. `useUIStore` holds the currently-editing task ID and pending-delete task ID shared between `TaskCard`, `EditTaskModal`, and delete confirmation UI. Both stores use a minimal custom event-emitter pattern (~25 lines each) so that any component subscribing via the hook re-renders when the shared value changes.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/hooks/useFilterStore.ts` | Module-level singleton for `activeAssigneeId: string | null` with getter and setter |
| Create | `src/hooks/useUIStore.ts` | Module-level singleton for `editingTaskId` and `pendingDeleteTaskId` with open/close actions |

## Acceptance Criteria

- [ ] `useFilterStore()` returns `{ activeAssigneeId: string | null, setActiveAssigneeId: (id: string | null) => void }`
- [ ] Calling `setActiveAssigneeId` from one component instance causes all other mounted components that called `useFilterStore()` to re-render with the new value
- [ ] `useUIStore()` returns `{ editingTaskId: string | null, openEditModal: (taskId: string) => void, closeEditModal: () => void, pendingDeleteTaskId: string | null, openDeleteConfirm: (taskId: string) => void, closeDeleteConfirm: () => void }`
- [ ] `openEditModal` sets `editingTaskId`; `closeEditModal` sets it back to `null`
- [ ] `openDeleteConfirm` sets `pendingDeleteTaskId`; `closeDeleteConfirm` sets it back to `null`
- [ ] Only one task can be in "editing" state and one in "pending delete" state at a time; opening a second modal closes the first
- [ ] Neither store imports React Context, Zustand, Redux, or any other state management library — only `useState` + a custom subscriber list
- [ ] `tsc --noEmit` passes with no errors

## Tests to Write

- [ ] **TC-store-01** — Filter store cross-component sync: mount two components both calling `useFilterStore()`; set `activeAssigneeId` in one; confirm the other re-renders with the new value.
- [ ] **TC-store-02** — UI store edit lifecycle: call `openEditModal('task-1')`, confirm `editingTaskId === 'task-1'`; call `closeEditModal()`, confirm `editingTaskId === null`.
- [ ] **TC-store-03** — Opening edit while delete is pending: confirm calling `openEditModal` while `pendingDeleteTaskId` is set clears the pending delete (only one modal open at a time).

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
