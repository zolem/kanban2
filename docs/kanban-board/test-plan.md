# Test Plan: Client-Only Kanban Board

> **Status**: Draft | **Created**: 2026-03-27 | **Author**: QA Analyst Agent

## Overview

This plan covers functional, persistence, animation, and resilience testing for a client-only React + IndexedDB kanban board. Every acceptance criterion in the requirements document is mapped to at least one executable test case, with deliberate emphasis on boundary conditions, empty/corrupt state, and failure paths that users are most likely to hit in production or during a live demo.

---

## Test Cases

---

### [US-001] Create a new task

#### TC-001: Add Task control opens input in the Todo column
- **Type**: E2E
- **Given**: The board is open and the Todo column is visible
- **When**: I click the "Add Task" control in the Todo column
- **Then**: A form or inline input appears within (or directly associated with) the Todo column; no form appears in the In Progress or Done columns
- **Priority**: P0

#### TC-002: Submit a valid title creates a card in the Todo column
- **Type**: E2E
- **Given**: The add-task form is open in the Todo column
- **When**: I type "Write unit tests" and submit the form
- **Then**: A new card with the title "Write unit tests" appears in the Todo column; the card does not appear in In Progress or Done; the task is retrievable from IndexedDB after submission
- **Priority**: P0

#### TC-003: New task is immediately persisted to IndexedDB
- **Type**: Integration
- **Given**: The add-task form has been submitted with a valid title
- **When**: I query the tasks object store in IndexedDB immediately after submission
- **Then**: A record exists whose title matches the submitted value and whose status is "todo" (or equivalent)
- **Priority**: P0

#### TC-004: Submit an empty title shows validation message and does not create a card
- **Type**: E2E
- **Given**: The add-task form is open
- **When**: I submit the form with the title field blank
- **Then**: No new card is added to any column; an inline validation message is visible in the form; the form remains open
- **Priority**: P0

#### TC-005: Submit a whitespace-only title is treated as empty
- **Type**: E2E
- **Given**: The add-task form is open
- **When**: I type three space characters into the title field and submit
- **Then**: No card is created; the validation message appears (whitespace-only strings must not bypass the empty-title guard)
- **Priority**: P1

#### TC-006: Title containing special characters is accepted and displayed correctly
- **Type**: E2E
- **Given**: The add-task form is open
- **When**: I submit the title `<script>alert(1)</script> & "quotes" 'here'`
- **Then**: The card is created; the title is rendered as literal text, not executed as HTML; no XSS occurs
- **Priority**: P1

#### TC-007: Title at the practical maximum length is accepted
- **Type**: E2E
- **Given**: The add-task form is open
- **When**: I paste a 500-character string as the title and submit
- **Then**: The card is created and the full title is stored; if the UI truncates display it does so gracefully without crashing
- **Priority**: P2

#### TC-008: Closing the form without submitting does not create a card
- **Type**: E2E
- **Given**: The add-task form is open and I have typed "Abandoned task"
- **When**: I dismiss the form (press Escape or click a cancel control)
- **Then**: No card is created; the board state is unchanged; IndexedDB contains no new record
- **Priority**: P1

#### TC-009: The "Add Task" control is only accessible for the Todo column
- **Type**: E2E
- **Given**: The board is rendered
- **When**: I inspect the In Progress and Done columns
- **Then**: Neither column has an "Add Task" control that would create a card directly in that column (new tasks always enter via Todo)
- **Priority**: P1

---

### [US-002] Move a task between columns via drag-and-drop

#### TC-010: Drag a card from Todo to In Progress
- **Type**: E2E
- **Given**: A task card exists in the Todo column
- **When**: I drag it and drop it onto the In Progress column
- **Then**: The card appears in In Progress; it is no longer in Todo; IndexedDB reflects the updated status immediately
- **Priority**: P0

#### TC-011: Drag a card from In Progress to Done
- **Type**: E2E
- **Given**: A task card exists in the In Progress column
- **When**: I drag it and drop it onto the Done column
- **Then**: The card appears in Done; IndexedDB reflects status "done"
- **Priority**: P0

#### TC-012: Drag a card backward (Done to Todo)
- **Type**: E2E
- **Given**: A task card exists in the Done column
- **When**: I drag it and drop it onto the Todo column
- **Then**: The card moves back to Todo; IndexedDB reflects the reverted status
- **Priority**: P1

