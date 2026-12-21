# EPMCDMETST-81366 — Test Plan (Draft)

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-81366

## 1) Testing Strategy

### Test levels
- **Unit/Script-level validation:** Validate the new `type-check` script execution and exit codes.
- **Config validation:** Validate that the TypeScript config used by the script enforces `noImplicitAny`.
- **Regression (light):** Ensure existing test commands (Jest) still work and scripts do not conflict.

### Test types
- Functional: script runs and returns expected status.
- Negative: deliberate TS error causes failure.
- Non-functional: ensure no emitted artifacts.

### Environments
- Local developer machine
- CI (if/when wired): same command should run headlessly.

### Entry criteria
- Dependencies installed.
- `typescript` available in the scope where script runs.

### Exit criteria
- All AC-mapped tests pass.
- Script is documented and repeatable.

## 2) Executable Test Cases (mapped to AC)

### TC-1: Script exists and is runnable
- **Maps to:** AC-1
- **Steps:**
  1. Run the documented command (e.g., `npm run type-check` at the intended scope).
- **Expected:** Command invokes `tsc --noEmit` (or equivalent) for `packages/task-search-ui`.

### TC-2: No emit artifacts
- **Maps to:** AC-2
- **Steps:**
  1. Delete any existing TS build outputs (if any).
  2. Run the type-check script.
  3. Inspect repo for new `.js` outputs under `packages/task-search-ui`.
- **Expected:** No new `.js`/`.d.ts` files are generated; command exits 0 when no TS errors.

### TC-3: Failure behavior / non-zero exit
- **Maps to:** AC-3
- **Steps:**
  1. Introduce a deliberate TS type error in a local working copy (do not commit).
  2. Run the type-check script.
- **Expected:** Command exits non-zero and prints TS error details.

### TC-4: noImplicitAny enforcement
- **Maps to:** AC-4
- **Steps:**
  1. Confirm `noImplicitAny` is set in the tsconfig used by the script (or inherited).
  2. Introduce an implicit `any` (e.g., untyped function param) locally.
  3. Run the type-check script.
- **Expected:** Compilation fails with an implicit any-related error.

### TC-5: Documentation verification
- **Maps to:** AC-5
- **Steps:**
  1. Open updated documentation.
  2. Follow steps exactly to run type-check.
- **Expected:** Docs accurately reflect command location and expected outcomes.

## 3) Traceability (AC ↔ Tests)
| Acceptance Criteria | Test Cases |
|---|---|
| AC-1 | TC-1 |
| AC-2 | TC-2 |
| AC-3 | TC-3 |
| AC-4 | TC-4 |
| AC-5 | TC-5 |
