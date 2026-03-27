# Task 009: `useUsers` React Hook

**Type**: Foundation
**Phase**: 4
**Depends on**: task-007
**User Story**: N/A — foundational

## What to Build

Implement the `useUsers` custom React hook that loads the user list from IndexedDB on mount and exposes a `createUser` function. Like `useTasks`, this hook is module-level singleton-scoped so that `AssigneeSelector` and `FilterBar` both see the same user list and any newly created user is immediately visible everywhere without a page reload.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/hooks/useUsers.ts` | Hook implementation: `users`, `isLoading`, `createUser` |

## Acceptance Criteria

- [ ] On mount, calls `userService.getAllUsers()` and stores the result; `isLoading` follows the same loading/settled pattern as `useTasks`
- [ ] `createUser(name)` calls `userService.createUser(name)`, then appends the returned `User` to the shared local `users` state
- [ ] If `createUser` rejects (e.g., blank name), the error is re-thrown and `users` state is not modified
- [ ] The hook is module-level singleton-scoped: all consumers see the same `users` array; a user created in `AssigneeSelector` on Task A is immediately visible when opening `AssigneeSelector` on Task B
- [ ] Returns `{ users: User[], isLoading: boolean, createUser: (name: string) => Promise<User> }`
- [ ] `tsc --noEmit` passes with no errors

## Tests to Write

- [ ] **TC-047** — New user appears in subsequent selectors: call `createUser('Diana')` via the hook, then read `users` from the same hook instance; confirm Diana is present.
- [ ] **TC-048** — User persists across simulated reload: seed a user, re-mount the hook (fresh mount), confirm the user appears in `users`.
- [ ] **TC-050** — Blank name rejected at hook level: call `createUser('')`, confirm the hook re-throws and `users` is unchanged.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
