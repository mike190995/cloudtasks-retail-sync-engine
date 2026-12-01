# CloudTasks Retail Sync Engine — Distributed Headless Commerce Middleware

[![Google Cloud Run](https://img.shields.io/badge/Compute-Cloud_Run_Microservices-4285F4?style=flat-square&logo=google-cloud)](https://cloud.google.com/run)
[![Google Cloud Tasks](https://img.shields.io/badge/Queue-Cloud_Tasks_Rate_Limiter-4285F4?style=flat-square&logo=google-cloud)](https://cloud.google.com/tasks)
[![Redis](https://img.shields.io/badge/State-Memorystore_Redis-DC382D?style=flat-square&logo=redis)](https://redis.io)
[![Prisma](https://img.shields.io/badge/ORM-Prisma_7-2D3748?style=flat-square&logo=prisma)](https://www.prisma.io)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript_5.9-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)

An enterprise-grade, event-driven middleware connecting physical retail POS ecosystems (**Lightspeed Retail**) and digital e-commerce storefronts (**WooCommerce**) using **Google Cloud Tasks**, **Memorystore (Redis)**, and **Cloud SQL (PostgreSQL)**.

---

### The Distributed Systems Problem

Synchronizing high-volume omnichannel retail inventory between physical brick-and-mortar stores and digital storefronts creates severe engineering hazards:
1. **Third-Party API Rate Limit Crushes:** Retail POS APIs enforce strict rate limits (e.g. 2–5 requests/second). Direct webhook-to-webhook synchronization collapses under flash sales or bulk warehouse stock adjustments.
2. **The "Infinite Webhook Echo" Loop:** Updating WooCommerce triggers a webhook to Lightspeed; Lightspeed registers the inventory change and fires a webhook back to WooCommerce, inducing an exponential recursive loop that exhausts API quotas and corrupts stock levels.
3. **Database Lock Contention:** High-frequency simultaneous inventory deductions during peak sales hours cause database deadlocks unless decoupled via an asynchronous queue.

---

### Architectural Solution & Data Flow

```mermaid
flowchart TD
    subgraph Ingress ["1. Ingress & Decoupling"]
        WooWebhook["WooCommerce Webhook"] -->|"POST Event"| IngressService["Cloud Run Ingress API"]
        LSWebhook["Lightspeed Webhook"] -->|"POST Event"| IngressService
        IngressService -->|"Enqueue Task (Rate-Limited)"| CloudTasks["Google Cloud Tasks<br/>(maxDispatches: 2.0/s)"]
    end

    subgraph Dedupe ["2. Deduplication & Loop Prevention"]
        CloudTasks -->|"Push Task"| WorkerService["Cloud Run Worker Service"]
        WorkerService -->|"Check State Hash (CRC32/SHA)"| Redis["Memorystore (Redis Cache)<br/>TTL: 300s Sync Lock"]
        Redis -->|"Duplicate / Self-Echo"| DropTask["Drop Task (Ack 200 OK)"]
        Redis -->|"Unique Event"| ProcessTask["Process Transformation"]
    end

    subgraph Storage ["3. Persistence & Egress"]
        ProcessTask -->|"Upsert Performance Mirror"| CloudSQL["Cloud SQL (PostgreSQL via Prisma)"]
        ProcessTask -->|"Universal Payload Mapper"| Mapper["Universal Data Mapper"]
        Mapper -->|"Rate-Controlled API Call"| Downstream["Target API (Lightspeed / WooCommerce)"]
    end
```

---

### Core Architectural Decisions

#### 1. Rate-Controlled Buffer via Google Cloud Tasks
Instead of processing webhooks synchronously, the Ingress API acknowledges the webhook in < 15ms and enqueues a Cloud Task with bounded throughput:
- `maxDispatchesPerSecond: 2.0`
- `maxConcurrentDispatches: 5`
- Exponential backoff retry policies (`maxAttempts: 5`, `minBackoff: 10s`)
This completely insulates upstream POS APIs from traffic spikes.

#### 2. Redis State Hashing Loop Breaker
To prevent the infinite echo loop, the Worker hashes the payload state (`SKU + Qty + Timestamp`). Before dispatching an update to the opposing platform, the Worker acquires a distributed lock in **Redis** with a 300-second TTL. If an incoming webhook matches the active sync lock, it is recognized as a self-originating echo and dropped safely.

#### 3. High-Speed Relational Mirror (Prisma + PostgreSQL)
Maintains an accurate snapshot of product inventory, SKU variants, OAuth credentials, and structured synchronization audit trails (`sync_logs`), allowing the custom headless storefront to serve catalog queries with sub-50ms latency without touching external third-party APIs.

---

### Project Structure

```
src/
├── config/             # Environment validation (Zod)
├── lib/
│   ├── prisma.ts       # Prisma 7 PostgreSQL client
│   ├── redis.ts        # ioredis connection & lock helpers
│   ├── tasks.ts        # Google Cloud Tasks client & dispatcher
│   └── logger.ts       # Structured Pino JSON logger
├── mappers/
│   └── universal.ts    # Bi-directional schema transformer
├── middleware/         # Admin auth, error handlers, Zod validators
├── routes/             # Ingress webhooks, admin dashboard, worker queues
├── services/           # Lightspeed & WooCommerce API clients
└── views/              # EJS monitoring dashboard & audit log viewer
```

---

### Quick Start

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Configure Environment:**
   ```bash
   cp .env.example .env
   # Populate PostgreSQL and Redis connection strings
   ```

3. **Initialize Database:**
   ```bash
   npx prisma migrate dev
   npx prisma db seed
   ```

4. **Run Development Server:**
   ```bash
   npm run dev
   ```

---

<div align="center">
  <sub>Architected for 99.99% data consistency, zero inventory drift, and high concurrency.</sub>
</div>
