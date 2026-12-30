# Wisley L.
**Senior Full-Stack & DevOps Engineer** · Java (Spring Boot) · Python · PostgreSQL · Ubuntu

I design, ship, and operate webhook-driven billing systems, AI automation pipelines, and hardened Linux infrastructure end-to-end — focused on idempotency, strict data isolation, and predictable production behavior.

`Fortaleza, Brazil (GMT-3)` · Direct daily overlap with **US (CST/EST)** and **UK** business hours

---

### Live Systems in Production (Private Codebases)

- [CobFácil](https://cobfaciltecnologia.com.br) — Billing management, automated WhatsApp payment reminders, and real-time Pix/boleto banking integrations (charge issuance, settlement reconciliation, and idempotent webhook processing). Built with **Java (Spring Boot)**, **PostgreSQL**, and **Flutter** (web & mobile) on self-managed **Ubuntu** servers.
- [AtendeZap AI](https://atendezap-ai.cobfaciltecnologia.com.br) — Event-driven WhatsApp AI assistant platform powered by webhooks and structured function calling (scheduling, automated reports, voice/audio replies, multimedia delivery, and retail order workflows) with per-account token/cost guardrails and deterministic rule validation.

---

### Engineering Principles

- **Webhooks are hostile until proven otherwise:** verify signatures, persist idempotency keys in PostgreSQL before side effects, and assume retries arrive out of order.
- **LLMs propose, deterministic code decides:** validate every model output against strict JSON schemas and business rules before touching state or billing.
- **Security verified by execution:** test multi-tenant access and Row Level Security (RLS) with isolated JWTs (`User A` vs. `User B`), never by reading syntax alone.

---

### Core Stack

| Layer | Technologies |
| --- | --- |
| **Backend & APIs** | Java, Spring Boot, Python, TypeScript, REST APIs, Webhooks |
| **Data & Security** | PostgreSQL, Supabase (RLS & multi-tenant access), SQL migrations |
| **AI & Automation** | Structured outputs, function calling, retry/idempotency & token guardrails |
| **Client & Infra** | Flutter (web & mobile), React, Docker, Ubuntu, Nginx, TLS & firewall hardening |

---

### Featured Open-Source Reference Kits

- [webhook-idempotency-spring-postgres](https://github.com/wisleylobo/webhook-idempotency-spring-postgres) — Signature verification, unique idempotency keys, and concurrent retry handling in Java Spring Boot + PostgreSQL.
- [postgres-supabase-rls-audit-kit](https://github.com/wisleylobo/postgres-supabase-rls-audit-kit) — Automated two-account JWT test harness (`User A` vs. `User B`) validating `SELECT`/`INSERT`/`UPDATE`/`DELETE` and `WITH CHECK` policies.
- [llm-extraction-rule-validator](https://github.com/wisleylobo/llm-extraction-rule-validator) — Python pipeline enforcing JSON schemas, domain checks, and a review queue for inconsistent model outputs.
