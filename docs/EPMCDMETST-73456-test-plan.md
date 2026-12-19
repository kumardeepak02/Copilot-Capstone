# JIRA: https://jiraeu.epam.com/browse/EPMCDMETST-73456

# Test Plan — EPMCDMETST-73456 — Reusable Button component

## 1) Test Strategy
### Test levels
- **Unit tests (primary):** Validate rendering, click handling, disabled/loading suppression, and accessibility attributes.
- **Integration (light):** Validate Button can be imported/used in an existing component within the UI package (optional, if quick).
- **Regression:** Run existing UI package test suite to ensure no breakage.

### Test types
- Functional
- Negative (click suppressed when disabled/loading)
- Accessibility attribute assertions (`aria-disabled`, `aria-busy`)

### Environments
- Local developer machine
- CI (if present) for running Jest + TypeScript compile

### Entry / Exit criteria
- **Entry:** Component compiles; test runner configured.
- **Exit:** All AC-mapped tests passing; `tsc --noEmit` passes with 0 errors.

## 2) Test Cases (Executable)
> Framework: `@testing-library/react` + existing Jest/Vitest setup as used in repo.

### TC-01 (AC-01): Render children text
**Steps**
1. Render `<Button>Click Me</Button>`
2. Query for role `button` and text `Click Me`
**Expected**
- A semantic `<button>` exists with visible text `Click Me`

### TC-02 (AC-02): Click calls handler once
**Steps**
1. Create `const onClick = jest.fn()` (or `vi.fn()` depending on repo)
2. Render `<Button onClick={onClick}>Click</Button>`
3. `userEvent.click(button)` (or `fireEvent.click` if user-event not available)
**Expected**
- `onClick` called exactly 1 time

### TC-03 (AC-03): Disabled state suppresses click + attributes
**Steps**
1. Render `<Button disabled onClick={onClick}>Click</Button>`
2. Click the button
**Expected**
- Button has attribute `disabled`
- Button has `aria-disabled="true"`
- `onClick` is not called

### TC-04 (AC-04 + Enhancement_1): Loading state shows indicator + suppresses click + aria-busy
**Steps**
1. Render `<Button isLoading onClick={onClick}>Click</Button>`
2. Assert loading indicator exists (e.g., `getByTestId('button-spinner')` or role/status)
3. Click the button
**Expected**
- Loading indicator is present
- Button is disabled (via `disabled` attr or effective suppression)
- `aria-busy="true"`
- `onClick` not called

### TC-05 (AC-05): TypeScript compile verification
**Steps**
1. From `packages/task-search-ui` (or repo root as configured), run `tsc --noEmit`
**Expected**
- Exit code 0
- No `any` usage introduced in Button implementation

## 3) Regression Checklist
- Run full UI package test suite (`npm test` or equivalent)
- Validate no exports are broken if Button is added to barrel

## 4) Traceability (AC → Tests)
| AC | Test cases |
|---|---|
| AC-01 | TC-01 |
| AC-02 | TC-02 |
| AC-03 | TC-03 |
| AC-04 | TC-04 |
| AC-05 | TC-05 |
