# Architecture Plan: Client-Only Kanban Board

> **Status**: Draft | **Created**: 2026-03-27 | **Author**: Architect Agent

## Overview

This is a greenfield React 18 application with no existing code. The system is a single-page, client-only kanban board that uses IndexedDB as its sole persistence layer, Framer Motion for animations, and @hello-pangea/dnd for drag-and-drop. Vite provides the dev/build toolchain while remaining trivially deployable as a static bundle — open `dist/index.html` in any browser or serve with `npx serve dist`.

## Codebase Context

There is no existing application code. The repository contains only `docs/kanban-board/requirements.md`. All patterns, conventions, and architectural decisions described here are net-new and must be established during implementation. The architecture must respect these hard constraints from the requirements:

- Vanilla JS/CSS/HTML with React — no additional app frameworks (Next.js, Remix, etc.)
- IndexedDB only — no localStorage, cookies, or network requests for data
- Three fixed columns: Todo, In Progress, Done
- Must run as a static file bundle; no server-side rendering or API routes
- Performance: visible feedback within 100 ms, 60 fps animations

## Build Tooling

**Vite 5** is the recommended build tool. It satisfies every constraint:

- `npm run dev` gives instant HMR during development
- `npm run build` produces a self-contained `dist/` folder; `dist/index.html` opens directly in a browser (with the caveat that ES module CORS restrictions mean a local file server — `npx serve dist` — is the one-line evaluation path, which is well within the "simple static file server" portability constraint)
- Zero config for React + TypeScript; `vite.config.ts` stays under 10 lines for this project
- Tree-shakes Framer Motion and other libraries correctly

**TypeScript** is recommended. The schema and state shapes are central to correctness; static types prevent whole classes of runtime bugs with minimal overhead in a project this size.

Proposed `package.json` dependencies:

```
react, react-dom                         — UI framework
@hello-pangea/dnd                        — drag-and-drop (maintained fork of react-beautiful-dnd)
framer-motion                            — card enter/exit/layout animations
idb                                      — thin typed wrapper around IndexedDB
uuid                                     — opaque card and user IDs (see Open Questions)
```

Dev dependencies: `vite`, `@vitejs/plugin-react`, `typescript`, `@types/react`, `@types/react-dom`.

### Why @hello-pangea/dnd over alternatives

| Library | Pro | Con |
|---|---|---|
| @hello-pangea/dnd | Actively maintained react-beautiful-dnd fork; opinionated, beautiful snap-back on cancel; column reordering built-in | Limited to vertical/horizontal list paradigm — fine for this use case |
| @dnd-kit/core | Most flexible, supports any pointer/keyboard strategy | More boilerplate to get the same visual quality; animation must be wired manually |
| HTML5 native drag | Zero deps | No smooth animations; pointer events inconsistent across browsers |

@hello-pangea/dnd wins for demo polish with minimal implementation cost.

### Why Framer Motion over GSAP

Framer Motion's `AnimatePresence` and `layout` prop integrate directly into the React component tree with zero imperative code. GSAP is more powerful but requires refs and manual lifecycle hooks that fight React's reconciler. For this use case — card mount/unmount animations and hover effects — Framer Motion is the lower-friction, higher-maintainability choice. It is also the smaller bundle for the subset of features used here.

## Components

### App

- **Location**: `src/App.tsx`
- **Responsibility**: Root component. Owns the DndContext provider, the top-level layout (header + board), and renders the `FilterBar` and `Board`. Reads the active assignee filter from `useFilterStore` and passes it down.
- **Approach**: Thin shell. All state lives in hooks/stores; App just assembles providers and layout.
- **Dependencies**: `Board`, `FilterBar`, `useFilterStore`, `DragDropContext` from @hello-pangea/dnd

### Board

- **Location**: `src/components/Board/Board.tsx`
- **Responsibility**: Renders the three `Column` components side by side. Receives `DragDropContext`'s `onDragEnd` callback and dispatches the resulting status update to the data layer.
- **Approach**: Subscribes to `useTasks`. On `onDragEnd`, calls `taskService.moveTask(taskId, newStatus, newPosition)`. The column layout is a CSS Grid with three equal-width tracks.
- **Dependencies**: `Column`, `useTasks`, `taskService`

### Column

