# Task 004: Shared Animation Variants

**Type**: Foundation
**Phase**: 1
**Depends on**: none
**User Story**: N/A — foundational

## What to Build

Create the centralized Framer Motion animation variant constants that every animated component imports. Defining them in one place ensures visual consistency across card entrance, exit, stagger, and modal animations, and makes it easy to tune timing in a single file. This task produces a pure constants module — no React components, no side effects.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/animations/variants.ts` | Exported `cardVariants`, `staggerContainer`, `modalVariants`, and `backdropVariants` constants |

## Acceptance Criteria

- [ ] `cardVariants` is exported and contains exactly three keys: `initial`, `animate`, `exit`
  - `initial`: `{ opacity: 0, y: 20, scale: 0.97 }`
  - `animate`: `{ opacity: 1, y: 0, scale: 1, transition: { duration: 0.22, ease: 'easeOut' } }`
  - `exit`: `{ opacity: 0, scale: 0.92, height: 0, marginBottom: 0, transition: { duration: 0.18 } }`
- [ ] `staggerContainer` is exported with `animate: { transition: { staggerChildren: 0.06 } }`
- [ ] `modalVariants` is exported with `initial`, `animate`, `exit` keys matching the architecture spec
- [ ] `backdropVariants` is exported with `initial: { opacity: 0 }`, `animate: { opacity: 1 }`, `exit: { opacity: 0 }` (for the edit modal overlay)
- [ ] The file imports nothing from React or the application — it is a pure data constants module
- [ ] `tsc --noEmit` passes on the file; all variants are typed as `import('framer-motion').Variants`

## Tests to Write

- [ ] **TC-052** — Card entrance animation: authored here as a specification anchor. When task-012 renders `TaskCard` inside `AnimatePresence`, the `initial` state must match `cardVariants.initial` values. Verified in task-012.
- [ ] **TC-054** — Card exit animation: `exit` variant drives the delete animation. Verified in task-018.
- [ ] **TC-056** — 60 fps animation performance: the variant durations (0.22 s enter, 0.18 s exit) are within the budget for 60 fps rendering. Performance test executed in task-022.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
