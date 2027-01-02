# Playwright Tdd Debugging Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-componentashwrath%2Fplaywright-tdd-debugging-skills-0A66C2?logo=github)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/componentashwrath/playwright-tdd-debugging-skills)

Production-ready AI coding agent skills for **Playwright Tdd Debugging Skills** (`tdd`, `systematic-debugging`, `testing`, `cypress`, `jest`, `git`, `commit`, `documentation`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add componentashwrath/playwright-tdd-debugging-skills@tdd -y
node .agents/skills/tdd/scripts/check-tdd.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add componentashwrath/playwright-tdd-debugging-skills -y
node .agents/skills/tdd/scripts/check-tdd.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`tdd`](./skills/tdd/SKILL.md)** | Software Architecture & Quality | [`check-tdd.mjs`](./skills/tdd/scripts/check-tdd.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@tdd -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 2 | **[`systematic-debugging`](./skills/systematic-debugging/SKILL.md)** | Software Architecture & Quality | [`check-systematic-debugging.mjs`](./skills/systematic-debugging/scripts/check-systematic-debugging.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@systematic-debugging -y` | Systematic root-cause debugging methodology combining evidence-first timeline correlation, deterministic minimal re... |
| 3 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@testing -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 4 | **[`cypress`](./skills/cypress/SKILL.md)** | Browser E2E & Automation | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@cypress -y` | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request a... |
| 5 | **[`jest`](./skills/jest/SKILL.md)** | Software Architecture & Quality | [`check-jest.mjs`](./skills/jest/scripts/check-jest.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@jest -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 6 | **[`git`](./skills/git/SKILL.md)** | Version Control | [`check-git.mjs`](./skills/git/scripts/check-git.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@git -y` | Production Git version-control discipline covering atomic commit hygiene, safe rebase/merge recovery via reflog, GP... |
| 7 | **[`commit`](./skills/commit/SKILL.md)** | Version Control | [`check-commit.mjs`](./skills/commit/scripts/check-commit.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@commit -y` | Production Git version-control discipline covering atomic commit hygiene, safe rebase/merge recovery via reflog, GP... |
| 8 | **[`documentation`](./skills/documentation/SKILL.md)** | Docs And Knowledge Workspaces | [`check-documentation.mjs`](./skills/documentation/scripts/check-documentation.mjs) | `npx -y skills add componentashwrath/playwright-tdd-debugging-skills@documentation -y` | Production technical documentation engineering built on Diataxis separation (tutorials, how-to guides, reference, e... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/tdd/scripts/check-tdd.mjs --json
node skills/tdd/scripts/check-tdd.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
