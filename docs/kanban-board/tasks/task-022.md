# Task 022: Polish Pass — Overdue Indicator, Empty States, Focus Styles, Keyboard Nav, Performance Verification

**Type**: Feature
**Phase**: 9
**Depends on**: task-012, task-013, task-017, task-018, task-019
**User Story**: US-008 — Smooth animations; US-012 — Visual design quality; US-013 — Overdue indicator; NFR — Accessibility, Performance

## What to Build

Complete all remaining visual and accessibility details that span multiple components but are too small to warrant their own tasks. This is the final integration pass before production build verification. Work includes: (1) overdue date indicator on cards past their due date when not in Done, (2) per-column empty-state prompts that disappear when the first card is added, (3) visible focus rings on all interactive controls, (4) keyboard navigation completeness audit, (5) animation performance verification with Chrome DevTools, and (6) confirming no data leaks to localStorage/cookies.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Modify | `src/components/TaskCard/TaskCard.tsx` | Add overdue indicator: compare `dueDate` to today; if past and `status !== 'done'`, render a red badge/icon |
| Modify | `src/components/Column/Column.tsx` | Ensure empty-state prompt shows when `tasks.length === 0` and disappears immediately when the first card is added |
| Modify | `src/styles/global.css` | Add global focus ring styles: `:focus-visible { outline: 2px solid var(--color-todo); outline-offset: 2px; }` for all interactive elements |
| Modify | `src/components/AssigneeSelector/AssigneeSelector.tsx` | Verify and fix keyboard navigation: arrow keys cycle through options, Home/End jump to first/last, Tab closes the dropdown |
| Modify | `src/components/EditTaskModal/EditTaskModal.tsx` | Trap focus within the modal when open; on close, return focus to the triggering element |

## Acceptance Criteria

- [ ] A task with a `dueDate` in the past and `status` of `"todo"` or `"in_progress"` displays a visible overdue indicator (e.g., red badge, warning icon, or red date text)
- [ ] A task with a `dueDate` in the past but `status === "done"` shows no overdue indicator
- [ ] A task with no `dueDate` shows no due date UI at all
- [ ] Each column shows its empty-state prompt when it has zero visible cards; the prompt disappears as soon as one card is present
- [ ] All interactive elements (card action buttons, Add Task button, Status Selector, AssigneeSelector input, FilterBar buttons, DemoSeedButton) have a visible `:focus-visible` outline — no `outline: none` without a replacement
- [ ] Tab key navigates through all interactive elements in a logical order; no focus traps outside the modal
- [ ] While `EditTaskModal` is open, Tab cycles through only the modal's interactive elements (focus trap); pressing Escape or clicking backdrop closes it and returns focus to the card's edit button
- [ ] Animations run at approximately 60 fps: open Chrome DevTools Performance panel, record a drag-and-drop and a card creation; confirm no frames exceed ~16.7 ms during animation sequences
- [ ] `localStorage`, `sessionStorage`, and network requests contain no task or user data after a full workflow
- [ ] `npm run build` succeeds; `npx serve dist` serves the app with all features working from the static bundle
- [ ] No console errors or React warnings during a complete workflow (create, assign, move, edit, delete, reload)

## Tests to Write

- [ ] **TC-071** — Overdue indicator shown: create a task with `dueDate` set to yesterday in a non-Done column; confirm the overdue indicator is visible on the card.
- [ ] **TC-072** — No overdue indicator on Done: move an overdue task to Done; confirm the indicator is absent.
- [ ] **TC-034** — Empty state disappears on first card: board shows empty-state prompt; create one task; confirm the prompt is gone and the card appears.
- [ ] **TC-085** — Full keyboard navigation: Tab through all controls without a mouse; confirm each is reachable and activatable.
- [ ] **TC-086** — Visible focus states: Tab through all interactive elements; confirm each has a visible focus ring.
- [ ] **TC-056** — 60 fps animation performance: record drag-and-drop in Chrome DevTools; confirm no frames exceed 16.7 ms during animations.
- [ ] **TC-081** — No data outside IndexedDB: after a full workflow, inspect localStorage, sessionStorage, and network tab; confirm no task/user data appears.
- [ ] **TC-082** — Static build works: run `npm run build`, serve `dist/`, perform full workflow; confirm all features work from the built artifact.
- [ ] **TC-083** — Chrome compatibility: run full workflow in latest stable Chrome; confirm no browser-compatibility errors.
- [ ] **TC-084** — Edge compatibility: run full workflow in latest stable Edge; confirm no browser-compatibility errors.
- [ ] **TC-089** — No console errors during full workflow: perform create → assign → move → edit → delete; confirm no red errors or React warnings in the console.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
