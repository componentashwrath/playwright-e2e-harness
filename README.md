# Playwright Tdd Debugging Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-componentashwrath%2Fplaywright-tdd-debugging-skills-0A66C2?logo=github)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)

Production-ready AI coding agent skills for **Playwright Tdd Debugging Skills** (`playwright`, `playwright-kit`, `javascript`, `testing`, `tdd`, `systematic-debugging`, `cypress`, `jest`, `git`, `commit`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add componentashwrath/playwright-tdd-debugging-skills@playwright -y
node .agents/skills/playwright/scripts/check-playwright.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add componentashwrath/playwright-tdd-debugging-skills -y
node .agents/skills/playwright/scripts/check-playwright.mjs --json
```

## Included Skills (10)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@playwright -y` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 2 | **[`playwright-kit`](./skills/playwright-kit/SKILL.md)** | Browser Automation & E2E Testing | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@playwright-kit -y` | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-... |
| 3 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@javascript -y` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 4 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@testing -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 5 | **[`tdd`](./skills/tdd/SKILL.md)** | Software Architecture & Quality | [`check-tdd.mjs`](./skills/tdd/scripts/check-tdd.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@tdd -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 6 | **[`systematic-debugging`](./skills/systematic-debugging/SKILL.md)** | Software Architecture & Quality | [`check-systematic-debugging.mjs`](./skills/systematic-debugging/scripts/check-systematic-debugging.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@systematic-debugging -y` | Systematic root-cause debugging methodology combining evidence-first timeline correlation, deterministic minimal re... |
| 7 | **[`cypress`](./skills/cypress/SKILL.md)** | Browser E2E & Automation | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@cypress -y` | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request a... |
| 8 | **[`jest`](./skills/jest/SKILL.md)** | Software Architecture & Quality | [`check-jest.mjs`](./skills/jest/scripts/check-jest.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@jest -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 9 | **[`git`](./skills/git/SKILL.md)** | Version Control | [`check-git.mjs`](./skills/git/scripts/check-git.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@git -y` | Production Git version-control discipline covering atomic commit hygiene, safe rebase/merge recovery via reflog, GP... |
| 10 | **[`commit`](./skills/commit/SKILL.md)** | Version Control | [`check-commit.mjs`](./skills/commit/scripts/check-commit.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@commit -y` | Production Git version-control discipline covering atomic commit hygiene, safe rebase/merge recovery via reflog, GP... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/playwright/scripts/check-playwright.mjs --json
node skills/playwright/scripts/check-playwright.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