#### TC-013: Drop a card outside any valid column snaps it back
- **Type**: E2E
- **Given**: A task card exists in any column
- **When**: I drag the card and release it over a non-column area (e.g., the page header or the gap between columns)
- **Then**: The card returns to its original column with a smooth snap-back animation; the status in IndexedDB is unchanged
- **Priority**: P0

#### TC-014: Snap-back animation plays on invalid drop
- **Type**: E2E (visual/animation)
- **Given**: A task card is dragged to an invalid drop target
- **When**: The card is released
- **Then**: A visible return animation plays (not a teleport/instant jump); the card does not remain in the dragging state
- **Priority**: P1

#### TC-015: Status is persisted to IndexedDB immediately after a valid drop
- **Type**: Integration
- **Given**: A card is in the Todo column
- **When**: I drag and drop it onto Done
- **Then**: Within 100 ms of the drop completing, the corresponding IndexedDB record has its status field updated to "done"
- **Priority**: P0

#### TC-016: Dragging a card does not affect other cards in the source column
- **Type**: E2E
- **Given**: Three cards exist in the Todo column
- **When**: I drag one card to In Progress
- **Then**: The remaining two cards stay in Todo and their data is unchanged
- **Priority**: P1

#### TC-017: Drop card onto its own column leaves state unchanged
- **Type**: E2E
- **Given**: A card is in the In Progress column
- **When**: I drag it and drop it back onto In Progress
- **Then**: The card remains in In Progress; no spurious IndexedDB write is triggered with a new timestamp that would cause false dirtiness
- **Priority**: P2

---

### [US-003] Move a task via status control (click-based alternative)

#### TC-018: Status control on a Todo card can advance to In Progress
- **Type**: E2E
- **Given**: A card is in the Todo column
- **When**: I open its status control and select "In Progress"
- **Then**: The card moves to the In Progress column; the status control on the card reflects the new state; IndexedDB is updated
- **Priority**: P0

#### TC-019: Status control on a Todo card can advance directly to Done
- **Type**: E2E
- **Given**: A card is in the Todo column
- **When**: I open its status control and select "Done"
- **Then**: The card moves to the Done column; IndexedDB reflects status "done"
- **Priority**: P0

#### TC-020: Status control on an In Progress card can move to Todo
- **Type**: E2E
- **Given**: A card is in the In Progress column
- **When**: I open its status control and select "Todo"
- **Then**: The card moves back to the Todo column; IndexedDB is updated
- **Priority**: P1

#### TC-021: Status control on an In Progress card can advance to Done
- **Type**: E2E
- **Given**: A card is in the In Progress column
- **When**: I open its status control and select "Done"
- **Then**: The card moves to Done; IndexedDB is updated
- **Priority**: P0

#### TC-022: Status control on a Done card can move to In Progress
- **Type**: E2E
- **Given**: A card is in the Done column
- **When**: I open its status control and select "In Progress"
- **Then**: The card moves to In Progress; IndexedDB is updated
- **Priority**: P1

#### TC-023: Status control on a Done card can move to Todo
- **Type**: E2E
- **Given**: A card is in the Done column
- **When**: I open its status control and select "Todo"
- **Then**: The card moves to Todo; IndexedDB is updated
- **Priority**: P1

#### TC-024: Status control does not offer the current column as a selectable destination
- **Type**: E2E
- **Given**: A card is in the In Progress column and its status control is open
- **When**: I inspect the available options
- **Then**: "In Progress" is either absent or visually disabled — selecting it does not create a duplicate or reset the card
- **Priority**: P2

#### TC-025: Status change via control is persisted to IndexedDB
- **Type**: Integration
- **Given**: A card is in Todo
- **When**: I use the status control to move it to Done
- **Then**: The IndexedDB record for that task has status "done" immediately after the UI updates
- **Priority**: P0

---

### [US-004] Delete a task

#### TC-026: Triggering delete shows a confirmation prompt or undo mechanism
- **Type**: E2E
- **Given**: A task card exists on the board
- **When**: I click the delete icon on the card
- **Then**: A confirmation dialog, popover, or inline undo banner appears before the card is removed; the card is still visible at this point
- **Priority**: P0

