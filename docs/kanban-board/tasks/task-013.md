# Task 013: Add Task Form — `AddTaskForm` (US-001, US-009)

**Type**: Feature
**Phase**: 7
**Depends on**: task-008, task-011, task-012
**User Story**: US-001 — Create a new task; US-009 — Optional task description

## What to Build

Implement the inline `AddTaskForm` component that appears inside the Todo column when the "Add Task" button is clicked. The form captures a required title and an optional description. On valid submission it calls `useTasks().createTask(...)` and the new card animates into the column. The form animates in/out via `AnimatePresence`. Empty-title and whitespace-only validation runs client-side with an inline error message. The `AssigneeSelector` slot exists in the form's layout but is wired in task-016.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/AddTaskForm/AddTaskForm.tsx` | Form component: title input, description textarea, assignee slot, submit/cancel; animates in/out |
| Create | `src/components/AddTaskForm/AddTaskForm.css` | Form card styling, input focus states, submit button styling |
| Modify | `src/components/Column/Column.tsx` | Add `AddTaskButton` that toggles `AddTaskForm` open; form only present in the Todo column |

## Acceptance Criteria

- [ ] A visible "Add Task" button (or affordance) is present only in the Todo column; In Progress and Done columns have no such control
- [ ] Clicking "Add Task" in the Todo column reveals the inline form; it animates in via `motion.div` with `AnimatePresence`
- [ ] The form contains: a text input for `title` (required, autofocused on open), a `<textarea>` for `description` (optional, labeled), and a submit button
- [ ] Submitting with a non-empty title calls `useTasks().createTask({ title, description: description || null, status: 'todo' })`, closes the form, and the new card appears in the Todo column with an entrance animation
- [ ] Submitting with an empty string (or whitespace-only) title shows an inline validation error message ("Title is required" or equivalent) without creating a card
- [ ] Pressing Escape or clicking a "Cancel" button closes the form without creating a card; any typed text is discarded
- [ ] The new card appears in the Todo column (never in In Progress or Done)
- [ ] The IndexedDB `tasks` store contains the new record immediately after submission
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-001** — Add Task opens in Todo: click "Add Task" in Todo column; confirm the form appears and is associated with the Todo column only.
- [ ] **TC-002** — Valid title creates card: type "Write unit tests", submit; confirm the card appears in the Todo column DOM.
- [ ] **TC-003** — Persisted to IndexedDB: after TC-002, query the tasks store; confirm the record exists with `status: "todo"`.
- [ ] **TC-004** — Empty title shows validation: submit with blank title; confirm no card is created and a validation message is visible.
- [ ] **TC-005** — Whitespace-only title rejected: type "   ", submit; confirm validation triggers and no card is created.
- [ ] **TC-006** — Special characters in title: submit `<script>alert(1)</script>`; confirm the card is created and the title is rendered as literal text (no XSS).
- [ ] **TC-007** — Max-length title: paste a 500-character title; confirm the card is created without error.
- [ ] **TC-008** — Cancel discards form: type "Abandoned task", press Escape; confirm no card is created.
- [ ] **TC-058** — Description saved: enter title "Design API" and description "Define REST endpoints"; confirm both are in the created task record.
- [ ] **TC-059** — No description is fine: submit with only a title; confirm the card is created with `description: null`.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
