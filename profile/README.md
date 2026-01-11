
# 💈 BarberOS

**BarberOS** is an open-source, multi-tenant SaaS platform designed to power modern barbershops — from appointment scheduling to financial management and customer loyalty.

Our mission is to give barbershop owners **full operational control**, **clean analytics**, and **digital presence**, without complexity or vendor lock-in.

---

## 🚀 What We’re Building

BarberOS is a modular platform composed of independent services and frontends, designed to scale from small shops to multi-location businesses.

### Core Features
- 🏢 **Multi-Tenant Architecture**
  - Isolated data per barbershop
  - Role-based access (owner, barber, staff)

- 📅 **Scheduling & Appointments**
  - Barber availability management
  - Client bookings & cancellations
  - Automated reminders

- 🌐 **Custom Landing Pages**
  - Public booking pages per tenant
  - Custom domains support
  - Services & pricing display

- 📊 **Admin Dashboard**
  - Cash in / cash out tracking
  - Sales & period reports
  - Products & services management
  - Barber performance metrics

- 💳 **Subscriptions & Loyalty**
  - Payment gateway integration
  - Recurring plans & fidelity programs
  - Webhook-driven billing system

---

## 🧱 Architecture Principles

- **API-first**
- **Multi-tenant by design**
- **Event-driven billing**
- **Stateless services**
- **Infrastructure as Code**
- **Security and data isolation by default**

---

## 🛠 Tech Stack

| Layer | Technology |
|-----|-----------|
| Backend | FastAPI (Python) |
| Frontend | Next.js / React |
| Database | PostgreSQL |
| Cache & Queues | Redis |
| Hosting | Container-based (Cloud Run compatible) |
| Payments | Stripe / Mercado Pago |
| Auth | JWT / OAuth2 |
| Observability | Sentry, structured logs |

---

## 📦 Repositories

| Repository | Description |
|----------|-------------|
| `barberos-api` | Core backend (FastAPI, multi-tenant) |
| `barberos-dashboard` | Admin dashboard per tenant |
| `barberos-landing` | Public booking & landing pages |
| `barberos-billing` | Subscription & payment logic |
| `barberos-infra` | Infrastructure & deployment configs |
| `barberos-docs` | Architecture, ADRs & API docs |

---

## 📐 Design Goals

- Clean domain boundaries
- Explicit tenant context
- No shared mutable state across tenants
- Predictable billing & reporting
- Easy onboarding for non-technical users

---

## 🔐 Security & Compliance

- Tenant-level data isolation
- Secure secrets management
- Auditable financial operations
- Webhook signature validation
- Strict permission boundaries

---

## 🤝 Contributing

We welcome contributions focused on:
- Backend architecture
- Data modeling
- Observability
- Frontend UX
- Documentation & ADRs

Please read the contribution guidelines in each repository before opening PRs.

---

## 🧭 Status

BarberOS is in **active development**.
APIs and architecture may evolve rapidly in early stages.

---

## 📬 Contact

Have ideas, feedback, or want to collaborate?

Open an issue or start a discussion — we’re building this in the open.

---

**Built with focus on real businesses, not demos.**
