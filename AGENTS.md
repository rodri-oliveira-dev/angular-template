# Agent instructions

This project's Baseline target is Baseline Widely available.

## Project conventions

- Read [Contributing](CONTRIBUTING.md), [Architecture](docs/architecture/README.md), [Security](docs/security/README.md), and [Code quality](docs/quality/README.md) before making changes that affect those areas.
- Follow the existing Angular standalone APIs, strict TypeScript, feature-first boundaries, and same-origin BFF model.
- Preserve security guardrails, coverage thresholds, and bundle budgets. Do not weaken them to make a change pass.

## Modern web platform

- Consult Modern Web Guidance when available for changes involving HTML, CSS, browser APIs, accessibility, or web performance. Otherwise consult authoritative browser and Angular documentation; do not install tooling without approval.
- Prefer semantic HTML, native platform features, and progressive enhancement when they fit the requirements and Angular's conventions. Avoid unnecessary dependencies and imperative workarounds.
- Verify feature compatibility against Baseline Widely available and the project's actual browser support requirements. Baseline is guidance for feature interoperability, not a replacement for Angular's browser support policy.
- For features outside the agreed target, require an appropriate fallback or a documented and approved compatibility decision. Do not enable volatile features or origin trials without explicit approval.
- Preserve keyboard navigation, focus management, accessible names, form semantics, and reduced-motion preferences. Prefer native semantics over custom ARIA widgets when suitable.
- Do not bypass Angular sanitization, CSP, XSRF protections, or the existing restrictions on client-side secrets, cookies, and storage.
- Treat legacy-scan findings as advisory. Verify each finding in context and avoid syntax-only churn or broad automatic refactors. Do not claim improvements without evidence.

## Validation

- Run the relevant existing formatting, lint, security, unit, build, and browser checks. For projects with E2E enabled, cover changed user flows with the existing browser suite; otherwise document the verification performed.
- For compatibility-sensitive changes, verify the affected browser engines when practical and disclose any untested target. Do not infer cross-browser compatibility from Chromium tests alone.
- Use runtime measurements when claiming improvements to LCP, INP, CLS, or other performance metrics.
- Document intentional changes to compatibility, security boundaries, dependencies, or budgets in the pull request.

See [Modern Web Guidance setup and advisory scanning](docs/quality/README.md#modern-web-guidance-optional) for opt-in installation. No agent plugin is required to install, build, test, or run the application.
