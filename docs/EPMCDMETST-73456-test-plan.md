# EPMCDMETST-73456 — Test Plan
Story link: https://jiraeu.epam.com/browse/EPMCDMETST-73456

## 1) Test strategy
### Test levels
- **Unit tests (primary):** Validate rendering, click behavior, disabled/loading logic, and accessibility attributes.
- **Integration (light):** Not required beyond unit tests; component is self-contained.
- **Regression:** Run existing UI test suite to ensure no breakage.

### Test types
- Functional positive tests
- Negative tests (click prevented)
- Accessibility-focused tests (Enhancement_2)

### Environments
- Local dev and CI test runner (Jest/Vitest + jsdom).

### Entry criteria
- Button component and types added.
- Test runner configured and passing baseline.

### Exit criteria
- All test cases pass.
- Coverage of each AC confirmed via traceability table.
- `tsc --noEmit` passes with 0 errors.

## 2) Test cases (executable outline)
> Tooling: `@testing-library/react` (+ user-event if already present; otherwise use `fireEvent`).

### TC-01 (AC-01) — Renders button with children
- **Given** `Button` rendered with `children="Click Me"`
- **When** querying by role `button`
- **Then** it exists and has text `Click Me`

### TC-02 (AC-02) — Click triggers handler once
- **Given** `onClick` mock and enabled button
- **When** user clicks
- **Then** handler called exactly 1 time

### TC-03 (AC-03) — Disabled blocks click and sets attributes
- **Given** `disabled={true}` and `onClick` mock
- **When** user clicks
- **Then** `onClick` not called
- **And** element has `disabled` attribute
- **And** element has `aria-disabled="true"`

### TC-04 (AC-04) — Loading shows indicator and blocks click
- **Given** `isLoading={true}` and `onClick` mock
- **When** rendered
- **Then** loading indicator is visible (by text/testid/role, per implementation)
- **And** click does not call handler
- **And** button is effectively disabled (native `disabled` and/or `aria-disabled="true"`)

### TC-05 (AC-01/04) — Loading + children coexist
- **Given** `isLoading={true}` and children content
- **When** rendered
- **Then** children still present or replaced per spec (document expected behavior in test)

### TC-06 (Enhancement_2) — Keyboard activation (Enter)
- **Given** enabled button with `onClick` mock
- **When** it receives focus and Enter key is pressed
- **Then** handler called

### TC-07 (Enhancement_2) — Keyboard activation (Space)
- **Given** enabled button with `onClick` mock
- **When** it receives focus and Space key is pressed
- **Then** handler called

### TC-08 (Enhancement_2) — `aria-label` passthrough
- **Given** `aria-label="Save"`
- **When** rendered
- **Then** underlying button has attribute `aria-label="Save"`

### TC-09 (AC-05) — TypeScript compile gate
- **Given** strict TS config
- **When** running `tsc --noEmit`
- **Then** 0 errors
- **And** confirm no `any` in Button component/types (code review gate)

## 3) Traceability (AC → test cases)
| AC | Test cases |
|---|---|
| AC-01 | TC-01, TC-05 |
| AC-02 | TC-02 |
| AC-03 | TC-03 |
| AC-04 | TC-04, TC-05 |
| AC-05 | TC-09 |
| Enhancement_2 | TC-06, TC-07, TC-08 |

## 4) Reporting expectations
- Attach test results to PR checks (CI) or provide local run output in PR comment if CI not configured.
- Any deviations (e.g., Tailwind not available) must be documented in the PR.
