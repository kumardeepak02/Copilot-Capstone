# Copilot-Capstone

## TypeScript type-check

Run the TypeScript type-check for `task-search-ui`:

```sh
cd packages/task-search-ui
npm ci
npm run type-check
```

This runs `tsc -p tsconfig.json --noEmit` and will exit non-zero if any type errors are found.
