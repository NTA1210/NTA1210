# Hi, I'm Nguyen Tuan Anh 👋

**Full-Stack Software Engineer (Backend-Focused)**  
📍 Da Nang, Vietnam · 💼 [LinkedIn](https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/) · 📫 [anhkn7@gmail.com](mailto:anhkn7@gmail.com) · 💻 [GitHub](https://github.com/NTA1210)

I build backend APIs, relational data systems, responsive web applications, and evaluated AI workflows using **TypeScript, Node.js (NestJS, Express), Python (FastAPI), PostgreSQL, Redis, React, and Next.js**.

---

## 🚀 Selected Work

### 🔹 [Ipellio](https://ipellio.com) — AI Brand Discovery & Registration SaaS (`STARTR`)
Online platform helping businesses discover brand names, research historical trademarks, and complete business or domain registrations.
- Built end-to-end AI brand discovery and semantic trademark search (`FastAPI`, `PostgreSQL/pgvector`, `OpenAI`, `Next.js`, `SSE`).
- Engineered coordinated Google OAuth, refresh-token rotation, session revocation, cross-tab logout, and PostgreSQL-tracked DNS update workflows.
- Built a shared `Storybook` UI library across two Next.js apps and reduced dashboard JS transfer from **2.19 MB to 708 KB** (separate homepage Lighthouse medians: **92.5 mobile / 100 desktop**).

### 🔹 [LCSP](https://lcsp.fogewise.io.vn) — AI Compliance & Code Auditing Platform
Compliance auditing platform that scans software repositories against legal and AI compliance rules, links findings to real source-code evidence, and supports structured human review.
- Architected `NestJS` backend modules with Clean Architecture/CQRS, RFC 7807 error sanitization, and `PostgreSQL/Prisma` transactions.
- Eliminated PostgreSQL deadlocks under parallel workers, scoped `SELECT ... FOR UPDATE` locks to tenant ownership, and built fault-tolerant background job recovery deployed on Linux VPS with `Docker`.
- Benchmarked a cost-tiered AI pipeline across **20 open-source repositories (50,000+ files)** with `LangSmith`: 3-class accuracy **72.1% → 82.4%**, **7.2%** high-cost model escalation, and **100% (42/42)** verified code citations.

### 🔹 [Learning Management System](https://github.com/NTA1210/learning-management-system) (`FPT Software`)
Online learning platform for course management, timed online exams, lesson file delivery, and real-time classroom messaging.
- Built `Node.js/Express` and `MongoDB` REST APIs with role-based access control, timed quiz autosave/recovery, server-side grading, and `Jest/Supertest` integration tests.
- Implemented authenticated `Socket.IO` classroom chat with cursor pagination, `MinIO` expiring signed file links, and a `Prerender` server middleware for public SPA SEO.

### 🔹 [Edu Center](https://edu-center.online) — Multi-Tenant Education SaaS (`Freelance`)
Education management platform serving **5,000+ users across 20+ branches**.
- Built multi-branch class management, attendance tracking, and curriculum assessment workflows (`Next.js`, `TypeScript`, `PostgreSQL`) with one-click Excel/PDF parent progress report exports.

### 🔹 [GitHub AI SaaS](https://github.com/NTA1210/ai-github-saas) — Repository & Meeting Assistant
- Built duplicate-safe GitHub commit synchronization, RAG code Q&A with source-file references (`OpenAI`, `Pinecone`), and async meeting transcription (`Inngest`, `AssemblyAI`).

---

## 🛠️ Technical Skills

- ⚙️ **Backend & APIs:** Node.js (NestJS, Express), Python (FastAPI), REST APIs, Clean Architecture / CQRS, OAuth / JWT, RBAC, Socket.IO, SSE
- 🗄️ **Databases & Caching:** PostgreSQL (schema design, transactions, row-level locking, pgvector), Prisma, SQLAlchemy, MongoDB, Redis
- 🎨 **Frontend:** TypeScript, JavaScript, React, Next.js (App Router), Tailwind CSS, TanStack Query, Zustand, Storybook, Figma, PDF.js Canvas
- 🤖 **AI & Evaluation:** OpenAI APIs, LangGraph, LangSmith benchmarking, semantic retrieval, RAG
- 🧪 **Testing & DevOps:** Jest, Supertest, Playwright, Pytest, Docker, GitHub Actions CI, Linux VPS

---

💬 Open to Full-Stack and Backend Engineering roles (Da Nang on-site or Remote).
