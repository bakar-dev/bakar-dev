<div align="center">

# Hi, I'm Muhib Bur Rahmaan Bakar 👋

### Senior Full-Stack Engineer · AI Product Engineer

I build SaaS products and AI features end to end, from database schema to the last pixel, and I run them in production.

[Portfolio](https://bakar-dev.github.io) · [Resume](https://bakar-dev.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/bakardev) · [Vyspero](https://vyspero.com)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

## About me

- 7+ years building SaaS products and enterprise web applications.
- **Principal Software Engineer at NorthBay Solutions**, leading frontend work on Intelligize+ AI (LexisNexis): an AI chatbot with streaming, cited answers, AI-assisted search and virtualized grids over millions of SEC filings.
- **Founder and sole engineer of [Vyspero](https://vyspero.com)**, an AI support agent for Shopify stores, live in production with its first paying merchant.
- **Contract full-stack engineer** on a US multi-tenant telehealth platform (NestJS, Next.js, LiveKit, AWS).
- Based in Lahore, Pakistan. Open to senior, staff and founding engineer roles, remote or on-site.

## Featured work

### 🤖 Vyspero: AI customer support for Shopify stores

A store adds one script tag and gets an agent that answers shoppers from that store's own products, policies and FAQs, and hands off to a person instead of guessing.

- Crawler that builds each store's knowledge base in **PostgreSQL + pgvector** and refreshes it every 6 hours
- Retrieval-first **agent loop with tool calling**, streamed over **Server-Sent Events**, with a fallback chain across OpenAI, Gemini and Groq
- Guardrails enforced in code: store-scoped queries, links checked against the store's data before the customer sees them
- Dependency-free **embeddable widget** in Shadow DOM, 14 kB gzipped, with product cards and Shopify "Buy now" links
- Verified **Shopify order lookup**, live human takeover, and **WhatsApp** confirmation of cash-on-delivery orders
- NestJS, Prisma, React, Docker Compose and Caddy on Hetzner · 435 automated tests

*Source is private (production system with customer data). Happy to walk through the code in an interview.*

### 🩺 Telehealth platform (contract, client under NDA)

Multi-tenant, HIPAA-focused telehealth SaaS for a US healthcare company, built with NestJS, Next.js 15, PostgreSQL, Redis and Elasticsearch. I work on video visits (LiveKit waiting rooms, reconnects, server-verified host controls, a per-provider Zoom option), migration of legacy schedules and messages, e-signature forms, and CI/CD and secrets hardening on AWS.

### ⚖️ Intelligize+ AI (LexisNexis)

AI legal and SEC-filings research used by most Am Law 100 firms and all Big Four accounting firms. I lead the frontend: chatbot UI, AI search and smart filters, virtualized data grids.

### 🚚 Delivery Delight

Food-truck ordering and delivery: NestJS backend with PostGIS delivery-radius search, Stripe payments with idempotent webhooks, BullMQ scheduled orders and real-time order tracking over WebSockets.

## Tech I use

**Frontend:** React, Next.js, TypeScript, Redux Toolkit, RTK Query, Tailwind CSS, Vite, Highcharts

**Backend:** Node.js, NestJS, Express, Prisma, Drizzle, REST, SSE, WebSockets, BullMQ

**Data:** PostgreSQL, pgvector, PostGIS, Redis, MongoDB

**AI:** RAG, embeddings and vector search, LLM tool calling, streaming, multi-provider fallback, OCR

**Integrations:** Shopify Admin API, WhatsApp Cloud API, Stripe, SMTP/IMAP

**DevOps and testing:** Docker, Caddy, Linux (Hetzner), AWS, GitHub Actions, Vercel, Vitest, Jest, Playwright

## GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=bakar-dev&show_icons=true&theme=transparent&hide_border=true" alt="Muhib's GitHub statistics" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=bakar-dev&layout=compact&theme=transparent&hide_border=true" alt="Most used languages" />

</div>
