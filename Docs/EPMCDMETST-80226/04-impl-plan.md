# EPMCDMETST-80226 — Implementation Plan

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-80226

## 1. Overview

### Objective
Align the `Button` component API and implementation to the Jira-defined contract, while improving accessibility (focus indication) and repository hygiene (remove UTF‑8 BOM) within `packages/button-component`.

### Problem statement / user impact
The current `button-component` types and implementation deviate from the Jira “ground truth” contract, limiting consumers from passing native button attributes, exposing forbidden props (`className`), requiring `label` instead of `children`, lacking the `danger` variant, and missing `isLoading` behavior. Additionally, UTF‑8 BOM artifacts can break tooling/parsers, and missing `:focus-visible` styles reduce accessibility.

### Success criteria (mapped to acceptance criteria)
- Types match the Jira contract (AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-9)
- Component forwards native attrs and supports loading state behavior/accessibility (AC-7, AC-8)
- A11y focus indication is visible via `:focus-visible` (AC-11)
- UTF‑8 BOM removed from impacted files in `packages/button-component` (AC-10)

## 2. Scope

### In scope
- Update `packages/button-component/src/components/Button/Button.types.ts` to export:
  ```ts
  interface ButtonProps extends Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'className'> {
    children: ReactNode;
    variant?: ButtonVariant; // includes 'danger'
    size?: ButtonSize;
    isLoading?: boolean;
  }
  ```
  - Use an **interface** (not type alias)
  - Ensure no `any` usage
  - Make `children` required
  - Remove `label` as a required prop (remove entirely or keep only optional/deprecated for compatibility)

- Update component implementation:
  - Spread supported native button attributes onto the rendered `<button>` via `{...rest}`
  - Ensure `className` is not accepted via `ButtonProps`
  - Implement `isLoading`:
    - when `true`, force `disabled={true}`
    - set accessible busy state (e.g., `aria-busy="true"`)
    - clicking must not trigger `onClick`

- Styling/a11y:
  - Add visible `:focus-visible` styling in `Button.module.css`

- Repo hygiene:
  - Remove UTF‑8 BOM from all impacted files under `packages/button-component` (source + config)

### Out of scope
- Adding new dependencies such as `@testing-library/user-event`
- Root workspace orchestration script changes

## 3. Acceptance Criteria (AC)

AC-1. `ButtonProps` is an interface and extends `Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'className'>`.

AC-2. `ButtonProps` contains no `any` types.

AC-3. `children: ReactNode` is required and rendered.

AC-4. `label` is not required (removed or optional/deprecated only).

AC-5. `variant` supports at minimum `primary | secondary | danger` and rendering supports it.

AC-6. `size` is a union type and affects rendered output.

AC-7. Native attrs forwarded via `{...rest}` (prove `type="submit"` and an aria attribute are forwarded).

AC-8. `isLoading === true` → disabled is `true`, `aria-busy="true"`, click does not trigger `onClick`.

AC-9. `className` cannot be passed via `ButtonProps` (TS blocks it).

AC-10. UTF‑8 BOM removed from impacted files under `packages/button-component`.

AC-11. Visible `:focus-visible` styling added to `Button.module.css`.

## 4. Assumptions & Dependencies

- The repo already contains a test framework (likely Jest + React Testing Library) used by other packages; we will follow existing patterns.
- `packages/button-component` exists and has a `Button` component with a `.types.ts` and `.module.css` file.
- The `danger` variant has an agreed CSS treatment or can be introduced consistently with existing variants.

Dependencies
- Any downstream usage of `label` / `className` might require consumer updates; contract mandates breaking changes for `className`.

## 5. Approach / Design

### Types
- Import `ButtonHTMLAttributes` from `react`.
- Export `ButtonProps` as interface extending `Omit<...,'className'>`.
- Ensure `children` is required.
- Ensure `variant` includes `danger` in `ButtonVariant` union.
- `size` union remains/created as `ButtonSize` and used to drive styling.

### Component
- Destructure `isLoading`, `variant`, `size`, `children` and collect native props as `...rest`.
- Render:
  - `<button {...rest} disabled={rest.disabled || isLoading} aria-busy={isLoading || undefined} ...>`
  - Ensure event handlers do not fire when loading (guard `onClick` or rely on disabled + test).

### Styling / A11y
- Add `:focus-visible` styles with clear contrast and outline/box-shadow.
- Ensure focus styles are not removed by existing rules.

### BOM removal
- Identify files in `packages/button-component` that include BOM and rewrite them without BOM.

## 6. Work Breakdown Structure (WBS)

| Task ID | Task | Owner (suggested) | AC mapping |
|---|---|---|---|
| T1 | Audit current `Button` types/implementation/styles and locate BOM-affected files | Dev | AC-10 |
| T2 | Refactor `Button.types.ts` to match contract (interface, omit className, required children, add danger, add isLoading) | Dev | AC-1,2,3,4,5,6,9 |
| T3 | Update Button component to forward native attrs, implement isLoading behavior/accessibility | Dev | AC-3,7,8 |
| T4 | Add `:focus-visible` styling to `Button.module.css` | Dev | AC-11 |
| T5 | Remove UTF‑8 BOM from impacted files in `packages/button-component` | Dev | AC-10 |
| T6 | Add/adjust tests for native attr forwarding, isLoading behavior, variant/size smoke | Dev/QA | AC-5,6,7,8 |
| T7 | Validate TS build and existing test suite for regression | Dev/QA | All |

## 7. Milestones & Estimates (rough)

- M1 (0.5–1 day): T1–T3 (types + component behavior)
- M2 (0.5 day): T4–T5 (focus-visible + BOM cleanup)
- M3 (0.5–1 day): T6–T7 (tests + regression)

Critical path: Contract types (T2) → component changes (T3) → tests/regression (T6–T7).

## 8. Risks & Mitigations

- **Breaking consumer changes** (removing `label` requirement, forbidding `className`) → communicate change; if needed keep `label?: string` deprecated for one release.
- **Variant styling mismatch** → reuse existing variant patterns; confirm design token usage before introducing new tokens.
- **BOM cleanup causing noisy diffs** → restrict to `packages/button-component` only; verify formatting unchanged.

## 9. Release / Rollout / Rollback

- Rollout: merge changes to base branch; release as next package version per repo’s release process.
- Rollback: revert PR or restore previous component/types; BOM removal is safe to keep even if feature reverts.

## 10. Definition of Done (DoD)

- [ ] All AC-1…AC-11 met
- [ ] Tests updated/added and passing in CI
- [ ] No new runtime dependencies added
- [ ] Code reviewed and approved
- [ ] Documentation updated if required for consumers (optional)

## 11. Traceability (AC → Tasks)

| Acceptance Criteria | Tasks |
|---|---|
| AC-1 | T2 |
| AC-2 | T2 |
| AC-3 | T2, T3 |
| AC-4 | T2 |
| AC-5 | T2, T3, T6 |
| AC-6 | T2, T3, T6 |
| AC-7 | T3, T6 |
| AC-8 | T3, T6 |
| AC-9 | T2 |
| AC-10 | T1, T5 |
| AC-11 | T4 |
