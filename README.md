# Playwright Tdd Debugging Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-componentashwrath%2Fplaywright-tdd-debugging-skills-0A66C2?logo=github)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)

Production-ready AI coding agent skills for **Playwright Tdd Debugging Skills** (`commit`, `cypress`, `documentation`, `git`, `javascript`, `jest`, `playwright`, `playwright-kit`, `react`, `scraping`, `systematic-debugging`, `tdd`, `testing`, `typescript`, `vercel`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add componentashwrath/playwright-tdd-debugging-skills@commit -y
node .agents/skills/commit/scripts/check-commit.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add componentashwrath/playwright-tdd-debugging-skills -y
node .agents/skills/commit/scripts/check-commit.mjs --json
```

## Included Skills (15)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`commit`](./skills/commit/SKILL.md)** | Version Control | [`check-commit.mjs`](./skills/commit/scripts/check-commit.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@commit -y` | Production Git version-control discipline covering atomic commit hygiene, safe rebase/merge recovery via reflog, GP... |
| 2 | **[`cypress`](./skills/cypress/SKILL.md)** | Browser E2E & Automation | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@cypress -y` | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request a... |
| 3 | **[`documentation`](./skills/documentation/SKILL.md)** | Docs And Knowledge Workspaces | [`check-documentation.mjs`](./skills/documentation/scripts/check-documentation.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@documentation -y` | Production technical documentation engineering built on Diataxis separation (tutorials, how-to guides, reference, e... |
| 4 | **[`git`](./skills/git/SKILL.md)** | Version Control | [`check-git.mjs`](./skills/git/scripts/check-git.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@git -y` | Production Git version-control discipline covering atomic commit hygiene, safe rebase/merge recovery via reflog, GP... |
| 5 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@javascript -y` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 6 | **[`jest`](./skills/jest/SKILL.md)** | Software Architecture & Quality | [`check-jest.mjs`](./skills/jest/scripts/check-jest.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@jest -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 7 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@playwright -y` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 8 | **[`playwright-kit`](./skills/playwright-kit/SKILL.md)** | Browser Automation & E2E Testing | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@playwright-kit -y` | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-... |
| 9 | **[`react`](./skills/react/SKILL.md)** | Frontend Frameworks | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@react -y` | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reduc... |
| 10 | **[`scraping`](./skills/scraping/SKILL.md)** | Browser E2E & Automation | [`check-scraping.mjs`](./skills/scraping/scripts/check-scraping.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@scraping -y` | Production web scraping and structured data extraction enforcing `robots.txt` compliance, per-host politeness throt... |
| 11 | **[`systematic-debugging`](./skills/systematic-debugging/SKILL.md)** | Software Architecture & Quality | [`check-systematic-debugging.mjs`](./skills/systematic-debugging/scripts/check-systematic-debugging.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@systematic-debugging -y` | Systematic root-cause debugging methodology combining evidence-first timeline correlation, deterministic minimal re... |
| 12 | **[`tdd`](./skills/tdd/SKILL.md)** | Software Architecture & Quality | [`check-tdd.mjs`](./skills/tdd/scripts/check-tdd.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@tdd -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 13 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@testing -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 14 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@typescript -y` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |
| 15 | **[`vercel`](./skills/vercel/SKILL.md)** | Frontend Hosting & Platforms | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@vercel -y` | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Verc... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/commit/scripts/check-commit.mjs --json
node skills/commit/scripts/check-commit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
