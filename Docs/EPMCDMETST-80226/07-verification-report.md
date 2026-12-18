# EPMCDMETST-80226 — Test Plan / Verification Report (Draft)

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-80226

## 1. Test Strategy

### Goals
Verify the `Button` component API and behavior match the Jira contract:
- Contract-aligned TypeScript types
- Native button attributes forwarding
- `isLoading` behavior and accessible busy indication
- `danger` variant and `size` behavior
- Visible `:focus-visible` styling
- UTF‑8 BOM removed from impacted files within `packages/button-component`

### Test levels
- **Type-level / build validation**: `tsc` compilation and (if available) type assertion tests.
- **Component unit tests**: render `<Button />` and assert DOM props/classes.
- **Regression**: run existing test suites in CI/local.

### Environments
- Local dev + CI pipeline.

### Entry criteria
- Changes compiled locally (or in CI) and button-component package builds.

### Exit criteria
- All test cases in Section 3 pass.
- AC mapping satisfied (Section 4).

## 2. Test Data

- Simple children strings: `"Save"`, `"Delete"`
- Attributes: `type="submit"`, `aria-label="Save"`, `data-testid="btn"`

## 3. Executable Test Plan (Test Cases)

> Note: Names are suggestions; align to repo’s existing test naming conventions.

### TC-1: Types extend native attrs and omit className
- **Purpose**: Validate contract typing.
- **Steps**:
  1. Attempt to use `<Button type="submit" name="x" value="y" aria-label="Save">Save</Button>`.
  2. Attempt to pass `className="foo"`.
- **Expected**:
  - Native attrs compile.
  - `className` produces TypeScript error.
- **Covers**: AC-1, AC-7, AC-9

### TC-2: children required; label not required
- **Steps**:
  1. Attempt to render `<Button />` without children.
  2. Attempt to render `<Button>Save</Button>` without `label`.
- **Expected**:
  - Missing children fails type-check.
  - `label` is not required.
- **Covers**: AC-3, AC-4

### TC-3: Forwards native attributes to <button>
- **Steps**:
  1. Render `<Button type="submit" aria-label="Save">Save</Button>`.
  2. Query rendered `<button>`.
- **Expected**:
  - `<button>` has `type="submit"`.
  - `<button>` has `aria-label="Save"`.
- **Covers**: AC-7

### TC-4: isLoading disables and sets aria-busy; prevents click
- **Steps**:
  1. Render `<Button isLoading onClick={mockFn}>Save</Button>`.
  2. Assert `disabled === true`.
  3. Assert `aria-busy === "true"`.
  4. Click button.
- **Expected**:
  - `mockFn` not called.
- **Covers**: AC-8

### TC-5: variant includes danger
- **Steps**:
  1. Render `<Button variant="danger">Delete</Button>`.
- **Expected**:
  - Renders successfully.
  - Danger styling hook is applied (className internal / data-attr / style per implementation).
- **Covers**: AC-5

### TC-6: size affects rendered output
- **Steps**:
  1. Render `<Button size="sm">Save</Button>` and `<Button size="lg">Save</Button>`.
- **Expected**:
  - Distinct size styling hooks applied.
- **Covers**: AC-6

### TC-7: focus-visible styling present
- **Steps**:
  1. Keyboard-focus the button (tab).
  2. Verify focus ring/outline visible.
- **Expected**:
  - Visible focus indication meets WCAG guidance.
- **Covers**: AC-11

### TC-8: UTF-8 BOM removed
- **Steps**:
  1. Scan files under `packages/button-component` for BOM (`\ufeff`) in CI or locally.
  2. Run TypeScript build / lint.
- **Expected**:
  - No BOM found.
  - Tooling parses files successfully.
- **Covers**: AC-10

## 4. Traceability (AC → Test Cases)

| Acceptance Criteria | Test Cases |
|---|---|
| AC-1 | TC-1 |
| AC-2 | TC-1 (and code review / build validation) |
| AC-3 | TC-2 |
| AC-4 | TC-2 |
| AC-5 | TC-5 |
| AC-6 | TC-6 |
| AC-7 | TC-1, TC-3 |
| AC-8 | TC-4 |
| AC-9 | TC-1 |
| AC-10 | TC-8 |
| AC-11 | TC-7 |

## 5. Reporting

- Record results in the PR description and/or attach screenshots for focus-visible verification.
- CI logs serve as evidence for build/test execution.