#### TC-027: Confirming deletion removes the card from the board and IndexedDB
- **Type**: E2E
- **Given**: The delete confirmation is showing for a card
- **When**: I confirm the deletion
- **Then**: The card is removed from the column; the corresponding record is absent from IndexedDB; the delete-out animation plays before DOM removal
- **Priority**: P0

#### TC-028: Cancelling deletion leaves the card unchanged
- **Type**: E2E
- **Given**: The delete confirmation is showing for a card
- **When**: I dismiss or cancel the confirmation
- **Then**: The card remains in its column; no changes are written to IndexedDB
- **Priority**: P0

#### TC-029: Deleting one card does not affect other cards
- **Type**: E2E
- **Given**: Two cards exist in the Todo column
- **When**: I delete the first card and confirm
- **Then**: The second card remains in Todo with its original data intact; IndexedDB contains only the second card's record
- **Priority**: P1

#### TC-030: Deleting the only card in a column renders an empty-state prompt for that column
- **Type**: E2E
- **Given**: Exactly one card exists in a column and all other columns are also empty
- **When**: I delete that card and confirm
- **Then**: The column renders an empty-state prompt (not a blank, featureless box); the board is otherwise unchanged
- **Priority**: P2

---

### [US-005] Persist tasks across page reloads

#### TC-031: All tasks reappear in correct columns after a full page reload
- **Type**: E2E
- **Given**: Tasks exist in all three columns (at least one per column), each with a title
- **When**: I reload the page (hard refresh)
- **Then**: Every task reappears in the column matching its persisted status; no tasks are missing or duplicated
- **Priority**: P0

#### TC-032: Task data integrity is maintained across reload
- **Type**: E2E
- **Given**: A task has a title, optional description, and an assignee
- **When**: I reload the page
- **Then**: The card displays the same title, description, and assignee as before the reload; no fields are blank or corrupted
- **Priority**: P0

#### TC-033: Board renders with empty columns when IndexedDB is empty
- **Type**: E2E
- **Given**: IndexedDB has been cleared (or the app is run for the first time with no stored data)
- **When**: The page loads
- **Then**: All three columns are rendered; each displays a clear empty-state prompt inviting the user to add tasks; no error messages appear
- **Priority**: P0

#### TC-034: Empty-state prompt disappears when the first task is added
- **Type**: E2E
- **Given**: The board is showing the empty-state prompt in the Todo column
- **When**: I create a new task
- **Then**: The empty-state prompt is replaced by the new card; In Progress and Done still show their empty-state prompts
- **Priority**: P1

#### TC-035: Load time for up to 500 tasks is within 500 ms
- **Type**: Performance
- **Given**: IndexedDB contains 500 task records spread across all three columns
- **When**: The page is loaded (cold load, no in-memory cache)
- **Then**: All cards are rendered and the board is fully interactive within 500 ms as measured by browser performance tooling
- **Priority**: P1

#### TC-036: Data written by one browser tab is visible after reload in the same tab
- **Type**: E2E
- **Given**: Tasks are created in Tab A
- **When**: Tab A is closed and the same URL is opened in a new Tab B in the same browser profile
- **Then**: All previously created tasks appear in Tab B (confirming IndexedDB persistence, not just in-memory state)
- **Priority**: P0

---

### [US-006] Assign a task to an existing user

#### TC-037: Assignee selector lists all existing users
- **Type**: E2E
- **Given**: Three user records exist in IndexedDB ("Alice", "Bob", "Carol")
- **When**: I open the assignee selector on a task card or creation form
- **Then**: All three names are displayed in the selector; no user is missing or duplicated
- **Priority**: P0

#### TC-038: Selecting a user sets them as the assignee and shows name/initials on card
- **Type**: E2E
- **Given**: The assignee selector is open and users are listed
- **When**: I select "Alice"
- **Then**: The selector closes; the task card displays "Alice" (name or initials/avatar); the card does not show a different user's identifier
- **Priority**: P0

#### TC-039: Assignment is persisted to IndexedDB
- **Type**: Integration
- **Given**: I have assigned "Alice" to a task
- **When**: I query the task record in IndexedDB
- **Then**: The assignee field references Alice's user ID (or name); the field is not null or undefined
- **Priority**: P0

