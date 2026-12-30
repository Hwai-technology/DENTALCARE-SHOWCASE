# Clinical & Operational Workspace — Screenshots Gallery

All screenshots below are **verified Angular 22 UI prototypes** using synthetic demonstration data. Backend API persistence and clinical workflows are planned across Phases 3–8. For all 8 desktop & mobile Odontogram views, see [docs/gallery-odontogram.md](gallery-odontogram.md).

---

## 0. Clinic Operational Dashboard (Málaga Centro)
*Original file: `DentalCare Group.png` · Light Theme · English (`en`, LTR)*

Displays the branch-scoped **Clinic Dashboard** (`DEMO PREVIEW · ENTERPRISE`, `Dr. Javier Mendoza — Endodontics`) with KPI cards (`Active Patients: 2`, `Visit History: 5`, `Open Treatment Plans: 1`, `Medical Alerts: 1 · GDPR · Ley 41/2002`), quick actions (`New Clinical Examination`, `New Patient`, `Imaging & X-Rays`), chronological **Visit History** with `+ Follow-up` buttons, and the **Patients** quick-access panel (`Penicillin` alert, `Examine`, `Visit History`).

![Clinic Dashboard — Málaga Centro](../assets/images/dashboard/DentalCare%20Group.png)

---

## 1. Interactive FDI Odontogram (3D GLB & Surface Charting)
*Original file: `Interactive FDI Odontogram .png` · Light Theme · English (`en`, LTR)*

Displays the chairside **Interactive FDI Odontogram** supporting **Permanent (32)**, **Primary (20)**, and **Mixed Dentition** modes with 5 clinical views (`Arch View`, `3D GLB Model`, `Realistic Jaw`, `Quadrants`, `Surface Matrix`). Includes an interactive Three.js 3D jaw model (`Front`, `Upper`, `Lower`, `Left`, `Right`, `Cutaway`, `V2 / V3 Nerves`, `X-Ray / Pulp`, `.GLB`) with `Jaw`, `Gingiva`, and `Bone` opacity sliders, `Visual Dental Report PDF` export, severe allergy alert (`Penicillin`), prior tooth history pills (`#48 Missing`, `#16 Caries`, `#26 Filled`), and a right-hand tooth inspector (`FDI #16 First Molar`) with anatomical surfaces (`WHOLE / M / D / O / B / L`), condition logging, and visit encounter links.

![Interactive FDI Odontogram](<../assets/images/clinical/odontogram/Interactive FDI Odontogram .png>)

---

## 2. Comprehensive Patient Registration (GDPR Art. 9)
*Original file: `Comprehensive Patient Registration .png` · Light Theme · English (`en`, LTR)*

Displays the structured **35+ field Patient Intake** form with dynamic age calculation (`Age: 36`) across five sections: Personal Identity & Official Identification (`DNI — Spanish National Identity Card`), Contact & Emergency Details, Residential Address & Insurance, Clinical Snapshot (blood group, allergy severity, known allergies, current medications — noting full 310+ health assessment available after save), and **Separate Non-Bundled Legal Consents** aligned with `GDPR Art. 9(2)` and `Ley 41/2002`.

![Comprehensive Patient Registration](<../assets/images/patients/Comprehensive Patient Registration .png>)

---

## 3. Appointments & Branch-Timezone Schedule
*Original file: `Schedule .png` · Light Theme · English (`en`, LTR)*

Displays the branch-scoped **Appointments & Schedule** workspace (`MÁLAGA CENTRO · EUROPE/MADRID`) with `Day / Week / Month` views, color-coded appointments mapped to treatment rooms (`Box 01 — Endodontics`, `Box 02 — Surgery & CBCT`) and statuses (`CONFIRMED`, `SCHEDULED`, `COMPLETED`), an **Appointment Waiting List** (`URGENT` priority with quick `Book`), and a **Patient Appointment Reminders & Notifications** panel (WhatsApp reminder preview).

![Appointments & Schedule](<../assets/images/appointments/Schedule .png>)

---

## 4. Dental Imaging & X-Rays Vault
*Original file: `Dental Imaging & X-Rays .png` · Light Theme · English (`en`, LTR)*

Displays the **DICOM · Signed S3 Storage** imaging workspace (`Private S3 · No Public URLs`) with modality filter tabs (`All Studies`, `Panoramic X-Ray`, `CBCT 3D`, `Periapical`, `Intraoral Photo`), `Upload Study` trigger, and explicit empty-state integration notice (`Connect /api/v1/imaging-studies or upload a study via the side drawer`).

![Dental Imaging & X-Rays](<../assets/images/clinical/imaging/Dental Imaging & X-Rays .png>)

---

## 5. Permission-Aware AI Assistant (Human-in-the-Loop)
*Original file: `AI Assistant .png` · Light Theme · English (`en`, LTR)*

Displays the **RBAC-Scoped, Human-in-the-Loop AI Assistant** featuring an audited Clinical Safety Boundary banner (assists scheduling, operations, and documentation drafts only; never bypasses RBAC, never crosses tenants, never diagnoses autonomously). Shows `Authorized Agents: 5`, `Org Tokens Used: 0 / 250,000`, `Pending Human Approvals: 0`, five specialized agents (`Administrative`, `Appointment`, `Patient Info`, `Reporting`, `Clinical Doc Assistant`), a **Human Approval Queue (Mandatory Before Mutations)**, and **AI Audit & Conversation History**.

![Permission-Aware AI Assistant](<../assets/images/clinical/ai-assistant/AI Assistant .png>)

---

## 6. Scoped Analytics & Reports
*Original file: `Reports .png` · Light Theme · English (`en`, LTR)*

Displays tenant-scoped operational, clinical, revenue, inventory, and P&L analytics (`Active Patients: 2`, `Collected: €200.00`, `Inventory Valuation: €3098.00`, `Net P&L Result: €235.00`), `Export Executive CSV`, **Available Scoped Report Packs** (`CSV` and `PDF`), and the tenant-isolated **Export Center**.

![Scoped Analytics & Reports](<../assets/images/reports/Reports .png>)

---

## 7. Multi-Clinic Inventory & Stock Ledger
*Original file: `inventory.png` · Dark Theme · English (`en`, LTR)*

Displays the Dark Theme **Inventory & Stock** workspace (`DentalCare Group · Málaga Centro · INVENTORY_MANAGER`) with KPI cards (`Active SKUs: 3`, `Inventory Valuation: €3098.00`, `Min-Stock Alerts: 1`, `Audited Movements: 0`), traceable SKU ledger (warehouse, lot, expiry, unit cost, `HEALTHY` / `LOW STOCK` badges), **Inter-Clinic Stock Transfers**, and **Immutable Stock Movement Audit Trail**.

![Multi-Clinic Inventory & Stock](../assets/images/inventory/inventory.png)
