# EPMCDMETST-81366 — Implementation Plan (Draft)

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-81366

## 1) Overview

### Objective
Add an explicit TypeScript compile verification step for `packages/task-search-ui` using `tsc --noEmit`, so merges can be gated on **0 TypeScript errors** and the team can consistently validate TypeScript correctness locally and in CI.

### Problem statement & user impact
Today the UI package relies on Jest + Testing Library tests, but there is no dedicated TypeScript compilation check. Type regressions (including implicit `any`) can slip through, increasing runtime risk and slowing delivery.

### In scope
- Add script(s) to run `tsc --noEmit` for `packages/task-search-ui`.
- Ensure the command returns non-zero on TypeScript errors.
- Ensure/enable `noImplicitAny: true` in the TS config used for the check (explicitly set if not present).
- Update documentation to explain how to run the type-check.

### Out of scope
- Broad refactors unrelated to making the type-check pass.
- Adding new linting/formatting rules.
- CI pipeline YAML changes (unless separately requested).

### Acceptance criteria (AC)
- **AC-1** Script exists to run TypeScript compile verification for `packages/task-search-ui` using `tsc --noEmit` (or equivalent).
- **AC-2** Script emits no build artifacts and succeeds when there are 0 TypeScript errors.
- **AC-3** Script exits non-zero and outputs TS errors when compilation fails.
- **AC-4** TypeScript configuration for this check enforces `noImplicitAny=true` (explicit or already present).
- **AC-5** Documentation updated describing how to run the TypeScript check and what it validates.

## 2) Assumptions & Dependencies
- Repository is `kumardeepak02/Copilot-Capstone`.
- Base branch is the repository default branch (`main`).
- `packages/task-search-ui/tsconfig.json` exists and is the intended TS config for compilation.
- Package manager: use the existing repo convention (TBD during implementation; do not introduce a new package manager).

## 3) Approach / High-level Design
1. Add a package script (preferred) and/or root-level script to execute TypeScript type-check:
   - Run from within `packages/task-search-ui`: `tsc -p tsconfig.json --noEmit`
2. Ensure TS config enforces `noImplicitAny: true`:
   - If already set, leave as-is.
   - If absent, add it explicitly.
3. Add docs entry in `README.md` (or existing docs location) explaining:
   - How to run the type-check
   - What success/failure looks like

## 4) Work Breakdown Structure (WBS)

### Dev tasks
1. **Discover existing scripts and TS config**
   - Inspect `package.json` (root + `packages/task-search-ui`) and `tsconfig.json`.
2. **Add type-check script**
   - Add `type-check` script to the most appropriate `package.json` (package-level preferred for targeted scope).
   - Ensure it runs `tsc -p tsconfig.json --noEmit` from within `packages/task-search-ui`.
3. **Enforce `noImplicitAny`**
   - Confirm `noImplicitAny` effective.
   - Update config only if required.
4. **Documentation update**
   - Add `TypeScript type-check` section with command(s) and expectations.

### QA tasks
- Verify script behavior:
  - Passes when types are correct.
  - Fails (non-zero) when a deliberate TS error is introduced.
  - Command (run from within `packages/task-search-ui`): `tsc -p tsconfig.json --noEmit`

### PM/TL tasks
- Confirm desired enforcement level (package-only vs monorepo-wide).
- Confirm DoD includes type-check script execution in CI (if CI exists).

## 5) Milestones & Rough Estimates
- Script + config verification: **0.5 day**
- Documentation update: **0.25 day**
- Validation / review: **0.25 day**

## 6) Risks & Mitigations
- **Risk:** Existing TS errors appear when running `tsc` for the first time.
  - **Mitigation:** Keep scope minimal—fix only issues required to make type-check pass in `task-search-ui`.
- **Risk:** Repo uses a different package manager and script conventions.
  - **Mitigation:** Follow existing repo scripts and lockfiles.

## 7) Communication Plan
- Daily async update in the team channel until PR merged.
- Tag reviewer(s) for quick turnaround.

## 8) Definition of Done (DoD)
- [x] Type-check script added and runnable locally.
- [x] `noImplicitAny` is enforced for `task-search-ui` compilation.
- [x] Docs updated.
- [x] PR opened with plan + test plan artifacts.

## 9) Traceability (AC ↔ Tasks)
| Acceptance Criteria | Implementation Tasks |
|---|---|
| AC-1 | WBS Dev Task #2 |
| AC-2 | WBS Dev Task #2 |
| AC-3 | WBS Dev Task #2 |
| AC-4 | WBS Dev Task #3 |
| AC-5 | WBS Dev Task #4 |
