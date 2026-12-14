<!-- Animated Header Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1C1917,50:44403C,100:A36100&height=200&section=header&text=Birhat%20Ta%C5%9F&fontSize=50&fontColor=FAFAF9&fontAlignY=38&desc=Full-Stack%20Software%20Engineer%20%C2%B7%20Systems%20Architecture&descSize=19&descAlignY=60&animation=fadeIn" width="100%" alt="Birhat Taş Header" />
</p>

<!-- Animated Typing Tagline -->
<p align="center">
  <a href="https://www.birhatmf.site">
    <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=21&duration=2800&pause=900&color=F5B963&center=true&vCenter=true&width=760&lines=Concurrency-Safe+Backends+%C2%B7+PostgreSQL+GiST+%26+Row+Locks;Next.js+16+%C2%B7+NestJS+11+%C2%B7+gRPC%2FProtobuf+Microservices;Self-Hosted+Linux+VPS+%C2%B7+Nginx+%C2%B7+Mail+Infra+%C2%B7+OWASP+Hardening;4+Commercial+Platforms+Live+in+Production" alt="Typing SVG" />
  </a>
</p>

<!-- Links -->
<p align="center">
  <a href="https://www.birhatmf.site">
    <img src="https://img.shields.io/badge/Portfolio-www.birhatmf.site-1C1917?style=for-the-badge&logo=vercel&logoColor=F5B963" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/birhattas21">
    <img src="https://img.shields.io/badge/LinkedIn-birhattas21-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:birhat.mff@gmail.com">
    <img src="https://img.shields.io/badge/Email-birhat.mff%40gmail.com-A36100?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### Overview

Computer Engineering graduate (**Manisa Celal Bayar University**) building production web platforms, concurrency-safe backends, and self-managed Linux infrastructure — backed by **4+ years of IT operations and team leadership**.

```text
  Production Track Record
  ├── Live Platforms     → villarentarea.com · pinkhometr.com.tr · sedatakgul.online · karaaslanhukuk.av.tr
  ├── Security & Auth    → White-box audit (0 Critical / 0 High) · TOTP 2FA · Per-request CSP Nonce · AES-256
  ├── Backend & Data     → PostgreSQL GiST & SELECT FOR UPDATE · 5+1 gRPC/Protobuf Microservices · Prisma ORM
  └── Infrastructure     → Linux VPS · Nginx SSL · PM2 · Self-Hosted Mail Server (SPF / DKIM / DMARC)
```

---

### Selected Production Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://villarentarea.com">VillaRentArea</a> — Booking Engine &amp; OTA Sync</h4>
      <p>Concurrency-safe reservation engine using PostgreSQL <code>SELECT FOR UPDATE</code> and GiST temporal exclusion constraints. Bi-directional RFC 5545 iCal sync (Airbnb, Booking, Vrbo) with AES-256 encrypted feeds and anti-SSRF filtering. Passed white-box security audit with <b>0 Critical / 0 High</b> findings.</p>
      <code>Next.js 15</code> <code>NestJS 11</code> <code>PostgreSQL 16</code> <code>Prisma</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://www.pinkhometr.com.tr">Pink Home (Zojo-Home)</a> — Custom E-Commerce</h4>
      <p>20+ model PostgreSQL/Prisma schema with workshop production stages, immutable order price snapshots, NkolayPos 3D Secure, TOTP 2FA, per-request CSP nonce, <code>sharp</code> WebP/AVIF pipeline, built-in CMS, and self-hosted mail infrastructure.</p>
      <code>Next.js 16</code> <code>React 19</code> <code>Prisma 7</code> <code>PostgreSQL 16</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://sedatakgul.online">Dükkân Berber</a> — Appointment &amp; Messaging</h4>
      <p>Deterministic, unit/smoke-tested slot computation engine with transaction-level conflict checks, Meta WhatsApp Cloud API OTP &amp; cron reminders, owner-locked Telegram bot, and click-to-edit inline CMS.</p>
      <code>Next.js 15</code> <code>Prisma</code> <code>SQLite</code> <code>NextAuth v5</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://karaaslanhukuk.av.tr">Karaaslan Hukuk</a> — Hardened Legal CMS</h4>
      <p>Express/SQLite backend hardened with Helmet, rate limiting, bcryptjs, and parameterized SQL, paired with route-based code-splitting and a modular drag-and-drop CMS.</p>
      <code>React 19</code> <code>Express.js</code> <code>SQLite</code> <code>Linux VPS</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Servio — gRPC Microservices Architecture</h4>
      <p>Multi-tenant pnpm monorepo with a Fastify API Gateway and 5 domain services communicating over Buf-checked gRPC/Protobuf contracts, Redis, OpenTelemetry OTLP tracing, and automated backup/restore checks.</p>
      <code>NestJS 11</code> <code>Fastify</code> <code>gRPC</code> <code>Protobuf</code> <code>Redis</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/birhatmf/mask-m-data">Mask Data</a> — Local-First KVKK PII Suite</h4>
      <p>Zero-cloud medical &amp; document PII redaction suite (Desktop, Web &amp; CLI): coordinate-accurate PDF redaction, local Tesseract OCR, XLSX/DOCX scrubbing, offline QR/barcode removal, and SHA-256 audit reports.</p>
      <code>Python</code> <code>FastAPI</code> <code>PyMuPDF</code> <code>Tesseract OCR</code>
    </td>
  </tr>
</table>

---

### Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,py,cs,nextjs,react,tailwind,nestjs,nodejs,express,fastapi,postgres,prisma,redis,sqlite,supabase,docker,nginx,linux,githubactions,git&perline=11" alt="Tech Stack Icons" />
</p>

---

### GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=birhatmf&show_icons=true&bg_color=1C1917&title_color=F5B963&icon_color=F5B963&text_color=FAFAF9&border_color=44403C&hide_border=false" height="170" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=birhatmf&layout=compact&langs_count=6&exclude_repo=Breast_Cancer_Analaysis,house-prices-advanced-regression-techniques,PythonProgramming,Statistics&bg_color=1C1917&title_color=F5B963&text_color=FAFAF9&border_color=44403C&hide_border=false" height="170" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=birhatmf&background=1C1917&border=44403C&stroke=44403C&ring=A36100&fire=F5B963&currStreakNum=FAFAF9&sideNums=FAFAF9&currStreakLabel=F5B963&sideLabels=D6D3D1&dates=A8A29E" alt="GitHub Streak" />
</p>

<!-- Animated Footer Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:A36100,50:44403C,100:1C1917&height=110&section=footer" width="100%" alt="Birhat Taş Footer" />
</p>
