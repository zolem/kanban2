# Task 012: `TaskCard` and `AssigneeBadge` Components

**Type**: Feature
**Phase**: 6
**Depends on**: task-002, task-003, task-004, task-008, task-009, task-010, task-011
**User Story**: US-011 — Visual assignee indicator on card; US-008 — Animations (card create/move/delete)

## What to Build

Build the `TaskCard` presentational component and the `AssigneeBadge` utility component. `TaskCard` renders all fields a task can have (title, truncated description, assignee badge, due date, overdue indicator, status selector slot, edit trigger, delete trigger), applies Framer Motion animations, and wires all action callbacks. `AssigneeBadge` derives a deterministic color from the user ID. At the end of this task, hardcoded demo tasks can be passed to `Column` and will render as fully styled, animated cards — action callbacks call `console.log` as stubs until wired in later tasks.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/TaskCard/TaskCard.tsx` | Full card component: `motion.div` with `layout` prop, `Draggable` wrapper, all field rendering, stub action handlers |
| Create | `src/components/TaskCard/TaskCard.css` | Card surface, border radius, shadow, typography, action button placement |
| Create | `src/components/AssigneeBadge/AssigneeBadge.tsx` | Circular badge showing user initials; color derived from `userId` hash mod palette |
| Create | `src/components/AssigneeBadge/AssigneeBadge.css` | Badge sizing, font, and color application |
| Modify | `src/components/Column/Column.tsx` | Render `TaskCard` list inside `AnimatePresence`; pass tasks filtered by status |

## Acceptance Criteria

- [ ] `TaskCard` renders the task `title` in a prominent heading style
- [ ] If `description` is non-null, a truncated (max 2 lines, `text-overflow: ellipsis`) preview is shown on the card
- [ ] If `assigneeId` is set, `AssigneeBadge` is rendered showing the user's initials (first letter of each word, max 2 characters, uppercase)
- [ ] If `assigneeId` is null/undefined, no badge or placeholder is rendered on the card face (no clutter per US-011)
- [ ] `AssigneeBadge` derives a stable background color for each user via `userId.split('').reduce(...)` or a similar deterministic hash, mapping to a palette of at least 6 distinct colors
- [ ] The `Draggable` wrapper from `@hello-pangea/dnd` surrounds the card and correctly passes `draggableId` (task id) and `index`
- [ ] The `motion.div` inside `Draggable` uses the `cardVariants` from `src/animations/variants.ts` for `initial`, `animate`, and `exit`
- [ ] The `motion.div` has the `layout` prop enabled; when `isDragging` is true (from `Draggable`'s render prop), the `layout` prop is set to `false` to avoid transform conflicts
- [ ] `whileHover={{ y: -2, boxShadow: 'var(--shadow-card-hover)' }}` is applied to the card for the lift effect (US-008 hover feedback)
- [ ] Stub handlers are wired to card action buttons: edit trigger calls `onEdit(task.id)`, delete trigger calls `onDelete(task.id)`, these props are required on `TaskCard`
- [ ] Cards render in `Column` wrapped in `AnimatePresence` so entrance/exit animations fire correctly
- [ ] No console errors, no React key warnings; `tsc --noEmit` passes

## Tests to Write

- [ ] **TC-066** — Assignee initials on card: render `TaskCard` with a task assigned to a user named "Carol Chen"; confirm the badge shows "CC".
- [ ] **TC-067** — No badge when unassigned: render `TaskCard` with `assigneeId: null`; confirm no badge element is present in the output.
- [ ] **TC-052** — Card entrance animation: wrap `TaskCard` in `AnimatePresence`, mount it, and confirm the `motion.div` starts with `opacity: 0` and transitions to `opacity: 1`.
- [ ] **TC-055** — Hover feedback: confirm `whileHover` prop is set on the card's `motion.div` (prop-level assertion is sufficient; visual verification in task-022).
- [ ] **TC-089** — No console errors: render a board with several hardcoded cards and confirm no React key warnings or prop-type errors appear.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
