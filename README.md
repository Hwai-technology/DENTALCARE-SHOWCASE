<div align="center">

# DentalCare SaaS

### Multi-Tenant, Multi-Branch Dental Clinic Management Platform

*Clinical precision for modern dental practices — built for Spain, the European Union, UK, and MENA.*

[![Status](https://img.shields.io/badge/Status-Active%20Development%20%7C%20UI%20Showcase-263D32?style=for-the-badge)](#project-status)
[![Market](https://img.shields.io/badge/Market-Spain%20%2F%20EU-B18A55?style=for-the-badge)](#spain--eu-regulatory-considerations)
[![Accessibility](https://img.shields.io/badge/Accessibility-WCAG%202.2%20AA%20Target-263D32?style=for-the-badge)](#warm-luxury-clinical-design-system)
[![i18n](https://img.shields.io/badge/i18n-EN%20%7C%20ES%20%7C%20AR%20(RTL)-B18A55?style=for-the-badge)](#multilingual-and-rtl-support)

![DentalCare SaaS — Public Website Hero (Light Theme, English)](<assets/images/public-website/home (1).png>)

[Clinical Gallery](docs/gallery-clinical.md) · [Odontogram Gallery](docs/gallery-odontogram.md) · [Platform & Public Gallery](docs/gallery-platform-and-public.md) · [Features](docs/features.md) · [Architecture](docs/architecture.md) · [Image Inventory](docs/image-inventory.md)

</div>

---

> **Public Showcase Notice:** This directory is a **public product and documentation showcase** for **DentalCare SaaS**. Proprietary source code, environment files, and database assets remain private. All screenshots use synthetic demonstration data.

## 1. Platform Overview & Four Applications

**DentalCare SaaS** unifies the full dental lifecycle (`Patient -> Examination -> FDI Odontogram -> Diagnosis -> Treatment Plan -> Procedure -> Immutable Invoice -> Payment -> Follow-Up`) across four strictly isolated application surfaces:

| Surface | Route Scope | Primary Users | Responsibility |
|---|---|---|---|
| **SaaS Platform Admin** | `/platform/*` | Platform Operators | Tenants, global regions, B2B subscription plans, operator RBAC, audit trails |
| **Clinic Management System** | `/org/*`, `/clinic/*` | Dentists, Staff, Owners | FDI Odontogram, EMR, scheduling, imaging, AI assistant, inventory, finance, reports |
| **Patient Portal** | `/portal/*` | Patients | Appointments, shared treatment plans, prescriptions, documents, consents, invoices |
| **Public Website** | `/` | Public Visitors | Clinic directory, privacy-safe patient booking, SaaS demo booking, EN/ES/AR showcase |

## 2. Featured Screenshots Gallery (26 Verified UI Screens)

### Clinical & Operational Workspace
*Full galleries: [docs/gallery-clinical.md](docs/gallery-clinical.md) · [docs/gallery-odontogram.md](docs/gallery-odontogram.md) (8 Desktop & Mobile Odontogram Views)*

#### Clinic Operational Dashboard (`DentalCare Group.png`)
![Clinic Operational Dashboard](<assets/images/dashboard/DentalCare Group.png>)

#### Interactive FDI Odontogram (8 Verified Desktop & Mobile Views)
*UI Prototype Verified (Backend Planned: Phase 4) · Detailed captions: [docs/gallery-odontogram.md](docs/gallery-odontogram.md)*

![Interactive FDI Odontogram — 3D GLB Model](<assets/images/clinical/odontogram/Interactive FDI Odontogram .png>)

| Primary Quadrants (`Interactive FDI Odontogram -2.png`) | Surface Matrix (`Interactive FDI Odontogra-3 .png`) |
|---|---|
| ![Odontogram Primary Quadrants](<assets/images/clinical/odontogram/Interactive FDI Odontogram -2.png>) | ![Odontogram Surface Matrix](<assets/images/clinical/odontogram/Interactive FDI Odontogra-3 .png>) |

| Primary Realistic Jaw (`Interactive FDI Odontogram -4.png`) | Permanent Realistic Jaw (`Interactive FDI Odontogram -5.png`) |
|---|---|
| ![Primary Realistic Jaw](<assets/images/clinical/odontogram/Interactive FDI Odontogram -4.png>) | ![Permanent Realistic Jaw](<assets/images/clinical/odontogram/Interactive FDI Odontogram -5.png>) |

| Mobile 3D GLB (`Interactive FDI Odontogram -1-mobile.png`) | Mobile Permanent (`Interactive FDI Odontogram-2-mobile.png`) | Mobile Primary (`Interactive FDI Odontogram-3-moblie .png`) |
|---|---|---|
| ![Mobile 3D GLB](<assets/images/clinical/odontogram/Interactive FDI Odontogram -1-mobile.png>) | ![Mobile Permanent Quadrants](<assets/images/clinical/odontogram/Interactive FDI Odontogram-2-mobile.png>) | ![Mobile Primary Quadrants](<assets/images/clinical/odontogram/Interactive FDI Odontogram-3-moblie .png>) |

#### Comprehensive Patient Registration (35+ Fields · GDPR Art. 9)
*File: `Comprehensive Patient Registration .png` — UI Prototype Verified (Backend Planned: Phase 3)*

![Comprehensive Patient Registration](<assets/images/patients/Comprehensive Patient Registration .png>)

#### Appointments & Branch-Timezone Schedule
*File: `Schedule .png` — UI Prototype Verified (Backend Planned: Phase 6)*

![Appointments & Schedule](<assets/images/appointments/Schedule .png>)

#### Permission-Aware AI Assistant (RBAC-Scoped · Human-in-the-Loop)
*File: `AI Assistant .png` — UI Prototype Verified (Backend Planned)*

![Permission-Aware AI Assistant](<assets/images/clinical/ai-assistant/AI Assistant .png>)

#### Dental Imaging & X-Rays Vault · Scoped Reports · Multi-Clinic Inventory
| Dental Imaging & X-Rays (`Dental Imaging & X-Rays .png`) | Scoped Analytics & Reports (`Reports .png`) | Multi-Clinic Inventory (`inventory.png`) |
|---|---|---|
| ![Dental Imaging](<assets/images/clinical/imaging/Dental Imaging & X-Rays .png>) | ![Reports](<assets/images/reports/Reports .png>) | ![Inventory](assets/images/inventory/inventory.png) |

---

### Public Website, Online Booking & SaaS Platform Admin
*Full gallery with all 11 public, booking, auth & platform admin screens: [docs/gallery-platform-and-public.md](docs/gallery-platform-and-public.md)*

| Patient Journey & FAQ (`home (2).png`) | Workspace Sign In (`login.png`) |
|---|---|
| ![Public Website Patient Journey & FAQ](<assets/images/public-website/home (2).png>) | ![Clinical Workspace Sign In](assets/images/administration/login.png) |

| Online Patient Booking (`book.png`) | SaaS Demo Walkthrough (`clinic-sass-demo.png`) |
|---|---|
| ![Online Patient Booking](assets/images/public-website/book.png) | ![SaaS Demo Booking](assets/images/public-website/clinic-sass-demo.png) |

| SaaS Platform Dashboard (`platform-dashboard.png`) | Global Regions & Data Residency (`global-regions.png`) |
|---|---|
| ![Platform Dashboard](assets/images/administration/platform-dashboard.png) | ![Global Regions](assets/images/administration/global-regions.png) |

| SaaS Subscription Plans (`plans.png`) | Platform Users & Roles (`users-roles.png`) |
|---|---|
| ![SaaS Subscription Plans](assets/images/administration/plans.png) | ![Platform Users & Roles](assets/images/administration/users-roles.png) |

| Spanish Dark Mode (`hotme (1)-dark.png`) | Arabic Dark Mode RTL (`home (1)-dark-languge.png`) |
|---|---|
| ![Spanish Dark Mode](<assets/images/public-website/hotme (1)-dark.png>) | ![Arabic Dark Mode RTL](<assets/images/public-website/home (1)-dark-languge.png>) |

## 3. Technology Stack & Architecture

- **Verified Frontend (`apps/web`):** Angular 22.3+ (Standalone Components, Signals, Reactive Forms), Tailwind CSS v4.1, TypeScript 6, Three.js (`^0.175`, powering 3D GLB Odontogram), Vitest 5.
- **Intended / Planned Backend (`apps/api` — Not Yet Initialized):** NestJS 12+ Modular Monolith (`/api/v1`, OpenAPI 3.x), Prisma 7+, PostgreSQL 19, Redis 8 + BullMQ, MinIO / S3-compatible private vault.
- **Runtime:** Node.js 26 LTS (`>=22.0.0`). See [docs/technology-stack.md](docs/technology-stack.md) and [docs/architecture.md](docs/architecture.md).

## 4. Warm Luxury Clinical Design System

| Token | Light Mode | Dark Mode | Role |
|---|---|---|---|
| `--color-forest` | `#263D32` | `#1B2A22` | Primary brand forest surfaces & sidebar |
| `--color-bg` | `#F6F4EF` | `#131915` | Warm Ivory page canvas |
| `--color-surface` | `#FDFCF9` | `#1B241F` | Soft Cream White cards & forms |
| `--color-brass` | `#B18A55` | `#E0C18E` | Muted Antique Brass highlights & focus rings |

Enforces a **5–7px** architectural border radius, tabular numerals, and **WCAG 2.2 AA** contrast across Light and Dark themes.

## 5. Multilingual and RTL Support

Native trilingual support for **English (`en`, LTR)**, **Spanish (`es`, LTR)**, and **Arabic (`ar`, RTL)** using CSS logical properties while keeping FDI tooth notation (`11–48`, `51–85`) anatomically invariant.

## 6. Spain / EU Regulatory Considerations

Architected for **GDPR (EU 2016/679)**, **LOPDGDD (Ley 3/2018)**, **Ley 41/2002** (patient autonomy & immutable clinical records), and **Veri*Factu** fiscal readiness, with regional residency controls (`EU South`, `EU Central`, `EU West`, `UK South`, `MENA`).

## 7. Ten-Phase Development Roadmap

1. **Foundation & Architecture** (Frontend & Design System Verified; Backend Pending) · 2. **Identity & SaaS Core** · 3. **Patients & Medical Records** · 4. **Dental Domain (FDI Odontogram)** · 5. **Clinical Operations** · 6. **Appointments** · 7. **Finance** · 8. **Inventory & Staff** · 9. **Reports & Portals** · 10. **Hardening & Launch**.

## 8. Project Status & Disclaimer

- **Status:** Active development — **26 verified Angular 22 UI prototypes** across Public Website, Booking, Auth, Platform Admin, Clinic Dashboard, Multi-View & Mobile 3D Odontogram, and Clinical Operations. Backend API (`apps/api`) is planned and not yet initialized.
- **Disclaimer:** All visible data is synthetic demonstration data. Planned capabilities and compliance targets are not yet deployed in production.
