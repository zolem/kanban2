# Task 017: `EditTaskModal` — Edit Title, Description, Assignee, Due Date (US-010, US-013)

**Type**: Feature
**Phase**: 8
**Depends on**: task-008, task-010, task-012, task-016
**User Story**: US-010 — Edit a task's title and description after creation; US-013 — Due date on a task

## What to Build

Implement the `EditTaskModal` component rendered as a React portal at the app root level. It opens when `useUIStore().editingTaskId` is non-null, pre-populates all editable fields from the current task, and calls `useTasks().updateTask()` on save. Fields: title (required), description (optional textarea), assignee selector (reuse `AssigneeSelector` from task-016), and due date (optional `<input type="date">`). The modal animates in/out using `modalVariants` from `src/animations/variants.ts`. Clicking the backdrop or pressing Escape closes without saving.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/EditTaskModal/EditTaskModal.tsx` | Portal-rendered modal: all four editable fields, save/cancel, Framer Motion enter/exit, backdrop click to close |
| Create | `src/components/EditTaskModal/EditTaskModal.css` | Modal overlay backdrop, centered card, z-index, responsive width |
| Modify | `src/App.tsx` | Render `<EditTaskModal />` inside a `ReactDOM.createPortal` targeting `document.body` |
| Modify | `src/components/TaskCard/TaskCard.tsx` | Wire the edit trigger button to call `useUIStore().openEditModal(task.id)` |

## Acceptance Criteria

- [ ] Clicking the edit trigger on a card calls `openEditModal(task.id)` and the modal appears with all current field values pre-populated
- [ ] The modal is rendered via `ReactDOM.createPortal` into `document.body` (not inline in the column) to avoid stacking context issues
- [ ] The modal animates in using `modalVariants.animate` and out using `modalVariants.exit` via `AnimatePresence`
- [ ] A semi-transparent backdrop renders behind the modal; clicking it closes the modal without saving
- [ ] Pressing Escape closes the modal without saving
- [ ] The title field is required; attempting to save with an empty or whitespace-only title shows an inline validation error and does not write to IndexedDB
- [ ] Saving valid changes calls `useTasks().updateTask(id, { title, description, assigneeId, dueDate })`, updates the card on the board, and persists to IndexedDB
- [ ] Due date field is an `<input type="date">`; value stored as ISO `YYYY-MM-DD` string; shown formatted on the task card after saving
- [ ] Cancelling via button, backdrop, or Escape leaves the task unchanged in both the UI and IndexedDB
- [ ] Editing a task does not change its `status` or move it to a different column
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-061** — Edit trigger opens modal with pre-populated fields: click edit on a card with known title/description; confirm both fields show the current values.
- [ ] **TC-062** — Save updates card and IndexedDB: change title to "Updated Title", save; confirm the card shows the new title and IndexedDB reflects it.
- [ ] **TC-063** — Empty title rejected: clear title field, attempt save; confirm validation error shown, original title retained.
- [ ] **TC-064** — Cancel applies no changes: type "Should Not Save", press Escape; confirm original title unchanged.
- [ ] **TC-065** — Edit does not change column: edit a card in In Progress; confirm it remains in In Progress after save.
- [ ] **TC-070** — Due date stored and shown: enter due date 2026-12-31, save; confirm the card shows the date and IndexedDB stores it.
- [ ] **TC-060** — Description accessible on card: save a task with description; confirm the description is readable on the card or via the edit modal.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
