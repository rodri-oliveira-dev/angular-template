> 🌐 Language: **English** | [Português (Brasil)](../pt-BR/quality/README.md)

# Code quality

The template separates static analysis from formatting:

- **ESLint** owns code-quality, Angular, TypeScript, and template rules.
- **Prettier** owns formatting.
- **Feature boundary check** prevents direct imports from one feature into another.
- **Frontend security check** rejects high-risk client-side patterns such as sanitizer bypasses and direct credential-prone browser storage access.

This avoids duplicate or conflicting style rules between the linter and formatter.

## Commands

Run lint and architecture guardrails:

```bash
npm run lint
npm run security:test
npm run security:audit
```

Apply safe ESLint fixes and rerun the architecture check:

```bash
npm run lint:fix
```

Format supported repository files:

```bash
npm run format
```

Verify formatting without changing files:

```bash
npm run format:check
```

## ESLint baseline

The flat config combines:

- ESLint recommended rules;
- typescript-eslint recommended rules;
- angular-eslint recommended TypeScript rules;
- angular-eslint recommended and accessibility template rules.

Component and directive selectors use the `app` prefix.

Stylistic formatting rules are intentionally not duplicated in ESLint. `eslint-config-prettier` is applied last so Prettier remains the single formatting authority.

## Feature import boundary

Files inside `src/app/features/<feature>/` may import:

- code from the same feature;
- `core/`;
- `shared/`;
- third-party packages.

They must not import implementation from another feature directly.

`npm run architecture:check` parses TypeScript imports and fails when a relative import crosses from one feature boundary into another.

If two features need the same abstraction, move the smallest reusable responsibility to `shared/` or `core/` instead of creating feature-to-feature coupling.

## Bundle budgets

Production build budgets remain enforced in `angular.json`:

| Budget              | Warning | Error |
| ------------------- | ------: | ----: |
| Initial bundle      |  500 kB |  1 MB |
| Any component style |    4 kB |  8 kB |

Budget changes should be explicit and justified in the pull request rather than raised automatically to make a build pass.

## Modern Web Guidance (optional)

[Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance) provides web-platform guidance for coding agents. It is a development aid, not a runtime dependency or a replacement for Angular, accessibility, security, or quality gates.

The root [AGENTS.md](../../AGENTS.md) defines the default Baseline target and is included in generated workspaces. Consumers may adapt the target to their supported browsers, with an explicit compatibility decision.

To opt in using Codex, follow the [official installation instructions](https://developer.chrome.com/docs/modern-web-guidance/get-started):

```bash
codex plugin marketplace add GoogleChrome/modern-web-guidance
codex plugin add modern-web-guidance@googlechrome
```

Installation is voluntary in the developer's agent environment. Review the publisher, version, and installation scope first; use an approved version for repeatable execution. No install is triggered by workspace generation, npm install, build, or CI.

For an advisory modernization audit, run the scanner from the workspace root with a reviewed, exact version of the CLI (replace `<version>`):

```bash
npx modern-web-guidance@<version> legacy-scan src --json
```

Inspect each result in context, verify browser support and any fallback, and propose focused changes only when they deliver measurable or functional benefit. The scan is not a compliance certificate or a blocking gate. Retain existing security boundaries and validate changes with the relevant lint, unit, build, and browser tests. Use runtime measurements for performance claims.

## Local quality gate

Before opening or approving a pull request, run:

```bash
npm run format:check
npm run lint
npm run build
npm test
```

Coverage and E2E remain available through `npm run test:coverage` and `npm run e2e`. The security gate can be executed with `npm run security:all`.
