# DentalCare SaaS — Technology Stack

This document clearly distinguishes between technologies **verified in the current frontend workspace** and the **intended backend and full-stack architecture**.

## 1. Runtime

- **Node.js 26 LTS** (minimum engine requirement `>=22.0.0`, `npm >=10.0.0`) — *Verified in root `package.json`*.

## 2. Frontend (`apps/web`)

| Technology | Role | Status |
|---|---|---|
| **Angular 22.3+** | Standalone Components, Signals, Reactive Forms, Lazy-Loaded Routes | Verified (`^22.3.0`) |
| **Tailwind CSS v4.1** | Utility-first styling mapped to Warm Luxury Clinical `@theme` CSS variables | Verified (`^4.1.0`) |
| **TypeScript 6** | Strict type safety across components, models, and services | Verified (`~6.0.2`) |
| **RxJS 7.8** | Reactive state and asynchronous streams | Verified (`~7.8.0`) |
| **Three.js** | 3D dental / visual rendering capabilities | Verified (`^0.175.0`) |
| **Vitest 5** | Unit and component testing framework | Verified (`^5.0.0`) |
| **Lucide / Custom UI Icons** | Consistent clinical iconography | Intended / Custom Icon Component |
| **Apache ECharts** | Clinical, financial, and SaaS analytics charts | Intended / Planned |
| **FullCalendar** | Multi-branch, multi-chair appointment scheduling | Intended / Planned |
| **Transloco / Modular i18n** | Trilingual (`en`, `es`, `ar`) localization and RTL support | Intended / Modular JSON i18n |

## 3. Backend (`apps/api` — Planned / Not Yet Initialized)

| Technology | Role | Status |
|---|---|---|
| **NestJS 12+** | Modular Monolith REST API (`/api/v1`) with strict TypeScript | Planned |
| **OpenAPI 3.x** | Interactive API contract documentation | Planned |
| **Prisma 7+** | Type-safe ORM and schema migrations | Planned |
| **PostgreSQL 19** | Primary relational database for multi-tenant clinical and financial data | Planned |
| **Redis 8 + BullMQ** | Tenant-scoped caching, rate limiting, and asynchronous background jobs | Planned |
| **MinIO / S3-Compatible Storage** | Private object storage for DICOM imaging, radiographs, and clinical documents | Planned |

## 4. Design System & Accessibility

- **Warm Luxury Clinical Tokens:** Centralized Light and Dark CSS variables (`#263D32` Deep Forest Green, `#F6F4EF` Warm Ivory, `#FDFCF9` Soft Cream White, `#B18A55` Muted Antique Brass).
- **Architectural Radius Cap:** 5–7px maximum border radius across cards, controls, and badges.
- **Accessibility Target:** WCAG 2.2 AA contrast in both Light and Dark themes, keyboard focus rings, and `prefers-reduced-motion` support.
