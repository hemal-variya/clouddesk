<div align="center">

# CloudDesk CMS & CRM

**One modern workspace for content, customers, and business operations — powered entirely by Google Apps Script, Google Sheets, and Google Drive.**

Zero cloud servers. Zero paid database bills. Zero external hosting costs.

[![Built with Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-V8%20Runtime-4285F4?logo=google&logoColor=white)](https://developers.google.com/apps-script)
[![Database](https://img.shields.io/badge/Database-Google%20Sheets%20(18%20Tables)-34A853?logo=googlesheets&logoColor=white)](#database-architecture-18-worksheets)
[![Storage](https://img.shields.io/badge/Storage-Google%20Drive-FBBC04?logo=googledrive&logoColor=black)](#security--architecture)
[![UI](https://img.shields.io/badge/UI-Bootstrap%205.3%20%7C%20Chart.js-7952B3?logo=bootstrap&logoColor=white)](#technology-stack)
[![License](https://img.shields.io/badge/Access-Private%20Source-0f172a)](#)

**[🚀 Launch Workspace](https://hemal-variya.github.io/clouddesk/)** · **[🌐 Public Website](https://hemal-variya.github.io/clouddesk/?site=1)** · **[📰 Blog](https://hemal-variya.github.io/clouddesk/?blog=1)**

</div>

---

## ✨ What Is CloudDesk?

**CloudDesk CMS & CRM** is a complete, production-oriented **Content Management System + Customer Relationship Management** SaaS web application built to run directly on a standard Google account using **Google Apps Script Web Apps**.

Instead of paying for cloud servers, managed databases, or multiple SaaS subscriptions, CloudDesk unifies **CRM pipelines, task tracking, website CMS publishing, private media storage, role-based access control, analytics, Excel exports, and audit logging** in a single, responsive interface.

---

## 📸 UI Showcase

> *Illustrative UI previews matching the CloudDesk CMS & CRM interface and design system.*

### 1. Secure Split-Screen Login & First-Time Setup
Sleek authentication screen featuring a one-time Super Admin setup wizard, brute-force lockout protection, PBKDF2-HMAC-SHA256 password hashing, and public website access.

![CloudDesk Login Screen](screenshots/01-login.jpg)

---

### 2. Live Admin Dashboard & Analytics
Real-time KPIs computed directly from Google Sheets — leads, contacts, companies, active deals, pipeline value, won revenue, pending/overdue tasks, published pages & posts — paired with interactive Chart.js visualizations, recent leads, and activity feed.

![CloudDesk Admin Dashboard](screenshots/02-dashboard.jpg)

---

### 3. Drag-and-Drop Sales Pipeline (Kanban & Table Views)
Manage opportunities across **New → Qualified → Proposal → Negotiation → Won → Lost** with instant drag-and-drop stage updates, automatic probability calculation, per-stage value totals, table toggle, and one-click CSV / Excel (`.xlsx`) export.

![CloudDesk Sales Pipeline Kanban](screenshots/03-sales-pipeline.jpg)

---

### 4. CRM Leads Management
Search, filter by status/source/priority, paginate, **import & export CSV**, export to **Excel (`.xlsx`)**, view linked activity timelines, and **atomically convert leads** into Contacts, Companies, and Deals with a single click.

![CloudDesk Leads Management](screenshots/04-leads-management.jpg)

---

### 5. CMS Page Builder, Rich-Text Editor & SEO Controls
Create dynamic website pages and blog posts with a built-in rich-text editor, reusable templates (`default`, `landing`, `sidebar`, `blank`), unique URL slugs, draft/published/scheduled status, home-page assignment, SEO meta title/description, server-side HTML sanitization, and **automatic revision history with one-click restore**.

![CloudDesk CMS Page Editor](screenshots/05-cms-page-editor.jpg)

---

### 6. Server-Enforced Roles & Permissions (RBAC Matrix)
Interactive permission matrix controlling **19 modules × 8 actions** (`view`, `create`, `edit`, `delete`, `publish`, `export`, `manage`, `view_all`) across **6 built-in system roles** plus custom roles — strictly enforced on the Apps Script server with row-level record scoping for sales executives.

![CloudDesk RBAC Roles and Permissions Matrix](screenshots/06-rbac-permissions.jpg)

---

## 🧩 Complete Feature List

| Module | Capabilities |
| --- | --- |
| **📊 Dashboard** | Live KPI cards, Sales Pipeline bar chart, Monthly Leads trend, Task Status doughnut, Recent Leads, Recent Activities, Quick Add menu, `Ctrl+K` Global Search, Light / Dark theme |
| **💼 CRM — Leads** | Full CRUD, search & multi-filter, priority/source/status tracking, follow-up dates, atomic lead conversion (Contact + Company + optional Deal), CSV import & export, Excel export |
| **👥 CRM — Contacts** | Contact directory, company linkage, address/location, linked deals & activity history |
| **🏢 CRM — Companies** | Business profiles, industry/website/revenue/employee tracking, linked contacts, leads & deal totals |
| **📈 CRM — Sales Pipeline** | Drag-and-drop Kanban board & table view across 6 stages, probability weighting, close dates, CSV & Excel export |
| **🕒 CRM — Activities** | Log calls, meetings, emails, and notes linked to any Lead, Contact, Company, or Deal |
| **✅ CRM — Tasks & Follow-ups** | Priorities, deadlines, reminders, Open / Overdue / Due Today / Upcoming buckets, quick completion toggles |
| **📄 CMS — Pages** | Dynamic pages, templates, rich-text editor, auto-slug, SEO metadata, Draft / Published / Scheduled workflow, home page selector, revision history & restore |
| **📰 CMS — Blog Posts** | Article editor, categories, tags, author tracking, SEO metadata, scheduling, revisions |
| **🏷️ CMS — Categories** | Color-coded blog categories with live post counts |
| **🖼️ CMS — Media Library** | Private Google Drive storage, drag-and-drop upload, MIME/extension/size validation (5 MB cap), authorized previews & downloads |
| **🧭 CMS — Menus** | Header / footer / sidebar navigation menus with ordered links & page-slug binding |
| **🌐 Public CMS Website** | Read-only public site (`?site=1`, `?page=<slug>`, `?blog=1`, `?blog=<slug>`) strictly isolated from admin APIs — serves only published/due-scheduled content |
| **📑 Reports & Exports** | Date-range reports (leads by status/source, deals by stage, monthly won sales, customer growth, task completion, CMS publishing), formula-safe CSV, native **Excel `.xlsx`** workbook export, print-ready layout |
| **🛡️ Administration** | User management, password reset (forced change), RBAC roles & permission matrix, system/company settings, Audit Logs & Login History, DB health validator, Drive JSON Backup & Restore |

---

## 🏗️ Security & Architecture

```mermaid
flowchart LR
    Browser["User Browser\n(Bootstrap 5 + Chart.js + ES6+)"] -->|"google.script.run"| GAS["Google Apps Script (V8)\nAuth · RBAC · Business Logic · Validation"]
    GAS -->|"Batched API + LockService\n+ CacheService"| Sheets["Private Google Sheets\n(18 Normalized Tables)"]
    GAS -->|"Authorized Proxy\n(No Raw File IDs Exposed)"| Drive["Private Google Drive\n(Media · Exports · Backups)"]
```

### Security Controls Built In
- **Salted PBKDF2-HMAC-SHA256** password hashing (RFC 2898) — no plaintext passwords stored anywhere.
- **Hashed opaque session tokens** — only SHA-256 digests are persisted in the `Sessions` sheet.
- **Brute-force rate limiting & lockout** via `CacheService`, plus absolute session expiration & inactivity auto-logout.
- **Server-side RBAC enforcement** on every endpoint — never relies on hidden UI buttons.
- **Row-level record scoping** so `Sales Executive` users only access their own assigned leads, contacts, deals, tasks, and activities.
- **Spreadsheet formula-injection neutralization** (`=`, `+`, `-`, `@`, `\t`, `\r` prefixes escaped on write and CSV export).
- **XSS defense-in-depth** — strict HTML escaping in all UI templates plus an allowlist HTML sanitizer on CMS rich-text content.
- **Concurrency safety** — every write executes inside `LockService.getScriptLock()`.
- **Audit trail** — immutable `AuditLogs` & `Login History` with automatic redaction of passwords, tokens, and internal IDs.

---

## 👥 Built-In Roles

| Role | Default Access |
| --- | --- |
| **Super Admin** | Unrestricted access to CRM, CMS, users, roles, settings, backups, restore, and audit logs |
| **Admin** | Full CRM & CMS management, user administration, reports, exports, settings, and audit logs |
| **CRM Manager** | Full management of leads, contacts, companies, deals, activities, tasks, and CRM reports |
| **Sales Executive** | Manage own assigned leads, contacts, deals, activities, and tasks (scoped view) |
| **Content Manager** | Full management of CMS pages, blog posts, categories, media library, and menus |
| **Editor** | Create and edit draft pages, blog posts, categories, and upload media assets |

*Custom roles can be created and configured anytime via the interactive RBAC Matrix.*

---

## 🗄️ Database Architecture (18 Worksheets)

Automatically provisioned and schema-validated on first run, using **unique IDs** (never row numbers):

| Group | Worksheets |
| --- | --- |
| **Security & Access** | `Users` · `Roles` · `Permissions` · `Sessions` · `AuditLogs` |
| **CRM** | `Leads` · `Contacts` · `Companies` · `Deals` · `Activities` · `Tasks` |
| **CMS** | `Pages` · `Posts` · `Categories` · `Media` · `Menus` · `Revisions` |
| **Configuration** | `Settings` |

---

## 🛠️ Technology Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | HTML5, CSS3 (Custom Light/Dark Design System), ES6+ JavaScript |
| **UI & Icons** | Bootstrap 5.3, Bootstrap Icons |
| **Charts** | Chart.js 4.4 |
| **Backend** | Google Apps Script (V8 Runtime) |
| **Database** | Google Sheets (Batched Read/Write + `CacheService` + `LockService`) |
| **File Storage** | Google Drive (Private `Media`, `Exports`, `Backups` folders) |
| **Exports** | RFC 4180 CSV, Native Google Sheets Excel (`.xlsx`), Full JSON Backup/Restore |
| **Dev & Hosting** | Google Apps Script Web App, `clasp` CLI, GitHub Pages launcher |

---

## 🔗 Live Launcher Links

This public repository hosts **only the lightweight redirect launcher and showcase media** — the full application source code is maintained separately in a private repository.

- **Workspace App:** https://hemal-variya.github.io/clouddesk/
- **Public CMS Website:** https://hemal-variya.github.io/clouddesk/?site=1
- **Public Blog:** https://hemal-variya.github.io/clouddesk/?blog=1

*Query parameters (`?site=1`, `?page=<slug>`, `?blog=1`, `?blog=<slug>`) are forwarded automatically to the deployed Web App.*

---

<div align="center">
  Built with ❤️ by <strong>Hemal Variya</strong> · Powered by Google Workspace
</div>
