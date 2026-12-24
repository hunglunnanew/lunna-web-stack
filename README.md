<div align="center">

# Lunna Web Stack V4

### Build smarter. Deploy leaner. Measure everything.

**A cost-aware, edge-first AI coding agent skill for building, auditing, optimizing and deploying modern websites.**

[English](README.md) · [Tiếng Việt](README.vi.md) · [Quick start](#quick-start) · [Skill](skills/lunna-web-stack/SKILL.md) · [Report an issue](https://github.com/hunglunnanew/lunna-web-stack/issues)

[![Version](https://img.shields.io/badge/version-V4-6366f1?style=flat-square)](skills/lunna-web-stack/SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/hunglunnanew/lunna-web-stack?style=flat-square&color=6366f1)](https://github.com/hunglunnanew/lunna-web-stack/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/hunglunnanew/lunna-web-stack?style=flat-square&color=6366f1)](https://github.com/hunglunnanew/lunna-web-stack/forks)
[![Validate skill](https://github.com/hunglunnanew/lunna-web-stack/actions/workflows/validate.yml/badge.svg)](https://github.com/hunglunnanew/lunna-web-stack/actions/workflows/validate.yml)

</div>

## What is Lunna Web Stack?

Lunna Web Stack is a reusable **Agent Skill** that gives AI coding assistants a structured engineering workflow for website development, architecture selection, cloud deployment, performance optimization, security and cost control.

Instead of installing every cloud service, the skill guides the agent toward the smallest architecture that satisfies the project's actual requirements. It is designed for Codex and Google Antigravity-style workflows, and can also be read directly as a structured instruction file.

## Why Lunna?

| Capability | What the agent is instructed to do |
| --- | --- |
| **Build and upgrade** | Inspect the existing codebase, preserve functionality and implement reversible changes. |
| **Choose an architecture** | Compare hosting, databases, caching, authentication and storage against project needs. |
| **Control costs** | Verify current pricing, free-tier eligibility, quotas and commercial-use restrictions. |
| **Improve performance** | Measure before and after; optimize bundles, caching, assets and API latency. |
| **Protect user data** | Validate authorization, secret handling, RLS and private-response caching. |
| **Deploy responsibly** | Test locally, deploy authorized previews first and document rollback steps. |

## Quick start

Clone the skill next to your existing website repository. Replace `my-website` with your project's actual directory.

### Codex — Windows PowerShell

```powershell
git clone https://github.com/hunglunnanew/lunna-web-stack.git
Set-Location .\my-website
New-Item -ItemType Directory -Force .agents/skills | Out-Null
Copy-Item -Recurse -Force ../lunna-web-stack/skills/lunna-web-stack .agents/skills/
```

### Codex — Linux / macOS

```bash
git clone https://github.com/hunglunnanew/lunna-web-stack.git
cd my-website
mkdir -p .agents/skills
cp -R ../lunna-web-stack/skills/lunna-web-stack .agents/skills/
```

### Google Antigravity

Copy the entire `skills/lunna-web-stack` directory, including its references, into `.agent/skills/` if that location is supported by your installed version. Otherwise, open [SKILL.md](skills/lunna-web-stack/SKILL.md) directly and ask your agent to follow it.

> Agent skill discovery and installation paths depend on the client version. This repository has not yet documented a verified end-to-end installation test on Codex or Antigravity.

For details, see the [installation guide](skills/lunna-web-stack/INSTALL.md).

## Try these prompts

### Build a new website

> Use the lunna-web-stack skill to build this website. Inspect requirements, select a cost-aware architecture, implement the application, run tests, and create setup and architecture documentation. Deploy an authorized preview if the required tools and accounts are available.

### Optimize an existing project

> Use lunna-web-stack to audit this repository. Preserve existing behavior, measure the baseline, improve performance and security, then report before-and-after results and remaining blockers.

### Compare hosting and backend services

> Use lunna-web-stack to evaluate Cloudflare, Vercel, Render, Supabase and relevant alternatives. Verify current official pricing and limits, explain the trade-offs, and recommend only the services this project actually needs.

## Adaptive cloud architecture

The skill provides a decision matrix, not a fixed stack.

| Workload | Candidate services and frameworks |
| --- | --- |
| Static websites and SPAs | React, Vite, Cloudflare static hosting |
| SSR and SEO-driven websites | Next.js, Vercel or Cloudflare Workers with a compatible adapter |
| APIs and backend workloads | Hono, Cloudflare Workers, existing backend, Render |
| Relational data and authentication | Supabase PostgreSQL, Supabase Auth |
| Independent lightweight edge data | Cloudflare D1 |
| Caching and rate limiting | HTTP/CDN cache, Upstash Redis when justified |
| File storage and media | Cloudflare R2, Supabase Storage, Cloudinary |
| Testing, CI/CD and monitoring | Playwright, Vitest, GitHub Actions, existing equivalents |

Service selection depends on actual requirements, verified eligibility, measurements and authorization. See the full [architecture decision matrix](skills/lunna-web-stack/references/architecture.md).

## Engineering workflow

```mermaid
flowchart TD
    A[Inspect repository] --> B[Measure baseline]
    B --> C[Choose minimal architecture]
    C --> D[Implement reversible changes]
    D --> E[Build, test and measure]
    E --> F{Authorized preview available?}
    F -->|Yes| G[Deploy and verify preview]
    F -->|No| H[Document manual steps]
    G --> I[Report evidence and rollback plan]
    H --> I
```

### Expected project handoff

The skill instructs the agent to produce these files in the **target project**, not in the skill repository itself:

| Deliverable | Purpose |
| --- | --- |
| `REPORT.md` | Evidence, performance comparison, risks, blockers and next steps |
| `SETUP.md` | Local setup and deployment instructions |
| `ARCHITECTURE.md` | Selected providers, decisions and trade-offs |
| `.env.example` | Sanitized environment variable template |

### Performance targets

| Metric | Target when applicable |
| --- | --- |
| Largest Contentful Paint (p75) | ≤ 2.5 s |
| Interaction to Next Paint (p75) | ≤ 200 ms |
| Cumulative Layout Shift (p75) | ≤ 0.1 |
| Lighthouse mobile score | ≥ 90 where realistic |

These are acceptance targets, not published benchmark results or guarantees. Read [acceptance and reporting](skills/lunna-web-stack/references/acceptance.md) for measurement and security checks.

## Safety and limitations

- The skill does not include credentials, accounts, paid subscriptions or pre-provisioned infrastructure.
- Free plans, quotas, regional availability and commercial-use terms must be reverified against official documentation.
- Provisioning and deployment require authorized provider access and compatible tools.
- No unapproved billing, destructive production changes or production DNS changes.
- Test results and deployment URLs must be reported only when verified.

## Repository layout

```text
lunna-web-stack/
├── README.md
├── README.vi.md
├── AGENTS.md
├── .github/workflows/validate.yml
└── skills/lunna-web-stack/
    ├── SKILL.md
    ├── INSTALL.md
    └── references/
        ├── architecture.md
        └── acceptance.md
```

## Contribute and share feedback

Have a reproducible bug, a provider-specific improvement or a real project case study? [Open an issue](https://github.com/hunglunnanew/lunna-web-stack/issues/new) with the agent version, expected behavior and sanitized evidence. Never include credentials or private data.

If Lunna Web Stack helps you, consider starring the repository so other developers can discover it.

<div align="center">

**Made by [hunglunnanew](https://github.com/hunglunnanew)**

[Explore the skill](skills/lunna-web-stack/SKILL.md) · [Read in Vietnamese](README.vi.md) · [GitHub issues](https://github.com/hunglunnanew/lunna-web-stack/issues)

</div>
