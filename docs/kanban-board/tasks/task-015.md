# Task 015: `StatusSelector` — Click-Based Column Move (US-003)

**Type**: Feature
**Phase**: 7
**Depends on**: task-008, task-012
**User Story**: US-003 — Move a task between columns using a status control on the card

## What to Build

Implement the `StatusSelector` component — a compact styled `<select>` element on each task card that provides a keyboard-accessible alternative to drag-and-drop for changing a card's column. When the value changes, the component calls `useTasks().moveTask(...)` and the card instantly moves to the new column. The current column's status is pre-selected and the current column option is visually disabled so the user cannot create a no-op.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/StatusSelector/StatusSelector.tsx` | Styled `<select>` with three `<option>` elements; `onChange` calls `moveTask`; current status is pre-selected and disabled |
| Create | `src/components/StatusSelector/StatusSelector.css` | Custom styling to match the design system; compact size suitable for placement on the card |
| Modify | `src/components/TaskCard/TaskCard.tsx` | Render `StatusSelector` on the card, passing current status and task id |

## Acceptance Criteria

- [ ] `StatusSelector` renders a `<select>` element with three options: "Todo", "In Progress", "Done"
- [ ] The option matching the card's current status is pre-selected when the selector opens
- [ ] The option matching the card's current status has `disabled` attribute so selecting it is a no-op
- [ ] Selecting a different option calls `useTasks().moveTask(taskId, newStatus, position)` where position places the card at the bottom of the destination column
- [ ] After selection, the card moves to the new column immediately (optimistic update); the change is persisted to IndexedDB
- [ ] A card in Todo can advance to In Progress or Done; a card in Done can move back to In Progress or Todo (all six status transitions work)
- [ ] The `<select>` is keyboard-accessible by default (native element); it has a visible focus state inheriting from global focus styles
- [ ] No browser `confirm()` dialogs; status change is immediate on selection
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-018** — Todo → In Progress via control: select "In Progress" on a Todo card; confirm the card moves.
- [ ] **TC-019** — Todo → Done via control: select "Done" on a Todo card; confirm the card moves.
- [ ] **TC-020** — In Progress → Todo via control: select "Todo" on an In Progress card; confirm the card moves back.
- [ ] **TC-021** — In Progress → Done via control: select "Done" on an In Progress card; confirm the card moves.
- [ ] **TC-022** — Done → In Progress via control: select "In Progress" on a Done card; confirm the card moves.
- [ ] **TC-023** — Done → Todo via control: select "Todo" on a Done card; confirm the card moves.
- [ ] **TC-024** — Current status disabled: open the selector on an In Progress card; confirm "In Progress" option is disabled.
- [ ] **TC-025** — Change persisted: use the control to move a card from Todo to Done; query IndexedDB; confirm `status: "done"`.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