- **Location**: `src/components/Column/Column.tsx`
- **Responsibility**: Renders a column header (title, task count badge), the `Droppable` drop zone, the stacked list of `TaskCard` components, and the `AddTaskButton` / inline `AddTaskForm`.
- **Approach**: Each column is a `Droppable` with `droppableId` equal to the column status string (`"todo"`, `"in_progress"`, `"done"`). `AnimatePresence` wraps the card list so additions and removals animate. Column accent color is a CSS custom property set via `data-status` attribute.
- **Dependencies**: `TaskCard`, `AddTaskForm`, `Droppable` from @hello-pangea/dnd, `AnimatePresence` from framer-motion

### TaskCard

- **Location**: `src/components/TaskCard/TaskCard.tsx`
- **Responsibility**: Renders a single task. Shows title, optional truncated description, assignee avatar/initials badge, optional due date with overdue indicator, and action controls (status selector, edit trigger, delete trigger).
- **Approach**: Wrapped in `motion.div` with `layout` prop so Framer Motion automatically animates any position change caused by reordering within a column. Entry animation: `initial={{ opacity: 0, y: 20 }}`, `animate={{ opacity: 1, y: 0 }}`. Exit animation via `AnimatePresence`: `exit={{ opacity: 0, scale: 0.9, height: 0 }}`. Hover state via `whileHover={{ y: -2, boxShadow: "0 8px 24px rgba(0,0,0,0.15)" }}`. The `Draggable` wrapper from @hello-pangea/dnd is applied *outside* the `motion.div` to avoid transform conflicts.
- **Dependencies**: `AssigneeBadge`, `StatusSelector`, `Draggable` from @hello-pangea/dnd, `motion` from framer-motion

### AddTaskForm

- **Location**: `src/components/AddTaskForm/AddTaskForm.tsx`
- **Responsibility**: Inline form for creating a new task. Appears when the "Add Task" button in a column is clicked. Fields: title (required), description (optional), assignee selector (optional).
- **Approach**: Local form state only (React `useState`). On submit, calls `taskService.createTask(...)`, then collapses. Empty-title validation is inline — no library needed for two fields. Animates in/out with `AnimatePresence` + `motion.div`.
- **Dependencies**: `AssigneeSelector`, `taskService`

### EditTaskModal

- **Location**: `src/components/EditTaskModal/EditTaskModal.tsx`
- **Responsibility**: Modal overlay for editing an existing task's title, description, assignee, and due date.
- **Approach**: Rendered at the App root level via a React portal (`ReactDOM.createPortal`) to escape stacking context issues. Controlled by a `selectedTaskId` piece of state in `useUIStore`. Animates in as a scaled overlay: `initial={{ opacity: 0, scale: 0.95 }}`. Backdrop click closes the modal.
- **Dependencies**: `AssigneeSelector`, `taskService`, `useUIStore`, `motion` from framer-motion

### AssigneeSelector

- **Location**: `src/components/AssigneeSelector/AssigneeSelector.tsx`
- **Responsibility**: Dropdown/combobox that lists existing users and provides a "Create new user" path.
- **Approach**: Custom dropdown built with a `<div>` + `role="listbox"` for accessibility. Filters the user list as the user types. If typed text matches no user, a "Create [name]" option appears at the top. On selection of the create option, calls `userService.createUser(name)` and immediately sets the returned user as the selection. No external combobox library — the interaction is simple enough to do accessibly in ~80 lines.
- **Dependencies**: `useUsers`, `userService`

### AssigneeBadge

- **Location**: `src/components/AssigneeBadge/AssigneeBadge.tsx`
- **Responsibility**: Renders a colored circle with the user's initials. Color is derived deterministically from the user ID (hash mod palette length) so the same user always gets the same color.
- **Approach**: Pure presentational component. No state.
- **Dependencies**: None (pure)

### StatusSelector

- **Location**: `src/components/StatusSelector/StatusSelector.tsx`
- **Responsibility**: A compact dropdown on the task card allowing click-based column changes (US-003).
- **Approach**: Native `<select>` element styled to match the design system. On change, calls `taskService.moveTask(...)`. Accessible by default.
- **Dependencies**: `taskService`

### FilterBar

- **Location**: `src/components/FilterBar/FilterBar.tsx`
- **Responsibility**: Board-level header control for filtering visible cards by assignee (US-014).
- **Approach**: Reads user list from `useUsers`. Renders a row of avatar buttons (one per user + "All"). Active filter stored in `useFilterStore`. Cards whose `assigneeId` does not match the filter are hidden via CSS (`display: none` or `visibility: hidden` to preserve column height) rather than being removed from the DOM, so animated re-entry is not needed.
- **Dependencies**: `useUsers`, `useFilterStore`, `AssigneeBadge`

### DemoSeedButton