#### TC-040: Assignee is shown correctly after page reload
- **Type**: E2E
- **Given**: A task has been assigned to "Bob"
- **When**: I reload the page
- **Then**: The task card still shows "Bob" as the assignee; the assignment has not been lost
- **Priority**: P0

#### TC-041: Task with no assignee shows no assignee indicator on the card
- **Type**: E2E
- **Given**: A task has no assignee set
- **When**: I view the card on the board
- **Then**: No avatar placeholder, "Unassigned" label, or blank avatar circle is shown on the card (no placeholder clutter per US-011)
- **Priority**: P1

#### TC-042: Assignee selector on an already-assigned task shows the current assignee as selected
- **Type**: E2E
- **Given**: A task is assigned to "Carol"
- **When**: I open the assignee selector on that task
- **Then**: "Carol" is visually indicated as the current selection; other users are listed but not pre-selected
- **Priority**: P1

#### TC-043: Changing the assignee replaces the previous assignee
- **Type**: E2E
- **Given**: A task is assigned to "Alice"
- **When**: I open the assignee selector and select "Bob"
- **Then**: The card now shows "Bob"; "Alice" is no longer shown on that card; IndexedDB reflects the updated assignee
- **Priority**: P1

---

### [US-007] Create a new user on the fly during task assignment

#### TC-044: Typing an unrecognized name offers a "Create new user" action
- **Type**: E2E
- **Given**: The assignee selector is open and the existing users are "Alice" and "Bob"
- **When**: I type "Diana" in the search/input field
- **Then**: A "Create new user: Diana" option (or equivalent) appears in the selector; no match against Alice or Bob is shown as selected
- **Priority**: P0

#### TC-045: Choosing "Create new user" creates the record in IndexedDB
- **Type**: Integration
- **Given**: I have typed "Diana" and selected "Create new user"
- **When**: I query the users object store in IndexedDB
- **Then**: A user record for "Diana" exists; the record has the same ID referenced on the task's assignee field
- **Priority**: P0

#### TC-046: Newly created user is immediately selected as the task's assignee
- **Type**: E2E
- **Given**: I have created "Diana" via the assignee selector on a specific task
- **When**: The selector closes
- **Then**: The task card shows "Diana" as the assignee; it does not show a previous assignee or no assignee
- **Priority**: P0

#### TC-047: Newly created user appears in the assignee selector for subsequent tasks
- **Type**: E2E
- **Given**: "Diana" was created on the fly while assigning Task A
- **When**: I open the assignee selector on a different task (Task B)
- **Then**: "Diana" appears in the user list alongside any previously existing users
- **Priority**: P0

#### TC-048: Newly created user persists across page reload
- **Type**: E2E
- **Given**: "Diana" was created on the fly
- **When**: I reload the page and open the assignee selector
- **Then**: "Diana" still appears in the user list; the user record was not lost on reload
- **Priority**: P0

#### TC-049: Typing a name that exactly matches an existing user does not offer "Create new user"
- **Type**: E2E
- **Given**: "Alice" already exists in IndexedDB
- **When**: I type "Alice" exactly in the assignee selector input
- **Then**: Alice is shown as a match; the "Create new user" option is not offered, preventing duplicate user records
- **Priority**: P1

#### TC-050: Attempting to create a user with a blank name is blocked
- **Type**: E2E
- **Given**: The assignee selector input is open
- **When**: I submit or trigger "Create new user" with an empty string
- **Then**: No user record is created; a validation message is shown or the action is silently suppressed
- **Priority**: P1

#### TC-051: Creating a user whose name differs only by case creates a new record (or is blocked, per policy)
- **Type**: E2E
- **Given**: "alice" (lowercase) exists; the expected behavior regarding case sensitivity should be documented
- **When**: I type "Alice" (title case) and choose "Create new user"
- **Then**: The application either (a) treats "alice" and "Alice" as distinct and creates a new record, or (b) matches the existing record — whichever is the defined policy; the outcome is consistent and no silent data corruption occurs
- **Priority**: P2

---

### [US-008] Animations for card creation, movement, and deletion

