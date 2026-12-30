# DentalCare SaaS — Technical Architecture

## 1. Architectural Overview

**DentalCare SaaS** is designed as a **Multi-Tenant, Multi-Branch Modular Monolith** paired with a **Standalone Angular 22 Workspace**. The architecture enforces strict isolation between organizations, regions, clinic branches, and the four logical application surfaces.

```mermaid
flowchart TB
  subgraph Surfaces["Four Logical Application Surfaces"]
    S1["SaaS Platform Admin (/platform/*)"]
    S2["Organization & Clinic Workspace (/org/*, /clinic/*)"]
    S3["Patient Portal (/portal/*)"]
    S4["Public Website & Booking (/)"]
  end

  subgraph Backend["Planned Backend: NestJS 12+ Modular Monolith (/api/v1)"]
    Guard["ExecutionContext · Tenant & RBAC Guard"]
    Core["Core Domains: Auth · Tenants · Subscriptions · Audit"]
    Clinical["Clinical Domains: Patients · Odontogram · Exams · Procedures · Imaging"]
    Ops["Operational Domains: Appointments · Finance · Inventory · Staff · Reports"]
  end

  subgraph Storage["Planned Data & Infrastructure"]
    DB[("PostgreSQL 19 + Prisma 7+")]
    Cache[("Redis 8 + BullMQ")]
    Vault[("MinIO / S3-Compatible Vault")]
  end

  Surfaces --> Guard
  Guard --> Core
  Guard --> Clinical
  Guard --> Ops
  Core --> DB
  Clinical --> DB
  Ops --> DB
  Core --> Cache
  Ops --> Cache
  Clinical --> Vault
```

## 2. Multi-Tenant & Multi-Branch Isolation

- **Tenant Boundary:** Every clinic entity is scoped to its tenant boundary (`clinicId` / `organizationId` migration tracked in ADR-01) and isolated via server-side `ExecutionContext`.
- **Cross-Layer Enforcement:** Isolation applies consistently across PostgreSQL queries, Redis cache keys, BullMQ background jobs, WebSocket rooms, S3 object prefixes, and frontend state stores.
- **Zero Default PHI Access for Platform Admins:** Platform operators (`PLATFORM_SUPER_ADMIN`, `PLATFORM_SUPPORT_ADMIN`, `PLATFORM_BILLING_ADMIN`, `PLATFORM_AUDITOR`) manage global metadata, regions, and B2B subscriptions without default access to patient clinical records.

## 3. Four Separated Application Surfaces

| Surface | Route Prefix | Primary Users | Data Scope |
|---|---|---|---|
| **SaaS Platform Admin** | `/platform/*` | Platform Operators | Global tenants, regions, plans, B2B billing, audit logs |
| **Clinic Management System** | `/org/*`, `/clinic/*` | Org Owners, Dentists, Staff | Scoped to authorized organization, regions, and clinic branches |
| **Patient Portal** | `/portal/*` | Patients | Scoped strictly to the authenticated patient's own permitted records |
| **Public Website** | `/` | Public Visitors | Privacy-safe published clinic catalog and sanitized booking requests |

## 4. Domain Integrity Principles

- **Strict Concept Separation:** Appointments are distinct from Clinical Visits; Treatment Plans are distinct from Performed Procedures; B2B SaaS Subscription Billing is strictly isolated from Patient Clinical Billing.
- **Immutability:** Clinical records (medical history revisions, odontogram visit snapshots) and issued financial documents (invoices, stock movement logs) are immutable; corrections are recorded via revisions or credit notes.
- **Multi-Region Data Residency:** Designed to support regional deployments (`EU South — Madrid`, `EU Central — Frankfurt`, `EU West — Paris HDS`, `UK South — London`, `MENA — Dubai`).

## 5. Current Implementation Status

- **Frontend (`apps/web`):** Angular 22.3+ workspace with Warm Luxury Clinical design tokens, Light/Dark themes, EN/ES/AR RTL support, and UI prototypes for Public Website, Authentication Preview, SaaS Platform Admin, and Clinic Inventory.
- **Backend (`apps/api`):** Architecture specified; NestJS 12+ / Prisma 7+ / PostgreSQL 19 / Redis 8 backend is not yet initialized and is scheduled across Phases 1–10.
