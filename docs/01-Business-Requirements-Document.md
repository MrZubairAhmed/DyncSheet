# Business Requirements Document (BRD)

**Project:** DynaSheet — Dynamic Spreadsheet Management System  
**Original Codename:** GridForge  
**Document Version:** 1.0  
**Date:** July 2026  
**Classification:** Internal

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Problem](#2-business-problem)
3. [Business Objectives](#3-business-objectives)
4. [Scope](#4-scope)
5. [Stakeholders](#5-stakeholders)
6. [User Model](#6-user-model)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Business Workflow](#9-business-workflow)
10. [Success Criteria](#10-success-criteria)
11. [Assumptions and Constraints](#11-assumptions-and-constraints)
12. [Future Enhancements](#12-future-enhancements)

---

## 1. Executive Summary

DynaSheet is a web-based platform that allows organizations and individual users to build custom spreadsheet-like applications without modifying the database schema for each new use case. Users create workspaces, define dynamic tables with custom columns, manage records through a modern interface, and export data to Excel.

The platform replaces ad-hoc Excel file management with a secure, centralized, and extensible application while preserving the flexibility users expect from spreadsheets.

---

## 2. Business Problem

Organizations rely heavily on Microsoft Excel and similar tools for operational data collection and reporting. While Excel is flexible, it presents significant limitations in enterprise contexts:

| Problem Area | Impact |
|--------------|--------|
| **Decentralized storage** | Data scattered across files, emails, and local drives |
| **No centralized security** | Access control is file-level, not user-level |
| **Limited validation** | Inconsistent data entry; no enforced column types |
| **Poor auditability** | Change history and accountability are difficult to track |
| **No structured workflows** | Manual processes; no integration with other systems |
| **Schema rigidity in custom apps** | Traditional apps require developer intervention for every new column or form |

DynaSheet addresses these gaps by providing a metadata-driven spreadsheet engine backed by a relational database and a REST API.

---

## 3. Business Objectives

| # | Objective | Measure of Success |
|---|-----------|-------------------|
| BO-1 | Replace spreadsheet-based data management with a centralized application | Users store and retrieve data exclusively through DynaSheet |
| BO-2 | Enable non-developers to define data structures dynamically | Users create columns without code or DBA involvement |
| BO-3 | Maintain spreadsheet-like flexibility | Users can add/remove columns and rows freely within business rules |
| BO-4 | Provide secure, user-scoped data access | Users can only access their own workspaces |
| BO-5 | Support Excel interoperability | Users can export any table to `.xlsx` format |
| BO-6 | Establish a foundation for future automation | Architecture supports formulas, import, and collaboration in later phases |

---

## 4. Scope

### 4.1 In Scope — Version 1

| Area | Description |
|------|-------------|
| Authentication | User login and logout via JWT |
| Workspaces | Create, view, edit, and delete personal workspaces |
| Dynamic tables | Create spreadsheet tables within workspaces |
| Dynamic columns | Define column name, data type, and display order |
| Data management | Create, edit, and delete records (rows) and cell values |
| Templates | Save table column structure as a reusable template |
| Excel export | Export any table to an Excel (`.xlsx`) file |
| Logging | System event logging and SQL operation logging |

### 4.2 Out of Scope — Version 1

| Area | Target Phase |
|------|--------------|
| Formula engine | Phase 2 |
| Excel import | Phase 2 |
| Charts and pivot tables | Phase 2+ |
| Real-time collaboration | Phase 2+ |
| Version history / full audit trail UI | Phase 2+ |
| Role-based access control (admin vs. user) | Phase 2+ |
| Search, sort, and filter (UI) | Under review — see [Business Rules Catalog](./02-Business-Rules-Catalog.md) |
| AI-assisted analysis | Future |

### 4.3 Scope Clarifications

The original GridForge BRD listed search, sort, and filter as in-scope for Phase 1. The business rules document lists these as undecided. **For Version 1, search/sort/filter are deferred** until a design decision is recorded. The API and database design will not block their future addition.

The original BRD described Administrator and Standard User roles. **Version 1 implements flat permissions** — all authenticated users have identical capabilities and manage only their own data. Role hierarchy is deferred to a future release.

---

## 5. Stakeholders

| Role | Interest | Responsibility |
|------|----------|----------------|
| **Business Owner** | ROI, adoption, feature priorities | Approves scope and releases |
| **System Administrator** | Deployment, monitoring, backups | Operates production environment |
| **Data Entry Users** | Ease of use, Excel-like experience | Primary end users |
| **Technical Team** | Architecture, maintainability, delivery | Design, build, and support the system |
| **Management** | Compliance, reporting, cost control | Strategic oversight |

---

## 6. User Model

### Version 1 — Flat Permission Model

All authenticated users share the same capabilities:

- Register and log in
- Create and manage personal workspaces
- Create unlimited tables, columns, and records within their workspaces
- Export tables to Excel
- Save and apply table templates

**There are no administrator or elevated roles in Version 1.**

Each user is linked to an employee profile record (`Employees`) for identity and contact information. A user account (`Users`) provides authentication credentials.

---

## 7. Functional Requirements

| ID | Requirement | Priority | Version |
|----|-------------|----------|---------|
| FR-001 | The system shall provide login and logout functionality | Must | 1.0 |
| FR-002 | The system shall allow users to create, view, edit, and delete workspaces scoped to their account | Must | 1.0 |
| FR-003 | The system shall allow users to create dynamic tables within a workspace | Must | 1.0 |
| FR-004 | The system shall allow users to define columns with name, data type, and sort order | Must | 1.0 |
| FR-005 | The system shall auto-generate a data grid based on defined columns | Must | 1.0 |
| FR-006 | The system shall allow users to add, edit, and delete records (rows) | Must | 1.0 |
| FR-007 | The system shall allow users to add, edit, and delete individual cell values | Must | 1.0 |
| FR-008 | The system shall enforce column name uniqueness within a table | Must | 1.0 |
| FR-009 | The system shall prevent data type changes on columns that contain data | Must | 1.0 |
| FR-010 | The system shall cascade-delete cell data when a column or record is deleted | Must | 1.0 |
| FR-011 | The system shall allow users to export any table to Excel (`.xlsx`) | Must | 1.0 |
| FR-012 | The system shall produce an empty Excel file when exporting a table with no data | Must | 1.0 |
| FR-013 | The system shall allow users to save a table's column structure as a reusable template | Must | 1.0 |
| FR-014 | The system shall log application/system events to `SysLogs` | Must | 1.0 |
| FR-015 | The system shall log SQL/data change events to `SqlLogs` | Must | 1.0 |
| FR-016 | The system shall support search, sort, and filter on table data | Should | TBD |
| FR-017 | The system shall import data from Excel files | Could | 2.0 |
| FR-018 | The system shall provide a formula engine | Could | 2.0 |
| FR-019 | The system shall provide a full audit trail user interface | Could | 2.0 |

---

## 8. Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-001 | **Performance** | Page and API response time under 3 seconds for standard operations under normal load |
| NFR-002 | **Security** | All API endpoints (except login) require valid JWT; passwords stored as hashes; HTTPS in production |
| NFR-003 | **Scalability** | Architecture supports horizontal scaling of the API layer |
| NFR-004 | **Availability** | Target 99.5% uptime in production (post go-live) |
| NFR-005 | **Maintainability** | Layered architecture with separation of endpoints, services, and data access |
| NFR-006 | **Responsiveness** | Frontend renders correctly on desktop and tablet viewports |
| NFR-007 | **Data integrity** | All write operations use parameterized queries; soft delete where applicable |
| NFR-008 | **Auditability** | All major entities maintain CreatedBy, CreatedDate, ModifiedBy, ModifiedDate |
| NFR-009 | **Extensibility** | New column types and features can be added without database schema migrations for user-defined structures |

---

## 9. Business Workflow

### 9.1 Primary User Journey

```
┌─────────┐    ┌───────────┐    ┌─────────────────┐    ┌──────────────┐
│  Login  │───▶│ Dashboard │───▶│ Create Workspace │───▶│ Create Table │
└─────────┘    └───────────┘    └─────────────────┘    └──────────────┘
                                                                │
                                                                ▼
┌──────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│ Export Excel │◀───│ Manage Data │◀───│  Add Columns │◀───│  Open Table │
└──────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
```

### 9.2 Detailed Application Flow

1. **Login** — User authenticates and receives a JWT token.
2. **Create workspace** — User creates a named workspace (personal container).
3. **View / edit / delete workspaces** — User manages their workspace list.
4. **Create table** — User adds a spreadsheet table inside a workspace.
5. **View / edit / delete tables** — User manages tables within a workspace.
6. **Add columns** — User defines column name, data type, and order.
7. **View / edit / delete columns** — User modifies table structure per business rules.
8. **Add data** — User enters records (rows) and cell values.
9. **View / edit / delete data** — User modifies or removes records and cells.
10. **Export Excel file** — User downloads the table as `.xlsx`.
11. **Save as template** *(optional)* — User saves column structure for reuse.

---

## 10. Success Criteria

Version 1 is considered complete when:

- [ ] A user can register, log in, and receive a JWT token
- [ ] A user can perform full CRUD on workspaces, tables, columns, and data
- [ ] A user cannot access another user's workspaces or data
- [ ] All 28 business rules in the catalog are enforced or explicitly deferred with documented rationale
- [ ] Any table (including empty tables) exports to a valid `.xlsx` file
- [ ] A table structure can be saved as a template and applied to a new table
- [ ] System and SQL logs capture operational events

---

## 11. Assumptions and Constraints

### Assumptions

- Users have modern web browsers (Chrome, Edge, Firefox — latest two versions).
- SQL Server is available for development and production.
- Users understand basic spreadsheet concepts (rows, columns, cells).
- Initial user accounts are created by an administrator or seed script (self-registration may be added later).

### Constraints

- Version 1 uses Dapper for data access (no Entity Framework).
- Version 1 uses ASP.NET Core Minimal API on .NET 10.
- Database schema for user-defined structures is frozen for Version 1.
- Cell values are stored as `NVARCHAR(MAX)`; type validation occurs in the application layer.

---

## 12. Future Enhancements

| Enhancement | Description |
|-------------|-------------|
| Excel import | Upload `.xlsx` files to populate tables |
| Formula engine | Calculated columns using spreadsheet formulas |
| Charts | Visual representations of table data |
| Pivot tables | Aggregated views across tables |
| Collaboration | Multi-user editing with real-time sync |
| Approval workflow | Record submission and approval states |
| Audit trail UI | User-facing change history |
| Public APIs | Third-party integration endpoints |
| AI-assisted analysis | Natural language queries and insights |
| Role-based access | Administrator, editor, viewer roles |

---

## Appendix A — Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React + TypeScript + Material UI + AG Grid |
| Backend | ASP.NET Core Minimal API (.NET 10) |
| Data access | Dapper |
| Database | Microsoft SQL Server |
| Authentication | JWT (JSON Web Tokens) |
| Excel generation | ClosedXML |
| API documentation | Swagger / OpenAPI |
