<div align="center">

# Hi, I'm Athul Nath T K 👋

### Full Stack Engineer · Multi-tenant SaaS & Marketplace Platforms

React · Node.js · NestJS · TypeScript · PostgreSQL · Stripe

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athul-nath-t-k-607b54279/)
[![Email](https://img.shields.io/badge/Email-18181B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tkathulnath@gmail.com)
![Open to Work](https://img.shields.io/badge/Open_to_Work-15803D?style=for-the-badge)

📍 Kochi, Kerala · Open to Kerala, Bengaluru, Hyderabad & Remote

</div>

---

## 👨‍💻 About

I'm a full stack engineer with 1.5+ years of professional experience building production SaaS and marketplace products. I work across the whole stack: database schema, secure REST APIs, payment flows and polished React frontends. I ship in fully remote Agile teams.

What I care about most: **tenant data isolation, money-handling correctness, and code other people can maintain.**

## 🚀 What I've Built

### WholeMartz: Multi-Vendor E-Commerce & Delivery Platform
*Siga Infotech · Dec 2025 – Present*

- Turborepo monorepo with **3 Express/TypeScript services, 51 TypeORM entities and 370+ REST endpoints** serving 5 React frontends
- Owned **payments and payouts**: signature-verified, idempotent Stripe webhooks and vendor settlement via Stripe Connect with per-vendor commission and a return-window holdback
- Built the **returns and refunds workflow**: vendor/admin approval, Stripe refunds, reverse-logistics pickups, transactional emails and PDF invoices
- Built the **delivery subsystem**: pincode-based routing, partners isolated in separate PostgreSQL schemas, live driver tracking over Socket.io
- Deployed backends to **AWS Lambda** via GitHub Actions (OIDC auth, change-based deploys)

### Cleets Cleaners: On-Demand Cleaning Marketplace
*Siga Infotech · May 2026 – Present*

- Top contributor (~60% of commits) across a customer/cleaner web + iOS/Android app (React, Capacitor), an admin portal and an Express + TypeORM API
- **Booking engine** with server-side price verification against Stripe charges (blocks client tampering) and slot-capacity scheduling that prevents double-booking
- **Polygon geofencing** with GPS-verified job start/finish, automated missed-visit handling and configurable cancellation/refund policies
- CRM ticketing with SLA tracking and live SSE updates; analytics reports backed by tuned PostgreSQL indexes

### Multi-Tenant SaaS Platform (50+ enterprise clients)
*Siga Infotech · Apr 2025 – Present*

- Tenant resolution middleware enforcing data isolation across clients
- JWT/OAuth2 auth with RBAC, following OWASP guidelines
- Optimized slow PostgreSQL endpoints through indexing and query restructuring; traced production slowdowns with AWS CloudWatch
- Built and documented a reusable React component library adopted across multiple feature areas
- **85% Jest coverage** on core modules

### MedApp: Healthcare Application *(in progress)*
Taking a collaborative college healthcare project (HIPAA-aligned records system with RBAC, audit logging and encryption) and modernizing it into an independently maintained app, with a focus on architecture, security and documentation.

## 🛠️ Tech Stack

| | |
|---|---|
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![TypeORM](https://img.shields.io/badge/TypeORM-E83524?style=flat-square) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white) |
| **Payments** | ![Stripe](https://img.shields.io/badge/Stripe_Checkout_&_Connect-635BFF?style=flat-square&logo=stripe&logoColor=white) ![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white) |
| **DevOps & Testing** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS_Lambda_·_EC2_·_S3-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white) |

## 🎯 Engineering Focus

- **Multi-tenancy:** tenant resolution, schema/row-level isolation, per-tenant config
- **Payments:** idempotent webhooks, Stripe Connect payouts, refunds, price-tamper protection
- **Security:** JWT/OAuth2, RBAC, OWASP practices, HIPAA-aligned design
- **Real-time:** Socket.io live tracking, Server-Sent Events
- **Performance:** query profiling, indexing, CloudWatch-driven debugging

## 📈 GitHub Stats

<div align="center">

![Athul's GitHub stats](https://github-readme-stats.vercel.app/api?username=Athul-Nath-tk&show_icons=true&hide_border=true&theme=default)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Athul-Nath-tk&layout=compact&hide_border=true&theme=default)

</div>

## 🌱 Currently Learning

Scalable system design · Advanced backend architecture · CI/CD and automated testing · Cloud-native development · AI-assisted engineering

## 📫 Let's Connect

I'm looking for **Full Stack, Backend or Frontend** roles where I can own features end to end.

- 💼 [LinkedIn](https://www.linkedin.com/in/athul-nath-t-k-607b54279/)
- ✉️ [tkathulnath@gmail.com](mailto:tkathulnath@gmail.com)

---

<div align="center">

*Building reliable software, one meaningful commit at a time.*

</div>