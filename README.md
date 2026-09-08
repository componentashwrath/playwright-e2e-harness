# Deterministic Browser Automation, Playwright & Cypress E2E Harnesses

Deterministic Browser Automation, Playwright & Cypress E2E Harnesses — curated by Component Ash Wrath (@componentashwrath) covering playwright, playwright-kit, cypress, testing.

- **Repository**: `componentashwrath/playwright-e2e-harness`
- **Skills**: 9 domain-native Agent Skills
- **Stacks**: Cypress / `cy.session`, `cy.intercept` Network Aliases, `data-cy` Selectors & Retryability (1), ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning (1), Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics (1), Python / `urllib.robotparser`, Per-Host Rate Limiting, Conditional `ETag` & HTML/JSON-LD Extraction (1), Python `unittest` / Contract-Driven, Deterministic & Boundary Testing (1), React 19 / TypeScript, Concurrent Transitions, Reducer State & Abortable Effects (1), TypeScript / Playwright Test Fixtures, Role-First Locators, Route Mocking & Traces (1), TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions (1), Vercel Platform / `@vercel/functions`, Fluid Compute, CDN Cache Headers & HMAC Webhooks (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add componentashwrath/playwright-e2e-harness
```

List available skills or install specific skills selectively:

```bash
npx skills add componentashwrath/playwright-e2e-harness --list
npx skills add componentashwrath/playwright-e2e-harness --skill playwright
npx skills add componentashwrath/playwright-e2e-harness --skill playwright --skill playwright-kit
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`playwright`](./skills/playwright/SKILL.md) | Playwright | Browser E2E & Automation | Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill playwright` |
| 2 | [`playwright-kit`](./skills/playwright-kit/SKILL.md) | Playwright Kit | Browser Automation & E2E Testing | TypeScript / Playwright Test Fixtures, Role-First Locators, Route Mocking & Traces | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill playwright-kit` |
| 3 | [`cypress`](./skills/cypress/SKILL.md) | Cypress | Browser E2E & Automation | Cypress / `cy.session`, `cy.intercept` Network Aliases, `data-cy` Selectors & Retryability | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill cypress` |
| 4 | [`testing`](./skills/testing/SKILL.md) | Testing | Software Architecture & Quality | Python `unittest` / Contract-Driven, Deterministic & Boundary Testing | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill testing` |
| 5 | [`scraping`](./skills/scraping/SKILL.md) | Scraping | Browser E2E & Automation | Python / `urllib.robotparser`, Per-Host Rate Limiting, Conditional `ETag` & HTML/JSON-LD Extraction | [`check-scraping.mjs`](./skills/scraping/scripts/check-scraping.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill scraping` |
| 6 | [`javascript`](./skills/javascript/SKILL.md) | JavaScript | Core Web Languages | ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill javascript` |
| 7 | [`react`](./skills/react/SKILL.md) | React | Frontend Frameworks | React 19 / TypeScript, Concurrent Transitions, Reducer State & Abortable Effects | [`check-react.mjs`](./skills/react/scripts/check-react.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill react` |
| 8 | [`vercel`](./skills/vercel/SKILL.md) | Vercel | Frontend Hosting & Platforms | Vercel Platform / `@vercel/functions`, Fluid Compute, CDN Cache Headers & HMAC Webhooks | [`check-vercel.mjs`](./skills/vercel/scripts/check-vercel.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill vercel` |
| 9 | [`typescript`](./skills/typescript/SKILL.md) | TypeScript | Core Web Languages | TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx skills add componentashwrath/playwright-e2e-harness --skill typescript` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`playwright`](./skills/playwright/SKILL.md) | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, deterministic `page.route` network mocking, web-first assertions, and zero-flake CI traces. | [Architecture](./skills/playwright/references/architecture-rules.md) · [Checklist](./skills/playwright/references/verification-checklist.md) |
| [`playwright-kit`](./skills/playwright-kit/SKILL.md) | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-first locators, deterministic `page.route` interception, and flake-free assertions. | [Architecture](./skills/playwright-kit/references/architecture-rules.md) · [Checklist](./skills/playwright-kit/references/verification-checklist.md) |
| [`cypress`](./skills/cypress/SKILL.md) | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request aliases, resilient `data-cy` selectors, and retryable assertions with zero static sleeps. | [Architecture](./skills/cypress/references/architecture-rules.md) · [Checklist](./skills/cypress/references/verification-checklist.md) |
| [`testing`](./skills/testing/SKILL.md) | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, boundary and invariant assertions, fast hermetic unit suites, and flake-free integration tests. | [Architecture](./skills/testing/references/architecture-rules.md) · [Checklist](./skills/testing/references/verification-checklist.md) |
| [`scraping`](./skills/scraping/SKILL.md) | Production web scraping and structured data extraction enforcing `robots.txt` compliance, per-host politeness throttling, conditional `If-None-Match` caching, bounded payload caps, and resilient HTML/JSON-LD parsing. | [Architecture](./skills/scraping/references/architecture-rules.md) · [Checklist](./skills/scraping/references/verification-checklist.md) |
| [`javascript`](./skills/javascript/SKILL.md) | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeouts, immutable `structuredClone` boundaries, and causal error chaining. | [Architecture](./skills/javascript/references/architecture-rules.md) · [Checklist](./skills/javascript/references/verification-checklist.md) |
| [`react`](./skills/react/SKILL.md) | Production React 19 component engineering using concurrent transitions, deferred filter values, discriminated reducer state, abort-safe data effects, ref-as-prop composition, and accessible live regions. | [Architecture](./skills/react/references/architecture-rules.md) · [Checklist](./skills/react/references/verification-checklist.md) |
| [`vercel`](./skills/vercel/SKILL.md) | Production Vercel deployment architecture covering `@vercel/functions` background `waitUntil` tasks, explicit `Vercel-CDN-Cache-Control` policies, regional function timeouts, and signed webhook handlers. | [Architecture](./skills/vercel/references/architecture-rules.md) · [Checklist](./skills/vercel/references/verification-checklist.md) |
| [`typescript`](./skills/typescript/SKILL.md) | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), branded domain IDs, discriminated `Result` types, and exhaustive switches. | [Architecture](./skills/typescript/references/architecture-rules.md) · [Checklist](./skills/typescript/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
playwright-e2e-harness/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── playwright/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-playwright.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/playwright/scripts/check-playwright.mjs
node skills/playwright/scripts/check-playwright.mjs --json --cwd .
node skills/playwright/scripts/check-playwright.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Component Ash Wrath. See [LICENSE](./LICENSE).
