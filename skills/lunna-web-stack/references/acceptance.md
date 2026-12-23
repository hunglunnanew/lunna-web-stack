# Acceptance and reporting

## Performance budgets (targets, not guarantees)
Measure before and after with identical conditions, representative pages, mobile throttling and preferably real-user data. Target p75 LCP <= 2.5s (stretch 1.8s), INP <= 200ms (stretch 100ms), CLS <= 0.1 (stretch 0.05). Lighthouse mobile >= 90 where realistic; report lab vs field separately. Aim initial compressed JS <= 150KB for simple routes; document exceptions. Measure API p50/p95 and cold starts; compare direct and cached paths. Do not invent INP from Lighthouse lab data. Use responsive images, lazy loading below fold, reserved image dimensions, route splitting, minimal third-party scripts and reduced-motion support.

## Required checks
- Build, lint, typecheck and relevant unit/integration/E2E tests; preserve existing features.
- Auth, authorization, RLS cross-user isolation, input validation, upload limits, CSRF/CORS as applicable, secure cookies, CSP, rate limits and dependency/secret checks.
- Responsive layout, keyboard navigation, accessible labels and contrast; test slow networks and failure states.
- Verify no secrets or private data in public cache, telemetry, browser bundle or repo.
- Test migrations on staging, backup restore, rollback and queue retry/idempotency when relevant.
- Check quota and cost estimates per provider; identify billing prerequisites and commercial restrictions.
- Verify preview URL and health endpoint if deployed. Never mark skipped tests passed.

## REPORT.md format
1. Summary and status (local / preview / production).
2. Baseline vs final metrics, test commands and evidence; mark unavailable measurements.
3. Architecture and provider decisions, including rejected services.
4. Files changed and migration details.
5. Free-tier assumptions, official links, date verified and risks.
6. Security checks, rollback, backup and remaining issues.
7. Manual steps and exact environment variable names (no values).
