# Reservation Radar: booking operations for a travel agency network

**A multi-branch web app (PWA) that follows every trip from booking to return: documents, checks, vouchers, passports, insurance and airline check-in for each leg, with reminders and push notifications sent to the right person.**

Built by [Nicholas Thaylor](https://www.linkedin.com/in/nicholas-thaylor/) · React 19 · Java 21 · Spring Boot · PostgreSQL

> This is a case study. The source code is private because it is an internal tool. Happy to walk through it in a call.

![Daily reminders dashboard](docs/dashboard.png)

| Operations view (desktop) | Booking detail (mobile) |
|---|---|
| ![Operations view](docs/operations.png) | ![Booking detail on mobile](docs/mobile-detail.png) |

<sub>Screenshots from the app's end-to-end test environment: every name, booking and number on screen is fictitious, and the client's brand name was removed.</sub>

---

## The problem

I work at the counter of a travel agency. Every trip has a chain of deadlines: documents, checks, the voucher, passport, insurance, and an airline check-in window that differs by carrier. These were tracked by hand. When an agent was off for the day, the deadlines of that agent's customers had no owner, and a missed check-in means an angry customer at the airport.

## What it does

- **One timeline per booking**, from sale to return, with every milestone and its deadline.
- **Check-in windows by airline**, based on each carrier's published rules.
- **A reminder queue on the dashboard** plus **push notifications on the phone** (installable PWA).
- **Coverage:** when an agent is off, the system hands that agent's deadlines to whoever is covering that day.
- **Multi-branch and multi-region**, with five roles: super admin, regional manager, store manager, supervisor, agent.
- **Team, days off, reports and a full audit log.**
- **Per-branch time zones** for every business decision.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    SPA["React 19 + Vite · PWA"]
    SW["Service worker<br/>cache + push"]
  end
  subgraph Cloudflare
    Pages["Pages<br/>static + security headers"]
    Keep["Worker keep-alive"]
  end
  API["Spring Boot API · Java 21<br/>Render · Docker"]
  DB[("PostgreSQL<br/>Supabase")]
  Push["Web Push<br/>(VAPID)"]
  Mail["Gmail API<br/>invites + recovery"]

  Pages --> SPA
  SPA -- HTTPS + JWT --> API
  SW <-- push --> Push
  API -- JDBC --> DB
  API --> Push
  API -- OAuth 2.0 --> Mail
  Keep --> API
```

The backend follows a layered structure (controller → service → repository → model, with DTOs on every boundary). On the frontend, `App.jsx` only composes the app: state and API calls live in hooks, and the business rules are pure functions with their own tests.

## Engineering highlights

### Security that lives on the server
- **JWT carrying a credential version:** changing or resetting a password invalidates every previous session.
- **Role-based routes plus branch-level scoping.** Every query is limited to the user's branches, matched by ID. Regional managers see the active branches of their regions. Agents see their own bookings and the ones they're covering today.
- **Hiding a button is never the protection.** One automated test runs *every route of the OpenAPI contract* as a user from another branch and as a manager from another region, and expects a refusal.
- Login rate limiting, a password policy, secrets only in environment variables, and sensitive fields (password, push token) never serialized.
- **Personal data (LGPD) inventory**: what is stored, why, how it's protected and the known gaps.

### Background jobs that don't lie
- A scheduler scans open milestones every minute during business hours, assigns coverage, builds a summary per shift and per-booking alerts.
- It writes in a short transaction and sends push notifications **only after the commit**, so nobody gets alerted about something that was rolled back.
- Date rollover runs per time zone at 00:05 local time for each branch.

### Performance measured, not guessed
I wrote a load test that seeds a realistic database (**50 branches, 200 people, 10,000 bookings**) and simulates concurrent users:

- **100 concurrent users for 5 minutes: 11,202 requests, 0 errors.**
- Found that the connection pool was the second bottleneck: tuning it **cut total p95 latency from 421 ms to 188 ms**.
- Queries use `@EntityGraph` to avoid N+1, and the security filter loads a user with branches and days off in **a single query**.
- Production SLOs: p95 < 300 ms and p99 < 1 s on the main dashboard, error rate < 0.1%.

### Quality
- **64 backend test files** (JUnit, Spring Boot Test, embedded PostgreSQL) and **55 frontend specs** (unit + Playwright E2E).
- **18 versioned database migrations** (Flyway).
- OpenAPI contract generated from the code.
- Own design system ("Atlas"): tokens, components, light/dark themes, keyboard navigation and reduced-motion support.

### Zero-cost pilot, production-ready path
- The pilot runs entirely on free tiers: Cloudflare Pages + Workers, Render, Supabase.
- A deployment kit (`docker compose` with database, API and site), backup and restore procedures, and a demo environment with fake data for stakeholders.

## AI-assisted engineering

I built this with AI agents working as an engineering team: I own the architecture, the business rules and the review; agents explore, implement and review in parallel under written project rules (`AGENTS.md`). Every architecture decision is documented, so the system stays maintainable by a person, not just by an AI.

## Status

- ✅ Bookings, milestones, airline check-in windows, reminders and push
- ✅ Multi-branch, multi-region, five roles, coverage, audit log
- ✅ Load-tested, demo environment, deployment kit
- ⏳ Rollout plan for the agency network

**Results so far:** the system is in its pilot phase, so there are no usage numbers to publish yet. What is measured today is engineering: 100 concurrent users for 5 minutes (11,202 requests) with zero errors, p95 cut from 421 ms to 188 ms by tuning the connection pool, and a test that tries every API route as a user from another branch. Real usage numbers will be added here once the rollout produces them.

## Tech stack

**Frontend:** `React 19` `Vite` `PWA` `Service Worker` `Web Push` `Axios` `Three.js` `Playwright` `Oxlint`
**Backend:** `Java 21` `Spring Boot` `Spring Security` `JWT` `Spring Data JPA` `Flyway` `PostgreSQL` `JUnit` `Gradle`
**Infra:** `Cloudflare Pages` `Cloudflare Workers` `Render (Docker)` `Supabase` `Gmail API (OAuth 2.0)`

---

[LinkedIn](https://www.linkedin.com/in/nicholas-thaylor/) · [nntecnologia.com](https://nntecnologia.com)
