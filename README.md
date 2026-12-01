<div align="center">

# Georgy Pevchikh

### Full-Stack Engineer

I design products and build them into working systems myself — from research and interface to data models, permissions, integrations, tests and deployment. Visual designer by training, full-stack engineer by practice.

[![Upwork](https://img.shields.io/badge/Upwork-Profile-14A800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01c6b4199075060eea)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/georgy-pevchikh-b84967406/)
[![X](https://img.shields.io/badge/X-@georgypevchikh-111111?style=for-the-badge&logo=x)](https://x.com/georgypevchikh)

</div>

## What I build

My background is in visual design, but my work spans the complete product system. I define the problem, model the workflow, design the interface and data boundary, integrate managed services, and build a delivery process that keeps decisions and implementation traceable.

| Product engineering | Backend and automation | Product systems |
|---|---|---|
| React, Next.js, TypeScript, React Native, Expo | Supabase, PostgreSQL, Auth, RLS, SQL, APIs, webhooks, n8n | Product discovery, UX architecture, data modeling, roles, permissions, design systems |

## Flagship work

### Personal OS — a memory layer for AI agents

*Own project · May 2026 – present · public repository since November 2026*

<a href="https://github.com/georgypevchikh/personal-os">
  <img src="https://raw.githubusercontent.com/georgypevchikh/personal-os/main/docs/img/vault-graph.png" alt="The real Personal OS vault in Obsidian's graph view, labels hidden" />
</a>

The system I work inside every day. Every Claude Code session I start, in any project, opens with the same memory: what is true now, what was decided and why, what went wrong last time. It started as a small learning vault and grew one real failure at a time.

- **Plain Markdown + git** underneath, a **Python CLI (`pos`)** on top — standard library only, 36 tests including end-to-end runs through real git hooks, CI on GitHub Actions.
- **Block graph** of 14 owners and 61 dependency edges, validated on every commit; a **failure-mode catalog** of the AI assistant's own mistakes, each with a prevention rule.
- **Deterministic health check**, a measured **cold-start token budget**, and a **privacy gate** that kept the private vault out of this public repo.
- **Empty starter vault** anyone can open in Obsidian — as a zip or a template repository.

[Repository](https://github.com/georgypevchikh/personal-os) · [One-page overview](https://georgypevchikh.github.io/personal-os/) · [Case studies](https://github.com/georgypevchikh/personal-os/blob/main/docs/case-studies.md) · [Starter vault](https://github.com/georgypevchikh/personal-os-starter)

### Restamenu Console — executable multi-tenant proof

*Own product · February 2026 – November 2026*

<a href="https://github.com/georgypevchikh/restamenu-console-demo">
  <img src="https://raw.githubusercontent.com/georgypevchikh/restamenu-console-demo/main/docs/images/proof-purchase-orders.png" alt="Restamenu purchase orders — priced by the tax engine, approved with OTP, synced to Xero" />
</a>

A public restaurant operations console, extended into a full billing & supplier-sync back office. It proves that tenant isolation lives in Postgres — and that a billing and accounting workflow can be built signed, idempotent and database-enforced end to end.

- **Next.js 16 + React 19 + TypeScript strict** on Vercel; **Supabase Auth + Postgres Row-Level Security** across two live tenants, with read- and write-side isolation tests.
- **Stripe subscription billing** (test mode): signed, idempotent webhooks, an event-ordering guard, and entitlements granted/revoked by a database trigger.
- **Xero accounting sync** (demo company) over **OAuth 2.0**: encrypted tokens, refresh rotation, and a fenced, idempotent bill push with paginated import.
- **Versioned tax engine**, **OTP-gated approvals** (Twilio SMS/WhatsApp), **server-side PDF**, and a **transactional outbox** with retry (delivered to Telegram via n8n during the July 2026 runs; the n8n host is currently offline).
- **Nine Supabase Edge Functions** (Deno), **29 SQL migrations**, and **186 + 30 tests** green in GitHub Actions.
- Everything financial runs in **sandbox/test** — a deployed demo, not a production billing operator.
- Product discovery with 3 restaurants in Vilnius; a test build of the private mobile app was piloted by one bar team to count bar stock.

[Live demo](https://restamenu-console-demo.vercel.app) · [Technical case study](https://github.com/georgypevchikh/restamenu-console-demo) · [CI](https://github.com/georgypevchikh/restamenu-console-demo/actions)

### StuffSycle — research-to-shipped marketplace

*Bachelor project · September 2025 – June 2026*

<a href="https://github.com/georgypevchikh/stuff-sycle-case-study">
  <img src="https://raw.githubusercontent.com/georgypevchikh/stuff-sycle-case-study/main/assets/screenshots/catalog.jpg" alt="StuffSycle university marketplace catalog" />
</a>

A peer-to-peer marketplace for a university community, built independently from the research question through product strategy, UX/UI, application architecture, backend integration and public deployment.

- React 18, TypeScript, Vite, React Router and Tailwind CSS.
- Supabase Auth, PostgreSQL (RLS) and Storage; guests can browse the catalog.
- Catalog, search, filters, listings, profiles, support and administration; item-linked messaging and reviews prototyped on demo data.
- **43-page bachelor project**, research with 30+ participants, graded with the highest mark.

[Live product](https://stuff-sycle-web-4.vercel.app/catalog) · [Product + engineering case study](https://github.com/georgypevchikh/stuff-sycle-case-study) · [Bachelor project](https://github.com/georgypevchikh/stuff-sycle-case-study/blob/main/docs/StuffSycle-bachelor-project.pdf)

## Engineering principles

- Product decisions before framework decisions.
- Database permissions before client-side assumptions.
- Migrations and code in version control; runtime secrets outside Git.
- Implemented, planned and exploratory work are labeled separately.
- Managed infrastructure first when it reduces surface area without weakening the data model.
- Every public claim should have an artifact behind it.
- A green local command is not finished until CI and the deployed result agree.

## All public repositories

This section is generated daily from the GitHub API. New public repositories appear automatically; the workflow commits only when repository metadata changes.

<!-- PUBLIC-REPOS:START -->
<!-- Generated by scripts/update_public_projects.py. Do not edit this block manually. -->
| Repository | What it demonstrates | Stack / topics | Links |
|---|---|---|---|
| **[restamenu-console-demo](https://github.com/georgypevchikh/restamenu-console-demo)** | Multi-tenant restaurant ops + billing demo — Next.js, Supabase RLS, Stripe (test), Xero OAuth, Deno Edge Functions, versioned tax engine, OTP approvals, transactional outbox → n8n → Telegram. Deployed, sandbox/test. | TypeScript · edge functions · multi tenant · n8n · nextjs | [Repository](https://github.com/georgypevchikh/restamenu-console-demo) · [Live](https://restamenu-console-demo.vercel.app) |
| **[stuff-sycle-case-study](https://github.com/georgypevchikh/stuff-sycle-case-study)** | Research-to-shipped university marketplace (bachelor project, highest mark) — product strategy, UX/UI, React, Supabase. Deployed; catalog runs on demo data. | case study · marketplace · product design · react | [Repository](https://github.com/georgypevchikh/stuff-sycle-case-study) · [Live](https://stuff-sycle-web-4.vercel.app/) |
| **[personal-os](https://github.com/georgypevchikh/personal-os)** | A local-first memory layer for AI agents: plain Markdown + git, a small CLI, a starter kit anyone can install. | Python · ai agents · claude code · cli · local first | [Repository](https://github.com/georgypevchikh/personal-os) |
| **[signalwatch](https://github.com/georgypevchikh/signalwatch)** | Hacker News tech-signal monitor (ran Jul–Sep 2026, now paused): deterministic pre-filter → OpenAI Structured Outputs → Postgres → Telegram/Discord via authenticated n8n webhook. | TypeScript · automation · hacker news · n8n · nextjs | [Repository](https://github.com/georgypevchikh/signalwatch) · [Live](https://signalwatch-one.vercel.app) |
<!-- PUBLIC-REPOS:END -->

## Availability

Open to full-time full-stack engineering roles in Vilnius or remote (EU), and to scoped product builds, AI-generated prototype productionization, React/Next.js/Supabase work, workflow automation, architecture and codebase audits, and long-term product engineering partnerships.

<div align="center">

[Upwork](https://www.upwork.com/freelancers/~01c6b4199075060eea) · [LinkedIn](https://www.linkedin.com/in/georgy-pevchikh-b84967406/) · [X](https://x.com/georgypevchikh)

</div>
