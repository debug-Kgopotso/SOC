# Cyber Security Monitoring

A personal portfolio rebuild of a security monitoring app. It is built in public and meant to be deployed later to Vercel.

**Every security event in this app is simulated.** The app does not scan, contact, or monitor a real network. Nothing here blocks real traffic or ingests live threat feeds.

The GitHub repository name is **SOC**. This is the second version. The first version stays at [Cyber-Security-MonitoringApp](https://github.com/debug-Kgopotso/Cyber-Security-MonitoringApp).

The full rebuild plan is in [`documentation/security_app_rebuild_plan.pdf`](documentation/security_app_rebuild_plan.pdf). Open tasks are in [`TASKS.md`](TASKS.md).

## Stack

| Part | Choice |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router |
| Backend | Java 25, Spring Boot 4.x, Spring Security, Spring Data JPA, Maven |
| Database | PostgreSQL 18, Flyway |
| Local database | Docker Compose |
| Tests | JUnit, Testcontainers, Vitest, Playwright |
| Hosting (later) | Vercel, hosted PostgreSQL such as Neon |

## Roles

| Role | Can do |
| --- | --- |
| Viewer | Read the dashboard, events, and threats. Default for every registration. |
| Analyst | Viewer rights, plus block and unblock, run the simulator, and read the audit log. |
| Admin | Analyst rights, plus manage users and unlock accounts. The first admin is created from environment variables at startup. |

## How this repo is built

One task from [`TASKS.md`](TASKS.md) per working day. Take the first unchecked task, finish only that task, then stop. Later phases stay empty until their task comes up.

Rough effort if you already know Spring and React: 8–12 weeks full time, or about 20–30 weeks at 15 hours a week.

## Local setup

Not ready yet. Phase 0 still has to install the toolchain, start PostgreSQL, and add CI. Copy `.env.example` to `.env` when that work starts, and keep real values out of Git.

## Left out of version one

Live packet capture, intrusion detection, outside threat feeds, real blocking, email or ticket alerts, multi-tenancy, and microservices.
