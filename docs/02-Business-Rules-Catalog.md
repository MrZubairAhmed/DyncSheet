# Business Rules Catalog

**Project:** DynaSheet  
**Document Version:** 1.0  
**Date:** July 2026  
**Total Rules:** 28 confirmed + 11 under review

---

## Purpose

This document defines the authoritative business rules for DynaSheet Version 1. All application logic, API behavior, and validation must comply with these rules. Rules are numbered for traceability in code comments, test cases, and issue tracking.

---

## Rule Categories

| Category | Rule IDs | Count |
|----------|----------|-------|
| User Management | BR-001 – BR-003 | 3 |
| Spreadsheet (Table) Management | BR-004 – BR-008 | 5 |
| Column Management | BR-009 – BR-015 | 7 |
| Record Management | BR-016 – BR-019 | 4 |
| Data Management | BR-020 – BR-021 | 2 |
| Export | BR-022 – BR-023 | 2 |
| Logging | BR-024 – BR-025 | 2 |
| General | BR-026 – BR-028 | 3 |

---

## Terminology Mapping

In this catalog, **spreadsheet** refers to a **table** (`ExcelTables`) — the dynamic grid entity. A **workspace** (`ExcelWorkspaces`) is the parent container that holds one or more spreadsheets.

---

## User Management

### BR-001 — Authentication Required
**Rule:** Users must register and log in to access the application.  
**Enforcement:** All endpoints except `/api/auth/login` require a valid JWT. Unauthenticated requests return HTTP 401.  
**Implementation layer:** Middleware / endpoint authorization.

### BR-002 — User Data Isolation
**Rule:** Every user manages only their own spreadsheets (workspaces and tables).  
**Enforcement:** Every query and mutation must filter by the authenticated user's ID. Never accept `UserId` from the request body for authorization decisions.  
**Implementation layer:** Service layer ownership checks.

### BR-003 — Flat Permissions (Version 1)
**Rule:** All users have the same permissions and capabilities. There are no admin roles in Version 1.  
**Enforcement:** No role-based authorization attributes or role checks in Version 1.  
**Implementation layer:** Architecture decision — defer RBAC to Phase 2.

---

## Spreadsheet (Table) Management

### BR-004 — Unlimited Tables
**Rule:** A user can create unlimited spreadsheets (tables).  
**Enforcement:** No artificial cap in application code for Version 1. Monitor performance if limits become necessary.  
**Implementation layer:** Service layer (no limit validation).

### BR-005 — Empty Column Set Allowed
**Rule:** A spreadsheet can exist without any columns.  
**Enforcement:** Table creation does not require columns. `CreateExcelTable` succeeds with zero columns.  
**Implementation layer:** Service layer — skip column validation on table create.

### BR-006 — Empty Record Set Allowed
**Rule:** A spreadsheet can exist without any records (rows).  
**Enforcement:** Tables with columns but zero rows are valid. Export produces headers only or an empty file per BR-023.  
**Implementation layer:** Service layer / export service.

### BR-007 — Rename Without Data Loss
**Rule:** Users can rename spreadsheets without affecting stored data.  
**Enforcement:** `UpdateExcelTable` modifies only the `Name` field. Column and cell data remain unchanged.  
**Implementation layer:** Repository update statement scoped to `Name`.

### BR-008 — Cascade Delete on Table
**Rule:** Deleting a spreadsheet deletes all associated columns and data.  
**Enforcement:** On table soft-delete, soft-delete all child columns and all `ExcelData` rows for that table.  
**Implementation layer:** Service layer transactional cascade.

---

## Column Management

### BR-009 — Unlimited Columns
**Rule:** A user can create unlimited columns within a spreadsheet.  
**Enforcement:** No artificial cap in Version 1.  
**Implementation layer:** Service layer (no limit validation).

### BR-010 — Unique Column Names Per Table
**Rule:** Column names must be unique within the same spreadsheet (table).  
**Enforcement:** Check for existing active column with the same name before insert/rename. Return HTTP 409 Conflict on violation.  
**Implementation layer:** Service layer + unique database constraint `(ExcelTableId, Name)`.

