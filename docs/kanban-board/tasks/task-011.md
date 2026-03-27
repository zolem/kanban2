# Task 011: Static Layout Shell — `App`, `Board`, `Column`

**Type**: Foundation
**Phase**: 5
**Depends on**: task-001, task-002, task-003, task-004, task-008
**User Story**: N/A — foundational

## What to Build

Build the top-level layout scaffolding: the `App` root component with its provider wrappers, the `Board` three-column grid, and the `Column` component with its header, task count badge, and empty-state slot. At the end of this task, loading the app shows a fully styled dark-theme board with three visually differentiated columns, correct accent colors, and empty-state text in each column. No cards exist yet — that comes in task-012. The `DragDropContext` wrapper is put in place here even though drag behavior is wired in task-014.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Modify | `src/App.tsx` | Replace stub: mount `DragDropContext`, `Board`, and placeholder `EditTaskModal` portal slot; call `useTasks` to pass data down |
| Create | `src/components/Board/Board.tsx` | Three-column CSS Grid layout; renders three `Column` instances; `onDragEnd` stub (no-op for now) |
| Create | `src/components/Board/Board.css` | CSS Grid: three equal columns, full-height layout, gap between columns |
| Create | `src/components/Column/Column.tsx` | Column header with title and task-count badge; `Droppable` wrapper (identity only, no drag logic yet); `AnimatePresence` wrapper for card list; empty-state slot |
| Create | `src/components/Column/Column.css` | Column card styling, header accent via `data-status`, border, background |

## Acceptance Criteria

- [ ] The board renders three columns side by side using CSS Grid with three `1fr` tracks
- [ ] Each column header displays its title ("Todo", "In Progress", "Done") and a count badge that reads `0` when empty
- [ ] Each column's left border or header accent uses the correct token color: `--color-todo` for Todo, `--color-in-progress` for In Progress, `--color-done` for Done, applied via `data-status` attribute selectors
- [ ] Each empty column displays a visible empty-state prompt (e.g., "No tasks yet — add one below") rather than a blank box
- [ ] `DragDropContext` from `@hello-pangea/dnd` wraps the board; each column is a `Droppable` with the correct `droppableId` (`"todo"`, `"in_progress"`, `"done"`)
- [ ] The layout fills the viewport height; columns scroll independently when they have many cards
- [ ] `useTasks()` is called in `App` or `Board` and the `tasks` array is passed to columns (even though no cards render yet, the data wire is in place)
- [ ] No console errors or React key warnings when rendering an empty board
- [ ] `tsc --noEmit` passes with no errors

## Tests to Write

- [ ] **TC-033** — Empty board renders correctly: load the app with an empty IndexedDB; confirm all three columns render with their headers and empty-state prompts and no error messages.
- [ ] **TC-069** — Column visual differentiation: confirm each column has a distinct accent color (check computed styles or `data-status` attribute) that matches its token value.
- [ ] **TC-009** — Add Task control placement: confirm the "Add Task" control (placeholder for now) appears only in the Todo column and not in In Progress or Done. (Full wiring in task-013.)

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
