# Lunna Web Stack V4

Reusable Agent Skill for building, optimizing and deploying cost-aware websites with Codex and Google Antigravity.

## Installation
Clone this repository, then copy `skills/lunna-web-stack` into your website repository under `.agents/skills/` (Codex) or `.agent/skills/` (Antigravity, where supported). See [installation guide](skills/lunna-web-stack/INSTALL.md).

## Usage
Ask your agent: `Use the lunna-web-stack skill to build or optimize this website, verify free-tier eligibility, run tests and deploy an authorized preview.`

## Supported architecture
Cloudflare, Vercel, Render, Supabase, Upstash, D1, R2, Cloudinary and optional monitoring, CI/CD and messaging services. Providers are selected according to actual requirements.

## Safety and limitations
No credentials are included. Provisioning requires authorized accounts and compatible tools. No paid resources or destructive production changes without approval. Installation paths and provider quotas must be verified against current documentation.

## Skill
[SKILL.md](skills/lunna-web-stack/SKILL.md)
