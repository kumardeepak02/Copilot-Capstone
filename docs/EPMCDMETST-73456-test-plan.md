# JIRA Story
- https://jiraeu.epam.com/browse/EPMCDMETST-73456

# Created Draft Test Plan

## 1) Testing strategy
### Scope
Validate the reusable `Button` component behavior, accessibility attributes, and styling hooks (`variant`, `size`) per AC-01..AC-06.

### Test levels
- **Unit/Component tests (primary):** `@testing-library/react`
- **Type-check gate:** `tsc --noEmit`
- **Regression (light):** ensure no existing component tests break.

### Test types
- Functional (rendering/click)
- Negative (disabled/loading prevents click)
- Accessibility checks (disabled/aria-disabled, aria-label passthrough)
- Styling hooks validation (class presence for variant/size)

### Environments
- Local dev machine
- CI (if configured) running tests + `tsc --noEmit`

### Entry criteria
- Button component + types compiled locally.
- Test runner configured for `packages/task-search-ui` (or equivalent package location).

### Exit criteria
- All tests passing.
- `tsc --noEmit` passes with 0 errors.
- Coverage of each AC demonstrated by at least one test.

## 2) Test cases (executable outline)
> Naming convention: TC-XX maps to ACs.

### TC-01 Render semantic button and children
- **Maps to:** AC-01
- **Steps:** render `<Button>Click Me</Button>`
- **Asserts:**
  - `getByRole('button', { name: /click me/i })` exists
  - tagName is `BUTTON`

### TC-02 Click triggers handler exactly once
- **Maps to:** AC-02
- **Steps:** render with `onClick={mock}`; user click
- **Asserts:** handler called `1` time

### TC-03 Disabled state sets attributes and blocks click
- **Maps to:** AC-03
- **Steps:** render `disabled={true}` and `onClick={mock}`; click
- **Asserts:**
  - element has `disabled` attribute
  - element has `aria-disabled="true"`
  - handler not called

### TC-04 Loading state shows indicator and blocks click
- **Maps to:** AC-04
- **Steps:** render `isLoading={true}` and `onClick={mock}`; click
- **Asserts:**
  - `getByTestId('button-spinner')` exists (or agreed indicator)
  - element disabled and `aria-disabled="true"`
  - handler not called

### TC-05 Variant applies expected styling hook
- **Maps to:** AC-06
- **Steps:** render with `variant="primary"`, then `secondary`, then `danger`
- **Asserts:** expected class token(s) present (e.g., contains `btn-primary` or Tailwind tokens chosen)

### TC-06 Size applies expected styling hook
- **Maps to:** AC-06
- **Steps:** render with `size="sm"`, `md`, `lg`
- **Asserts:** expected class token(s) present per mapping

### TC-07 ARIA passthrough
- **Maps to:** AC-03/AC-04 (a11y constraint)
- **Steps:** render with `aria-label="Save"` when children is an icon/element
- **Asserts:** `getByRole('button', { name: /save/i })` exists

### TC-08 TypeScript compile verification
- **Maps to:** AC-05
- **Steps:** run `tsc --noEmit`
- **Asserts:** zero errors, no `any` usage in Button component/types

## 3) Traceability (AC → test cases)
| Acceptance Criteria | Test Cases |
|---|---|
| AC-01 | TC-01 |
| AC-02 | TC-02 |
| AC-03 | TC-03, TC-07 |
| AC-04 | TC-04 |
| AC-05 | TC-08 |
| AC-06 | TC-05, TC-06 |

## 4) Reporting
- Attach test run output (CI link or local logs) to the implementation PR.
- Record any deviations (e.g., class naming differences) as PR notes and update tests accordingly.