#### TC-052: New card animates into view on creation
- **Type**: E2E (visual/animation)
- **Given**: The board is loaded
- **When**: I create a new task
- **Then**: The card does not appear instantaneously; a visible entrance animation (slide-in, expand, fade-in, or equivalent) plays before the card reaches its final resting position; the animation duration is perceptible (> ~150 ms) but not sluggish
- **Priority**: P0

#### TC-053: Card transitions smoothly when moved between columns
- **Type**: E2E (visual/animation)
- **Given**: A card exists in Todo
- **When**: I move it to In Progress (via drag-and-drop or status control)
- **Then**: The card moves with a smooth motion effect; there is no jump-cut or instant teleport; the transition does not stutter or drop frames on a mid-range laptop
- **Priority**: P0

#### TC-054: Card animates out before being removed from the DOM on deletion
- **Type**: E2E (visual/animation)
- **Given**: A card exists on the board and I confirm its deletion
- **When**: Deletion is confirmed
- **Then**: A visible exit animation (fade, collapse, shrink, or equivalent) plays; the card is removed from the DOM only after the animation completes; no layout jump occurs mid-animation
- **Priority**: P0

#### TC-055: Hover on interactive elements produces visible feedback
- **Type**: E2E (visual/animation)
- **Given**: The board is rendered with cards, buttons, and column headers
- **When**: I hover over any interactive element (card, delete button, add-task control, status control)
- **Then**: A visual feedback effect is immediately visible (e.g., shadow lift, color shift, scale change); the effect reverses when the cursor leaves
- **Priority**: P1

#### TC-056: Animations run at approximately 60 fps (no jank)
- **Type**: Performance (visual)
- **Given**: The board has at least 20 cards spread across columns
- **When**: I perform a drag-and-drop and a card creation in sequence while Chrome DevTools Performance panel is recording
- **Then**: No frames take longer than ~16.7 ms to paint during the animation sequences; no "long task" warnings appear for animation-related work
- **Priority**: P0

#### TC-057: Snap-back animation plays when a drag is cancelled (invalid drop)
- **Type**: E2E (visual/animation)
- **Given**: A card is being dragged
- **When**: I drop it on an invalid target (or press Escape to cancel)
- **Then**: The card animates back to its original position rather than teleporting; it does not stay frozen in the drag state
- **Priority**: P1

---

### [US-009] Optional task description

#### TC-058: Creating a task with a description saves both fields
- **Type**: E2E
- **Given**: The task creation form is open
- **When**: I enter a title "Design API" and a description "Define the REST endpoints and payloads" and submit
- **Then**: A card for "Design API" is created; the description is accessible on or via the card; IndexedDB stores the description alongside the title
- **Priority**: P1

#### TC-059: Creating a task without a description succeeds and stores a null/empty description
- **Type**: E2E
- **Given**: The task creation form is open
- **When**: I enter only a title and leave the description blank, then submit
- **Then**: The card is created successfully; no description indicator or empty description field is shown on the card; no error occurs
- **Priority**: P1

#### TC-060: Description is accessible on the card (visible or expandable)
- **Type**: E2E
- **Given**: A task has a non-empty description
- **When**: I view the card on the board
- **Then**: I can read the full description either directly on the card or by expanding/clicking a detail view; it is not permanently hidden with no access path
- **Priority**: P1

---

### [US-010] Edit a task's title and description after creation

#### TC-061: Triggering edit makes the title and description editable
- **Type**: E2E
- **Given**: A task card exists with a title and description
- **When**: I trigger the edit action on the card
- **Then**: The title and description become editable (inline or in a modal); the current values are pre-populated in the edit fields
- **Priority**: P1

#### TC-062: Saving edits updates the card and persists to IndexedDB
- **Type**: E2E
- **Given**: I have changed the title to "Updated Title" and the description to "Updated description"
- **When**: I save the changes
- **Then**: The card displays "Updated Title" and the new description; the old values are gone; IndexedDB reflects the updated fields
- **Priority**: P1

#### TC-063: Saving with an empty title is rejected
- **Type**: E2E
- **Given**: I am in edit mode for a card
- **When**: I clear the title field and attempt to save
- **Then**: The save is rejected; a validation message appears; the card retains its original title
- **Priority**: P1

#### TC-064: Cancelling the edit applies no changes
- **Type**: E2E
- **Given**: I have opened the edit view and modified the title to "Should Not Save"
- **When**: I cancel the edit
- **Then**: The card still shows its original title; IndexedDB is unchanged; no partial update has been written
- **Priority**: P1