### BR-011 — Column Names Unique Per Table Only
**Rule:** The same column name is allowed in different spreadsheets.  
**Enforcement:** Uniqueness constraint scoped to `ExcelTableId`, not global.  
**Implementation layer:** Database unique constraint design.

### BR-012 — Rename Column Preserves Data
**Rule:** Renaming a column changes only its name. Existing data remains unchanged.  
**Enforcement:** `UpdateExcelColumn` modifies only the `Name` field when no data type change is requested.  
**Implementation layer:** Repository update statement.

### BR-013 — Data Type Immutable When Data Exists
**Rule:** A column's data type cannot be changed if data already exists in that column.  
**Enforcement:** Before updating `DataType`, query `ExcelData` for any active records with that `ExcelColumnId`. If found, return HTTP 400 Bad Request.  
**Implementation layer:** Service layer validation.

### BR-014 — No Required Columns
**Rule:** Columns are optional. No column can be marked as required.  
**Enforcement:** Do not implement a `IsRequired` flag in Version 1. Empty cell values are permitted (BR-021).  
**Implementation layer:** Schema and API design — omit required-field validation.

### BR-015 — Cascade Delete on Column
**Rule:** Deleting a column permanently deletes all data stored in that column.  
**Enforcement:** On column soft-delete, soft-delete all `ExcelData` rows with that `ExcelColumnId`.  
**Implementation layer:** Service layer transactional cascade.

---

## Record Management

### BR-016 — Unlimited Records
**Rule:** A spreadsheet can contain unlimited records (rows).  
**Enforcement:** No artificial cap in Version 1.  
**Implementation layer:** Service layer.

### BR-017 — Multi-Value Records
**Rule:** Each record can contain multiple values (one per column).  
**Enforcement:** A record is identified by `ExcelRow` within a table. Each column may have one cell (`ExcelData` row) per record.  
**Implementation layer:** Data model design.

### BR-018 — Full Record CRUD
**Rule:** Records can be created, edited, and deleted at any time.  
**Enforcement:** Provide create, update, and delete endpoints/operations for records.  
**Implementation layer:** Service layer + API endpoints.

### BR-019 — Cascade Delete on Record
**Rule:** Deleting a record permanently removes all associated cell values.  
**Enforcement:** On record delete, soft-delete all `ExcelData` rows matching `(ExcelTableId, ExcelRow)`.  
**Implementation layer:** Service layer.

---

## Data Management

### BR-020 — Cell Identity
**Rule:** Data belongs to the intersection of a record (row) and a column.  
**Enforcement:** Each cell is uniquely identified by `(ExcelTableId, ExcelColumnId, ExcelRow)`. Upsert operations use this composite key.  
**Implementation layer:** Repository + service layer.

### BR-021 — Empty Cells Allowed
**Rule:** Empty cell values are allowed.  
**Enforcement:** Store empty cells as empty string (`''`) or omit the `ExcelData` row. Do not reject blank input.  
**Implementation layer:** Service layer validation — allow null/empty `Value`.

---

## Export

### BR-022 — Excel Export
**Rule:** Users can export any spreadsheet (table) to an Excel (`.xlsx`) file.  
**Enforcement:** Provide an export endpoint that generates a downloadable `.xlsx` using ClosedXML.  
**Implementation layer:** Export service.

### BR-023 — Empty Export
**Rule:** Exporting an empty spreadsheet generates an empty Excel file.  
**Enforcement:** Export service returns a valid `.xlsx` with no data rows (optionally no header row if no columns exist).  
**Implementation layer:** Export service edge-case handling.

---

## Logging

### BR-024 — System Logs
**Rule:** Application and system events are stored in system logs (`SysLogs`).  
**Enforcement:** Log errors, warnings, and significant application events to `SysLogs` via a logging service or middleware.  
**Implementation layer:** Infrastructure / middleware.

