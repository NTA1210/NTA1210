<div align="center">

# Hi, I'm Nguyễn Tuấn Anh 👋

### Full-Stack Software Engineer (Backend-Focused)

I build SaaS web applications, REST APIs, PostgreSQL-backed systems, and AI-enabled workflows with **TypeScript, Node.js (NestJS, Express), Python (FastAPI, LangGraph), React, Next.js, PostgreSQL, and Redis**.

<a href="https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:anhkn7@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>

</div>

## About Me

Backend-focused **Full-Stack Software Engineer** based in Da Nang, Vietnam, with 1.5+ years of experience shipping web products across frontend interfaces, RESTful APIs, relational databases, asynchronous workflows, and AI systems.

- ⚙️ **Backend & Data:** Node.js (NestJS, Express), Python (FastAPI), PostgreSQL (schema design, transactions, concurrency & row-level locking, pgvector), Redis, MongoDB
- 🎨 **Frontend & UI Craft:** React, Next.js (App Router), TypeScript, Storybook design systems, Figma-to-React, bundle & Core Web Vitals optimization
- 🤖 **AI Engineering & Evaluation:** RAG pipelines, semantic search, LangGraph workflows, and systematic LLM quality benchmarking with LangSmith
- 🧪 **Quality & Delivery:** Jest/Supertest, Playwright E2E, Pytest, Docker, CI/CD quality gates, and clear code reviews
- 🌐 **Languages:** Fluent English (TOEIC 870) · Native Vietnamese

## Core Tech Stack

### Languages & Frameworks

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat-square&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)

### Data, Testing & Infrastructure

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Storybook](https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### AI & Evaluation

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-2F855A?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-6C63FF?style=flat-square)

## Featured Projects

### 🔍 Ipellio — AI Brand Discovery & Business Registration SaaS
Online platform helping businesses discover brand names, research historical trademarks, and complete business or domain registrations.

- Built end-to-end AI brand discovery and semantic trademark search (`FastAPI`, `PostgreSQL/pgvector`, `OpenAI`, `Next.js`, `SSE`)
- Engineered Google OAuth, refresh-token rotation, session revocation, cross-tab logout, and PostgreSQL-tracked DNS update workflows
- Built a shared Storybook UI library across two Next.js apps and reduced dashboard JS transfer from **2.19 MB to 708 KB** (separate homepage Lighthouse medians: **92.5 mobile / 100 desktop**)

**Live:** [ipellio.com](https://ipellio.com)

### 🛡️ LCSP — AI Software Compliance & Code Auditing Platform
Compliance auditing platform that scans software repositories, links findings to source-code evidence, and supports structured human review.

- Architected `NestJS` backend modules with Clean Architecture/CQRS, RFC 7807 error sanitization, and `PostgreSQL/Prisma` transactions
- Eliminated PostgreSQL deadlocks under parallel audit workers, enforced tenant ownership inside `SELECT ... FOR UPDATE` queries, and built fault-tolerant background job recovery deployed on a Linux VPS with Docker
- Designed a cost-tiered AI evaluation pipeline benchmarked on **20 real open-source repos (50k+ files)** with LangSmith: raised accuracy from **72.1% to 82.4%**, kept high-cost model escalation to **7.2%**, and achieved **100% code-citation accuracy**

**Live:** [lcsp.fogewise.io.vn](https://lcsp.fogewise.io.vn) · **Repo:** [NTA1210/LCSP](https://github.com/NTA1210/LCSP)

### 🎓 Learning Management System (FPT Software)
Online learning platform helping teachers and students manage courses, take timed exams, share lesson files, and message in real time.

- Built `Node.js/Express` and `MongoDB` REST APIs with teacher/student RBAC, timed exam autosave/recovery, server-side grading, and `Jest/Supertest` test coverage
- Built authenticated real-time classroom chat (`Socket.IO`) with cursor pagination, secure `MinIO` signed file links, and a `Prerender` server middleware for public SPA SEO

**Repo:** [NTA1210/learning-management-system](https://github.com/NTA1210/learning-management-system)

### 🏫 Edu Center — Multi-Tenant Education Management SaaS (Freelance)
Education management SaaS helping 5,000+ teachers, staff, and parents across 20+ branches manage classes, attendance, student assessments, and progress reports.

- Built multi-branch class, attendance, and curriculum assessment workflows (`Next.js`, `TypeScript`, `PostgreSQL`) and one-click Excel/PDF parent progress report exports

**Live:** [edu-center.online](https://edu-center.online)

### 🤖 GitHub AI — Repository & Meeting Assistant
Open-source assistant for codebase Q&A, duplicate-safe commit synchronization, and automated meeting recording analysis (`Next.js`, `PostgreSQL/Prisma`, `OpenAI`, `Pinecone`, `Inngest`).

**Repo:** [NTA1210/ai-github-saas](https://github.com/NTA1210/ai-github-saas)

## Connect

- LinkedIn: [nguyen-tuan-anh-fullstack](https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/)
- Email: [anhkn7@gmail.com](mailto:anhkn7@gmail.com)