#### TC-065: Editing a task does not change its column or status
- **Type**: E2E
- **Given**: A card is in the In Progress column
- **When**: I edit its title and save
- **Then**: The card remains in In Progress; its status in IndexedDB is unchanged
- **Priority**: P1

---

### [US-011] Visual assignee indicator on the card

#### TC-066: Assigned card displays assignee initials or avatar prominently
- **Type**: E2E
- **Given**: A task is assigned to "Carol Chen"
- **When**: I view the card on the board
- **Then**: The card displays "CC" (initials) or an avatar in a location that is immediately visible without clicking; the indicator is not hidden in a tooltip or dropdown
- **Priority**: P1

#### TC-067: Unassigned card shows no assignee indicator
- **Type**: E2E
- **Given**: A task has no assignee
- **When**: I view the card
- **Then**: No avatar, initials circle, placeholder, or "Unassigned" label is visible on the card face
- **Priority**: P1

---

### [US-012] Visually distinct design and strong color palette

#### TC-068: Board uses a consistent design language
- **Type**: E2E (visual)
- **Given**: The board is rendered
- **When**: I inspect the typography, color usage, and component styling
- **Then**: A consistent font or font pairing is applied throughout; a defined color palette is used (not browser defaults); visual hierarchy is clear (column headers, card titles, metadata are distinguishable)
- **Priority**: P2

#### TC-069: Each of the three columns is visually differentiated
- **Type**: E2E (visual)
- **Given**: All three columns (Todo, In Progress, Done) are rendered
- **When**: I view them side by side
- **Then**: Each column has a distinct accent color, header treatment, or other visual differentiator; I can identify which column is which at a glance without reading the header text
- **Priority**: P2

---

### [US-013] Due date on a task

#### TC-070: Setting a due date stores it and shows it on the card
- **Type**: E2E
- **Given**: The task form is open
- **When**: I select a due date of 2026-12-31 and submit
- **Then**: The card displays the due date (formatted legibly); IndexedDB stores the date value on the task record
- **Priority**: P2

#### TC-071: Overdue task in a non-Done column shows a visual overdue indicator
- **Type**: E2E
- **Given**: A task with a due date of yesterday exists in the Todo or In Progress column
- **When**: I view the board
- **Then**: The card shows a distinct overdue indicator (e.g., red badge, warning icon); the indicator is not shown on Done cards regardless of date
- **Priority**: P2

#### TC-072: Overdue indicator is not shown on a Done card even if the due date has passed
- **Type**: E2E
- **Given**: A task was due yesterday but is in the Done column
- **When**: I view the card
- **Then**: No overdue indicator is shown; completion takes precedence over the past-due date
- **Priority**: P2

---

### [US-014] Filter board by assignee

#### TC-073: Selecting a user in the filter shows only their cards
- **Type**: E2E
- **Given**: Tasks are assigned to "Alice", "Bob", and one unassigned task
- **When**: I select "Alice" from the filter control
- **Then**: Only cards assigned to Alice are visible; Bob's cards and the unassigned card are hidden
- **Priority**: P2

#### TC-074: Clearing the filter restores all cards
- **Type**: E2E
- **Given**: The board is filtered to show only "Alice's" cards
- **When**: I clear the filter
- **Then**: All cards across all columns are visible again; nothing is permanently hidden
- **Priority**: P2

#### TC-075: Filter with no matching tasks produces empty columns, not an error
- **Type**: E2E
- **Given**: No tasks are assigned to "Carol"
- **When**: I filter by "Carol"
- **Then**: All columns appear empty with their empty-state prompts; no error message or crash occurs
- **Priority**: P2

---

### [US-015] Reorder cards within a column via drag-and-drop

#### TC-076: Dragging a card to a new position within the same column reorders it
- **Type**: E2E
- **Given**: Three cards exist in the Todo column in order: Card A, Card B, Card C
- **When**: I drag Card C to the top of the column above Card A
- **Then**: The column shows Card C, Card A, Card B in that order; the new order is persisted to IndexedDB
- **Priority**: P2

