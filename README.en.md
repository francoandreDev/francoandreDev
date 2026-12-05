<p align="right"><a href="README.md">Español</a> · <b>English</b></p>

<h1 align="center">Hi, I'm Franco Calmette 👋</h1>

<p align="center">
  <b>Full-stack developer · Angular · .NET · TypeScript</b><br>
  Lima, Peru 🇵🇪 · Open to on-site, hybrid and remote roles
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/franco-andré-cm/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:francoandre.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## 🧑‍💻 About me

I build and run production software end to end: architecture, backend, frontend, deployment and the observability to know when something breaks. I care about measurable results, documented decisions and tests that prevent regressions.

- 🏫 **Sole developer** of a school intranet in production (~240 students, 22 teachers, ~160 families).
- ⛏️ Full-stack developer on a team building an **ERP for mining operations**.
- 🖥️ Systems assistant: technical support and infrastructure, including a server migration to **Azure**.
- 📚 Currently studying distributed systems, reliability and system design ([knowledge](https://github.com/francoandreDev/knowledge)).

## 💼 Experience

### Systems Assistant · Armattura S.A.C. — *Nov 2025 – present*

**School intranet** (Angular, .NET 10, EF Core, Azure SQL, SignalR, PWA, Capacitor)
- Biometric attendance: **20,000+ records** since April, only 0.5 % entered manually.
- Family emails: **15,500+ sent** (98 % delivered), bounce detection, blocklist and zero exact duplicates enforced by a unique index.
- In-house observability: errors grouped by cause, end-to-end correlation, median server latency ≈ **155 ms**.
- Offline writes with a local queue (WAL) in the browser; k6 load-test generator built into the app.
- Diagnosed a 5-month-old concurrency bug (shared `DbContext` inside `Task.WhenAll`), traced it to the commit and fixed it with a regression test.
- Handover-ready: **148 invariants, 12 ADRs, 27 fitness functions, 3,896 backend tests**.
- Architecture and decisions are my own; implementation is AI-assisted under explicit process and verification rules.

**Mining ERP** (Angular, .NET, SQL Server, Python)
- Standardized screens: responsive tables, dynamic filters, PDF reports and watermarked Excel exports (380+ frontend commits).
- Performance: server-side pagination, Web Workers, lazy loading, Service Worker asset caching.
- Android app with Capacitor; role- and user-level permissions with expiration.
- Vehicle/carrier lookup service in **FastAPI + Playwright**: 12 sources, rate limiting, circuit breaker, retries with backoff, containerized.

**Infrastructure & support**
- Migrated a physical server to a **Windows Server VM on Azure**: migration scripts, backups, disk separation (SMB share, SQL Server, app data) and **WireGuard** access with no exposed ports.

### Web Developer · Agencia Online Consigue Ventas — *Feb 2025 – Jun 2025*
- WordPress, Elementor and WooCommerce sites in a remote Scrum team.

## 🚀 Public projects

| Project | Stack | What it is |
| --- | --- | --- |
| [monitoreo](https://github.com/francoandreDev/monitoreo) | TypeScript · Bun | Prototype exception-capture library for client, server and native apps. |
| [Reservas-Cine](https://github.com/francoandreDev/Reservas-Cine) | Angular · Spring Boot · PostgreSQL | Booking system with separated frontend, backend and database. |
| [repo-tickets](https://github.com/francoandreDev/repo-tickets) | Angular · Spring Boot | Ticketing app: versioned API, Kanban, users, roles, charts, soft/hard delete. |
| [knowledge](https://github.com/francoandreDev/knowledge) | MDX | Self-study reference: web, systems, git and teamwork, communication. |
| [small-challenges-qwik](https://github.com/francoandreDev/small-challenges-qwik) | Qwik · TypeScript | Small UI challenges — [live demo](https://small-challenges-qwik.vercel.app). |

## 🧰 Tech stack

**Daily**

![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)

**Also used in projects**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)

**Tooling & ops**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## 🎓 Education & certifications

- **Universidad Privada del Norte**
- **Cisco CCNA** — Introduction to Networks · Switching, Routing and Wireless Essentials (2025)
- **EF SET English** — B2 Upper Intermediate (2024)
- **Academlo** — Full-Stack Web Development & Computer Science; Data Structures and Algorithms; Back-End Node; Back-End Django; React (2022)
