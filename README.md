<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Nur Mohammad, full-stack software engineer in Dhaka, Bangladesh. A git graph of his career, from a first React contract in 2022 to shipping Shopdesk at Salaf Tech in 2026.">
</picture>

I build the unglamorous parts of software well: the data models, the integrations, the access rules and the deploys that have to keep working after launch.

Right now I'm a Software Engineer at **Salaf Tech** and the main full-stack engineer on **[Shopdesk](https://www.shopdesk.com.bd)**, a commerce platform that lets online shops in Bangladesh run their storefront, orders, courier booking, inventory and POS from one place. I work AI-first, and I'd rather ship something narrow that holds up than something broad that needs a rewrite in six months.

## The story so far

```text
$ git log --graph --oneline career

*   2026-11  (HEAD -> main) Software Engineer at Salaf Tech
|\
| * 2026-06  shopdesk: multi-tenant commerce platform, built end to end
|/
* 2026-01  promoted to Full-Stack Developer at Nukta Solutions
*   2025     four client platforms shipped across four domains
|\
| * multimail: shared-inbox SaaS on Nylas, moved to the EU region
| * gateway2pe: LMS with a secure, timed exam simulator
| * salaf-global: Meta ad-account CRM, 40+ ops hours saved a month
| * little-legacy-emr: EMR for a pediatric therapy provider in the US
|/
* 2024-01  joined Nukta Solutions as Frontend Developer
* 2023-09  Frontend Developer at Nifty IT Solutions
* 2022-12  first contract: React developer for a US client
```

## Selected work

<details open>
<summary><b>Shopdesk</b> · multi-tenant commerce SaaS for Bangladeshi online shops · <a href="https://www.shopdesk.com.bd">shopdesk.com.bd</a></summary>

<br>

- Main full-stack engineer since June 2026, stepping in as team lead when delivery needs it.
- Built multi-tenant authentication with refresh-token rotation and store switching, plus the dynamic plan, feature and quota controls behind the subscription tiers.
- Built shipping logistics for all 64 districts and 571 upazilas, with inventory, orders, shipments and finance kept in sync.

`React 19` `Vite` `RTK Query` `Next.js` `NestJS` `Prisma` `PostgreSQL` `Redis` `BullMQ` `Docker`

</details>

<details>
<summary><b>Little Legacy EMR</b> · HIPAA-aligned EMR for a pediatric therapy provider in San Diego</summary>

<br>

- One system for patient onboarding, scheduling, clinical notes, billing and payroll, replacing a spreadsheet workflow.
- Re-architected the first version (Laravel, MySQL) into a second one on Next.js, Node.js and MongoDB.
- The client reported about 70% less manual paperwork.

`Next.js` `TypeScript` `Node.js` `Express` `MongoDB` `Redis` `Docker` `AWS`

</details>

<details>
<summary><b>Salaf Global</b> · CRM for a Meta-partnered ad agency</summary>

<br>

- Account provisioning, top-ups, payments and spend monitoring in one place.
- Built the Meta API integration layer: token rotation, batched requests that stay inside rate limits, and errors that recover without losing data.
- Removed manual ad-account provisioning, saving the operations team an estimated 40+ hours a month.

`Next.js` `TypeScript` `Node.js` `Express` `MongoDB` `Meta Graph API` `AWS`

</details>

<details>
<summary><b>Gateway2PE</b> · LMS for US engineers preparing for the NCEES FE and PE exams</summary>

<br>

- Modeled entitlements per payment plan, so access follows enrollment state instead of branching in the UI.
- Built the exam module: timed server-side sessions and grading that never trusts the client.
- Scheduled checks expire access on time across every service that reads it.

`Next.js` `TypeScript` `Redux` `Node.js` `MongoDB` `Stripe` `AWS`

</details>

<details>
<summary><b>Multimail</b> · shared-inbox SaaS for agencies</summary>

<br>

- Teams manage client mailboxes without sharing a password, and turn emails into tasks on a kanban board.
- Integrated Nylas as the mail layer for Gmail and Outlook, then ran the production migration into the EU region.

`Next.js` `TypeScript` `Node.js` `MongoDB` `Nylas`

</details>

## Toolbox

| Layer | What I reach for |
| :-- | :-- |
| Interface | React, Next.js, TypeScript, React Native (Expo), Tailwind CSS, shadcn/ui, Redux Toolkit, RTK Query |
| API | Node.js, NestJS, Express, REST, GraphQL, Prisma, Mongoose |
| Data | PostgreSQL, MongoDB, Redis |
| Background | BullMQ, cron jobs, webhooks |
| Integrations | Meta Graph API, Stripe, SSLCommerz, Nylas, Firebase |
| Infrastructure | Docker, AWS (S3, EC2, CloudFront), GitHub Actions, Nginx, Cloudflare, Vercel |
| AI | OpenAI, Claude, Gemini, Model Context Protocol (MCP) |

## Say hello

Most of what I ship lives in private repositories, so the contribution graph says more than the pinned ones do.

[Portfolio](https://www.mohammadnur.me) · [Résumé](https://www.mohammadnur.me/resume) · [LinkedIn](https://www.linkedin.com/in/programmer-nur/) · [mohammadnur5480@gmail.com](mailto:mohammadnur5480@gmail.com)