- **Location**: `src/components/DemoSeedButton/DemoSeedButton.tsx`
- **Responsibility**: A single button in the board header that populates the board with predefined sample data (US-016).
- **Approach**: On click, calls `demoSeedService.seed()` which writes a fixed dataset (defined inline in the service) to IndexedDB in a single transaction. Cards stagger into view using Framer Motion's `staggerChildren` variant on the column lists.
- **Dependencies**: `demoSeedService`

## Data Model

### IndexedDB Database

- **Database name**: `kanban-db`
- **Version**: `1`
- **Library**: `idb` (typed wrapper; avoids raw `IDBRequest` callback pyramid)

### Object Store: `tasks`

| Field | Type | Notes |
|---|---|---|
| `id` | `string` (UUID v4) | keyPath; generated client-side |
| `title` | `string` | Required; max 200 chars enforced in UI |
| `description` | `string \| null` | Optional long text |
| `status` | `"todo" \| "in_progress" \| "done"` | Column identity |
| `position` | `number` | Float for ordering within a column; gap strategy (0, 1, 2, ...) with rebalance on conflict |
| `assigneeId` | `string \| null` | Foreign key into `users` store; null = unassigned |
| `dueDate` | `string \| null` | ISO 8601 date string (`YYYY-MM-DD`); null = no due date |
| `createdAt` | `string` | ISO 8601 timestamp; set on creation, never mutated |
| `updatedAt` | `string` | ISO 8601 timestamp; updated on every write |

Indexes on `tasks`:
- `by_status` on `status` — used when loading all tasks for a column
- `by_assignee` on `assigneeId` — used for the assignee filter (US-014)
- `by_status_position` on `[status, position]` — compound index for fetching tasks in a column already sorted

### Object Store: `users`

| Field | Type | Notes |
|---|---|---|
| `id` | `string` (UUID v4) | keyPath |
| `name` | `string` | Display name; trimmed on save |
| `createdAt` | `string` | ISO 8601 timestamp |

No indexes required on `users` — the full user list is small and loaded once into memory.

### Position Strategy

Cards within a column are ordered by `position` (a plain integer, 0-indexed). On drag-and-drop reorder, the moved card is assigned `position = (prevNeighbor.position + nextNeighbor.position) / 2` (midpoint insertion, similar to a fractional index). When all gaps collapse below a threshold (difference < 0.001), a full rebalance of that column assigns sequential integers. This avoids any schema migration to support US-015 while keeping writes minimal (only the moved card is written on reorder, not the whole column).

## Interfaces & Contracts

### `db.ts` — Database Singleton

```typescript
// src/db/db.ts
import { openDB, DBSchema, IDBPDatabase } from 'idb';

interface KanbanDB extends DBSchema {
  tasks: { key: string; value: Task; indexes: { by_status: string; by_assignee: string; 'by_status_position': [string, number] } };
  users: { key: string; value: User };
}

export async function getDB(): Promise<IDBPDatabase<KanbanDB>>;
```

`getDB()` is called once at app startup and the resolved promise is passed into both services via a module-level singleton (not React context — services are not React-aware).

### `taskService.ts`

```typescript
// src/services/taskService.ts
export interface TaskService {
  getAllTasks(): Promise<Task[]>;
  createTask(input: CreateTaskInput): Promise<Task>;
  updateTask(id: string, patch: Partial<Omit<Task, 'id' | 'createdAt'>>): Promise<Task>;
  moveTask(id: string, status: Task['status'], position: number): Promise<Task>;
  deleteTask(id: string): Promise<void>;
}

export interface CreateTaskInput {
  title: string;
  description?: string;
  status: Task['status'];
  assigneeId?: string;
  dueDate?: string;
}
```

### `userService.ts`

```typescript
// src/services/userService.ts
export interface UserService {
  getAllUsers(): Promise<User[]>;
  createUser(name: string): Promise<User>;
}
```

### `useTasks` hook

```typescript
// src/hooks/useTasks.ts
export function useTasks(): {
  tasks: Task[];           // all tasks, loaded once, kept in sync via local state
  isLoading: boolean;
  error: Error | null;
  createTask: (input: CreateTaskInput) => Promise<void>;
  updateTask: (id: string, patch: Partial<Task>) => Promise<void>;
  moveTask: (id: string, status: Task['status'], position: number) => Promise<void>;
  deleteTask: (id: string) => Promise<void>;
}
```

