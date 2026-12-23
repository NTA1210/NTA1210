<div align="center">
  <img src="./assets/hero.svg" alt="Nguyen Tuan Anh — Full-Stack Software Engineer" width="100%" />
</div>

<br />

<div align="center">
  <a href="https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/">
    <img src="https://img.shields.io/badge/LinkedIn-0F172A?style=for-the-badge&logo=linkedin&logoColor=2DD4BF" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:anhkn7@gmail.com">
    <img src="https://img.shields.io/badge/Email-0F172A?style=for-the-badge&logo=gmail&logoColor=2DD4BF" alt="Email" />
  </a>
  &nbsp;
  <a href="https://ipellio.com">
    <img src="https://img.shields.io/badge/Live%20SaaS-Ipellio-146B76?style=for-the-badge" alt="Ipellio" />
  </a>
  &nbsp;
  <a href="https://lcsp.fogewise.io.vn">
    <img src="https://img.shields.io/badge/AI%20Platform-LCSP-146B76?style=for-the-badge" alt="LCSP" />
  </a>
</div>

---

### Engineering Focus

Backend-focused **Full-Stack Software Engineer** with **1.5+ years of experience** building RESTful APIs, concurrent PostgreSQL systems, responsive Next.js interfaces, and evaluated AI workflows. Based in Da Nang, Vietnam · Fluent English (`TOEIC 870`).

| Domain | Core Capabilities |
| :--- | :--- |
| **Backend & APIs** | `Node.js` (`NestJS`, `Express`), `Python` (`FastAPI`), REST APIs, Clean Architecture / CQRS, OAuth/JWT token rotation, RBAC, WebSockets (`Socket.IO`), SSE |
| **Data & Caching** | `PostgreSQL` (schema design, transactions, row-level locking, `pgvector`), `Prisma`, `SQLAlchemy`, `MongoDB`, `Redis` |
| **Frontend & UI** | `TypeScript`, `React`, `Next.js` (App Router), `Tailwind CSS`, `TanStack Query`, `Zustand`, `Storybook`, `Figma`, `PDF.js Canvas`, bundle & Core Web Vitals optimization |
| **AI & Evaluation** | `OpenAI APIs`, `LangGraph`, `LangSmith` multi-repo benchmarking, semantic retrieval, cost-tiered LLM pipelines |
| **Quality & Delivery** | `Jest`, `Supertest`, `Playwright`, `Pytest`, `Docker`, GitHub Actions CI gates, Linux VPS deployment |

---

### Selected Production & Engineering Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://ipellio.com">Ipellio</a> — AI Brand Discovery &amp; Registration SaaS</h4>
      <p><em>Online platform helping businesses discover brand names, research historical trademarks, and complete business or domain registrations.</em></p>
      <ul>
        <li>Built end-to-end AI brand discovery and semantic trademark search (<code>FastAPI</code>, <code>PostgreSQL/pgvector</code>, <code>OpenAI</code>, <code>Next.js</code>, <code>SSE</code>).</li>
        <li>Engineered coordinated Google OAuth, refresh-token rotation, session revocation, cross-tab logout, and PostgreSQL-tracked DNS update workflows.</li>
        <li>Built a shared <code>Storybook</code> UI library across two Next.js apps and cut dashboard JS transfer from <strong>2.19 MB to 708 KB</strong> (separate homepage Lighthouse medians: <strong>92.5 mobile / 100 desktop</strong>).</li>
      </ul>
      <p><code>Next.js</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>pgvector</code> <code>Redis</code> <code>Storybook</code> <code>Playwright</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://lcsp.fogewise.io.vn">LCSP</a> — AI Compliance &amp; Code Auditing Platform</h4>
      <p><em>Compliance auditing platform that scans software repositories, links findings to source-code evidence, and supports structured human review.</em></p>
      <ul>
        <li>Architected <code>NestJS</code> modules with Clean Architecture/CQRS, RFC 7807 error sanitization, and <code>PostgreSQL/Prisma</code> transactions.</li>
        <li>Eliminated PostgreSQL deadlocks under parallel workers, scoped <code>SELECT ... FOR UPDATE</code> locks to tenant ownership, and built fault-tolerant background job recovery deployed on Linux VPS with <code>Docker</code>.</li>
        <li>Benchmarked a cost-tiered AI pipeline across <strong>20 open-source repos (50k+ files)</strong> with <code>LangSmith</code>: accuracy <strong>72.1% → 82.4%</strong>, <strong>7.2%</strong> high-cost model escalation, <strong>100% (42/42)</strong> verified code citations.</li>
      </ul>
      <p><code>NestJS</code> <code>PostgreSQL</code> <code>Prisma</code> <code>LangGraph</code> <code>LangSmith</code> <code>Next.js</code> <code>Docker</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/NTA1210/learning-management-system">Learning Management System</a> — FPT Software</h4>
      <p><em>Online learning platform for course management, timed online exams, lesson file delivery, and real-time classroom messaging.</em></p>
      <ul>
        <li>Built <code>Node.js/Express</code> and <code>MongoDB</code> REST APIs with teacher/student RBAC, timed quiz autosave/recovery, server-side grading, and <code>Jest/Supertest</code> tests.</li>
        <li>Implemented authenticated <code>Socket.IO</code> classroom chat with cursor pagination, <code>MinIO</code> expiring signed file links, and a <code>Prerender</code> server middleware for public SPA SEO.</li>
      </ul>
      <p><code>Node.js</code> <code>Express</code> <code>MongoDB</code> <code>Socket.IO</code> <code>MinIO</code> <code>React</code> <code>Jest</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://edu-center.online">Edu Center</a> — Multi-Tenant Education SaaS &amp; <a href="https://github.com/NTA1210/ai-github-saas">GitHub AI</a></h4>
      <p><em>Freelance education SaaS (5,000+ users across 20+ branches) and an open-source repository/meeting assistant.</em></p>
      <ul>
        <li><strong>Edu Center:</strong> Built multi-branch class, attendance, and curriculum assessment workflows (<code>Next.js</code>, <code>TypeScript</code>, <code>PostgreSQL</code>) with one-click Excel/PDF parent progress report exports.</li>
        <li><strong>GitHub AI:</strong> Built duplicate-safe GitHub commit sync, RAG code Q&amp;A with source-file references, and async meeting transcription via <code>Inngest</code> and <code>AssemblyAI</code>.</li>
      </ul>
      <p><code>Next.js</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Prisma</code> <code>OpenAI</code> <code>Pinecone</code></p>
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>Open to Full-Stack / Backend Engineering roles (Da Nang on-site or Remote) · <a href="mailto:anhkn7@gmail.com">anhkn7@gmail.com</a> · <a href="https://www.linkedin.com/in/nguyen-tuan-anh-fullstack/">LinkedIn</a></sub>
</div>