### BR-025 — SQL Logs
**Rule:** SQL-related operations and database change events are stored separately (`SqlLogs`).  
**Enforcement:** Log insert, update, and delete operations with old/new values to `SqlLogs`.  
**Implementation layer:** Repository layer or interceptors.

---

## General

### BR-026 — Audit Fields
**Rule:** All major entities must maintain audit information: `CreatedBy`, `CreatedDate`, `ModifiedBy`, `ModifiedDate`.  
**Enforcement:** Set audit fields on every create and update operation using the authenticated user's ID and current timestamp.  
**Implementation layer:** Service layer / base repository helper.

### BR-027 — Soft Delete
**Rule:** Soft delete should be used where applicable.  
**Enforcement:** Set `IsDeleted = 1` instead of physical `DELETE`. All queries filter `IsDeleted = 0` unless explicitly querying deleted records.  
**Implementation layer:** Repository layer — all SELECT and UPDATE queries.

### BR-028 — Dynamic Schema
**Rule:** The application must support dynamic spreadsheet structures without requiring database schema changes by the developer.  
**Enforcement:** User-defined columns and data are stored in metadata tables (`ExcelColumns`, `ExcelData`), not as dynamically created SQL columns.  
**Implementation layer:** Core architecture principle.

---

## Rules Under Review (Not Yet Decided)

The following topics have not been finalized. Do not implement until a decision is recorded and a new rule ID is assigned.

| # | Question | Recommendation for V1 |
|---|----------|----------------------|
| UR-01 | Can a spreadsheet (table) be duplicated? | Defer — useful feature for Phase 1.5 |
| UR-02 | Can users reorder columns? | Implement via `SortOrder` field update (low effort) |
| UR-03 | Can users reorder records? | Defer — requires `SortOrder` on rows or renumbering logic |
| UR-04 | Can columns be hidden instead of deleted? | Defer — add `IsVisible` flag in Phase 2 |
| UR-05 | Can deleted spreadsheets be restored? | Defer — soft delete enables this in Phase 2 |
| UR-06 | Can users import Excel files? | Out of scope — Phase 2 (FR-017) |
| UR-07 | Can users search within a spreadsheet? | Defer — API can support later without schema change |
| UR-08 | Can users filter and sort data? | Defer — AG Grid supports client-side; server-side later |
| UR-09 | Will there be pagination for large datasets? | Recommended for Phase 1 if tables exceed 1,000 rows |
| UR-10 | Will there be limits on file size or number of records? | Defer — monitor in production |
| UR-11 | Should there be autosave or manual save? | Recommend autosave with debounce on cell edit |

---

## Rule Traceability Matrix

| Rule ID | Functional Requirement | API Endpoint(s) |
|---------|------------------------|-----------------|
| BR-001 | FR-001 | `POST /api/auth/login` |
| BR-002 | FR-002 | All workspace/table/column/data endpoints |
| BR-004 – BR-008 | FR-003 | `/api/tables/*` |
| BR-009 – BR-015 | FR-004, FR-008, FR-009, FR-010 | `/api/columns/*` |
| BR-016 – BR-021 | FR-006, FR-007 | `/api/data/*` |
| BR-022 – BR-023 | FR-011, FR-012 | `GET /api/export/{tableId}` |
| BR-024 – BR-025 | FR-014, FR-015 | Internal — logging services |
| BR-026 – BR-028 | NFR-008, NFR-007, NFR-009 | All write operations |

---

## Database Entities Referenced

| Entity | Table Name | Role |
|--------|------------|------|
| Employee profile | `Employees` | User identity and contact details |
| User account | `Users` | Authentication and ownership |
| Workspace | `ExcelWorkspaces` | User-scoped container |
| Table | `ExcelTables` | Dynamic spreadsheet |
| Column | `ExcelColumns` | Column metadata |
| Cell data | `ExcelData` | Individual cell values |
| Formula | `ExcelFormulas` | Future — formula definitions |
| System log | `SysLogs` | Application event log |
| SQL log | `SqlLogs` | Data change audit log |
