# EPMCDMETST-80226 — Implementation Plan (Draft)

## 1. Overview
**Objective**
Align the Button component API and implementation to the Jira contract:
- children-first props (required `children: ReactNode`)
- supports native button attributes via `ButtonHTMLAttributes<HTMLButtonElement>`
- omit `className` from public props
- add `danger` variant
- add `isLoading` behavior
Also: remove UTF‑8 BOM from impacted files and add visible `:focus-visible` styles.

**Note (docs-only in this repository)**
This repository (`kumardeepak02/codemie-capstone`) currently does not contain `packages/button-component` (as observed from the repository tree available via the configured datasource). Therefore, this PR delivers **planning artifacts only**. Implementation should be executed in the repository that contains the Button component.

## 2. Scope
### In-scope
1. Types/contract update (as specified in Jira)
2. Component implementation update (native attrs forwarding, loading behavior)
3. Styling / accessibility: add visible `:focus-visible`
4. Repo hygiene: remove UTF‑8 BOM from impacted files under `packages/button-component`
5. Update/add tests for behavior and contract

### Out of scope
- Adding new runtime libs (e.g., `@testing-library/user-event`)
- Workspace root orchestration changes

## 3. Acceptance Criteria (AC)
- **AC-1** `ButtonProps` is an **interface** and extends `Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'className'>`.
- **AC-2** `ButtonProps` contains **no `any`**.
- **AC-3** `children: ReactNode` is **required**.
- **AC-4** `label` is **removed entirely**.
- **AC-5** `variant` union includes `danger`.
- **AC-6** `size` remains a union type and affects output.
- **AC-7** Native attrs forwarded via `{...rest}` onto `<button>`; prove `type="submit"` and `aria-*` are preserved.
- **AC-8** `isLoading=true` sets `disabled=true` and exposes accessible busy state (e.g. `aria-busy="true"`); click does not fire `onClick`.
- **AC-9** `className` not accepted by `ButtonProps` (TS blocks it).
- **AC-10** UTF‑8 BOM removed from impacted files under `packages/button-component`.
- **AC-11** Visible `:focus-visible` styling added in `Button.module.css`.

## 4. Approach / Architecture (high-level)
### 4.1 Types
Refactor `packages/button-component/src/components/Button/Button.types.ts`:
```ts
interface ButtonProps extends Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'className'> {
  children: ReactNode;
  variant?: ButtonVariant; // includes 'danger'
  size?: ButtonSize;
  isLoading?: boolean;
}
```
- Ensure `children` is required
- Remove `label`
- Ensure `className` cannot be passed

### 4.2 Component
- Destructure props: `{ children, isLoading, disabled, ...rest }`
- Render `<button {...rest} disabled={isLoading ? true : disabled} aria-busy={isLoading ? true : undefined}>...`.
- Ensure `onClick` is not executed while loading (guard).

### 4.3 Styles
Add `:focus-visible` style in `Button.module.css`:
- visible outline
- sufficient contrast
- no reliance on color-only if possible

### 4.4 UTF-8 BOM removal
- Identify files containing `\ufeff` and remove BOM.
- Verify build/test tooling continues to parse TS/JSON correctly.

## 5. Work Breakdown Structure (WBS)
| Task ID | Task | Owner (suggested) | Maps to AC |
|---|---|---|---|
| T1 | Update `ButtonProps` contract + variants/sizes typings | Dev | AC-1,2,3,4,5,6,9 |
| T2 | Update Button component to forward native attrs and implement `isLoading` | Dev | AC-3,7,8 |
| T3 | Add `:focus-visible` styles | Dev | AC-11 |
| T4 | Remove UTF‑8 BOM from impacted files | Dev | AC-10 |
| T5 | Add/update tests for attrs + loading | QA/Dev | AC-7,8 |
| T6 | Regression sanity checks (variants, sizes, focus) | QA | AC-5,6,11 |

## 6. Milestones / Estimates
- M1 Contract/type changes (T1): 0.5 day
- M2 Component + styles (T2–T3): 0.5–1 day
- M3 Tests + BOM cleanup (T4–T6): 0.5–1 day

## 7. Risks & Mitigations
- **Breaking change** (removal of `label`, disallow `className`) — Mitigate via changelog/upgrade note in PR; consider a major/minor release depending on versioning policy.
- **A11y regressions** — Mitigate via tests for aria attributes and manual keyboard navigation verification.
- **BOM removal** might touch multiple files — keep diffs minimal and validate build/test.

## 8. Release / Rollout / Rollback
- Rollout: ship as a versioned package release once merged in the correct repository.
- Rollback: revert the commit(s) or release a patch that restores previous prop surface if critical.

## 9. Definition of Done (DoD)
- All AC met (AC-1..AC-11)
- TypeScript build passes; no `any` introduced
- Unit tests green; new tests added for attrs + loading
- BOM removed from impacted files and verified via tooling
- `:focus-visible` visible with keyboard navigation

## 10. Traceability (AC → Tasks)
| AC | Tasks |
|---|---|
| AC-1 | T1 |
| AC-2 | T1 |
| AC-3 | T1, T2 |
| AC-4 | T1, T2 |
| AC-5 | T1, T2 |
| AC-6 | T1, T2 |
| AC-7 | T2, T5 |
| AC-8 | T2, T5 |
| AC-9 | T1 |
| AC-10 | T4 |
| AC-11 | T3, T6 |