#### TC-077: Reordered card position survives a page reload
- **Type**: E2E
- **Given**: I have reordered cards in the Todo column
- **When**: I reload the page
- **Then**: The cards reappear in the saved order; the default (insertion) order is not restored
- **Priority**: P2

---

### [US-016] Demo seed action

#### TC-078: Triggering the seed action on an empty board populates all three columns
- **Type**: E2E
- **Given**: The board is empty (IndexedDB has no tasks or users)
- **When**: I trigger the "demo seed" action
- **Then**: Tasks appear in all three columns; multiple distinct assignees are present; all seeded tasks are stored in IndexedDB
- **Priority**: P2

#### TC-079: Seed action plays appropriate animations for each seeded card
- **Type**: E2E (visual/animation)
- **Given**: The board is empty
- **When**: I trigger the seed action
- **Then**: Seeded cards animate into view (entrance animation); they do not pop in all at once without transition
- **Priority**: P2

---

### Non-Functional Requirements

#### TC-080: Interaction feedback is visible within 100 ms
- **Type**: Performance
- **Given**: The board is loaded with at least 10 cards
- **When**: I perform a card creation, move, or delete action
- **Then**: A visible change (animation start, UI update, or feedback indicator) begins within 100 ms of the user action as measured by browser performance tooling
- **Priority**: P0

#### TC-081: No data is stored outside IndexedDB
- **Type**: Integration
- **Given**: I perform task creation, assignment, edits, and status changes
- **When**: I inspect localStorage, sessionStorage, cookies, and network requests in the browser DevTools
- **Then**: No task or user data appears in localStorage, sessionStorage, or cookies; no network requests carrying task data are made; all data is exclusively in IndexedDB
- **Priority**: P0

#### TC-082: Application runs from a static file with no build step
- **Type**: Integration
- **Given**: The project files are present on disk
- **When**: I open the entry HTML file directly in the browser (or via a simple static server like `python -m http.server`) without any transpilation step
- **Then**: The application loads and all core functionality works; no "module not found" or build-related errors appear in the console
- **Priority**: P1

#### TC-083: Application works in latest stable Chrome
- **Type**: E2E (cross-browser)
- **Given**: The latest stable release of Chrome is installed
- **When**: I run the full happy-path workflow (create, move, assign, delete, reload)
- **Then**: All features behave correctly; no console errors related to browser compatibility
- **Priority**: P0

#### TC-084: Application works in latest stable Edge
- **Type**: E2E (cross-browser)
- **Given**: The latest stable release of Microsoft Edge is installed
- **When**: I run the full happy-path workflow
- **Then**: All features behave correctly; no console errors related to browser compatibility
- **Priority**: P0

#### TC-085: Interactive controls are keyboard-accessible
- **Type**: E2E (accessibility)
- **Given**: The board is loaded
- **When**: I navigate using Tab/Shift-Tab and activate controls using Enter/Space
- **Then**: I can reach and activate the Add Task control, delete icon, edit action, status control, and assignee selector without using a mouse; focus order is logical
- **Priority**: P1

#### TC-086: All interactive controls have visible focus states
- **Type**: E2E (accessibility)
- **Given**: The board is loaded
- **When**: I tab through all interactive elements
- **Then**: Each focused element has a clearly visible focus ring or equivalent indicator; no element has `outline: none` without a custom focus style
- **Priority**: P1

#### TC-087: Application degrades gracefully when IndexedDB is unavailable
- **Type**: E2E (resilience)
- **Given**: The browser is in a mode where IndexedDB is blocked or throws on open (e.g., certain private-browsing configurations, or by overriding `window.indexedDB` to simulate failure in DevTools)
- **When**: The application loads
- **Then**: An informative, human-readable message is displayed explaining that persistence is unavailable; the app does not throw an unhandled error, show a blank screen, or crash silently; basic UI is still rendered
- **Priority**: P1

#### TC-088: Application does not crash or corrupt data when IndexedDB write fails mid-operation
- **Type**: Integration (resilience)
- **Given**: IndexedDB is available but a write operation is made to fail (simulate by throttling or interrupting the transaction)
- **When**: A task creation or status change is attempted
- **Then**: The application catches the error, displays an appropriate message or rolls back the UI change, and does not leave IndexedDB in an inconsistent state
- **Priority**: P1

