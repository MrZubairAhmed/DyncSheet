# Development Roadmap

**Project:** DynaSheet  
**Document Version:** 1.0  
**Date:** July 2026  
**Target:** Version 1.0 Release

---

## Table of Contents

1. [Overview](#1-overview)
2. [Phase Summary](#2-phase-summary)
3. [Detailed Phases](#3-detailed-phases)
4. [Definition of Done](#4-definition-of-done)
5. [Review Checkpoints](#5-review-checkpoints)
6. [Risk Register](#6-risk-register)

---

## 1. Overview

This roadmap defines the recommended implementation sequence for DynaSheet Version 1. Each phase builds on the previous one and ends with a testable, reviewable deliverable.

**Guiding principle:** Stop redesigning. Implement, test, then refine only when real requirements emerge.

---

## 2. Phase Summary

| Phase | Name | Duration (Est.) | Deliverable |
|-------|------|-----------------|-------------|
| 0 | Foundation | 1–2 days | Running API with DB connectivity and Swagger |
| 1 | Authentication | 2–3 days | Login/logout with JWT |
| 2 | Workspaces | 2 days | Full workspace CRUD |
| 3 | Tables | 2 days | Full table CRUD with ownership checks |
| 4 | Columns | 2–3 days | Column CRUD with business rule enforcement |
| 5 | Data Operations | 3–4 days | Row/cell CRUD and grid endpoint |
| 6 | Excel Export | 2 days | `.xlsx` download for any table |
| 7 | Templates | 2–3 days | Save and apply column templates |
| 8 | Logging & Hardening | 2 days | SysLogs, SqlLogs, error handling polish |
| — | **Total** | **~18–23 days** | Version 1.0 ready for UAT |

---

## 3. Detailed Phases

### Phase 0 — Foundation

**Goal:** Establish project structure, database connectivity, and development tooling.

**Tasks:**

- [ ] Create folder structure per [System Architecture](./03-System-Architecture.md)
- [ ] Add NuGet packages: Dapper, Microsoft.Data.SqlClient, Swashbuckle
- [ ] Configure connection string in `appsettings.Development.json`
- [ ] Implement `IDbConnectionFactory` / `SqlConnectionFactory`
- [ ] Register services in DI (`Program.cs`)
- [ ] Add Swagger / OpenAPI
- [ ] Add global exception handling middleware
- [ ] Run database script + recommended indexes/constraints
- [ ] Create one health-check endpoint: `GET /api/health`

**Exit Criteria:**
- Application starts without errors
- Swagger UI accessible
- Health endpoint returns 200 and confirms DB connectivity

---

### Phase 1 — Authentication

**Goal:** Secure the API with JWT-based authentication.

**Tasks:**

- [ ] Create `User` and `Employee` entity models
- [ ] Implement `IUserRepository` with login query
- [ ] Implement password hashing (BCrypt or ASP.NET PasswordHasher)
- [ ] Implement `IJwtTokenService` — generate token with `userId`, `username` claims
- [ ] Create `POST /api/auth/login` endpoint
- [ ] Create `POST /api/auth/logout` endpoint
- [ ] Configure JWT Bearer authentication middleware
- [ ] Add `[Authorize]` / `.RequireAuthorization()` to all non-auth endpoints
- [ ] Seed a development user in SQL

**Exit Criteria:**
- Login with valid credentials returns JWT
- Protected endpoint returns 401 without token
- Protected endpoint returns 200 with valid token
- Invalid credentials return 401

**Business Rules:** BR-001, BR-003

---

### Phase 2 — Workspaces

**Goal:** Users can manage personal workspaces.

**Tasks:**

- [ ] Create `ExcelWorkspace` entity and DTOs
- [ ] Implement `IWorkspaceRepository` (CRUD with soft delete)
- [ ] Implement `IWorkspaceService` with ownership checks (BR-002)
- [ ] Create workspace endpoints (POST, GET, GET/{id}, PUT/{id}, DELETE/{id})
- [ ] Cascade soft-delete: workspace → tables → columns → data (BR-008)
- [ ] Write integration tests or manual test script

**Exit Criteria:**
- User A cannot access User B's workspaces (404 returned)
- Full CRUD works for authenticated user
- Deleting workspace soft-deletes all child entities

**Business Rules:** BR-002, BR-026, BR-027

---

### Phase 3 — Tables

**Goal:** Users can create and manage spreadsheet tables within workspaces.

**Tasks:**

- [ ] Create `ExcelTable` entity and DTOs
- [ ] Implement `ITableRepository`
- [ ] Implement `ITableService` — verify workspace ownership before any operation
- [ ] Create table endpoints
- [ ] Allow table creation with zero columns (BR-005) and zero rows (BR-006)
- [ ] Cascade soft-delete: table → columns → data (BR-008)

**Exit Criteria:**
- Tables can be created in owned workspaces only
- Empty tables (no columns, no rows) are valid
- Rename does not affect data (BR-007)
- Delete cascades to columns and data

**Business Rules:** BR-004 – BR-008

---

### Phase 4 — Columns

**Goal:** Users can define and manage dynamic columns on tables.

**Tasks:**

- [ ] Create `ExcelColumn` entity, DTOs, and `DataType` enum
- [ ] Implement `IColumnRepository`
- [ ] Implement `IColumnService` with all column business rules
- [ ] Enforce unique column name per table (BR-010) — return 409 on conflict
- [ ] Block data type change when column has data (BR-013) — return 400
- [ ] Cascade soft-delete column data on column delete (BR-015)
- [ ] Add unique DB constraint `UQ_Columns_Table_Name`
- [ ] Create column endpoints

**Exit Criteria:**
- Duplicate column name in same table returns 409
- Same column name in different tables is allowed (BR-011)
- Data type change blocked when data exists
- Column delete removes all cell data in that column

**Business Rules:** BR-009 – BR-015

---

### Phase 5 — Data Operations

**Goal:** Users can manage records (rows) and cell values.

**Tasks:**

- [ ] Create `ExcelData` entity and DTOs
- [ ] Implement `IDataRepository` — upsert, delete, grid query
- [ ] Implement `IDataService`:
  - Auto-assign next `ExcelRow` number
  - Validate cell value against column `DataType`
  - Allow empty cell values (BR-021)
- [ ] Create data endpoints (create row, update cell, update row, delete row)
- [ ] Create `GET /api/tables/{id}/grid` — combined columns + rows payload
- [ ] Wrap cascade deletes in transactions

**Exit Criteria:**
- Create 3 columns, add 5 rows, update one cell, delete one row — data stays consistent
- Empty cells stored correctly
- Grid endpoint returns correct structure for frontend
- Row numbers are sequential per table

**Business Rules:** BR-016 – BR-021, BR-028

---

### Phase 6 — Excel Export

**Goal:** Users can download any table as an Excel file.

**Tasks:**

- [ ] Add ClosedXML NuGet package
- [ ] Implement `IExportService`
- [ ] Build grid from columns (by SortOrder) and cell data
- [ ] Handle edge cases: empty table, columns-only, full data
- [ ] Create `GET /api/tables/{tableId}/export` — return file stream
- [ ] Set correct content headers for `.xlsx` download

**Exit Criteria:**
- Table with data exports correctly formatted `.xlsx`
- Empty table exports valid empty `.xlsx` (BR-023)
- File opens correctly in Microsoft Excel

**Business Rules:** BR-022, BR-023

---

### Phase 7 — Templates

**Goal:** Users can save and reuse table column structures.

**Tasks:**

- [ ] Run template table migration script (see [Database Design](./04-Database-Design.md))
- [ ] Create `ExcelTemplate` and `ExcelTemplateColumn` entities
- [ ] Implement `ITemplateRepository` and `ITemplateService`
- [ ] Implement save-as-template: copy columns from table to template (no data)
- [ ] Implement apply-template: copy template columns to target table
- [ ] Create template endpoints

**Exit Criteria:**
- Save table structure as template — columns copied, no data
- Apply template to new table — columns created with correct names, types, and order
- Templates are user-scoped (BR-002)

---

### Phase 8 — Logging and Hardening

**Goal:** Production-ready logging, error handling, and final polish.

**Tasks:**

- [ ] Implement `ISysLogService` — write to `SysLogs` on errors and critical events (BR-024)
- [ ] Implement SQL change logging to `SqlLogs` on INSERT/UPDATE/DELETE (BR-025)
- [ ] Review all endpoints for consistent error responses
- [ ] Verify all 28 business rules are enforced or documented as deferred
- [ ] Add API integration tests for critical paths
- [ ] Update Swagger with auth configuration
- [ ] Final code review and cleanup

**Exit Criteria:**
- Errors appear in `SysLogs`
- Data changes appear in `SqlLogs`
- All business rules verified against implementation
- No unhandled exceptions in happy-path and error-path testing

**Business Rules:** BR-024, BR-025, BR-026, BR-027

---

## 4. Definition of Done

A phase is complete when:

1. All tasks in the phase checklist are done
2. Exit criteria are verified (manual or automated tests)
3. Code follows the layered architecture (no SQL in endpoints, no business logic in repositories)
4. Relevant business rules are enforced and noted in code comments where non-obvious
5. Swagger reflects the new endpoints

Version 1.0 is complete when all 8 phases pass their exit criteria and the [BRD Success Criteria](./01-Business-Requirements-Document.md#10-success-criteria) checklist is fully satisfied.

---

## 5. Review Checkpoints

Share the following with your architect/reviewer at each checkpoint:

| After Phase | Share For Review |
|-------------|-----------------|
| 0 | `Program.cs`, connection factory, folder structure, Swagger screenshot |
| 1 | Auth service, JWT config, login endpoint, middleware |
| 2 | Workspace service ownership check, repository queries |
| 4 | Column business rule enforcement (especially BR-010, BR-013, BR-015) |
| 5 | Grid endpoint, row numbering logic, data type validation |
| 6 | Sample exported `.xlsx` file |
| 8 | Full project — all services, final Swagger export |

**What to ask in each review:**
- Am I enforcing ownership correctly?
- Is my layer separation correct?
- Are business rules enforced in the right layer?
- Are my SQL queries safe and efficient?

---

## 6. Risk Register

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Large tables cause slow grid load | High | Medium | Add pagination in Phase 5 exit criteria if > 1,000 rows; index `ExcelData` |
| Password stored in plain text | Critical | Low if guided | Enforce hashing in Phase 1 code review |
| User accesses another user's data | Critical | Medium | Ownership check pattern in every service method |
| Scope creep (search, filter, import) | Medium | High | Defer per business rules UR-06 – UR-09; stick to roadmap |
| Template table not created before Phase 7 | Low | Medium | Run migration script at start of Phase 7 |
| Inconsistent naming (DyncSheet vs DynaSheet) | Low | High | Standardize on **DynaSheet** in code; keep DB name as-is |
| IDENTITY seed gaps cause confusion | Low | Low | Document seed values; do not rely on specific ID ranges in code |

---

## Appendix — Frontend Development (Parallel Track)

Frontend development can begin after Phase 1 (auth is working):

| Frontend Phase | Depends On | Features |
|----------------|------------|----------|
| FE-1 | Phase 1 | Login page, JWT storage, auth guard |
| FE-2 | Phase 2 | Workspace list and CRUD UI |
| FE-3 | Phase 3–4 | Table and column management UI |
| FE-4 | Phase 5 | AG Grid data entry and editing |
| FE-5 | Phase 6 | Export button and file download |
| FE-6 | Phase 7 | Template save and apply UI |

Use AG Grid for the spreadsheet grid — it supports dynamic columns which aligns with the metadata-driven model.
