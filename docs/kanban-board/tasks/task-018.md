# Task 018: Delete Confirmation and Exit Animation (US-004)

**Type**: Feature
**Phase**: 8
**Depends on**: task-008, task-010, task-012
**User Story**: US-004 — Delete a task

## What to Build

Implement the delete flow: the delete icon on `TaskCard` opens an inline confirmation state (or a small confirmation popover on the card itself) managed via `useUIStore().pendingDeleteTaskId`. Confirming calls `useTasks().deleteTask(id)`. The card plays its `exit` animation from `cardVariants` before being removed from the DOM, handled by `AnimatePresence` already wrapping the column's card list. Cancelling restores the card to its normal state.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Modify | `src/components/TaskCard/TaskCard.tsx` | Wire delete trigger to `openDeleteConfirm(task.id)`; render inline confirm UI when `pendingDeleteTaskId === task.id` |
| Create | `src/components/TaskCard/DeleteConfirm.tsx` | Small inline component showing "Delete?" with Confirm and Cancel buttons, rendered inside the card |
| Modify | `src/components/Column/Column.tsx` | Ensure `AnimatePresence` is properly set up so the `exit` variant fires on task removal |

## Acceptance Criteria

- [ ] Clicking the delete icon on a card shows an inline confirmation UI (within the card, not a browser `window.confirm()` dialog); the card remains visible at this point
- [ ] The confirmation UI shows at minimum a "Confirm" button and a "Cancel" button
- [ ] Clicking "Confirm" calls `useTasks().deleteTask(task.id)`, removes the task from local state, and the card plays its `exit` animation (fade + collapse) before being removed from the DOM
- [ ] Clicking "Cancel" returns the card to its normal display state; no changes are made to IndexedDB
- [ ] Only one card can be in "pending delete" state at a time; triggering delete on a second card while another is pending clears the first card's confirmation UI
- [ ] After deletion, the remaining cards in the column are unaffected — their data and order are unchanged
- [ ] If the deleted card was the only card in its column, the column's empty-state prompt reappears after the exit animation completes
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-026** — Delete icon shows confirmation: click delete on a card; confirm the inline confirm UI is visible and the card is still in the DOM.
- [ ] **TC-027** — Confirm removes card and cleans up IndexedDB: confirm deletion; confirm the card is gone from the DOM and absent from IndexedDB.
- [ ] **TC-028** — Cancel leaves card unchanged: click Cancel; confirm the card is still present and IndexedDB is unchanged.
- [ ] **TC-029** — Other cards unaffected: with two cards in Todo, delete the first; confirm the second remains with its original data.
- [ ] **TC-030** — Empty-state appears after last card deleted: delete the only card in a column; confirm the empty-state prompt renders after the animation.
- [ ] **TC-054** — Exit animation plays: confirm deletion triggers the `exit` variant animation (card fades/collapses before DOM removal, not instant removal).

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