The hook holds `tasks` in React state. Every mutating operation calls the service (writing to IndexedDB) and then applies an optimistic local state update. There is no polling or subscription to IndexedDB — this is a single-tab app and IndexedDB is treated as a write-through cache. This keeps state management simple without needing Zustand, Redux, or any external state library.

### `useUsers` hook

```typescript
// src/hooks/useUsers.ts
export function useUsers(): {
  users: User[];
  isLoading: boolean;
  createUser: (name: string) => Promise<User>;
}
```

### `useFilterStore`

```typescript
// src/hooks/useFilterStore.ts
// Plain React useState lifted to a module-level singleton via a custom hook
// so FilterBar and Board both see the same value without prop drilling or context
export function useFilterStore(): {
  activeAssigneeId: string | null;
  setActiveAssigneeId: (id: string | null) => void;
}
```

Implemented as a minimal event-emitter backed store (< 30 lines) rather than pulling in Zustand. For a two-consumer piece of state this is the right size.

### `useUIStore`

```typescript
// src/hooks/useUIStore.ts
export function useUIStore(): {
  editingTaskId: string | null;
  openEditModal: (taskId: string) => void;
  closeEditModal: () => void;
  pendingDeleteTaskId: string | null;
  openDeleteConfirm: (taskId: string) => void;
  closeDeleteConfirm: () => void;
}
```

Same pattern as `useFilterStore` — module-level singleton, no external library.

### Animation Variants (shared constants)

```typescript
// src/animations/variants.ts
export const cardVariants = {
  initial: { opacity: 0, y: 20, scale: 0.97 },
  animate: { opacity: 1, y: 0, scale: 1, transition: { duration: 0.22, ease: 'easeOut' } },
  exit:    { opacity: 0, scale: 0.92, height: 0, marginBottom: 0, transition: { duration: 0.18 } },
};

export const staggerContainer = {
  animate: { transition: { staggerChildren: 0.06 } },
};

export const modalVariants = {
  initial: { opacity: 0, scale: 0.95 },
  animate: { opacity: 1, scale: 1, transition: { duration: 0.18, ease: 'easeOut' } },
  exit:    { opacity: 0, scale: 0.95, transition: { duration: 0.14 } },
};
```

### CSS Design Tokens

