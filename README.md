# M R Insurance Solutions — Corporate Portal Static Demo

[![HTML5](https://img.shields.io/badge/HTML5-Static_Pages-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Shared_Stylesheet-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Zero JS](https://img.shields.io/badge/JavaScript-None_(Pure_HTML%2FCSS)-222222?style=flat-square)](#technology--limitations)
[![Pages](https://img.shields.io/badge/Views-38_Pages-16845b?style=flat-square)](#portal-roles--page-inventory)

A pure HTML5 + CSS3 interactive static client presentation demo showcasing the multi-role **M R Insurance Solutions Corporate Portal** (Phase 1 MVP for Thoughtsol). Built without JavaScript or backend dependencies so stakeholders can preview every dashboard, workflow, and sidebar navigation path directly in any browser.

---

## 🔗 Repository

- **GitHub Repository**: [https://github.com/connecttws/MR_Insurance_Static_Demo](https://github.com/connecttws/MR_Insurance_Static_Demo)

---

## 🚀 Quick Start

1. Clone or download the repository:
   ```bash
   git clone https://github.com/connecttws/MR_Insurance_Static_Demo.git
   ```
2. Open [`index.html`](index.html) directly in any modern browser (or serve via any static file server).
3. Select one of the **five demo roles** on the workspace selector screen (no credentials required).
4. Use the sidebar navigation links to explore all pages within each portal.

---

## 🧭 Portal Roles & Page Inventory

The demo includes **38 static HTML pages** organized around five corporate roles:

### 1. M R Admin (`admin-*.html` — 13 pages)
Central brokerage administration for clients, policy masters, endorsements, claims, and compliance:
- `admin-dashboard.html` — Executive overview & activity metrics
- `admin-clients.html` — Corporate client master list
- `admin-onboarding.html` — New client setup workflow
- `admin-users.html` — Internal & client user management
- `admin-insurers.html` — Insurer & policy master configuration
- `admin-formats.html` — Endorsement/upload format builder
- `admin-endorsements.html` — Central endorsement desk
- `admin-ecards.html` — E-card issuance & batch tracking
- `admin-parents.html` — Parent coverage plan configuration
- `admin-claims.html` — Central claims inbox
- `admin-reports.html` — Internal analytics & reporting
- `admin-audit.html` — System audit trail & activity logs
- `admin-templates.html` — Communication & document templates

### 2. M R Support (`support-*.html` — 4 pages)
Servicing workspace for account managers and operational support teams:
- `support-dashboard.html` — Daily servicing queue overview
- `support-clients.html` — Assigned corporate accounts
- `support-endorsements.html` — Endorsement handling queue
- `support-tickets.html` — Service request tickets *(Phase 2 preview)*

### 3. HR Admin (`hr-*.html` — 9 pages)
Corporate HR workspace (Thoughtsol) for managing workforce coverage:
- `hr-dashboard.html` — HR benefits summary & quick actions
- `hr-employees.html` — Employee roster & enrollment directory
- `hr-endorsements.html` — Monthly additions/deletions endorsements
- `hr-ecards.html` — Employee e-card repository
- `hr-parents.html` — Parental insurance enrollment tracker
- `hr-claims.html` — Company-wide claims monitoring
- `hr-policies.html` — Active policies & cashless hospital network
- `hr-reports.html` — HR & payroll deduction reports
- `hr-support.html` — Brokerage helpdesk & escalations

### 4. Finance (`finance-*.html` — 3 pages)
Dedicated financial reconciliation and payroll deduction views:
- `finance-dashboard.html` — Finance & billing summary
- `finance-premium.html` — Parent policy premium deduction report
- `finance-downloads.html` — Payroll & statement download history

### 5. Employee Portal (`employee-*.html` — 8 pages)
Self-service benefits hub for covered employees:
- `employee-dashboard.html` — Employee home & coverage snapshot
- `employee-ecards.html` — Digital health e-card access
- `employee-coverage.html` — Policy benefits, limits & sub-limits
- `employee-hospitals.html` — Cashless network hospital directory
- `employee-family.html` — Dependent & parent enrollment details
- `employee-claims.html` — Personal claim submission status
- `employee-profile.html` — Profile & demographic correction requests
- `employee-help.html` — Support contacts & claim guidance

*(Entry screen: `index.html` — Role selector landing page)*

---

## 🎨 Design System (`assets/styles.css`)

All 38 pages share a single responsive CSS stylesheet ([`assets/styles.css`](assets/styles.css)):
- **Palette**: Navy sidebar (`#14243b`), Royal Blue actions (`#2864dc`), Pale tint highlights (`#edf3ff`), Semantic status pills (`ok` green `#16845b`, `warn` amber `#a86a10`, `bad` red `#bd454c`).
- **Typography**: `Inter, system-ui, -apple-system, "Segoe UI", sans-serif`.
- **Responsive Breakpoints**:
  - `<= 950px`: Compact sidebar (`215px`) & 2-column KPI grid
  - `<= 700px`: Horizontal scrollable top navigation & single-column mobile layout

---

## 📋 Source Scope

Content and terminology are based on the 15-page `M R Insurance Solutions Corporate Portal – Development Proposal and Requirements` dated **23 Nov 2026**.  
Phase 1 MVP for first client **Thoughtsol** is the primary experience. Renewal enrollment and other later features are not presented as completed Phase 1 functionality. Ticketing is shown as a preview because the proposal defines the Support role and also lists tickets among Phase 2 candidates.

---

## ⚙️ Technology & Limitations

- **Pure HTML5 & CSS3**: All views styled via one shared stylesheet (`assets/styles.css`).
- **No JavaScript**: Zero client-side scripting or framework runtime required.
- **Static Navigation**: Links route directly between static `.html` pages.
- **Visual Placeholders**: Buttons, search filters, upload/download actions, and forms are static UI mockups with no backend, database, live authentication, or file processing.

---

## 🔒 Demo Data Disclaimer

All people, employee IDs, claim references, counts, phone numbers, email addresses, and INR amounts shown across the portal are **fictional illustrative placeholders**. Premium values are not approved insurance quotations. Replace with client-approved demo data before external circulation.
