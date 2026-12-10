# Cyber Security Monitoring

A personal portfolio rebuild of a security monitoring app. It is built in public and meant to be deployed later to Vercel.

**Every security event in this app is simulated.** The app does not scan, contact, or monitor a real network. Nothing here blocks real traffic or ingests live threat feeds.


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


## Local setup

Not ready yet. Phase 0 still has to install the toolchain, start PostgreSQL, and add CI. Copy `.env.example` to `.env` when that work starts, and keep real values out of Git.

## Left out of version one

Live packet capture, intrusion detection, outside threat feeds, real blocking, email or ticket alerts, multi-tenancy, and microservices.
