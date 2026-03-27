# Task 007: User Service — `userService.ts`

**Type**: Foundation
**Phase**: 3
**Depends on**: task-002, task-005
**User Story**: N/A — foundational

## What to Build

Implement user record management as pure async functions. The service exposes exactly two operations: fetch all users and create a new user. There is intentionally no delete or update — the architecture explicitly excludes user deletion in this release. The `useUsers` hook in task-009 wraps this service.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/services/userService.ts` | `getAllUsers` and `createUser` implementations |

## Acceptance Criteria

- [ ] `getAllUsers(): Promise<User[]>` — reads all records from the `users` store; returns an empty array when the store is empty; no indexes are used (full scan is acceptable given the small expected dataset)
- [ ] `createUser(name: string): Promise<User>` — trims whitespace from `name`, throws a validation error if the trimmed name is empty, generates a UUID v4 `id`, sets `createdAt` to the current ISO timestamp, writes the record to IndexedDB, and returns the complete `User`
- [ ] `createUser` does not enforce uniqueness — duplicate names are permitted (the open question of case-sensitivity is left to the caller; this service saves whatever trimmed string it receives)
- [ ] No React imports anywhere in this file
- [ ] All writes use a `"readwrite"` transaction; the read uses a `"readonly"` transaction
- [ ] `tsc --noEmit` passes with no errors

## Tests to Write

- [ ] **TC-045** — Create user integration: call `createUser('Diana')`, then call `getAllUsers()` and confirm Diana's record is in the returned array with a non-empty `id`.
- [ ] **TC-050** — Blank name rejected: call `createUser('   ')` (whitespace only) and confirm it rejects/throws before writing anything to IndexedDB.
- [ ] **TC-048** — User persists across reload: create a user, reload the simulated DB singleton (by calling `getDB()` fresh), call `getAllUsers()`, and confirm the record still exists.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
