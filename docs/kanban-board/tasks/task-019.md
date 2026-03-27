# Task 019: `FilterBar` — Filter Board by Assignee (US-014)

**Type**: Feature
**Phase**: 8
**Depends on**: task-009, task-010, task-012
**User Story**: US-014 — Filter the board by assignee

## What to Build

Implement the `FilterBar` component rendered in the board header. It shows an "All" button followed by one avatar button per user. Clicking a user sets `useFilterStore().activeAssigneeId` to that user's ID; clicking "All" clears the filter. Cards whose `assigneeId` does not match the active filter are hidden via CSS rather than removed from the DOM, preserving column heights and avoiding animated re-entry. When no filter is active, all cards are visible.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/FilterBar/FilterBar.tsx` | Row of avatar filter buttons ("All" + one per user); sets `activeAssigneeId` on click |
| Create | `src/components/FilterBar/FilterBar.css` | Horizontal button row, active state highlight, spacing |
| Modify | `src/components/Board/Board.tsx` | Render `FilterBar` above the column grid |
| Modify | `src/components/TaskCard/TaskCard.tsx` | Read `activeAssigneeId` from `useFilterStore()`; apply `visibility: hidden` (or `display: none`) when the card's `assigneeId` does not match and a filter is active |

## Acceptance Criteria

- [ ] `FilterBar` renders an "All" button followed by one `AssigneeBadge` button per user from `useUsers()`
- [ ] Clicking a user's button sets `activeAssigneeId` to that user's id; the button gains an active visual state
- [ ] Clicking "All" sets `activeAssigneeId` to `null`; all cards become visible again; no active user button is highlighted
- [ ] When a filter is active, cards whose `assigneeId !== activeAssigneeId` are hidden but remain in the DOM (column heights do not collapse)
- [ ] Unassigned tasks are hidden when any user filter is active (they have no assignee match)
- [ ] When all tasks are hidden by the filter (e.g., filtering by a user who has no tasks), the columns appear empty but no error occurs
- [ ] Newly created users appear in `FilterBar` immediately (no reload needed, thanks to `useUsers` singleton)
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-073** — Filter shows only selected user's cards: with tasks assigned to Alice, Bob, and one unassigned, select Alice; confirm only Alice's cards are visible.
- [ ] **TC-074** — Clear filter restores all cards: after filtering to Alice, click "All"; confirm all cards are visible.
- [ ] **TC-075** — Filter with no matches shows empty columns: filter by Carol who has no tasks; confirm columns appear empty with no error.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
