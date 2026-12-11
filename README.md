<div align="center">

# Ahmed Saleh

**Software Engineer — ASP.NET Core (C#) · TypeScript / Node.js · Production Web Systems & Agentic AI**

[![Portfolio](https://img.shields.io/badge/Portfolio-asaleh.dev-10B981?style=flat-square&logo=google-chrome&logoColor=white)](https://asaleh.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmed--saleh--swe-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-saleh-swe/)
[![Email](https://img.shields.io/badge/Email-a.saleh.dev%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:a.saleh.dev@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-Unix69-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/Unix69/)

</div>

---

### About

Final-year Computer Science student at **Alamein International University** (ABET-accredited, graduating May 2027) building backend and full-stack systems that hold up after `git push` — focused on clean architecture, observability, load testing, container reliability, and practical Agentic AI workflows.

---

### Experience & Leadership

**Full-Stack Software Engineer (Freelance)** — *Paradise Sharm Tours* (`Jan 2025 – Present`)
- Architected and deployed a 5-language (`EN/AR/RU/DE/IT`) tour booking platform with **Next.js 15, Express, MongoDB, Traefik v3, and Cloudflare Tunnel**, serving **174 MAU across 6 countries** (`91/100/92` Lighthouse, `0.9s` FCP, `0` CLS).
- Engineered observability and capacity gates with **Prometheus, Grafana, and k6** (up to **220 concurrent VUs**, 2-hour soak tests, `37,622` reqs at `187.9 ms` p95) alongside automated daily MongoDB backups (7-day retention), RBAC, and JWT refresh rotation.
- Built a **Sharp.js** WebP image variant pipeline and instrumented **PostHog, Google Analytics, and Plerdy** across 651 tracked users to drive two UX conversion iterations.

**Software Engineer Intern (IT Automation & DevOps)** — *Bibliotheca Alexandrina · ICT Sector* (`Jul – Aug 2026`)
- Built high-availability **Docker Compose** stacks (3 Apache containers behind **NGINX primary/backup failover**) and a **2-node Docker Swarm** cluster.
- Hardened container images (least-privilege non-root users, minimal attack surface) and documented repeatable patterns in [`docker-best-practices`](https://github.com/AbooSalh/docker-best-practices).

**Technical Head** — *AIU ICPC Community* (`Apr 2026 – Present`)
- Leading development of a Codeforces-style full-stack training platform (**Next.js + Node.js**) with problem archives, live contests, and real-time leaderboards for a **600-member** community; competed in **ECPC Day 2** (Aug 2026).

---

### Selected Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **AI Industrial Safety & Surveillance System** *(AIU Graduation Project · `AIU-SoftWave`)* | `RTSP` · `YOLO` · `ByteTrack` · `Backend API` · `ADRs` | Config-driven CCTV-to-safety-events platform (`p95 <= 5 s` latency budget, 6 written ADRs, pluggable `IStandardEvent` contract for post-MVP Agentic MCP assistant) |
| [**Greater Cairo Transportation Network**](https://github.com/AIU-SoftWave/Greater-Cairo-Transportation-Network) | `C#` · `ASP.NET Core` · `EF Core` · `Next.js` · `Leaflet` | Modular monolith routing 35 locations & 74 roads: **A\*** (**39% faster** than Dijkstra, 40% fewer expansions), **0/1 Knapsack DP** (**42%** over greedy), `< 2 ms` avg API via `IMemoryCache` |
| [**E-commerce REST API**](https://github.com/AbooSalh/ecommerce-api-expressjs) | `TypeScript` · `Node.js` · `Express` · `MongoDB` · `Stripe` | 8+ modules, Stripe webhooks, DRY `BaseController`, MFA-protected account deletion, security hardening, **62.4% Jest/Supertest** coverage |
| [**Docker Best Practices**](https://github.com/AbooSalh/docker-best-practices) | `Docker` · `NGINX` · `Docker Swarm` · `Linux` | Container image security hardening, NGINX HA failover configs, and Swarm deployment patterns |
| [**Express TypeScript Template**](https://github.com/AbooSalh/express-ts-template) | `TypeScript` · `Node.js` · `Express` | Reusable REST API starter with modular architecture, request validation, and centralized error handling |

---

### Core Stack

- **Backend & Languages:** `C#` · `ASP.NET Core` · `EF Core` · `TypeScript` · `Node.js` · `Express.js` · `Python` · `Java` · `SQL`
- **Frontend:** `Next.js` · `React` · `React Query` · `TailwindCSS` · `Radix UI`
- **Data & Infrastructure:** `PostgreSQL` · `MongoDB` · `MySQL` · `SQLite` · `Docker` · `Docker Swarm` · `NGINX` · `Traefik` · `GitHub Actions` · `AWS`
- **Observability & Testing:** `Prometheus` · `Grafana` · `k6` · `Jest` · `Supertest` · `xUnit` · `SonarQube`
