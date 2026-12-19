# Jira Story
https://jiraeu.epam.com/browse/EPMCDMETST-81354

# EPMCDMETST-81354 — Test Plan (Draft)

## 1. Test strategy
Primary validation via **unit tests** for the reusable Button component.

### Test levels
- **Unit tests (required):** verify DOM indicator and interaction blocking.
- **Regression (unit):** ensure existing click behavior is unchanged when not loading.

### Test types
- Functional (indicator rendering, disabled semantics)
- Negative/interaction prevention (clicks do not invoke `onClick`)
- Regression (non-loading click invokes exactly once)

## 2. Test environment & data
- Local + CI unit test execution.
- No special test data required.

## 3. Entry / exit criteria
**Entry criteria:**
- Button component location identified.
- Test framework configured and runnable.

**Exit criteria:**
- All tests below pass locally and in CI.
- Coverage demonstrates AC-2..AC-6 behaviors.

## 4. Test cases (executable)
> Note: Exact selectors depend on implementation (e.g., indicator text `Loading…`).

### TC-1 — Indicator visible (AC-2)
- **Given** Button rendered with `isLoading=true`
- **When** component is rendered
- **Then** a visible loading indicator exists in the DOM (e.g., contains `Loading…`).

### TC-2 — Click blocked while loading (AC-3)
- **Given** Button with `isLoading=true` and `onClick=mockFn`
- **When** user clicks the button
- **Then** `mockFn` is **not** called.

### TC-3 — Disabled semantics while loading (AC-4)
- **Given** Button rendered with `isLoading=true`
- **When** component is rendered
- **Then** `aria-disabled="true"` is present.
- **And** if underlying element is a `<button>`, `disabled` attribute is set.

### TC-4 — Non-loading click regression (AC-6)
- **Given** Button with `isLoading=false` and `onClick=mockFn`
- **When** user clicks once
- **Then** `mockFn` is called exactly once.

### TC-5 — Disabled prop compatibility (supporting regression)
- **Given** Button with `disabled=true` and `isLoading=false`
- **When** user clicks
- **Then** `onClick` is not called.
- **And** `aria-disabled` / `disabled` semantics match existing behavior.

## 5. Traceability (AC ↔ tests)
| AC | Description | Tests |
|---|---|---|
| AC-2 | Indicator rendered when loading | TC-1 |
| AC-3 | Click does not invoke `onClick` when loading | TC-2 |
| AC-4 | `disabled` and `aria-disabled` set when loading | TC-3 |
| AC-5 | Unit tests cover AC-2..AC-4 | TC-1..TC-3 |
| AC-6 | Regression: when not loading, click fires once | TC-4 |
