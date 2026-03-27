# Task 002: TypeScript Domain Types

**Type**: Foundation
**Phase**: 1
**Depends on**: none
**User Story**: N/A — foundational

## What to Build

Define all shared TypeScript types and enums that every other module imports. This is a pure type file — no runtime logic, no React, no IndexedDB. Every service, hook, and component depends on these shapes being stable; locking them down before any other code is written prevents cascading refactors later.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/types.ts` | All domain types: `Task`, `User`, `TaskStatus`, `CreateTaskInput`, `UpdateTaskInput` |

## Acceptance Criteria

- [ ] `TaskStatus` is a string union type with exactly three members: `"todo"`, `"in_progress"`, `"done"`
- [ ] `Task` has all fields from the data model: `id` (string), `title` (string), `description` (string | null), `status` (TaskStatus), `position` (number), `assigneeId` (string | null), `dueDate` (string | null), `createdAt` (string), `updatedAt` (string)
- [ ] `User` has fields: `id` (string), `name` (string), `createdAt` (string)
- [ ] `CreateTaskInput` has: `title` (string), `description` (optional string), `status` (TaskStatus), `assigneeId` (optional string), `dueDate` (optional string)
- [ ] `UpdateTaskInput` is `Partial<Omit<Task, 'id' | 'createdAt'>>` or an equivalent explicit type
- [ ] `tsc --noEmit` passes with no errors on this file in isolation (no implicit `any`, no missing fields)
- [ ] The file is a plain `.ts` module with no side effects — only `export type` / `export interface` declarations

## Tests to Write

- [ ] **TC-type-01** — TypeScript compilation check: a separate test helper file imports all exported types and assigns valid mock objects to them. `tsc --noEmit` on that helper must pass, confirming every field is correctly typed and none are accidentally `any`.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
