# Task 020: `DemoSeedButton` and `demoSeedService` (US-016)

**Type**: Feature
**Phase**: 8
**Depends on**: task-008, task-009, task-011
**User Story**: US-016 — Board-level demo seed action

## What to Build

Implement the `DemoSeedButton` component and `demoSeedService`. The service contains a fixed, hard-coded dataset of sample tasks (spanning all three columns) and sample users (at least three), all with realistic-looking content. On click, the service writes the entire dataset to IndexedDB in a single batch (one transaction per store), then the board reloads its state from the hook. The seeded cards stagger into view using `staggerContainer` and `cardVariants` so the demo feels alive. The button is placed in the board header.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/services/demoSeedService.ts` | Fixed seed dataset; `seed()` writes users then tasks to IndexedDB; `clear()` empties both stores |
| Create | `src/components/DemoSeedButton/DemoSeedButton.tsx` | Button in board header; on click calls `demoSeedService.seed()` then triggers a full state reload via `useTasks` and `useUsers` |
| Create | `src/components/DemoSeedButton/DemoSeedButton.css` | Styled button matching design system |
| Modify | `src/components/Board/Board.tsx` | Render `DemoSeedButton` in the header row alongside `FilterBar` |

## Acceptance Criteria

- [ ] Clicking the seed button on an empty board populates all three columns with tasks; at least 2 tasks appear in each column
- [ ] At least 3 distinct users are seeded; tasks are assigned across these users; at least one task per column has an assignee
- [ ] At least one seeded task has a due date in the past (to trigger the overdue indicator) and at least one has a future due date
- [ ] All seeded tasks and users are written to IndexedDB; reloading the page after seeding shows all seeded data
- [ ] Seeded cards animate into view with a staggered entrance (cards do not all appear simultaneously); the stagger uses `staggerContainer` and `cardVariants`
- [ ] The seed action is idempotent-safe: clicking it on a board that already has cards clears existing data first, then writes the seed data (or alternatively adds on top — document which behavior is chosen; either is acceptable)
- [ ] The `DemoSeedButton` is visible in the board header; it does not obscure column content
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-078** — Seed populates all columns: click seed on empty board; confirm tasks appear in all three columns and all records are in IndexedDB.
- [ ] **TC-079** — Staggered animations play: confirm seeded cards animate in (entrance animation fires); they do not all pop in instantly.
- [ ] **TC-036** — Seeded data persists across reload: after seeding, close and reopen the tab; confirm all seeded tasks appear.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
