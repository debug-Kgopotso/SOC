# Daily tasks

Work the first unchecked item only. Check it off in this file when it is done, in the same commit as the work. Do not start the next task on the same day.

Estimates are from the rebuild plan and assume about 15 hours a week. A "task" is one checklist row, not a whole phase.

## Phase 0 — Setup (2–3 days)

Finished when PostgreSQL runs locally and the screen checklist is committed.

- [x] Create the repo with `frontend/`, `backend/`, and `database/` folders.
- [x] Add `.gitignore` and `.env.example` before the first commit.
- [ ] Write a checklist of every screen and action in the [old app](https://github.com/debug-Kgopotso/Cyber-Security-MonitoringApp). Put it in `documentation/screen_checklist.md`.
- [ ] Install JDK 25, Node LTS, and Docker, and record the versions in the README.
- [ ] Start PostgreSQL with Docker Compose.
- [ ] Add a GitHub Actions workflow that runs tests on each push, and extend it as code arrives.

## Phase 1 — Database (about 1 week)

Finished when an empty database builds itself from the migrations when the backend starts.

- [ ] Write `V1__create_tables.sql`: `users`, `security_events`, `threats`, `audit_logs`.
- [ ] Add constraints for role, severity, and status, and unique username, email, and threat IP.
- [ ] Add indexes on event time, severity, status, and audit time (`V2__add_indexes.sql`).
- [ ] Write optional development seed data with no real passwords.
- [ ] Create the Spring Boot project and connect Flyway to `database/migrations`.

## Phase 2 — Backend security (1.5–2 weeks)

Finished when tests prove each role is refused what it should not reach, and locked accounts cannot sign in.

- [ ] User entity, repository, service, and registration with input validation.
- [ ] Argon2id password hashing (Bouncy Castle). Store only the hash and a strength label.
- [ ] Login, logout, and current-user endpoints using HttpOnly, Secure, SameSite session cookies.
- [ ] Enable CSRF protection suited to a single-page app.
- [ ] Lock after 5 failed logins. Use the same error message for every failure. Rate-limit login, with counts in the database.
- [ ] Store sessions in PostgreSQL with Spring Session JDBC. Add its tables in a migration.
- [ ] Do a trial Vercel deployment once login works.
- [ ] Enforce roles on the server. Create the first admin from environment variables.
- [ ] Record register, login, logout, and failures in the audit log.

## Phase 3 — Backend features (1.5–2 weeks)

Finished when every endpoint in the API table works and has a test.

- [ ] Dashboard summary: counts by severity and failed logins in the last hour.
- [ ] Events list with paging and filters.
- [ ] Threat list, block, and unblock.
- [ ] Simulator for all event types, with every row flagged as simulated.
- [ ] Audit log and user management endpoints.
- [ ] One consistent error format and OpenAPI documentation.

## Phase 4 — Frontend foundation (about 1 week)

Finished when a user can register, sign in, refresh the page, and stay signed in.

- [ ] Create the Vite project. Proxy `/api` to the backend in development.
- [ ] Dark theme, page layout, and navigation.
- [ ] One API client that sends cookies and the CSRF token and handles errors.
- [ ] Home, register, and login pages. Protected routes. Logout.

## Phase 5 — Frontend screens (2–3 weeks)

Finished when every item on the Phase 0 checklist works in the new app.

- [ ] Dashboard with severity counts, failed logins, and active events.
- [ ] Threat page with block and unblock for analysts and admins.
- [ ] Simulator controls, with a visible "Simulated data" label.
- [ ] Audit log and user administration pages.
- [ ] Loading, empty, error, and access-denied states.

## Phase 6 — Testing and hardening (about 1 week)

Finished when all tests pass from a clean clone.

- [ ] Fill backend test gaps using Testcontainers with real PostgreSQL.
- [ ] Component tests and one end-to-end test: login, simulate, block, check the audit log.
- [ ] Check for dependency vulnerabilities, security headers, and secrets in Git.

## Phase 7 — Deploy to Vercel (3–5 days)

Finished when the public link supports register, login, the dashboard, and the simulator, and sessions survive a quiet period.

- [ ] Write `Dockerfile.vercel`: build React, and copy it and the migrations into the Spring Boot image.
- [ ] Serve the React pages and `/api` from one app. Refreshing a page route must work.
- [ ] Listen on the `PORT` variable. Read the real visitor address from the proxy headers.
- [ ] Create the hosted PostgreSQL database. Use a least-privilege app account if possible.
- [ ] Set database, password, and first-admin values as Vercel environment variables.
- [ ] Import the GitHub repo into Vercel so each push deploys.
- [ ] Point preview deployments at a separate database, and test a restore.

## Phase 8 — Publish on GitHub (2–3 days)

Finished when a stranger can understand, run, and try the project from the README alone.

- [ ] README: purpose, screenshots, live demo link, stack, local setup, and deployment.
- [ ] State clearly that all events are simulated and no real network is monitored.
- [ ] Add a licence (MIT is a common choice) and link the old repo as the first version.
- [ ] Check the Git history for secrets, and replace any that were ever committed.
- [ ] On the register page, tell visitors this is a demo and not to reuse a real password.
- [ ] Say what personal data is stored (email, IP address) and how to have it deleted.

## API to build

| Method and path | Purpose | Access |
| --- | --- | --- |
| `POST /api/auth/register`, `/login` | Create account, sign in | Public |
| `POST /api/auth/logout`, `GET /api/auth/me` | Sign out, current user | Signed in |
| `GET /api/dashboard` | Summary counts | Signed in |
| `GET /api/events`, `/api/threats` | Lists | Signed in |
| `POST /api/threats/{id}/block`, `/unblock` | Change blocked flag | Analyst, Admin |
| `POST /api/simulator/runs` | Create practice rows | Analyst, Admin |
| `GET /api/audit-logs` | Audit history | Analyst, Admin |
| `GET /api/users`, `PATCH /api/users/{id}` | List, change role, unlock | Admin |
