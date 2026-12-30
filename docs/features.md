# DentalCare SaaS — Features & Capabilities

This document classifies DentalCare SaaS features by application surface and distinguishes **UI Prototypes Verified in Screenshots** from **Architected / Planned Capabilities**.

---

## 1. Clinic Management System

| Module | Capabilities | Status |
|---|---|---|
| **Interactive FDI Odontogram** | Permanent (32), Primary (20), Mixed dentition; 5 views including 3D GLB Model (`Jaw`/`Gingiva`/`Bone` sliders, `Cutaway`, `V2/V3 Nerves`, `X-Ray/Pulp`); surface charting (`WHOLE/M/D/O/B/L`); allergy badge; Visual Dental Report PDF | UI Prototype Verified (`Interactive FDI Odontogram .png`) · Backend Planned (Phase 4) |
| **Comprehensive Patient Intake** | 35+ field GDPR Art. 9 registration, dynamic age, Spanish DNI ID, emergency contact, insurance, clinical snapshot, non-bundled legal consents (`GDPR Art. 9(2)` / `Ley 41/2002`) | UI Prototype Verified (`Comprehensive Patient Registration .png`) · Backend Planned (Phase 3) |
| **Appointments & Schedule** | Branch-timezone (`Europe/Madrid`) `Day/Week/Month` grid, room/box conflict prevention, waiting list (`URGENT`), WhatsApp patient reminders | UI Prototype Verified (`Schedule .png`) · Backend Planned (Phase 6) |
| **Dental Imaging & X-Rays** | DICOM & Private S3 signed storage (`No Public URLs`), modality filters (`Panoramic`, `CBCT 3D`, `Periapical`, `Intraoral Photo`), study upload drawer | UI Prototype Verified (`Dental Imaging & X-Rays .png`) · Backend Planned (Phase 5) |
| **Permission-Aware AI Assistant** | RBAC-scoped, Human-in-the-Loop AI with 5 specialized agents, org token quota, mandatory Human Approval Queue before mutations, audit history | UI Prototype Verified (`AI Assistant .png`) · Backend Planned |
| **Scoped Analytics & Reports** | Tenant-scoped KPIs (Patients, Collected, Inventory Valuation, Net P&L), Executive CSV export, scoped CSV/PDF report packs | UI Prototype Verified (`Reports .png`) · Backend Planned (Phase 9) |
| **Inventory & Stock** | Multi-clinic SKU ledger, warehouse/lot & expiry tracking, min-stock alerts, inter-clinic transfers, immutable movement audit trail | UI Prototype Verified (`inventory.png`) · Backend Planned (Phase 8) |
| **Finance & Billing** | Service pricing, immutable patient invoices, credit notes, payment allocations, refunds, expenses, cash register, Veri*Factu readiness | Architected · Backend Planned (Phase 7) |

---

## 2. SaaS Platform Admin

| Module | Capabilities | Status |
|---|---|---|
| **Platform Dashboard** | Active orgs, MRR/ARR, AI tokens consumed, collected SaaS billing, subscribed orgs table, audit trail | UI Prototype Verified (`platform-dashboard.png`) · Backend Planned (Phase 2) |
| **Global Regions & Residency** | 5 regions (`eu-south-es`, `eu-central-de`, `eu-west-fr`, `uk-london`, `me-central-ae`), compliance residency, latency, health, maintenance toggles | UI Prototype Verified (`global-regions.png`) · Backend Planned (Phase 2) |
| **SaaS Subscription Plans** | Isolated B2B billing domain; `Starter v1` (€149), `Professional v1` (€349), `Enterprise v1` (€790); immutable archiving | UI Prototype Verified (`plans.png`) · Backend Planned (Phase 2) |
| **Platform Users & Roles** | Operator invite, 4 platform roles, `MFA ENFORCED` badges, status & suspend controls | UI Prototype Verified (`users-roles.png`) · Backend Planned (Phase 2) |

---

## 3. Public Website, Booking & Patient Portal

| Module | Capabilities | Status |
|---|---|---|
| **Public Website & Trilingual RTL** | Hero, Clinical Engine, 4-step Patient Journey, FAQ, Light/Dark themes, `en` / `es` / `ar` RTL | UI Prototype Verified (`home (1).png`, `home (2).png`, `hotme (1)-dark.png`, `home (1)-dark-languge.png`) |
| **Online Patient Booking** | Per-org/branch selector, Spanish VAT/IVA rules (`0% Medical Exempt` vs `+21% IVA`), specialist picker, promo codes, live summary | UI Prototype Verified (`book.png`) · Backend Planned (Phase 9) |
| **Clinic SaaS Demo Booking** | 3 complimentary demo tracks, live CET date/time slots, contact & reminder preferences | UI Prototype Verified (`clinic-sass-demo.png`) · Backend Planned (Phase 9) |
| **Clinical Workspace Sign In** | Split-screen sign-in + 9 scoped RBAC demo workspaces (`All`, `Clinical`, `Operations`, `Platform & Portal`) | UI Prototype Verified (`login.png`) · Backend Auth Planned (Phase 2) |
| **Patient Portal** | Appointments, shared treatment plans, prescriptions, documents, consents, invoices | Architected · Backend Planned (Phase 9) |
