# Task 016: `AssigneeSelector` and User Creation Flow (US-006, US-007)

**Type**: Feature
**Phase**: 7
**Depends on**: task-009, task-012, task-013
**User Story**: US-006 — Assign a task to an existing user; US-007 — Create a new user on the fly during assignment

## What to Build

Build the `AssigneeSelector` combobox component: a custom dropdown that lists existing users, supports type-to-filter, shows a "Create [name]" option when the typed text matches no existing user, and calls `useUsers().createUser()` on that path. Wire it into `AddTaskForm` (task-013) and expose the hook so `EditTaskModal` (task-017) can also use it. The component must be accessible: `role="combobox"`, `role="listbox"`, keyboard navigation with arrow keys, and Enter to select.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/components/AssigneeSelector/AssigneeSelector.tsx` | Custom combobox: text input, filtered user list, "Create [name]" option, accessibility attributes |
| Create | `src/components/AssigneeSelector/AssigneeSelector.css` | Dropdown positioning, list item hover states, create-option highlight |
| Modify | `src/components/AddTaskForm/AddTaskForm.tsx` | Replace assignee slot stub with `AssigneeSelector`; pass selected user id to `createTask` |

## Acceptance Criteria

- [ ] `AssigneeSelector` renders a text input; clicking or focusing it opens a dropdown listing all users from `useUsers()`
- [ ] Typing in the input filters the list to users whose names contain the typed string (case-insensitive)
- [ ] When the typed text does not exactly match any existing user name (case-insensitive comparison), a "Create [typed name]" option appears at the top of the list
- [ ] When the typed text exactly matches an existing user name, the "Create" option is not shown (prevents duplicates per TC-049)
- [ ] Selecting an existing user closes the dropdown and sets that user as the selected assignee; their `AssigneeBadge` appears in the form
- [ ] Selecting "Create [name]" calls `useUsers().createUser(name)`, immediately selects the new user as the assignee, and closes the dropdown
- [ ] Attempting to trigger "Create" with a blank or whitespace-only name is silently suppressed (or shows a validation message)
- [ ] The selector has `role="combobox"` on the input and `role="listbox"` on the dropdown; `role="option"` on each item
- [ ] Arrow keys navigate the list; Enter confirms the highlighted option; Escape closes the dropdown without changing selection
- [ ] The newly created user appears in `AssigneeSelector` on any subsequent task (thanks to `useUsers` singleton — no page reload needed)
- [ ] `tsc --noEmit` passes; no console errors

## Tests to Write

- [ ] **TC-037** — All users listed: with Alice, Bob, Carol in IndexedDB, open the selector; confirm all three appear.
- [ ] **TC-038** — Select user sets assignee: select Alice; confirm the task card/form shows Alice's badge.
- [ ] **TC-039** — Assignment persisted: assign Alice, submit/save; query IndexedDB; confirm `assigneeId` matches Alice's id.
- [ ] **TC-040** — Assignee survives reload: assign Bob, reload; confirm the card still shows Bob.
- [ ] **TC-042** — Current assignee pre-selected: open selector on a task assigned to Carol; confirm Carol's name appears as the current value.
- [ ] **TC-043** — Changing assignee replaces previous: change from Alice to Bob; confirm card shows Bob, not Alice.
- [ ] **TC-044** — Unknown name shows Create option: type "Diana" (no match); confirm "Create new user: Diana" appears.
- [ ] **TC-045** — Create user writes to IndexedDB: select "Create Diana"; query users store; confirm Diana exists.
- [ ] **TC-046** — New user immediately selected: after creating Diana, confirm the form/card shows Diana.
- [ ] **TC-047** — New user in subsequent selector: create Diana on Task A; open selector on Task B; confirm Diana is listed.
- [ ] **TC-049** — Exact match hides Create option: type "Alice" exactly; confirm no "Create" option appears.
- [ ] **TC-050** — Blank name suppressed: trigger create with empty input; confirm no user record created.
- [ ] **TC-085** — Keyboard navigation: confirm arrow keys navigate the list and Enter selects without a mouse.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
