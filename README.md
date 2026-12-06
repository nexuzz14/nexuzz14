<div align="center">

<a href="https://nabilcf.my.id">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=%24+neofetch+--user+nexuzz14;%24+role+%E2%86%92+Backend-Oriented+Full+Stack+Developer;%24+stack+%E2%86%92+Laravel+%7C+Node.js+%7C+NestJS+%7C+Next.js;%24+status+%E2%86%92+Open+to+Remote+Engineering+Roles" alt="Terminal Typing SVG" />
</a>

[![Portfolio](https://img.shields.io/badge/Portfolio-nabilcf.my.id-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://nabilcf.my.id)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mnabilcf-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mnabilcf/)
[![Email](https://img.shields.io/badge/Email-mnabilcf14@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mnabilcf14@gmail.com)
![Profile Views](https://komarev.com/ghpvc/?username=nexuzz14&color=38BDF8&style=for-the-badge&label=VIEWS)

</div>

```text
    _   __ _       nexuzz14@semarang
   / | / /| |      ────────────────────────────────────────────────────────
  /  |/ / | |      Name:     Muhammad Nabil Cahya Firdaus
 / /|  /  | |___   Role:     Backend-Oriented Full Stack Developer
/_/ |_/   |_____|  Current:  Web Developer Intern (Remote) @ CV DBKLIK Indonesia
                   Contrib:  Backend Engineer @ Xolvon.com (ID: XOL-DEV-2026-003)
                   Edu:      B.S. Informatics Engineering @ UNNES
                   Certs:    BNSP Junior Programmer · Google Cybersecurity
                   Testing:  PHPUnit · Playwright · pgTAP · Vitest
```

---

### Interactive System Architectures *(Click to Expand & Zoom Diagrams)*

<details>
<summary><b>1. LendLoop — Bidirectional HMAC-SHA256 & Idempotent n8n Pipeline</b> · <code>Next.js · Clerk · Convex · n8n</code></summary>
<br />

```mermaid
flowchart LR
    UI[Next.js + Clerk Auth] -->|JWT + Role Claims| CX[Convex RBAC Functions]
    CX -->|Signed POST + HMAC-SHA256| N8N[n8n Request Notification]
    CRON[n8n Daily Overdue Cron] -->|Signed GET /overdue-loans| CX
    CRON -->|Signed POST + Idempotency Key| CX
    N8N -.->|On Failure| ERR[n8n Error Handler]
    CRON -.->|On Failure| ERR
```

- **Data Minimization**: Public board exposes `name` + `category` only (zero owner PII).
- **Security**: Server-side RBAC in Convex, `±300s` replay protection, constant-time signature verify, and `by_idempotency_key` deduplication.
- **Repo**: [github.com/nexuzz14/lendloop](https://github.com/nexuzz14/lendloop)

</details>

<details>
<summary><b>2. CV DBKLIK Omnichannel Portal — Marketplace APIs & Background Queues</b> · <code>Laravel · MySQL · Horizon</code></summary>
<br />

```mermaid
flowchart LR
    SHP[Shopee & TikTok Shop Open APIs] <-->|HMAC-SHA256 + Cursor Pagination| JOB[Laravel Horizon Queue Jobs]
    JOB -->|Rate-Limit & Retry Handling| DB[(MySQL + Cache)]
    DB -->|Sanctum + RBAC| UI[Blade + AJAX Back-Office]
```

- Automated scheduled sync for campaign, ads, and performance metrics with query optimization and automated feature tests.

</details>

<details>
<summary><b>3. Orbit — Offline-First Cross-Platform Sync</b> · <code>Flutter · Next.js · Supabase · pgTAP</code></summary>
<br />

```mermaid
flowchart LR
    MOB[Flutter Mobile + Drift SQLite] <-->|Bidirectional Sync| SUPA[(Supabase PostgreSQL + RLS)]
    WEB[Next.js Web App] <-->|Authenticated Queries| SUPA
    PGTAP[pgTAP Database Tests] -.->|Verifies RLS & Invariants| SUPA
```

- **Repo**: [github.com/nexuzz14/orbit](https://github.com/nexuzz14/orbit)

</details>

<details>
<summary><b>4. Xolvon Platform, BLU Transport CRM & POS BakeBliss</b> · <code>NestJS · Laravel 13 · React 19</code></summary>
<br />

- **[Xolvon Platform](https://xolvon.com/verify)** (`XOL-DEV-2026-003`): NestJS/TypeScript REST API, `JWT/Argon2`, rate limiting, Cloudflare D1/R2 presigned uploads, & Playwright E2E.
- **BLU Transport CRM**: Migrated legacy PHP Native CRM/TMS into Laravel 13 with PHPUnit regression & state-parity tests.
- **[POS BakeBliss](https://github.com/nexuzz14/pos-bakebliss)**: Live React 19 + Supabase PWA POS handling **951+ real transactions**, analytics, Excel export, & Web Bluetooth printing.

</details>

---

### Bento Overview

<table>
<tr>
<td width="50%" valign="top">

**Now Building & Exploring**
- 🏢 **CV DBKLIK Indonesia** — Laravel marketplace integrations & background queues
- ⚡ **Automation & AI** — n8n workflows, Agentic AI harnesses, & LLM APIs
- 🧪 **Reliability First** — PHPUnit, Playwright, pgTAP, & Vitest

</td>
<td width="50%" valign="top">

**Core Stack**
<div align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,nodejs,nestjs,express,ts,js,react,nextjs,flutter,dart,tailwind,mysql,postgres,sqlite,supabase,cloudflare,docker,git,postman,vitest&perline=7" alt="Tech Stack Icons" />
</div>

</td>
</tr>
</table>

---

### Live GitHub Metrics & Contribution Snake

<div align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nexuzz14&theme=tokyonight" alt="Profile Details" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nexuzz14&theme=tokyonight" alt="Repos Per Language" />
</div>

<br />

<div align="center">
  <img src="https://streak-stats.demolab.com?user=nexuzz14&theme=transparent&hide_border=true&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" alt="GitHub Streak" />
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nexuzz14/nexuzz14/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nexuzz14/nexuzz14/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/nexuzz14/nexuzz14/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>
