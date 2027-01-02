# Playwright E2e Harness

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-componentashwrath%2Fplaywright-e2e-harness-0A66C2?logo=github)](https://skills.sh/componentashwrath/playwright-e2e-harness)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/componentashwrath/playwright-e2e-harness)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/componentashwrath/playwright-e2e-harness)

Production-ready AI coding agent skills for **Playwright E2e Harness** (`playwright`, `playwright-kit`, `cypress`, `testing`, `scraping`, `javascript`, `react`, `vercel`, `typescript`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add componentashwrath/playwright-e2e-harness@playwright -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add componentashwrath/playwright-e2e-harness -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json
npx -y skills add componentashwrath/playwright-e2e-harness --skill playwright --skill playwright-kit -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@playwright -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 2 | **[`playwright-kit`](./skills/playwright-kit/SKILL.md)** | Browser Automation & E2E Testing | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@playwright-kit -y && node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json` | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-... |
| 3 | **[`cypress`](./skills/cypress/SKILL.md)** | Browser E2E & Automation | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@cypress -y && node .agents/skills/cypress/scripts/check-cypress.mjs --json` | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request a... |
| 4 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@testing -y && node .agents/skills/testing/scripts/check-testing.mjs --json` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 5 | **[`scraping`](./skills/scraping/SKILL.md)** | Browser E2E & Automation | [`check-scraping.mjs`](./skills/scraping/scripts/check-scraping.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@scraping -y && node .agents/skills/scraping/scripts/check-scraping.mjs --json` | Production web scraping and structured data extraction enforcing `robots.txt` compliance, per-host politeness throt... |
| 6 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@javascript -y && node .agents/skills/javascript/scripts/check-javascript.mjs --json` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 7 | **[`react`](./skills/react/SKILL.md)** | Frontend Frameworks | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@react -y && node .agents/skills/react/scripts/check-react.mjs --json` | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reduc... |
| 8 | **[`vercel`](./skills/vercel/SKILL.md)** | Frontend Hosting & Platforms | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@vercel -y && node .agents/skills/vercel/scripts/check-vercel.mjs --json` | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Verc... |
| 9 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add componentashwrath/playwright-e2e-harness@typescript -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/playwright/scripts/check-playwright.mjs --json
node skills/playwright/scripts/check-playwright.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
