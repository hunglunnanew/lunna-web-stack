# Architecture decision matrix

| Capability | Default | Alternative / activation condition |
|---|---|---|
| Hosting | Cloudflare static hosting for SPA; Vercel for eligible Next.js | Netlify only if specific features or tested recovery justify it |
| DNS/TLS | Cloudflare DNS | DNS-only for origins where proxy is unsupported or redundant |
| API | Existing backend or Hono Workers | Vercel regional functions for DB-heavy SSR; Render for Python/native dependencies |
| Relational data | Supabase PostgreSQL | D1 for independent lightweight SQLite workloads |
| Auth | Supabase Auth | Existing secure identity provider |
| Cache | HTTP cache + client query cache | Upstash Redis after measuring hit rate and latency; KV for eventual-consistency config |
| Files | R2 or existing storage | Supabase Storage for tightly integrated private ACLs |
| Media | Pre-generated responsive WebP/AVIF | Cloudinary for dynamic transformations |
| Async | One queue with durable job status | Cloudflare Queues or QStash after verifying availability |
| Realtime | Supabase Realtime | Durable Objects for stateful rooms when justified |
| Search | PostgreSQL FTS/trigram | Dedicated search only after evidence |
| Email/push | Resend / FCM | Only when product requires it |
| AI | Server-side provider adapter | Gateway and fallback only when needed; quotas and privacy checked |
| Monitoring | Sentry + uptime check | OpenTelemetry/Grafana for deeper diagnostics |
| CI/CD | GitHub Actions | Existing equivalent |

## Routing
Use direct browser-to-CDN for public immutable assets. For authenticated requests, use same-origin API where practical. Avoid routing every request through Cloudflare Workers, Vercel and Render. Choose compute/database regions based on measured latency from Vietnam and supported regions. Test p50/p95, cold and warm requests. Keep Redis close to compute; bypass it when it increases latency. Never cache private responses publicly. Use cache keys scoped to authorization where needed, TTL and explicit invalidation.

## Reliability
Use timeouts, exponential backoff with jitter, circuit breakers and idempotency keys for writes. Never blindly retry payments or other non-idempotent operations. Use transactional outbox where atomic DB/event consistency is needed. Return accepted job status only after durable persistence. Separate staging and production credentials. Use versioned releases, additive migrations and tested restoration. Failover is optional, must preserve data consistency and must be tested; do not silently switch authoritative databases.

## Free-tier guardrails
Verify official pricing and account eligibility before provisioning. Vercel Hobby has historically been restricted to personal non-commercial use; verify current terms. Some free services sleep, pause, require billing details or charge overages. Prefer hard caps where supported; otherwise alert and disable optional workloads before quota exhaustion. A budget alert is not a hard spending cap. Never evade provider quotas. Use synthetic fixtures in staging.

## Official documentation starting points
- https://developers.cloudflare.com/
- https://vercel.com/docs and https://vercel.com/pricing
- https://render.com/docs and https://render.com/pricing
- https://supabase.com/docs and https://supabase.com/pricing
- https://upstash.com/docs and https://upstash.com/pricing
- https://cloudinary.com/documentation and https://cloudinary.com/pricing
- https://docs.github.com/actions
