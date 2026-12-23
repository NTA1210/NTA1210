<div align="center">

# Hi, I'm Nguyễn Tuấn Anh 👋

### Full-Stack Software Engineer (Backend-Focused)

I build production SaaS applications, relational backend systems, and evaluated AI workflows with **TypeScript, Node.js (NestJS, Express), Python (FastAPI), PostgreSQL, Redis, React, and Next.js**.

<a href="https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:anhkn7@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>

</div>

## About Me

I'm a **Backend-focused Full-Stack Software Engineer** with **1.5+ years of experience** building RESTful APIs, concurrent PostgreSQL systems, responsive Next.js interfaces, and evaluated AI workflows.

- 🔭 Building production SaaS and AI-assisted compliance & brand-intelligence platforms
- ⚙️ Focused on API architecture (Clean Architecture / CQRS), PostgreSQL transactions & locking, authentication, and performance
- 🧪 Committed to reliability through Playwright E2E, Jest/Supertest, Pytest, and CI quality gates
- 🤖 Building and benchmarking AI workflows with LangGraph, LangSmith, pgvector, and RAG
- 📍 Based in Da Nang, Vietnam · Fluent English (`TOEIC 870`)

## Core Tech Stack

### Backend & APIs

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)

### Frontend & UI

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Storybook](https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

### Databases & Caching

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

### AI & Evaluation

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangGraph_%2F_LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_%26_Vector_Search-6C63FF?style=flat-square&logo=searxng&logoColor=white)

### Testing & DevOps

![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_VPS-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Featured Projects

### 🔍 Ipellio — AI Brand Discovery & Business Registration SaaS (`STARTR`)
Online platform helping businesses discover brand names, research historical trademarks, and complete business or domain registrations.

- Built end-to-end AI brand discovery and semantic trademark search (`FastAPI`, `PostgreSQL/pgvector`, `OpenAI`, `Next.js`, `SSE`)
- Engineered coordinated Google OAuth, refresh-token rotation, session revocation, cross-tab logout, and PostgreSQL-tracked DNS update workflows
- Built a shared Storybook UI library across two Next.js apps and reduced dashboard JS transfer from **2.19 MB to 708 KB** (separate homepage Lighthouse medians: **92.5 mobile / 100 desktop**)

**Live:** [ipellio.com](https://ipellio.com)

### 🛡️ LCSP — AI Software Compliance & Code Auditing Platform
Compliance auditing platform that scans software repositories against legal and AI compliance rules, links findings to real source-code evidence, and supports structured human review.

- Architected `NestJS` backend modules with Clean Architecture/CQRS, RFC 7807 error sanitization, and `PostgreSQL/Prisma` transactions
- Eliminated PostgreSQL deadlocks under parallel workers, enforced tenant ownership inside `SELECT ... FOR UPDATE` queries, and built fault-tolerant background job recovery deployed on a Linux VPS with Docker
- Designed a cost-tiered AI evaluation pipeline benchmarked on **20 real open-source repos (50,000+ files)** with LangSmith: raised 3-class accuracy from **72.1% to 82.4%**, kept high-cost model escalation to **7.2%**, and achieved **100% (42/42) code-citation faithfulness**

**Live:** [lcsp.fogewise.io.vn](https://lcsp.fogewise.io.vn) · **Repo:** [NTA1210/LCSP](https://github.com/NTA1210/LCSP)

### 🎓 Learning Management System (`FPT Software`)
Online learning platform helping teachers and students manage courses, take timed exams, share lesson files, and message in real time.

- Built `Node.js/Express` and `MongoDB` REST APIs with teacher/student RBAC, timed exam autosave/recovery, server-side grading, and `Jest/Supertest` test coverage
- Built authenticated real-time classroom chat (`Socket.IO`) with cursor pagination, secure `MinIO` signed file links, and a `Prerender` server middleware for public SPA SEO

**Repo:** [NTA1210/learning-management-system](https://github.com/NTA1210/learning-management-system)

### 🏫 Edu Center — Multi-Tenant Education Management SaaS (`Freelance`)
Education management SaaS helping **5,000+ users across 20+ branches** manage classes, attendance, student assessments, and progress reports.

- Built multi-branch class, attendance, and curriculum assessment workflows (`Next.js`, `TypeScript`, `PostgreSQL`) with one-click Excel/PDF parent progress report exports

**Live:** [edu-center.online](https://edu-center.online)

### 🤖 GitHub AI — Repository & Meeting Assistant
Open-source assistant for codebase Q&A, duplicate-safe commit synchronization, and automated meeting recording analysis (`Next.js`, `PostgreSQL/Prisma`, `OpenAI`, `Pinecone`, `Inngest`, `AssemblyAI`).

**Repo:** [NTA1210/ai-github-saas](https://github.com/NTA1210/ai-github-saas)

## Connect

- 💼 LinkedIn: [nguyen-tuan-anh-fullstack](https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/)
- 📫 Email: [anhkn7@gmail.com](mailto:anhkn7@gmail.com)
