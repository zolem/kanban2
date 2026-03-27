# Task Execution Plan: Client-Only Kanban Board

**Total tasks**: 22
**Execution phases**: 9

---

## Phase 1 — Foundation: Project Scaffold and Shared Definitions
*These tasks have no dependencies on each other and can run in parallel.*
*All Phase 2+ work is blocked until this phase is complete.*

| Task | Title | Type |
|------|-------|------|
| [task-001](./tasks/task-001.md) | Project Scaffold — Vite + React + TypeScript | Foundation |
| [task-002](./tasks/task-002.md) | TypeScript Domain Types | Foundation |
| [task-003](./tasks/task-003.md) | Design Tokens and Global CSS | Foundation |
| [task-004](./tasks/task-004.md) | Shared Animation Variants | Foundation |

---

## Phase 2 — Foundation: IndexedDB Layer
*Depends on: Phase 1 complete (task-001 for the runnable environment, task-002 for types).*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-005](./tasks/task-005.md) | IndexedDB Layer — `db.ts` | Foundation | task-001, task-002 |

---

## Phase 3 — Foundation: Service Layer
*Depends on: task-002 (types) and task-005 (database). Both services can be built in parallel.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-006](./tasks/task-006.md) | Task Service — `taskService.ts` | Foundation | task-002, task-005 |
| [task-007](./tasks/task-007.md) | User Service — `userService.ts` | Foundation | task-002, task-005 |

---

## Phase 4 — Foundation: React Hooks and UI State
*Depends on: Phase 3 complete for task-008 and task-009. task-010 only needs task-002 but is grouped here since all hooks are logically coupled and consuming components need them all at once.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-008](./tasks/task-008.md) | `useTasks` React Hook | Foundation | task-006 |
| [task-009](./tasks/task-009.md) | `useUsers` React Hook | Foundation | task-007 |
| [task-010](./tasks/task-010.md) | UI State Stores — `useFilterStore` and `useUIStore` | Foundation | task-002 |

---

## Phase 5 — Foundation: Static Layout Shell
*Depends on: task-001 (scaffold), task-002 (types), task-003 (tokens), task-004 (variants), task-008 (useTasks data wire). Produces a styled, empty board that Phase 6 feature work builds on.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-011](./tasks/task-011.md) | Static Layout Shell — `App`, `Board`, `Column` | Foundation | task-001, task-002, task-003, task-004, task-008 |

---

## Phase 6 — Feature: `TaskCard` and `AssigneeBadge`
*Depends on: Phase 5 complete plus task-009 and task-010. Produces the core card component that all remaining feature tasks build on. Nothing in Phase 7 can start without this.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-012](./tasks/task-012.md) | `TaskCard` and `AssigneeBadge` Components | Feature | task-002, task-003, task-004, task-008, task-009, task-010, task-011 |

---

## Phase 7 — Features: Core Interactions (parallel)
*Depends on: task-012 complete. These five feature slices are independent of each other and can be built in parallel by five separate agents.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-013](./tasks/task-013.md) | Add Task Form — `AddTaskForm` (US-001, US-009) | Feature | task-008, task-011, task-012 |
| [task-014](./tasks/task-014.md) | Drag-and-Drop Between and Within Columns (US-002, US-015) | Feature | task-008, task-011, task-012 |
| [task-015](./tasks/task-015.md) | `StatusSelector` — Click-Based Column Move (US-003) | Feature | task-008, task-012 |
| [task-016](./tasks/task-016.md) | `AssigneeSelector` and User Creation Flow (US-006, US-007) | Feature | task-009, task-012, task-013 |
| [task-019](./tasks/task-019.md) | `FilterBar` — Filter Board by Assignee (US-014) | Feature | task-009, task-010, task-012 |

*Note: task-016 depends on task-013 because `AssigneeSelector` is wired into `AddTaskForm`. If task-013 and task-016 are given to the same agent they can be done sequentially; if separate agents, task-016 must wait for task-013's `AddTaskForm` to exist before modifying it.*

