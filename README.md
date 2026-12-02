<div align="center">

<img src="media/ken3a-icon.png" width="64" alt="Ken3a logo">

# Ken3a

**Software that runs the office of a cleaning business.**<br>
Scheduling, a crew app, quotes, invoices, payroll, hiring, and an AI assistant that only acts when the owner says yes.

In production, used daily by cleaning companies · English & French · [ken3a.com](https://ken3a.com)

</div>

> **This repository is a showcase. The source code is private.**
> Every screenshot and clip comes from the app's demo company, so the names, addresses and amounts are made up.
> Every image has a light and a dark version, and shows the one that matches your screen.

<!-- VIDEO: edit this file on github.com and drag upload-to-github/ken3a-tour.mp4 onto this line.
     GitHub uploads it and puts a playable link here. Then delete this comment. -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/home-dark.webp">
  <img src="media/home-light.webp" alt="Ken3a home screen: today's visits, crew on the clock, revenue this month, and the AI assistant panel">
</picture>

---

## What it does

The owner of a cleaning company spends their evenings on everything around the cleaning: rebuilding the day when someone calls in sick, sending addresses and gate codes, chasing invoices, working out payroll with a calculator. Ken3a does that office work. It drafts and prepares, and nothing goes to a client or a cleaner until the owner approves it.

### Schedule: the week on one board

Recurring cleans (every 1 to 8 weeks), one-time jobs and every cleaner on one board, with the week's revenue, hours, taxes and crew pay above it. Auto-assign suggests who goes where. Drag a visit to move it, and Ken3a asks who should be told: the cleaner, the customer, both, or nobody.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/sched-move-dark.gif">
  <img src="media/sched-move-light.gif" alt="Dragging a visit to a new day, then choosing who gets notified">
</picture>

### An assistant that answers from the real numbers

Ask how the month went, who owes money or who's free tomorrow, typed or out loud, in the app or on Telegram. It answers from the business's own data. When asked to change something, it shows exactly what will change and waits for a yes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/ai-ask-dark.gif">
  <img src="media/ai-ask-light.gif" alt="Asking 'Who owes me money?' and getting a precise answer">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/ai-do-dark.gif">
  <img src="media/ai-do-light.gif" alt="The assistant proposes moving a visit and waits for Yes">
</picture>

### A crew app for the cleaners, and a live view for the owner

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/crew-day-dark.webp">
  <img src="media/crew-day-light.webp" align="right" width="220" alt="Crew app: today's visit with address, booked time and Navigate button">
</picture>

Each cleaner gets their own app, native on Android and built with Capacitor:

- **Today, Week and Check-in** tabs: their visits, rooms and booked time
- **The address**, with one-tap navigation
- **GPS clock-in** at the door
- **More time?** They ask right from the visit
- **English or French**, light or dark

On the owner's side, **On the Clock** shows who is working, who is late and who is running over, updated every 30 seconds.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/ontheclock-dark.webp">
  <img src="media/ontheclock-light.webp" alt="On the Clock: who is working now, late clock-ins, and scheduled vs clocked time for each cleaner">
</picture>

### Customers, quotes and invoices

Each customer has one page: service plan, home and work order, billing, messages and history, plus a checklist of what's missing. Quotes are priced from the company's own price book. Finished visits become invoices with Québec sales taxes (GST/QST) included. Customers pay by saved card (Stripe or Square), cash, or Interac e-Transfer, and incoming e-Transfers are matched to their invoice. Customers also get their own portal: upcoming visits, invoices, messages and reschedule requests.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/customers-detail-dark.webp">
  <img src="media/customers-detail-light.webp" alt="Customer profile with status steps, profile completeness and what they owe">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/quote-dark.gif">
  <img src="media/quote-light.gif" alt="Building a quote: service, rooms, how often, add-ons">
</picture>

### Payroll and profitability

Payroll is built from clocked hours, tips and bonuses, with a statement PDF for each person. The profitability view shows what's left after crew pay for each customer and each service, so the owner can see which clients need a rate raise.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/payroll-dark.webp">
  <img src="media/payroll-light.webp" alt="Pay board: hours, pay, tips and balances per cleaner, with Pay buttons">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/profitability-dark.webp">
  <img src="media/profitability-light.webp" alt="Profitability: margin overall, by customer and by service">
</picture>

### Hiring and HR

Applicants come into a pipeline. From there: interviews, onboarding, training, documents, performance and team surveys.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/hr-hiring-dark.webp">
  <img src="media/hr-hiring-light.webp" alt="Hiring pipeline with applicants, source, stage and next step">
</picture>

### Also inside

- **46 automations**, each one a switch: appointment reminders, quote follow-ups, collections, booking notifications, review requests and more
- **Website builder** with an AI editor ("make the hero say…", "add an FAQ"), in English and French, with landing pages and online booking with a card deposit
- **Email marketing:** campaigns, automated flows, templates and analytics
- **Shared inbox:** texts, emails and calls in one thread per contact, with AI-drafted replies the owner approves
- Memberships, inventory, work orders, photo records, quality checks and reports
- **Setup by conversation:** Ken3a asks about services, prices, team and hours, and configures itself from the answers
- A built-in help guide with short looping clips, in English and French

---

## By the numbers

| ~550,000 | ~9,900 | 1,336 | 46 | 1,838 |
|:---:|:---:|:---:|:---:|:---:|
| lines of code | automated tests | API endpoints | automations | commits since May 2026 |

- **Code:** Python 379k lines · JavaScript/React 137k · CSS 34k, across ~480 React components
- **Tests:** 8,779 backend and 1,100+ frontend, about 168,000 lines of test code
- **Version 10.5**, in English and French (Québec)

<sub>As of December 2026.</sub>

---

## How it's built

```mermaid
flowchart TB
  subgraph clients["Who uses it"]
    owner["Owner app<br/>React PWA"]
    crew["Crew app<br/>native Android"]
    portal["Customer<br/>portal"]
    site["Website +<br/>online booking"]
  end

  nginx["Nginx"]

  subgraph api["FastAPI · Python"]
    routes["1,336 endpoints<br/>split by domain"]
    loops["46 automations<br/>in-process loops"]
    ai["AI layer<br/>Claude, GPT-4o fallback"]
  end

  pg[("PostgreSQL<br/>row-level security<br/>per tenant")]
  redis[("Redis")]
  ext["Stripe · Square · Twilio<br/>Resend · Telegram<br/>Google Calendar · IMAP · ntfy"]

  owner & crew & portal & site --> nginx
  nginx --> routes
  nginx ~~~ loops & ai
  routes & loops --> pg
  routes --> redis
  loops & ai --> ext
```

**Stack:** Python, FastAPI, SQLAlchemy 2, PostgreSQL, Redis, React, Vite, Capacitor, Leaflet, React Flow, Recharts, Docker Compose, Nginx, Anthropic Claude API, OpenAI API, Stripe, Square, Twilio, Resend.

### Engineering highlights

- **Built by one developer with Claude Code.** Ken3a was designed and built by one developer, with [Claude Code](https://claude.com/claude-code) as a pair programmer across the whole stack. The guard rails below are what keep that safe at this size: a change that breaks a rule fails before it can ship.
- **Multi-tenant, walled twice.** Every business's data is separated by PostgreSQL row-level security and again by a tenant wall in the ORM layer. Tests check that every customer-related table stays inside the tenant the transaction is pinned to.
- **Deploys that can't skip the tests.** Every release runs lint, then the frontend tests, then the full backend suite (~8,800 tests). If any step fails, nothing ships. There is no override flag, on purpose.
- **Architecture rules written as tests.** The full URL surface is a committed snapshot, so any API change shows up as a reviewable diff. Other tests catch a route registered twice, a Python name used but never defined (and the reverse), route order quietly mattering, and CSS selectors colliding across files.
- **Refactored while live.** A 7,179-line router was split by domain. No router may now pass ~1,200 lines, and a ratchet test stops new cross-layer imports.
- **Automations moved in-house.** The automations that used to run in an external workflow tool were moved into the app's own background loops, and the tool was removed from the server.
- **AI proposes, people approve.** Claude is the primary model and GPT-4o the fallback. Anything that reaches a customer or a cleaner is a draft until the owner says yes.
- **Every screen in both themes and both languages.** Light and dark switch live. A test fails the deploy if a core screen has no help article or if any help text is missing its French.
- **Release notes on every update.** Each deploy publishes a plain-English note that users see in the app.

---

<div align="center">

Designed and built by [Mike](https://www.linkedin.com/in/mike-manukyan/) with Claude Code · [LinkedIn](https://www.linkedin.com/in/mike-manukyan/) · [ken3a.com](https://ken3a.com)

<sub>© 2026 Ken3a. All rights reserved. The source code is not public.</sub>

</div>

<!-- When the YouTube course is public, add a line here: More videos: https://www.youtube.com/@ken3a-app -->