#### TC-089: No console errors or warnings during normal operation
- **Type**: E2E
- **Given**: The browser console is open
- **When**: I perform a full workflow: load the board, create a task, assign a user, move the task, edit it, and delete it
- **Then**: No errors (red) and no unexpected warnings (yellow) appear in the console; React key warnings, prop-type errors, and unhandled promise rejections are all absent
- **Priority**: P1

---

## Coverage Summary

| User Story | Title | Happy Path | Edge Cases | Failure Scenarios | Total TCs |
|------------|-------|-----------|------------|-------------------|-----------|
| US-001 | Create a new task | TC-001, TC-002, TC-003 | TC-005, TC-006, TC-007, TC-008, TC-009 | TC-004 | 9 |
| US-002 | Drag-and-drop between columns | TC-010, TC-011, TC-015 | TC-012, TC-016, TC-017 | TC-013, TC-014 | 8 |
| US-003 | Status control (click-based move) | TC-018, TC-019, TC-021, TC-025 | TC-020, TC-022, TC-023, TC-024 | — | 8 |
| US-004 | Delete a task | TC-027 | TC-029, TC-030 | TC-026, TC-028 | 5 |
| US-005 | Persistence across reload | TC-031, TC-032, TC-033, TC-036 | TC-034 | TC-035 (perf) | 6 |
| US-006 | Assign to existing user | TC-037, TC-038, TC-039, TC-040 | TC-041, TC-042, TC-043 | — | 7 |
| US-007 | Create user on the fly | TC-044, TC-045, TC-046, TC-047, TC-048 | TC-049, TC-051 | TC-050 | 8 |
| US-008 | Animations (card create/move/delete) | TC-052, TC-053, TC-054, TC-055 | TC-057 | TC-056 (perf) | 6 |
| US-009 | Optional task description | TC-058, TC-060 | TC-059 | — | 3 |
| US-010 | Edit title and description | TC-061, TC-062 | TC-065 | TC-063, TC-064 | 5 |
| US-011 | Assignee indicator on card | TC-066 | TC-067 | — | 2 |
| US-012 | Visual design quality | TC-068, TC-069 | — | — | 2 |
| US-013 | Due date | TC-070, TC-071 | TC-072 | — | 3 |
| US-014 | Filter by assignee | TC-073, TC-074 | TC-075 | — | 3 |
| US-015 | Reorder cards within column | TC-076 | TC-077 | — | 2 |
| US-016 | Demo seed action | TC-078 | TC-079 | — | 2 |
| NFR | Performance, storage, a11y, resilience | TC-080, TC-081, TC-082, TC-083, TC-084 | TC-085, TC-086, TC-089 | TC-087, TC-088 | 10 |
| **Total** | | | | | **89** |

---

## Out of Scope

- **Real-time multi-user sync**: The application is explicitly client-only with no WebSocket or server infrastructure. No tests cover concurrent edits from multiple browser instances simultaneously (that is a future concern only if a backend is added).
- **Authentication and authorization**: There is no login flow, session management, or access control. Tests do not cover unauthorized access paths.
- **Multiple boards or workspaces**: Only a single board per browser origin is supported. Board switching, creation, or deletion is not tested.
- **File and image attachments**: Not implemented in this release.
- **Export/import (CSV, JSON)**: Explicitly deferred.
- **Mobile/touch drag-and-drop**: The primary target is desktop. Touch-specific drag events on mobile viewports are not covered; Safari on iOS and Chrome on Android are not in the test matrix.
- **Safari and Firefox (best-effort only)**: The requirements classify these as best-effort. Cross-browser parity tests (TC-083, TC-084) cover only Chrome and Edge. Any Safari/Firefox failures are noted but do not gate a release.
- **IndexedDB schema migration testing**: No version-upgrade migration path is specified in the requirements. Testing behavior when the IndexedDB schema version changes (upgradeNeeded event edge cases) is deferred until a schema version increment is planned.
- **User deletion behavior**: The requirements leave the behavior of deleting a user record (and what happens to their assigned tasks) as an open question. No test cases cover user deletion until a policy decision is made.
- **Priority levels on cards**: Listed as an open question; no acceptance criteria exist. Tests will be added if the feature is scoped.
- **Human-readable vs. opaque task IDs**: An implementation detail left open; not directly testable at the UI layer and deferred to engineering.