---

## Phase 8 — Features: Advanced Interactions (parallel)
*Depends on: Phase 7 complete. These five tasks can run in parallel.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-017](./tasks/task-017.md) | `EditTaskModal` — Edit Title, Description, Assignee, Due Date (US-010, US-013) | Feature | task-008, task-010, task-012, task-016 |
| [task-018](./tasks/task-018.md) | Delete Confirmation and Exit Animation (US-004) | Feature | task-008, task-010, task-012 |
| [task-020](./tasks/task-020.md) | `DemoSeedButton` and `demoSeedService` (US-016) | Feature | task-008, task-009, task-011 |
| [task-021](./tasks/task-021.md) | IndexedDB Error Banner and Graceful Degradation (NFR) | Feature | task-005, task-011 |

---

## Phase 9 — Polish and Verification
*Depends on: Phase 8 complete. All components must exist before the final integration pass.*

| Task | Title | Type | Depends on |
|------|-------|------|------------|
| [task-022](./tasks/task-022.md) | Polish Pass — Overdue Indicator, Empty States, Focus Styles, Keyboard Nav, Performance Verification | Feature | task-012, task-013, task-017, task-018, task-019 |

---

## Dependency Graph

```
Phase 1 (no deps)
  task-001 ─┐
  task-002 ─┤
  task-003 ─┤
  task-004 ─┘
             │
Phase 2      └──► task-005 (needs 001 + 002)
                        │
Phase 3      ┌──────────┴──────────┐
             ▼                     ▼
          task-006              task-007
          (taskService)         (userService)
             │                     │
Phase 4      ▼                     ▼
          task-008              task-009      task-010 (needs 002 only)
          (useTasks)            (useUsers)
             │                     │              │
Phase 5      └──────────┬──────────┘              │
                        ▼                         │
                    task-011 ◄────────────────────┘
                    (Layout shell;
                     needs 001,002,003,004,008)
                        │
Phase 6                 ▼
                    task-012
                    (TaskCard + AssigneeBadge;
                     needs 002,003,004,008,009,010,011)
                        │
         ┌──────────────┼───────────────────────────────┐
Phase 7  ▼              ▼              ▼                 ▼
      task-013       task-014       task-015          task-019
      (AddTaskForm)  (DnD+reorder)  (StatusSelector)  (FilterBar)
         │
         ▼
      task-016
      (AssigneeSelector; needs 009,012,013)

Phase 8  ┌──────┬──────┬──────┐
         ▼      ▼      ▼      ▼
      task-017 task-018 task-020 task-021
      (EditModal) (Delete) (Seed) (DBError)

Phase 9
         └──────────────────► task-022
                              (Polish + verification;
                               needs 012,013,017,018,019)
```

### Key dependency chains

- **The scaffold (task-001) and types (task-002) are the root of everything.** No other task can start until they exist. They should be the very first work assigned.

- **task-005 → task-006/task-007 → task-008/task-009 → task-011 → task-012** is the critical spine. Any delay in this chain delays the entire Phase 7 parallel fan-out.

- **task-012 unlocks five parallel tasks in Phase 7.** Once `TaskCard` is done, five agents can work simultaneously: AddTaskForm, DnD, StatusSelector, AssigneeSelector (after AddTaskForm), and FilterBar.

- **task-016 has an intra-phase dependency on task-013.** `AssigneeSelector` needs to modify `AddTaskForm`. If these are assigned to the same agent, that is the safest path. If separate agents, task-016 must be explicitly sequenced after task-013 is merged.

- **task-010 (UI stores) can start as early as Phase 1** since it only needs task-002, but it is placed in Phase 4 because its consumers (task-012 onwards) are not ready until then. An agent working ahead can start it in Phase 2 or 3 with no risk.

- **task-021 (DB error banner) can be parallelized with Phase 7** if capacity allows — it only needs task-005 and task-011. It is placed in Phase 8 conservatively so it does not block any Phase 7 work.
