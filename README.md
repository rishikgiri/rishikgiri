<div align="center">

# Hi, I'm Rishikesh 👋

### Tech Lead · Adobe Commerce · Headless Storefronts (EDS) · App Builder · AI

I build fast, scalable commerce platforms that teams can trust. I work across the full **Adobe Commerce** stack, from Magento 2 back-end architecture to headless storefronts on **Edge Delivery Services**, and the **App Builder** integrations that connect commerce to the rest of the business.

**Platforms That Scale · Storefronts That Convert · Integrations That Last**

🏅 **Adobe Commerce Certified**

[![Portfolio](https://img.shields.io/badge/rishikgiri.github.io-portfolio-2563eb?style=flat-square)](https://rishikgiri.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=flat-square)](https://www.linkedin.com/in/rishikeshkumargiri/)
[![Adobe Commerce](https://img.shields.io/badge/Adobe_Commerce-certified-EB1000?style=flat-square)](https://rishikgiri.github.io/about/)

</div>

---

## 🧭 How I Lead

- 🏛️ **Architecture First:** the right extension point beats the quickest hack. Systems should be easy to understand, upgrade and extend.
- 👀 **Review as Mentoring:** code review is where teams level up, with clear feedback, shared standards and fewer surprises in production.
- ⚡ **Performance Is a Feature:** fast storefronts convert better. Core Web Vitals are requirements, not afterthoughts.
- 🚢 **Ship, Measure, Improve:** small, safe, frequent releases with feedback loops instead of risky big-bang launches.
- 🤖 **AI Where It Helps:** practical adoption that measurably speeds teams up, with guardrails for quality.

---

## 💼 What I Do

#### 🛒 Adobe Commerce / Magento 2
Custom modules and extensions, solution architecture, third-party integrations, upgrades and code quality. Performance tuning with Redis, Varnish and OpenSearch, and front ends with Hyvä and PWA Studio.

#### ⚡ Headless Storefronts with Edge Delivery Services
Fast, composable storefronts on Adobe EDS, using commerce drop-in blocks on top of Adobe Commerce. SEO-friendly, with Core Web Vitals as a first-class requirement.

#### 🔌 Adobe App Builder Integrations
Out-of-process extensions that keep the Commerce core clean. Event-driven integrations with Adobe I/O Events, REST and GraphQL APIs, serverless actions and Admin UI extensions.

#### 🤖 AI in Commerce
AI-assisted development and code review with Claude, GitHub Copilot and Cursor. Catalog and content automation, and smarter shopping experiences.

#### 🧑‍💻 Technical Leadership
Architecture decisions, code review and hands-on delivery. Helping teams ship with confidence through clear standards and mentoring.

---

## 🚀 Open Source

#### 🛡️ [webhook-guard](https://github.com/rishikgiri/webhook-guard)
Secure webhook signature verification for Node.js. Integrations are only as trustworthy as the events they accept, so this package verifies every incoming webhook before your code acts on it.

[![npm](https://img.shields.io/npm/v/@rkgiri/webhook-guard?style=flat-square&color=CB3837&label=npm)](https://www.npmjs.com/package/@rkgiri/webhook-guard)
[![CI](https://img.shields.io/github/actions/workflow/status/rishikgiri/webhook-guard/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/rishikgiri/webhook-guard/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-online-2563eb?style=flat-square)](https://webhook-guard.rishikeshkumar7301.workers.dev)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/rishikgiri/webhook-guard/blob/main/LICENSE)

- 🔐 **Constant-time HMAC-SHA256** verification over the exact raw request bytes
- ⏱️ **Replay protection** with signed timestamps and a tolerance window
- 🔄 **Secret rotation**, hex or base64 signatures and `sha256=`-style prefixes
- 📦 **Zero runtime dependencies**, TypeScript-first, ESM and CommonJS
- ✅ **142 tests**, CI on Node 22 and 24, published to npm with provenance

```sh
npm install @rkgiri/webhook-guard
```

#### 📦 15 npm packages for Node.js
Small packages that each solve one problem, with TypeScript types and an MIT license. They need Node.js 22.12 or newer.

**Safer apps and releases**

| Package | What it does | GitHub |
|---|---|---|
| [**env-doctor**](https://www.npmjs.com/package/@rkgiri/env-doctor) | Finds missing, wrong and risky environment variables before your app starts | [Code](https://github.com/rishikgiri/env-doctor) |
| [**node-healthcheck**](https://www.npmjs.com/package/@rkgiri/node-healthcheck) | Health and readiness checks for Node.js, with memory, CPU and event loop delay | Soon |
| [**api-diff**](https://www.npmjs.com/package/@rkgiri/api-diff) | Compares two OpenAPI files and tells you what breaks for the people who use your API | [Code](https://github.com/rishikgiri/api-diff) |
| [**db-migration-guard**](https://www.npmjs.com/package/@rkgiri/db-migration-guard) | Finds SQL migrations that lose data, lock tables or break the running app | [Code](https://github.com/rishikgiri/db-migration-guard) |
| [**log-sanitizer**](https://www.npmjs.com/package/@rkgiri/log-sanitizer) | Removes passwords, keys, tokens, card numbers and email addresses from your logs | [Code](https://github.com/rishikgiri/log-sanitizer) |

**APIs, queues and data**

| Package | What it does | GitHub |
|---|---|---|
| [**idempotency-kit**](https://www.npmjs.com/package/@rkgiri/idempotency-kit) | Stops double payments and double orders when a request arrives twice | [Code](https://github.com/rishikgiri/idempotency-kit) |
| [**rate-limit-plus**](https://www.npmjs.com/package/@rkgiri/rate-limit-plus) | Rate limiting for Node.js that stays exact across many servers | Soon |
| [**queue-watch**](https://www.npmjs.com/package/@rkgiri/queue-watch) | Watches BullMQ queues and tells you when jobs fail, wait too long or have no worker | Soon |
| [**cache-sync**](https://www.npmjs.com/package/@rkgiri/cache-sync) | A fast cache in memory that is cleared on all servers at the same time | [Code](https://github.com/rishikgiri/cache-sync) |
| [**audit-log-kit**](https://www.npmjs.com/package/@rkgiri/audit-log-kit) | An audit trail for your app that shows if someone changed it | [Code](https://github.com/rishikgiri/audit-log-kit) |

**AI apps**

| Package | What it does | GitHub |
|---|---|---|
| [**ai-cost-guard**](https://www.npmjs.com/package/@rkgiri/ai-cost-guard) | Budgets for AI requests: stops a request before it costs too much | [Code](https://github.com/rishikgiri/ai-cost-guard) |
| [**ai-output-validator**](https://www.npmjs.com/package/@rkgiri/ai-output-validator) | Makes sure that an AI's JSON has the form your app expects | [Code](https://github.com/rishikgiri/ai-output-validator) |
| [**prompt-versioner**](https://www.npmjs.com/package/@rkgiri/prompt-versioner) | Keeps versions of your AI prompts, shows what changed and which one works best | Soon |
| [**agent-observer**](https://www.npmjs.com/package/@rkgiri/agent-observer) | Shows what your AI agent did: tools, steps, errors, time and tokens | [Code](https://github.com/rishikgiri/agent-observer) |
| [**mcp-testkit**](https://www.npmjs.com/package/@rkgiri/mcp-testkit) | Tests MCP servers: tools, schemas, answers and errors | Soon |

```sh
npm install @rkgiri/env-doctor
```

See them all on [npm](https://www.npmjs.com/~rkgiri).

---

## 🧩 Magento 2 Extensions

Fifteen extensions for Magento Open Source and Adobe Commerce 2.4.6 to 2.4.9, built on one shared module, [**RKP Base**](https://github.com/rishikgiri/magento2-rkp-base).

| Extension | What it does |
|---|---|
| **Order management** | Invoices, ships, holds or cancels orders by your own rules |
| **WhatsApp order notifications** | Order, payment, shipping and delivery updates on WhatsApp |
| **COD verification** | Confirms cash on delivery orders with a one-time code |
| **Product import and export** | CSV, XML, JSON or a web address, with your own field mapping |
| **Multi-warehouse inventory sync** | Stock of every warehouse from its own file or API |
| **Magento SEO automation** | Meta templates, schema.org data and redirects for 404 pages |
| **AI product descriptions** | Writes and translates in bulk with Claude, with your approval |
| **Checkout manager** | Your own checkout fields, with validation and rules |
| **Abandoned cart recovery** | Reminders by email and WhatsApp, and what you won back |
| **GST invoices** | CGST, SGST and IGST, and e-invoices for the government portal |
| **Returns management** | From the customer's request to the refund |
| **ERP connector** | Orders and customers out, products and stock in, over REST |
| **Customer group pricing** | Special prices with quantity breaks and dates |
| **Product feeds** | Google Shopping, Meta and other marketplaces |
| **Admin activity log** | Who changed what in the admin, with alerts |

These are commercial, so their code is private. [Message me on LinkedIn](https://www.linkedin.com/in/rishikeshkumargiri/) if you want to see one or use it in your store.

---

## 🧪 Also Building

- 🧭 **15 Chrome extensions:** SEO, security headers, redirects, page speed, broken links, JSON, API requests, technology detection, and AI helpers for reading, writing and shopping
- 📝 **WordPress plugins:** security audit, SEO, backups with a real restore test, uptime, broken links, image optimization, database cleaning, spam protection and an activity log

They're built and tested, and will be released here one after another.

---

<div align="center">

## 🛠️ Tech Stack

**🛒 Commerce & Platforms**<br>
![Adobe Commerce](https://img.shields.io/badge/Adobe_Commerce-EB1000?style=for-the-badge)
![Magento 2](https://img.shields.io/badge/Magento_2-EE672F?style=for-the-badge)
![Adobe App Builder](https://img.shields.io/badge/App_Builder-FA0F00?style=for-the-badge)
![Edge Delivery Services](https://img.shields.io/badge/Edge_Delivery_Services-1473E6?style=for-the-badge)
![Adobe I/O Events](https://img.shields.io/badge/Adobe_I/O_Events-FA0F00?style=for-the-badge)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)

**💻 Languages**<br>
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)

**🎨 Front End**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Hyvä](https://img.shields.io/badge/Hyvä_Themes-0A1F44?style=for-the-badge)
![PWA Studio](https://img.shields.io/badge/PWA_Studio-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)

**⚙️ Backend, APIs & Data**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-009688?style=for-the-badge&logo=openapiinitiative&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)

**☁️ Infrastructure & DevOps**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Varnish](https://img.shields.io/badge/Varnish-0A2A4A?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**🤖 AI Tools**<br>
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-412991?style=for-the-badge)
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)

---

## 🤝 Let's Connect

Always happy to talk about **Adobe Commerce architecture**, **headless storefronts with EDS**, **App Builder integrations**, **performance** and **AI in e-commerce**.

🌐 **[rishikgiri.github.io](https://rishikgiri.github.io)** · 💼 **[LinkedIn](https://www.linkedin.com/in/rishikeshkumargiri/)**

</div>