```css
/* src/styles/tokens.css */
:root {
  --color-bg:           #0f0f13;
  --color-surface:      #1a1a24;
  --color-surface-2:    #22222f;
  --color-border:       #2e2e3e;

  --color-todo:         #6366f1;   /* indigo */
  --color-in-progress:  #f59e0b;   /* amber */
  --color-done:         #10b981;   /* emerald */

  --color-text-primary: #f1f1f5;
  --color-text-muted:   #8b8b9e;

  --radius-card:        12px;
  --radius-badge:       999px;
  --shadow-card:        0 2px 8px rgba(0,0,0,0.4);
  --shadow-card-hover:  0 8px 24px rgba(0,0,0,0.6);

  --font-sans: 'Inter', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

Each column header and left border accent picks up `--color-{status}` via `data-status` CSS attribute selectors.

## Implementation Sequence

1. **Scaffold Vite + React + TypeScript project** — establishes `package.json`, `vite.config.ts`, `index.html`, and `src/main.tsx`. Install all dependencies in one pass. This is the foundation everything else builds on.

2. **Define TypeScript types** (`src/types.ts`: `Task`, `User`, column status enum) — all subsequent code depends on these shapes. Define them before writing any logic.

3. **Implement `db.ts`** — open the IndexedDB database with `idb`, create both object stores and all indexes in the `upgrade` callback. Write and manually test in browser devtools before building services on top.

4. **Implement `taskService.ts` and `userService.ts`** — pure async functions with no React dependency. Can be unit-tested in isolation (or manually via the console) before any UI exists.

5. **Implement `useTasks` and `useUsers` hooks** — wire services into React state with optimistic updates. This is the data layer surface the entire UI will consume.

6. **Build static layout: `App`, `Board`, `Column` shells** — CSS Grid layout, column headers, design tokens applied. No data, no drag-and-drop yet — just the visual skeleton with hardcoded placeholder cards.

7. **Implement `TaskCard`** — render all fields (title, description, assignee badge, due date). Hardcode click handlers that `console.log` for now. This is the most complex presentational component; get it right visually before wiring behavior.

8. **Add Framer Motion animations to `TaskCard` and `Column`** — `AnimatePresence`, `motion.div`, `layout` prop, card variants. Verify 60 fps in Chrome devtools before moving on. Animation bugs found later are much harder to debug.

9. **Integrate @hello-pangea/dnd** — wrap `Board` in `DragDropContext`, columns in `Droppable`, cards in `Draggable`. Wire `onDragEnd` to `useTasks.moveTask`. Test snap-back on cancel (drop outside valid target).

10. **Implement `AddTaskForm`** — inline form, validation, animate in/out. Wire to `useTasks.createTask`. Test that new cards animate in correctly.

11. **Implement `AssigneeSelector` and `AssigneeBadge`** — combobox with create-new-user path. Wire to `useUsers`.

12. **Implement `EditTaskModal`** — portal, all fields editable, wire to `useTasks.updateTask`.

13. **Implement delete confirmation** — inline confirm UI on card (not a browser `confirm()` dialog), animate card out on confirm. Wire to `useTasks.deleteTask`.

14. **Implement `StatusSelector`** on card — click-based column move as alternative to drag.

15. **Implement `FilterBar`** — assignee filter UI, `useFilterStore`, card visibility logic.

16. **Implement `DemoSeedButton` and `demoSeedService`** — fixed seed dataset, staggered card animations on seed. Include overdue and assigned tasks to showcase all card states.

17. **IndexedDB graceful degradation** — wrap `getDB()` in a try/catch at app startup; if it throws, render a full-screen error banner (`src/components/DBErrorBanner.tsx`) instead of the board.

18. **Polish pass** — overdue date indicator, empty-state prompts per column, focus styles, keyboard navigation for `AssigneeSelector` and `EditTaskModal`.

19. **Production build verification** — `npm run build`, open `dist/index.html` via `npx serve dist`, verify all features work from the built artifact.

## Risks & Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| Framer Motion `layout` prop conflicts with @hello-pangea/dnd's own transform-based drag positioning | Med | Apply `layout` only to non-dragging cards; disable it on the currently-dragged item via the `isDragging` prop from @hello-pangea/dnd. If conflicts persist, remove `layout` from dragging cards entirely — the dnd library's native animation is already smooth. |
| IndexedDB position values collide after many midpoint insertions, making sort order unstable | Low | The midpoint rebalance threshold catches this. Rebalance triggers rarely but must be tested with a column of 50+ cards. |
| AnimatePresence exit animations cause a visible flash when a card moves columns (card briefly appears in both columns) | Med | Cards moving between columns should not use `AnimatePresence` exit — the dnd library handles the visual transition. Only use exit animations for true deletions and for add/cancel actions. |
| `idb` bundle size surprises (currently ~1 kB minified + gzipped) | Low | Non-issue; noted for awareness. If bundle size becomes a concern, `idb` is the first candidate to replace with raw IndexedDB calls. |
| Private browsing mode silently fails IndexedDB in some Safari versions | Med | Wrap all `getDB()` calls in try/catch; the DB error banner (step 17) covers this. Log the caught error to the console for debuggability. |
| @hello-pangea/dnd accessibility — drag-and-drop is not keyboard accessible by default | Med | The requirements mark keyboard accessibility as "Should Have" and the status selector (US-003) is the keyboard path. Document this trade-off in code comments. |

## Open Questions

- [ ] **Task IDs: UUIDs vs sequential integers** — *Assumption made: UUID v4 strings. They are safe to generate client-side without coordination, are collision-resistant, and are the standard for local-first apps. Sequential IDs would require reading the current max from IndexedDB on every insert.*

- [ ] **Priority levels on cards** — *Assumption made: Not included in this architecture. The requirements list it as an open question owned by Product/Design. The data model has room for a `priority` field (`"high" | "medium" | "low" | null`) to be added without migration — it simply needs a new optional column in the `tasks` object store — but no UI is planned until the question is resolved.*

- [ ] **Behavior when a user is deleted** — *Assumption made: User deletion is not implemented in this release. The `userService` exposes no `deleteUser` method. Tasks with a deleted `assigneeId` would show a "Unknown user" state if deletion were added later; the data model handles this gracefully since `assigneeId` is nullable.*

- [ ] **Demo seed button in initial build** — *Assumption made: Yes, included (US-016, step 16 above). The requirements note that demo value is high priority, and the seed button is low-cost to implement once the core data layer exists.*

- [ ] **Animation library choice** — *Assumption made: Framer Motion. Rationale documented in the Build Tooling section.*

- [ ] **Card reordering within a column (US-015)** — *Assumption made: The `position` field and midpoint insertion strategy are included in the data model from day one (no schema migration later), and @hello-pangea/dnd supports same-column reordering with zero additional library work. This feature is implemented as part of the drag-and-drop step (step 9).*
