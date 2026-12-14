# Birhat Taş

**Computer Engineer · Full-Stack Software Engineer & Systems Architect**  
Designing concurrency-safe backends, production web platforms, and self-hosted Linux infrastructure.

[![Portfolio](https://img.shields.io/badge/Portfolio-www.birhatmf.site-1C1917?style=flat-square&logo=vercel&logoColor=white)](https://www.birhatmf.site)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-birhattas21-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/birhattas21)
[![Email](https://img.shields.io/badge/Email-birhat.mff%40gmail.com-A36100?style=flat-square&logo=gmail&logoColor=white)](mailto:birhat.mff@gmail.com)

---

### About

Computer Engineering graduate (**Manisa Celal Bayar University**) specializing in **system architecture**, **database concurrency invariants**, **application security**, and **self-managed Linux infrastructure**.

I architect and ship end-to-end production software—from PostgreSQL locking engines, gRPC microservices, and multi-tenant RLS isolation to self-hosted mail servers (SPF/DKIM/DMARC) and offline KVKK document tooling—backed by **4+ years of IT operations and team leadership**.

---

### Selected Production Systems & Engineering Projects

| System | Architecture & Highlights | Stack |
| --- | --- | --- |
| **[VillaRentArea](https://villarentarea.com)** *(Live)* | Concurrency-safe booking engine using PostgreSQL `SELECT FOR UPDATE` & GiST temporal exclusion constraints; bi-directional RFC 5545 OTA iCal sync (AES-256 + anti-SSRF); white-box security audit (**0 Critical / 0 High**) | `Next.js 15` `NestJS 11` `PostgreSQL 16` `Prisma` |
| **[Pink Home (Zojo-Home)](https://www.pinkhometr.com.tr)** *(Live)* | Custom furniture e-commerce & workshop-tracking platform; 20+ model PostgreSQL schema, immutable order snapshots, NkolayPos 3D Secure, TOTP 2FA, CSP nonce, `sharp` WebP/AVIF & built-in CMS | `Next.js 16` `React 19` `Prisma 7` `PostgreSQL 16` |
| **[Dükkân Berber](https://sedatakgul.online)** *(Live)* | Deterministic slot computation engine with transaction-level conflict checks, Meta WhatsApp Cloud API OTP/reminders, Telegram owner bot & click-to-edit inline CMS | `Next.js 15` `Prisma` `SQLite` `NextAuth v5` |
| **[Karaaslan Hukuk](https://karaaslanhukuk.av.tr)** *(Live)* | Hardened Express/SQLite backend (Helmet, rate-limiting, bcryptjs, parameterized SQL) with modular drag-and-drop CMS & route-based code splitting | `React 19` `Express.js` `SQLite` |
| **Servio** | Multi-tenant microservices monorepo: Fastify API Gateway + 5 domain services over Buf-checked gRPC/Protobuf contracts, Redis & OpenTelemetry OTLP tracing | `NestJS 11` `Fastify` `gRPC` `Protobuf` `Redis` |
| **[Mask Data](https://github.com/birhatmf/mask-m-data)** | Local-first, zero-cloud KVKK medical PII redaction suite (Desktop, Web & CLI): coordinate-accurate PDF redaction, Tesseract OCR, ZXing QR/barcode removal & SHA-256 audit reports | `Python` `FastAPI` `PyMuPDF` `Tesseract` |

---

### Technical Stack

- **Languages:** TypeScript, JavaScript (ES2024), Python, SQL, C#
- **Web & Mobile:** Next.js (App Router, Server Actions), React 19, React Native, Expo, Tailwind CSS, Zustand, TanStack Query
- **Backend & Distributed Systems:** NestJS, Fastify, Express.js, FastAPI, REST APIs, gRPC / Protocol Buffers (Buf), Zod
- **Databases & Concurrency:** PostgreSQL (GiST Exclusion Constraints, Row-Level Locks, Row Level Security), Prisma ORM, Supabase, Redis, SQLite, MySQL
- **Infrastructure & DevOps:** Linux VPS, Nginx (Reverse Proxy, SSL/TLS), PM2, Docker, GitHub Actions, OpenTelemetry, Self-Hosted Mail Server (SPF, DKIM, DMARC)
- **Security & Integrations:** TOTP 2FA, NextAuth v5, JWT, RBAC, OWASP Hardening, AES-256, CSP Nonce, NkolayPos 3D Secure, Meta WhatsApp Cloud API, Telegram Bot API

---

<p align="center">
  <sub>4+ years in IT infrastructure &amp; operations leadership · BSc Computer Engineering · Based in Turkey</sub>
</p>
