# Task 014: Drag-and-Drop Between and Within Columns (US-002, US-015)

**Type**: Feature
**Phase**: 7
**Depends on**: task-008, task-011, task-012
**User Story**: US-002 — Move a task via drag-and-drop; US-015 — Reorder cards within a column

## What to Build

Wire `@hello-pangea/dnd`'s `onDragEnd` callback in the `Board` component to call `useTasks().moveTask(...)`. This enables cross-column moves and same-column reordering in a single implementation since the library handles both cases through the same callback. The position calculation (midpoint insertion) for same-column reordering must correctly derive the `position` value passed to `moveTask`. The snap-back animation on an invalid drop is provided for free by the library when `onDragEnd` returns without a destination.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Modify | `src/components/Board/Board.tsx` | Implement `onDragEnd`: extract `draggableId`, `source`, `destination`; compute new position; call `useTasks().moveTask()`; handle null destination (snap-back) as a no-op |

## Acceptance Criteria

- [ ] Dragging a card from any column and dropping it on a different column moves the card to that column in the UI immediately (optimistic update) and updates the `status` in IndexedDB
- [ ] Dragging a card and releasing it over a non-column area (null destination) results in the card snapping back to its original position with the library's native snap-back animation; no IndexedDB write occurs
- [ ] Dropping a card back onto its own column at the same position results in no state change and no IndexedDB write (no-op detection)
- [ ] Dragging Card C above Card A in the same column results in the order [C, A, B]; the `position` values stored in IndexedDB correctly reflect this order
- [ ] After a same-column reorder, reloading the page preserves the new order
- [ ] Moving a card does not change any other card's data in the source column (titles, descriptions, assignees are unchanged)
- [ ] `layout` prop on `TaskCard`'s `motion.div` is set to `false` while a card `isDragging` to avoid transform conflicts; other cards in the column animate their positions smoothly using the `layout` prop
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-010** — Drag Todo → In Progress: drag a card to In Progress; confirm it appears there and is gone from Todo.
- [ ] **TC-011** — Drag In Progress → Done: drag a card to Done; confirm `status: "done"` in IndexedDB.
- [ ] **TC-012** — Drag backward Done → Todo: drag a done card back to Todo; confirm status reverts.
- [ ] **TC-013** — Invalid drop snaps back: release card over the page header; confirm it returns to original column; no IndexedDB write.
- [ ] **TC-014** — Snap-back animation: confirm the snap-back is animated (not instant); the card does not remain frozen.
- [ ] **TC-015** — Persistence within 100 ms of drop: immediately after `onDragEnd`, query IndexedDB; confirm status is updated.
- [ ] **TC-016** — Other cards unaffected: move one of three Todo cards; confirm the other two remain unchanged.
- [ ] **TC-017** — Same-column no-op: drop a card onto its own column at the same index; confirm no `updatedAt` change in IndexedDB.
- [ ] **TC-076** — Within-column reorder: drag Card C to top; confirm UI order [C, A, B] and IndexedDB `position` values reflect this.
- [ ] **TC-077** — Reorder survives reload: after reordering, reload; confirm cards reappear in saved order.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
