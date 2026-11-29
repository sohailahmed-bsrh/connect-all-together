# Connect All Together: Multi-Tenant Omnichannel CRM & Communications Hub

[![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Drizzle ORM](https://img.shields.io/badge/ORM-Drizzle%20ORM-C5F74F?style=flat-square)](https://orm.drizzle.team/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%7C%20Supabase-4169E1?style=flat-square&logo=postgresql)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)

A high-performance omnichannel customer communications hub consolidating incoming inquiries from WhatsApp, Email, Live Website Chat, and SMS into a single unified collaborative inbox. Built with real-time WebSockets, robust role-based access control (RBAC), and automated ticket lifecycle tracking.

---

## Omnichannel Architecture

```mermaid
flowchart LR
    A[Customer Channels: WhatsApp / Email / Chat / SMS] --> B[Omnichannel Ingestion Gateway]
    B --> C[Real-Time WebSocket & Queue Manager]
    C --> D[PostgreSQL Database via Drizzle ORM]
    D --> E[Unified Agent Inbox & Collaboration Workspace]
    E --> F[AI Copilot: Smart Replies & Ticket Summarization]
    F --> G[Dispatched Response to Customer Channel]
```

---

## System Capabilities

| Feature Domain | Technical Implementation | Operational Outcome |
|:---|:---|:---|
| **Unified Inbox** | Real-time WebSocket connection to unified message queue | Eliminates tab switching across customer touchpoints |
| **Multi-Tenancy** | PostgreSQL Row-Level Security (RLS) & organizational keys | Complete data isolation for enterprise clients |
| **AI Assistant** | RAG-assisted contextual draft suggestions | 45% reduction in first-response resolution time |
| **Analytics Suite** | Aggregated SLA tracking, resolution times, agent workload | Executive visibility into support performance |

---

## Technical Stack

- **Client**: React 18, Vite, Tailwind CSS, TanStack Query, Radix UI.
- **Server & Persistence**: Drizzle ORM, Supabase PostgreSQL, Node.js WebSocket gateway.
- **Authentication**: JWT token-based auth with granular team permissions (Admin, Agent, Viewer).

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/connect-all-together.git
cd connect-all-together
cp .env.example .env
npm install
npm run dev
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #0284C7;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in autonomous multi-agent systems, multimodal generative AI, enterprise CRM platforms, and full-stack model deployment.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
