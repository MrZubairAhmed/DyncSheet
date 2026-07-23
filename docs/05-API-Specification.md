# API Specification

**Project:** DynaSheet  
**Document Version:** 1.0  
**Date:** July 2026  
**Base URL:** `https://{host}/api`  
**Authentication:** JWT Bearer Token

---

## Table of Contents

1. [Conventions](#1-conventions)
2. [Authentication APIs](#2-authentication-apis)
3. [Workspace APIs](#3-workspace-apis)
4. [Table APIs](#4-table-apis)
5. [Column APIs](#5-column-apis)
6. [Data APIs](#6-data-apis)
7. [Template APIs](#7-template-apis)
8. [Export APIs](#8-export-apis)
9. [Common Response Codes](#9-common-response-codes)

---

## 1. Conventions

### 1.1 General Rules

| Rule | Description |
|------|-------------|
| Base path | All endpoints prefixed with `/api` |
| Content type | `application/json` for request and response bodies |
| Authentication | `Authorization: Bearer {token}` header on all endpoints except login |
| User scoping | User ID derived from JWT — never passed as a trusted authorization parameter |
| Soft delete | DELETE endpoints perform soft delete (`IsDeleted = 1`) |
| Timestamps | ISO 8601 format in responses: `2026-07-23T12:00:00Z` |

### 1.2 Standard Error Response

```json
{
  "statusCode": 400,
  "message": "Human-readable error description.",
  "traceId": "00-abc123def456"
}
```

### 1.3 Audit Fields in Responses

All entity responses include:

```json
{
  "createdBy": 10,
  "createdDate": "2026-07-23T10:00:00Z",
  "modifiedBy": 10,
  "modifiedDate": "2026-07-23T10:00:00Z",
  "isActive": true
}
```

---

## 2. Authentication APIs

### POST /api/auth/login

Authenticate a user and receive a JWT token.

**Authentication:** None

**Request Body:**

```json
{
  "username": "admin",
  "password": "your-password"
}
```

**Success Response — 200 OK:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "expiresAt": "2026-07-23T20:00:00Z",
  "user": {
    "id": 10,
    "username": "admin",
    "email": "admin@dynasheet.local"
  }
}
```

**Error Responses:**

| Code | Condition |
|------|-----------|
| 400 | Missing username or password |
| 401 | Invalid credentials |
| 401 | Account inactive or deleted |

**Business Rules:** BR-001

---

### POST /api/auth/logout

Invalidate the current session.

**Authentication:** Required

**Request Body:** None

**Success Response — 204 No Content**

> Note: With stateless JWT, logout is primarily client-side (discard token). If token blacklisting is added later, this endpoint will invalidate the server-side record.

**Business Rules:** BR-001

---

## 3. Workspace APIs

All workspace endpoints require authentication. Users can only access their own workspaces (BR-002).

---

### POST /api/workspaces

Create a new workspace.

**Request Body:**

```json
{
  "name": "My Project Workspace"
}
```

**Success Response — 201 Created:**

```json
{
  "id": 105,
  "name": "My Project Workspace",
  "userId": 10,
  "createdBy": 10,
  "createdDate": "2026-07-23T10:00:00Z",
  "modifiedBy": 10,
  "modifiedDate": "2026-07-23T10:00:00Z",
  "isActive": true
}
```

**Validation:**

| Field | Rule |
|-------|------|
| name | Required, max 250 characters, not empty |

**Business Rules:** BR-002, BR-026

---

### GET /api/workspaces

Get all workspaces for the authenticated user.

**Success Response — 200 OK:**

```json
[
  {
    "id": 105,
    "name": "My Project Workspace",
    "userId": 10,
    "createdDate": "2026-07-23T10:00:00Z",
    "modifiedDate": "2026-07-23T10:00:00Z",
    "isActive": true
  }
]
```

**Business Rules:** BR-002

---

### GET /api/workspaces/{id}

Get a workspace by ID.

**Success Response — 200 OK:** Single workspace object (same shape as create response).

**Error Responses:**

| Code | Condition |
|------|-----------|
| 404 | Workspace not found or not owned by current user |

**Business Rules:** BR-002

---

### PUT /api/workspaces/{id}

Update a workspace.

**Request Body:**

```json
{
  "name": "Renamed Workspace"
}
```

**Success Response — 200 OK:** Updated workspace object.

**Business Rules:** BR-002, BR-007, BR-026

---

### DELETE /api/workspaces/{id}

Soft-delete a workspace and all child tables, columns, and data.

**Success Response — 204 No Content**

**Business Rules:** BR-002, BR-008, BR-027

---

## 4. Table APIs

Tables (spreadsheets) live inside workspaces. All operations verify workspace ownership.

---

### POST /api/workspaces/{workspaceId}/tables

Create a new table in a workspace.

**Request Body:**

```json
{
  "name": "Sales Data Q3"
}
```

**Success Response — 201 Created:**

```json
{
  "id": 100,
  "excelWorkspaceId": 105,
  "name": "Sales Data Q3",
  "createdBy": 10,
  "createdDate": "2026-07-23T10:00:00Z",
  "modifiedBy": 10,
  "modifiedDate": "2026-07-23T10:00:00Z",
  "isActive": true
}
```

**Business Rules:** BR-004, BR-005, BR-006

---

### GET /api/workspaces/{workspaceId}/tables

Get all tables in a workspace.

**Success Response — 200 OK:** Array of table objects.

---

### GET /api/tables/{id}

Get a table by ID.

**Success Response — 200 OK:** Single table object.

**Error Responses:**

| Code | Condition |
|------|-----------|
| 404 | Table not found or user does not own the parent workspace |

---

### PUT /api/tables/{id}

Update (rename) a table.

**Request Body:**

```json
{
  "name": "Sales Data Q3 - Updated"
}
```

**Success Response — 200 OK:** Updated table object.

**Business Rules:** BR-007

---

### DELETE /api/tables/{id}

Soft-delete a table and cascade-delete all columns and data.

**Success Response — 204 No Content**

**Business Rules:** BR-008, BR-015, BR-019

---

### GET /api/tables/{id}/grid

Get the full table grid — columns and all cell data in one payload. Recommended for frontend grid rendering.

**Success Response — 200 OK:**

```json
{
  "table": {
    "id": 100,
    "name": "Sales Data Q3",
    "excelWorkspaceId": 105
  },
  "columns": [
    { "id": 105, "name": "Product", "dataType": "Text", "sortOrder": 1 },
    { "id": 110, "name": "Amount", "dataType": "Number", "sortOrder": 2 }
  ],
  "rows": [
    {
      "excelRow": 1,
      "cells": {
        "105": "Widget A",
        "110": "1500.00"
      }
    },
    {
      "excelRow": 2,
      "cells": {
        "105": "Widget B",
        "110": "2300.50"
      }
    }
  ]
}
```

---

## 5. Column APIs

---

### POST /api/tables/{tableId}/columns

Create a new column in a table.

**Request Body:**

```json
{
  "name": "Product Name",
  "dataType": "Text",
  "sortOrder": 1
}
```

**Allowed DataType values:** `Text`, `Number`, `Date`, `Boolean`

**Success Response — 201 Created:**

```json
{
  "id": 105,
  "excelTableId": 100,
  "name": "Product Name",
  "dataType": "Text",
  "sortOrder": 1,
  "createdBy": 10,
  "createdDate": "2026-07-23T10:00:00Z",
  "modifiedBy": 10,
  "modifiedDate": "2026-07-23T10:00:00Z",
  "isActive": true
}
```

**Error Responses:**

| Code | Condition |
|------|-----------|
| 409 | Column name already exists in this table (BR-010) |

**Business Rules:** BR-009, BR-010, BR-014

---

### GET /api/tables/{tableId}/columns

Get all columns for a table, ordered by `sortOrder`.

**Success Response — 200 OK:** Array of column objects.

---

### PUT /api/columns/{id}

Update a column (rename and/or reorder).

**Request Body:**

```json
{
  "name": "Product",
  "dataType": "Text",
  "sortOrder": 1
}
```

**Error Responses:**

| Code | Condition |
|------|-----------|
| 400 | Data type change requested but column contains data (BR-013) |
| 409 | New name conflicts with existing column in same table (BR-010) |

**Business Rules:** BR-012, BR-013

---

### DELETE /api/columns/{id}

Soft-delete a column and cascade-delete all cell data in that column.

**Success Response — 204 No Content**

**Business Rules:** BR-015

---

## 6. Data APIs

---

### POST /api/tables/{tableId}/rows

Create a new record (row) with cell values.

**Request Body:**

```json
{
  "cells": [
    { "columnId": 105, "value": "Widget A" },
    { "columnId": 110, "value": "1500.00" }
  ]
}
```

**Success Response — 201 Created:**

```json
{
  "excelRow": 1,
  "cells": [
    { "id": 10, "excelColumnId": 105, "value": "Widget A" },
    { "id": 11, "excelColumnId": 110, "value": "1500.00" }
  ]
}
```

**Notes:**
- Server assigns the next `excelRow` number automatically.
- Empty or omitted cells are allowed (BR-021).
- Values are validated against column `DataType`.

**Business Rules:** BR-016, BR-017, BR-018, BR-020, BR-021

---

### PUT /api/data/{id}

Update a single cell value.

**Request Body:**

```json
{
  "value": "Widget A - Updated"
}
```

**Success Response — 200 OK:** Updated cell object.

**Business Rules:** BR-018, BR-020, BR-021

---

### PUT /api/tables/{tableId}/rows/{excelRow}

Update all cell values for an existing row.

**Request Body:**

```json
{
  "cells": [
    { "columnId": 105, "value": "Widget A" },
    { "columnId": 110, "value": "1600.00" }
  ]
}
```

**Success Response — 200 OK:** Updated row object.

**Business Rules:** BR-018, BR-020

---

### DELETE /api/tables/{tableId}/rows/{excelRow}

Soft-delete a record and all its cell values.

**Success Response — 204 No Content**

**Business Rules:** BR-019

---

### DELETE /api/data/{id}

Soft-delete a single cell value.

**Success Response — 204 No Content**

---

## 7. Template APIs

Templates store column structure only — no cell data.

---

### POST /api/tables/{tableId}/save-as-template

Save a table's column structure as a reusable template.

**Request Body:**

```json
{
  "name": "Sales Report Template"
}
```

**Success Response — 201 Created:**

```json
{
  "id": 1,
  "name": "Sales Report Template",
  "userId": 10,
  "columns": [
    { "name": "Product", "dataType": "Text", "sortOrder": 1 },
    { "name": "Amount", "dataType": "Number", "sortOrder": 2 }
  ],
  "createdDate": "2026-07-23T10:00:00Z"
}
```

---

### GET /api/templates

Get all templates for the authenticated user.

**Success Response — 200 OK:** Array of template objects (with columns).

---

### GET /api/templates/{id}

Get a template by ID.

**Success Response — 200 OK:** Single template object with columns.

---

### PUT /api/templates/{id}

Update a template name or column definitions.

**Request Body:**

```json
{
  "name": "Updated Template Name"
}
```

**Success Response — 200 OK:** Updated template object.

---

### DELETE /api/templates/{id}

Soft-delete a template.

**Success Response — 204 No Content**

---

### POST /api/templates/{templateId}/apply

Apply a template to a new or existing table — creates columns from template definition.

**Request Body:**

```json
{
  "tableId": 100
}
```

**Success Response — 200 OK:** Array of created column objects.

---

## 8. Export APIs

---

### GET /api/tables/{tableId}/export

Export a table to Excel (`.xlsx`).

**Authentication:** Required

**Success Response — 200 OK:**

```
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
Content-Disposition: attachment; filename="Sales-Data-Q3.xlsx"
```

**Response Body:** Binary `.xlsx` file stream.

**Export Rules:**

| Condition | Output |
|-----------|--------|
| Table with columns and data | Header row + data rows |
| Table with columns, no data | Header row only |
| Table with no columns | Empty workbook (valid `.xlsx`) |

**Business Rules:** BR-022, BR-023

---

## 9. Common Response Codes

| HTTP Code | Meaning | When Used |
|-----------|---------|-----------|
| 200 | OK | Successful GET, PUT |
| 201 | Created | Successful POST creating a resource |
| 204 | No Content | Successful DELETE or logout |
| 400 | Bad Request | Validation failure, business rule violation |
| 401 | Unauthorized | Missing or invalid JWT |
| 404 | Not Found | Resource not found or not accessible to user |
| 409 | Conflict | Duplicate column name, unique constraint violation |
| 500 | Internal Server Error | Unhandled server exception |

---

## Appendix — Endpoint Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| POST | `/api/workspaces` | Create workspace |
| GET | `/api/workspaces` | List workspaces |
| GET | `/api/workspaces/{id}` | Get workspace |
| PUT | `/api/workspaces/{id}` | Update workspace |
| DELETE | `/api/workspaces/{id}` | Delete workspace |
| POST | `/api/workspaces/{workspaceId}/tables` | Create table |
| GET | `/api/workspaces/{workspaceId}/tables` | List tables |
| GET | `/api/tables/{id}` | Get table |
| PUT | `/api/tables/{id}` | Update table |
| DELETE | `/api/tables/{id}` | Delete table |
| GET | `/api/tables/{id}/grid` | Get full grid |
| POST | `/api/tables/{tableId}/columns` | Create column |
| GET | `/api/tables/{tableId}/columns` | List columns |
| PUT | `/api/columns/{id}` | Update column |
| DELETE | `/api/columns/{id}` | Delete column |
| POST | `/api/tables/{tableId}/rows` | Create row |
| PUT | `/api/data/{id}` | Update cell |
| PUT | `/api/tables/{tableId}/rows/{excelRow}` | Update row |
| DELETE | `/api/tables/{tableId}/rows/{excelRow}` | Delete row |
| DELETE | `/api/data/{id}` | Delete cell |
| POST | `/api/tables/{tableId}/save-as-template` | Save template |
| GET | `/api/templates` | List templates |
| GET | `/api/templates/{id}` | Get template |
| PUT | `/api/templates/{id}` | Update template |
| DELETE | `/api/templates/{id}` | Delete template |
| POST | `/api/templates/{templateId}/apply` | Apply template |
| GET | `/api/tables/{tableId}/export` | Export to Excel |
