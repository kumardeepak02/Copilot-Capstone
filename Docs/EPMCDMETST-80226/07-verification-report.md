# EPMCDMETST-80226 — Test Plan & Verification Report (Draft)

## 1. Purpose
Define an executable test plan to validate that the Button component meets the Jira contract requirements:
- contract/type surface
- native attribute forwarding
- `danger` variant
- `isLoading` behavior
- focus-visible accessibility styling
- UTF‑8 BOM removal hygiene

**Note (docs-only in this repository):** This repo does not currently include `packages/button-component`, so this document is intended to be executed in the repository where the Button component lives.

## 2. Test scope
### In scope
- Unit tests for props/behavior
- Type-level checks (compile-time)
- Basic accessibility checks related to focus-visible and aria attributes
- Sanity regression for existing variants/sizes

### Out of scope
- Adding new libs (e.g., `@testing-library/user-event`)
- Full cross-browser matrix (unless mandated by product)

## 3. Test environments
- Local dev environment
- CI pipeline (unit tests + build)
- Optional: Storybook/demo environment if available for manual focus-visible verification

## 4. Test data / setup
- None beyond rendering the component with representative props.

## 5. Test levels and cases

### 5.1 Type/Contract verification (compile-time)
**TC-1 (AC-1, AC-9):** `ButtonProps` extends native button attributes but rejects `className`.
- Steps: attempt to pass `type`, `name`, `aria-label`, `data-testid` (should compile); attempt to pass `className` (should fail).
- Expected: native attrs accepted; `className` rejected.

**TC-2 (AC-2):** No `any` types in `Button.types.ts`.
- Steps: run `tsc` and ensure no implicit any warnings; code review scan for `any`.
- Expected: no `any` used.

**TC-3 (AC-3, AC-4):** `children` required; `label` removed.
- Steps: compile sample usage missing `children` (should fail). Search for `label` prop usage and verify it’s removed/updated.
- Expected: `children` required; `label` not present.

### 5.2 Unit tests (runtime)
**TC-4 (AC-7):** Forwards `type="submit"`.
- Render `<Button type="submit">Save</Button>`
- Assert rendered element has `type="submit"`.

**TC-5 (AC-7):** Forwards a11y attrs.
- Render `<Button aria-label="Save">Save</Button>`
- Assert rendered element has `aria-label="Save"`.

**TC-6 (AC-8):** `isLoading` disables and sets busy state.
- Render `<Button isLoading onClick=mock>Save</Button>`
- Assert `disabled === true`
- Assert `aria-busy === "true"` (or truthy depending on implementation)

**TC-7 (AC-8):** Click does not fire `onClick` while loading.
- Simulate click on rendered button.
- Assert mock not called.

**TC-8 (AC-5):** `danger` variant styling/class applied.
- Render `<Button variant="danger">Delete</Button>`
- Assert expected className/token mapping applied.

**TC-9 (AC-6):** Size affects output.
- Render `<Button size="sm">Small</Button>` (or existing supported size)
- Assert expected className/token mapping applied.

### 5.3 Accessibility/manual checks
**TC-10 (AC-11):** Keyboard focus shows visible `:focus-visible` indicator.
- Steps: Tab to the button in a browser.
- Expected: visible outline/ring is present and distinguishable.

### 5.4 Hygiene checks
**TC-11 (AC-10):** UTF‑8 BOM removed from impacted files.
- Steps: search for BOM marker; confirm git diff shows only BOM removal where applicable.
- Expected: no BOM remains; tooling parses files.

## 6. Entry / Exit criteria
**Entry**
- Base branch build/tests pass.

**Exit**
- All test cases TC-1..TC-11 pass.
- AC coverage complete.

## 7. Traceability (AC → Test Cases)
| AC | Test cases |
|---|---|
| AC-1 | TC-1 |
| AC-2 | TC-2 |
| AC-3 | TC-3 |
| AC-4 | TC-3 |
| AC-5 | TC-8 |
| AC-6 | TC-9 |
| AC-7 | TC-4, TC-5 |
| AC-8 | TC-6, TC-7 |
| AC-9 | TC-1 |
| AC-10 | TC-11 |
| AC-11 | TC-10 |
