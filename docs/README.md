# DynaSheet — Project Documentation

**Product Name:** DynaSheet (Dynamic Spreadsheet Management System)  
**Original Codename:** GridForge  
**Version:** 1.0  
**Last Updated:** July 2026  
**Status:** In Development

---

## Overview

DynaSheet is a metadata-driven, web-based platform that enables users to create custom spreadsheet-like applications without requiring developers to alter the database schema for each new use case. Users define workspaces, build dynamic tables with custom columns, manage records through a modern interface, and export data to Excel.

This documentation set consolidates the Business Requirements Document (BRD), business rules, technical architecture, database design, API specification, and development roadmap into a single professional reference for the project team.

---

## Documentation Index

| # | Document | Description |
|---|----------|-------------|
| 1 | [Business Requirements Document](./01-Business-Requirements-Document.md) | Executive summary, objectives, scope, stakeholders, and functional requirements |
| 2 | [Business Rules Catalog](./02-Business-Rules-Catalog.md) | Numbered business rules (BR-001 through BR-028) and open design questions |
| 3 | [System Architecture](./03-System-Architecture.md) | Technology stack, layered architecture, security, and deployment overview |
| 4 | [Database Design](./04-Database-Design.md) | Entity relationships, table definitions, constraints, and indexing strategy |
| 5 | [API Specification](./05-API-Specification.md) | REST endpoints, request/response contracts, and authentication flow |
| 6 | [Development Roadmap](./06-Development-Roadmap.md) | Phased implementation plan, milestones, and review checkpoints |

---

## Terminology

| Term | Database Entity | Description |
|------|-----------------|-------------|
| **User** | `Users` | An authenticated person who accesses the system |
| **Employee** | `Employees` | HR/profile record linked to a user account |
| **Workspace** | `ExcelWorkspaces` | A personal container owned by a user; holds one or more tables |
| **Table** (Spreadsheet) | `ExcelTables` | A dynamic spreadsheet grid within a workspace |
| **Column** | `ExcelColumns` | A user-defined field (metadata) on a table |
| **Record** (Row) | `ExcelRow` + `ExcelData` | A logical row of data; cell values stored per column |
| **Cell** | `ExcelData` | A single value at the intersection of a record and a column |
| **Template** | `ExcelTemplates`* | A reusable table structure (columns only, no data) |

\* Template tables are planned for Version 1; see [Database Design](./04-Database-Design.md).

---

## Domain Hierarchy

```
User
 └── Workspace (ExcelWorkspaces)
      └── Table (ExcelTables)
           ├── Columns (ExcelColumns)
           └── Data / Cells (ExcelData)
```

---

## Version 1 Feature Summary

- User authentication (login / logout)
- Workspace CRUD (user-scoped)
- Dynamic table CRUD
- Dynamic column CRUD with data-type validation
- Record and cell data operations
- Save table structure as reusable template
- Export table to Excel (`.xlsx`)
- System and SQL audit logging

---

## Related Assets

| Asset | Location |
|-------|----------|
| Database script | `Project/DynaSheet/DynaSheet/scripts/DBScripts.sql` |
| API project | `Project/DynaSheet/DynaSheet/` |
| Source BRD (Word) | `Documentation/GridForge_BRD.docx` |
| Source business rules (Word) | `Documentation/Business Rules.docx` |

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | July 2026 | Project Team | Initial consolidated documentation from BRD and business rules |
