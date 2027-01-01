# playwright-e2e-harness — Workspace Agent Instructions

## Step 1 — Mandatory Workspace Baseline Check

Before generating, editing, or reviewing code in this workspace, run the bundled baseline verification script:

```console
node skills/playwright/scripts/check-playwright.mjs --json
```

If installed via `npx skills add componentashwrath/playwright-e2e-harness`, run:

```console
node .agents/skills/playwright/scripts/check-playwright.mjs --json
```
