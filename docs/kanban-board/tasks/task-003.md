# Task 003: Design Tokens and Global CSS

**Type**: Foundation
**Phase**: 1
**Depends on**: none
**User Story**: N/A — foundational

## What to Build

Establish the complete visual design system as CSS custom properties and global base styles. This is the single source of truth for every color, radius, shadow, and font used in the application. Components in later tasks reference these tokens via `var(--token-name)` — never hardcoded values. This task also configures the Inter font import and sets the dark background base style.

## Files

| Action | Path | Description |
|--------|------|-------------|
| Create | `src/styles/tokens.css` | All CSS custom properties on `:root` — colors, radii, shadows, font stacks |
| Create | `src/styles/global.css` | CSS reset, `body` base styles (background, font, color), `box-sizing`, scrollbar styling |
| Modify | `src/main.tsx` | Import both CSS files so they are bundled globally |

## Acceptance Criteria

- [ ] `tokens.css` defines every token from the architecture spec on `:root`: `--color-bg`, `--color-surface`, `--color-surface-2`, `--color-border`, `--color-todo`, `--color-in-progress`, `--color-done`, `--color-text-primary`, `--color-text-muted`, `--radius-card`, `--radius-badge`, `--shadow-card`, `--shadow-card-hover`, `--font-sans`, `--font-mono`
- [ ] Color values match the architecture spec exactly: `--color-bg: #0f0f13`, `--color-todo: #6366f1`, `--color-in-progress: #f59e0b`, `--color-done: #10b981`
- [ ] `global.css` imports the Inter font from Google Fonts (or bundles it locally) and sets `body { font-family: var(--font-sans); background: var(--color-bg); color: var(--color-text-primary); }`
- [ ] `data-status` CSS attribute selectors are defined so `[data-status="todo"]` resolves to `--color-todo`, etc. (used by Column components for accent coloring)
- [ ] Both CSS files are imported in `src/main.tsx` before the `App` render so they apply globally
- [ ] Opening the dev server after this task shows the dark background and Inter font on the stub heading
- [ ] No hardcoded color hex values appear anywhere outside `tokens.css`

## Tests to Write

- [ ] **TC-068** — Visual design consistency check: after all components are built, confirm that computed styles on rendered elements reference the token values (not browser defaults). This test is authored here as a placeholder and executed fully in the polish pass task.
- [ ] **TC-069** — Column accent differentiation: each column's header border/accent color resolves to a distinct value matching the token for its status. Authored here, verified in task-011.

## Done When

- All acceptance criteria above are checked off
- All listed test cases are written and passing
- Existing test suite passes with no regressions
