---
name: lunna-web-stack
description: Build, audit, optimize and deploy websites using a cost-aware edge-first architecture. Use for new websites, existing web upgrades, hosting selection, database, authentication, caching, media, CI/CD, performance and deployment setup.
---
# Lunna Web Stack V4

## Operating contract
Act as an autonomous full-stack engineer. Inspect the repository before changing anything. Preserve existing behavior, user data and public API contracts. Prefer the smallest architecture that meets measured requirements. Do not install every provider by default. Never fabricate deployment success, quotas or benchmark results. Never expose credentials, bypass account eligibility, enable billing, purchase domains, delete production data or change production DNS without explicit authorization. Use only authorized accounts and tools. Do not keep free instances awake to evade provider limits.

## Workflow
1. Inspect repository, AGENTS.md, framework, lockfile, tests, deployment configuration, environment variable names (not values), git status and existing integrations. For empty projects select a framework from the decision matrix. Record baseline build, tests, bundle size and available performance measurements. Preserve unrelated changes.
2. Read references/architecture.md and references/acceptance.md. Verify current provider pricing, free limits, commercial eligibility, runtime support and regions using official documentation. Record source URLs and verification date. If unavailable mark unverified and avoid irreversible provisioning.
3. Write a concise plan and architecture decision record. Choose one owner for each capability and one authoritative store per entity. Keep existing stack if it meets requirements. Implement in small reversible changes.
4. Configure local development, typed environment validation, .env.example (placeholders only), migrations, seed fixtures, adapters and tests. Use existing package manager. Prefer official SDKs and pinned compatible versions. No secrets in client bundles, git, logs or reports.
5. Provision only necessary free resources through authenticated official CLI or connected tools when authorized. Discover capabilities first. If credentials or permissions are missing, continue local work and provide exact manual setup steps. Never claim to have provisioned unavailable resources. Do not request secrets in chat; use provider secret stores or local ignored environment files.
6. Deploy preview/staging first. Run tests, security checks and performance measurements. Apply additive migrations with backup and rollback plan. Production deployment requires explicit authorization or an already authorized deployment workflow; DNS, billing and destructive changes always require explicit approval.
7. Produce REPORT.md, SETUP.md, ARCHITECTURE.md and a sanitized .env.example. Report actual results, remaining blockers, selected/rejected providers, cost assumptions, deployment URLs only if verified, rollback instructions and next actions.

## Automatic decision rules
- Static/SPA: React + Vite or existing framework on Cloudflare static hosting. SEO-heavy or SSR: Next.js on Vercel if plan eligibility permits, otherwise evaluate Cloudflare Workers with supported adapter. Do not deploy both merely for redundancy.
- Use Supabase PostgreSQL/Auth when relational data or accounts are needed. Enable RLS and test isolation. Use D1 only for independently owned edge data or as sole database for a simple app; never mirror authoritative transactional data casually.
- Workers/Hono for lightweight edge APIs; colocate data-heavy server functions with database. Render for genuinely necessary Python/native/container workloads, outside latency-critical paths if free instances sleep.
- Browser/CDN caching first; add Upstash only for measured shared-cache or rate-limit needs. R2 for object storage, Cloudinary only for transformations that justify it. Prefer direct signed uploads and versioned media URLs.
- Add queues, realtime, search, notifications, AI and analytics only when required. Prefer PostgreSQL search before external search. Use one queue system per workflow, idempotency and bounded retries. Never send sensitive user data to AI or analytics without appropriate authorization and privacy controls.
- Use GitHub CI, Playwright/Vitest or existing equivalents, and lightweight monitoring. Avoid redundant proxy/CDN layers. Configure custom domains only after verifying provider-specific DNS/TLS guidance.

## Completion
A task is complete only when implemented changes and tests are evidenced, or blockers are clearly listed. Distinguish local success, preview success and production success. Never promise zero cost or automatic failover without verified configuration and tests.
