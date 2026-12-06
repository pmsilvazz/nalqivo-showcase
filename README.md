<div align="center">

# Nalqivo

**Online booking, calendar and operations for appointment-based businesses.**<br>
Barbershops · Hair salons · Nail & beauty studios · Florists

[![Status](https://img.shields.io/badge/status-in%20production-2ea043?style=flat-square)](https://igorbarbeirobookings.social/marcar)
[![Client](https://img.shields.io/badge/paying%20client-live-1f6feb?style=flat-square)](https://igorbarbeirobookings.social/marcar)
[![Stack](https://img.shields.io/badge/Cloudflare%20Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://nalqivosoftware.com)
[![Frontend](https://img.shields.io/badge/React%2019%20%2B%20TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://nalqivosoftware.com)
[![Location](https://img.shields.io/badge/Porto%2C%20Portugal-🇵🇹-24292f?style=flat-square)](https://nalqivosoftware.com)

[nalqivosoftware.com](https://nalqivosoftware.com) · [Live client booking page](https://igorbarbeirobookings.social/marcar)

<br>

<img src="screenshots/marketing.png" alt="Nalqivo — Marketing site hero with interactive 3D stage" width="100%" />

</div>

> [!NOTE]
> **Private source code.** Nalqivo is a commercial product in active production, so this repository is a public showcase of what it does, how it is architected and what I built. I am happy to walk through the architecture and codebase in an interview.

---

## Product tour

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Customer booking page</strong><br>
      <sub>24/7 branded booking in under a minute — no app, no account, express next-slot shortcut.</sub>
      <br><br>
      <img src="screenshots/booking.png" alt="Branded customer booking page with express next-slot button" width="100%" />
    </td>
    <td width="50%" valign="top">
      <strong>Business dashboard</strong><br>
      <sub>Live day &amp; week schedule, KPIs, next client in the chair and one-tap visit completion.</sub>
      <br><br>
      <img src="screenshots/dashboard.png" alt="Business dashboard showing today's schedule, revenue and next client" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <strong>Daily summary &amp; end-of-day close</strong><br>
      <sub>Instant breakdown across services, tips, retail extras and payment methods (cash, MB WAY, card), with one-tap corrections.</sub>
      <br><br>
      <img src="screenshots/daily-summary.png" alt="Daily summary modal with services, tips, products and payment breakdown" width="76%" />
    </td>
  </tr>
</table>

<sub>*Dashboard and daily summary screenshots use synthetic demo data.*</sub>

---

## The problem

Small appointment-based businesses still run on paper calendars, phone calls and back-and-forth WhatsApp messages. Customers can only book while the shop is open, no-shows leave empty chairs, and closing the day means adding up cash, card and MB WAY payments by hand.

## What Nalqivo does

Nalqivo brings the entire flow between *"I'd like to book"* and *"day closed"* into one multi-tenant platform, tailored to each business's own logo, colours, services, staff schedules and booking rules.

### For the customer

- **24/7 branded booking page** with no app to install and no account to create
- **Under-a-minute flow:** choose a service, pick a time, leave your name and phone number
- **Two-tap repeat bookings:** returning clients get their usual service pre-selected and an express button for the next open slot (*"Book now: tomorrow at 11:00"*)
- **Self-service management:** instant confirmation with a `.ics` calendar download and a private link (`#token=…`) to view, reschedule or cancel without calling the shop

### For the business

- **Calendars & staff:** day and week views (with drag-and-drop rescheduling), per-staff services, weekly hours, breaks, blocked slots, holidays and special opening hours. Staff accounts see only their own calendar; owners manage clients, pricing, payments and settings
- **Client records:** permanent client profiles with visit history, private preferences (never exposed outside the dashboard) and one-tap rebooking
- **Payments & daily close:** cash, card and MB WAY payments, tips, retail products/extras (with unit prices snapshotted at sale time), payment audit history and a **Daily summary** modal to close the day in seconds
- **Reports & operations:** monthly revenue (services, tips, products), clients served, returning rate, calendar occupancy, online booking share, expense tracking, cash balance, formula-safe CSV exports for the accountant, and a **System status** view tracking unpaid/overdue visits, messaging health and verified database backups
- **Staff alerts:** encrypted Web Push notifications (VAPID) on phone and desktop for new, changed and cancelled bookings, a 1-hour pre-visit reminder and a 21:00 daily summary alert

### Running on its own

- **Atomic scheduling:** rescheduling frees the old slot and claims the new one in a single transaction; SQLite triggers enforce no double bookings and no overlaps with closed periods
- **Server-enforced rules & idempotency:** minimum notice, booking horizon, per-staff opening hours and Europe/Lisbon DST transitions are enforced on the server, with 24-hour idempotency keys so flaky mobile connections never create duplicate bookings
- **Scheduled automation:** a Cloudflare Worker cron runs every minute to dispatch notifications, expire stale requests, send owner reminders and run the opt-in data-retention policy (with optional Cloudflare Queue fan-out for higher volume)
- **Automated client messaging:** official WhatsApp Business Cloud API (Meta) for confirmations and 24 h / 3 h reminders with separate opt-in, signed delivery webhooks and `STOP` / `PARAR` handling, alongside per-tenant encrypted support for email (Resend) and SMS (Twilio) with atomic daily/monthly budget caps. *Built and tested; WhatsApp is being switched on as the client's Meta Business account is approved.*

---

## How a booking flows

```mermaid
flowchart TD
    A[Customer opens<br>the booking page] --> B[Picks service<br>and time]
    B --> C[Booking lands in<br>the staff calendar]
    C --> D[Confirmation with<br>private #token link]
    D --> E[Reminders<br>24 h and 3 h before]
    E --> F{Change<br>needed?}
    F -- yes, via private link --> G[Atomic reschedule:<br>calendar updates, old slot reopens]
    G --> E
    F -- no --> H[Visit, payment & extras recorded,<br>daily summary closed]
```

The platform is structured as three layers in one system: the **customer booking page**, the **business dashboard** (calendar, clients, staff, payments, reports, operations) and a **shared foundation** handling tenant isolation, scheduling rules, notifications, backups and data protection.

---

## In production

- **Paying client — Barbearia Igor Araújo** (Barcelos, northern Portugal) runs on Nalqivo every day:
  - Customers book 24/7 on a page in his own brand ([see it live](https://igorbarbeirobookings.social/marcar))
  - Igor manages his week, holiday blocks, client records and preferences, retail extras, tips, reports and daily close from the dashboard
- **Public company site — [nalqivosoftware.com](https://nalqivosoftware.com)** runs as an isolated Cloudflare Worker with its own D1 database for the consultation booking calendar and Cloudflare Email Routing, so marketing deploys never touch the production app or client data

## Business model

A monthly subscription with no upfront cost. Setup, maintenance and ongoing support are included.

| Plan | Price | Included |
|---|---|---|
| **Solo** | €19.99/month + VAT | 1 professional, branded booking page, calendar, clients, payments & reports |
| **Team** | €39.99/month + VAT | Up to 5 professionals, individual calendars & hours, advanced reports |
| **Custom** | Quote | Larger teams and custom integrations |

---

## Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, TypeScript, Vinext (Next.js App Router on Vite), Tailwind CSS 4, Recharts, Zod |
| **Marketing site** | Separate Cloudflare Worker (`nalqivo-site`), static SPA, interactive Three.js / WebGL 3D stage (with reduced-motion & CSS fallback), consultation scheduler, Cloudflare Email Routing, PT & EN |
| **Backend** | Cloudflare Workers (TypeScript), 1-minute cron trigger, optional Cloudflare Queues for notification fan-out |
| **Database & storage** | Cloudflare D1 (SQLite) with SQL-first Drizzle migrations & triggers; private Cloudflare R2 bucket for tenant media |
| **Messaging** | WhatsApp Business Cloud API (Meta) with HMAC-signed webhooks; Resend (email) & Twilio (SMS) with per-tenant encrypted credentials; Web Push (VAPID / RFC 8291) |
| **Auth & security** | Better Auth, TOTP 2FA (with replay prevention), Cloudflare Turnstile, nonce-based CSP, HSTS, hashed `#token` private links, per-IP rate limiting |
| **Billing & domains** | Stripe subscriptions & signed webhooks; custom domain DNS verification & Cloudflare for SaaS TLS provisioning |
| **Testing** | ~100 Node test runner unit tests + isolated Worker integration suites (bookings, WhatsApp, operations, 100k-visit scaling, and a 21-group multi-tenant SaaS suite) |

## Engineering highlights

- **Multi-tenant from the database up.** Every request runs inside an `AsyncLocalStorage` tenant context with a D1 adapter that wraps reads in `NOT MATERIALIZED` `tenant_id`-filtered CTEs (and scopes staff accounts to their own `staff_id`), enforces explicit `tenant_id` predicates on mutations, and pairs with SQLite triggers to block cross-tenant references and slot overlaps.
- **Built for the open screen — verified at 100k visits.** The dashboard fetches only the visible week, polls a lightweight revision counter every 30 s (pausing when the tab is hidden), and paginates clients via cursors with server-side accent-insensitive prefix search for Portuguese names. SQLite VM benchmarks stay flat (**54 instructions** for indexed agenda reads, **46** for revision checks) from 1,000 to 100,000 historical visits.
- **Privacy and security by design.** Private booking links pass tokens in the URL fragment (`#token=…`) so they never hit server requests or logs and are stored only as hashes; client preferences never leave the dashboard or enter external messages; per-tenant provider keys are encrypted at rest with AES-GCM (using `tenant_id` as AAD); and an opt-in retention policy anonymises old client records while keeping financial totals intact.
- **Safe concurrency and idempotency.** Booking submissions carry an idempotency key that recovers the original booking and private link for 24 h on retries, payment updates use optimistic revision checks with an audit trail, and rescheduling swaps slots atomically.
- **Phone-first, zero-overflow UX.** Most customers book on their phone, so the booking flow, dashboard and marketing site each have dedicated mobile layouts with 44 px touch targets and sticky action bars.

---

## My role

Founder and sole developer. I designed, built and operate the product end to end: booking flow, business dashboard, multi-tenant backend, automated messaging, billing, marketing site and Cloudflare infrastructure. I also handle client onboarding, from the first call to configuring their live page.

## Roadmap

- [ ] WhatsApp confirmations and reminders live for every client
- [ ] A dedicated website for each business
- [ ] More automations

---

<div align="center">

Built by **Pedro Silva** · [GitHub](https://github.com/pmsilvazz) · [LinkedIn](https://www.linkedin.com/in/pmsilvaa)

</div>
