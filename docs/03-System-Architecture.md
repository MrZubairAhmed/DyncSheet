# System Architecture

**Project:** DynaSheet  
**Document Version:** 1.0  
**Date:** July 2026

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Technology Stack](#2-technology-stack)
3. [Layered Architecture](#3-layered-architecture)
4. [Project Structure](#4-project-structure)
5. [Authentication and Security](#5-authentication-and-security)
6. [Data Access Pattern](#6-data-access-pattern)
7. [Error Handling](#7-error-handling)
8. [Logging Strategy](#8-logging-strategy)
9. [Deployment Architecture](#9-deployment-architecture)

---

## 1. Architecture Overview

DynaSheet follows a classic three-tier architecture with a metadata-driven data layer. The frontend communicates with a REST API; the API enforces business rules and delegates data persistence to Dapper repositories against SQL Server.

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client (Browser)                         │
│              React + TypeScript + Material UI + AG Grid          │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTPS / REST + JWT
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   ASP.NET Core Minimal API                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  Endpoints  │─▶│  Services   │─▶│  Repositories (Dapper)  │ │
│  │  (HTTP)     │  │  (Business  │  │  (SQL / Parameterized)  │ │
│  │             │  │   Rules)    │  │                         │ │
│  └─────────────┘  └─────────────┘  └────────────┬────────────┘ │
│         │                                        │              │
│         │         Middleware (Auth, Exception,   │              │
│         │         Logging)                       │              │
└─────────┼────────────────────────────────────────┼──────────────┘
          │                                        │
          ▼                                        ▼
   ┌─────────────┐                        ┌─────────────────┐
   │   Swagger   │                        │   SQL Server    │
   │  (OpenAPI)  │                        │   (DyncSheet)   │
   └─────────────┘                        └─────────────────┘
```

---

## 2. Technology Stack

| Layer | Technology | Version / Notes |
|-------|------------|-----------------|
| **Runtime** | .NET | 10.0 |
| **API framework** | ASP.NET Core Minimal API | Web SDK |
| **Data access** | Dapper | Micro-ORM for parameterized SQL |
| **Database driver** | Microsoft.Data.SqlClient | SQL Server connectivity |
| **Database** | Microsoft SQL Server | Relational store |
| **Authentication** | JWT Bearer | Stateless token auth |
| **Password hashing** | BCrypt or ASP.NET `PasswordHasher` | Never store plain text |
| **Excel export** | ClosedXML | `.xlsx` generation |
| **API docs** | Swashbuckle (Swagger) | OpenAPI spec |
| **Frontend** | React + TypeScript | SPA |
| **UI components** | Material UI | Design system |
| **Data grid** | AG Grid | Spreadsheet-like grid UI |

---

## 3. Layered Architecture

### 3.1 Layer Responsibilities

| Layer | Responsibility | Allowed | Not Allowed |
|-------|----------------|---------|-------------|
| **Endpoints** | HTTP routing, request validation, response mapping, status codes | Call services, map DTOs | SQL queries, business rules |
| **Services** | Business rules, ownership checks, orchestration, transactions | Call repositories, throw domain exceptions | Raw SQL, HTTP concerns |
| **Repositories** | Parameterized Dapper queries, CRUD operations | Execute SQL, map to entities | Business logic, authorization |
| **Models** | Entity classes, DTOs, enums, request/response objects | Data shapes only | Behavior |

### 3.2 Request Flow Example — Update Cell Value

```
Client PUT /api/data/{id}
    │
    ▼
Endpoint: Validate JWT → parse request body → call DataService.UpdateAsync()
    │
    ▼
Service: Verify user owns table → validate data type → set audit fields
    │
    ▼
Repository: Execute parameterized UPDATE on ExcelData
    │
    ▼
SqlLogs: Record old/new values (BR-025)
    │
    ▼
Endpoint: Return 200 OK with updated DTO
```

---

## 4. Project Structure

Recommended folder layout for the API project (`DynaSheet/`):

```
DynaSheet/
├── Program.cs                      # Application entry point, DI, middleware
├── appsettings.json                # Configuration (no secrets in source control)
├── appsettings.Development.json    # Dev connection strings
│
├── Extensions/
│   ├── ServiceCollectionExtensions.cs   # DI registration
│   └── WebApplicationExtensions.cs      # Middleware pipeline
│
├── Middleware/
│   ├── ExceptionHandlingMiddleware.cs
│   └── RequestLoggingMiddleware.cs
│
├── Models/
│   ├── Entities/                   # Database row models (1:1 with tables)
│   ├── Dtos/                       # API response objects
│   ├── Requests/                   # API request objects
│   └── Enums/                      # DataType, LogLevel, OperationType
│
├── Repositories/
│   ├── Interfaces/
│   │   ├── IWorkspaceRepository.cs
│   │   ├── ITableRepository.cs
│   │   └── ...
│   └── Implementations/
│       ├── WorkspaceRepository.cs
│       └── ...
│
├── Services/
│   ├── Interfaces/
│   │   ├── IWorkspaceService.cs
│   │   └── ...
│   └── Implementations/
│       ├── WorkspaceService.cs
│       └── ...
│
├── Endpoints/
│   ├── AuthEndpoints.cs
│   ├── WorkspaceEndpoints.cs
│   ├── TableEndpoints.cs
│   ├── ColumnEndpoints.cs
│   ├── DataEndpoints.cs
│   ├── TemplateEndpoints.cs
│   └── ExportEndpoints.cs
│
├── Infrastructure/
│   ├── SqlConnectionFactory.cs     # IDbConnection factory
│   └── JwtTokenService.cs
│
└── scripts/
    └── DBScripts.sql               # Database creation script
```

---

## 5. Authentication and Security

### 5.1 Authentication Flow

```
1. Client POST /api/auth/login { username, password }
2. Server validates credentials against Users table (hashed password)
3. Server generates JWT with claims: userId, username
4. Client stores token (memory or secure storage)
5. Client sends Authorization: Bearer {token} on all subsequent requests
6. JWT middleware validates token on each request
```

### 5.2 Security Requirements

| Requirement | Implementation |
|-------------|----------------|
| Password storage | Hash with BCrypt or ASP.NET Core PasswordHasher — never plain text |
| SQL injection prevention | Parameterized queries only via Dapper |
| Authorization | User ID from JWT claims — never from request body |
| HTTPS | Required in production |
| CORS | Restrict to known frontend origin in production |
| Token expiry | Configure reasonable JWT expiration (e.g., 8 hours) |
| Input validation | Validate all request DTOs before service layer |

### 5.3 Ownership Check Pattern

Every service method that reads or mutates user data must verify ownership:

```csharp
// Example: before any workspace operation
var workspace = await _workspaceRepo.GetByIdAsync(workspaceId);
if (workspace == null || workspace.UserId != currentUserId || workspace.IsDeleted)
    throw new NotFoundException("Workspace not found.");
```

Apply the same pattern traversing the hierarchy: workspace → table → column → data.

---

## 6. Data Access Pattern

### 6.1 Connection Management

- Register `IDbConnectionFactory` as a singleton.
- Create a new `SqlConnection` per request (scoped or using `using` in repository methods).
- Do not hold open connections across async boundaries unnecessarily.

### 6.2 Query Conventions

| Convention | Rule |
|------------|------|
| Parameterization | Always use `@ParameterName` — never string concatenation |
| Soft delete filter | All SELECT queries include `AND IsDeleted = 0` |
| Audit on write | Set `ModifiedBy`, `ModifiedDate` on every UPDATE |
| Transactions | Use transactions for cascade operations (delete table → columns → data) |

### 6.3 Supported Column Data Types (Application Enum)

| DataType Value | Validation Rule |
|----------------|-----------------|
| `Text` | Any string |
| `Number` | Parseable as decimal |
| `Date` | Parseable as date (ISO 8601 preferred) |
| `Boolean` | `true`, `false`, `1`, `0` |

Store all values as `NVARCHAR(MAX)` in `ExcelData.Value`. Validate type in the service layer before insert/update.

---

## 7. Error Handling

### 7.1 Standard Error Response

All unhandled exceptions and business rule violations return a consistent JSON shape:

```json
{
  "statusCode": 400,
  "message": "Column data type cannot be changed when data exists.",
  "traceId": "00-abc123..."
}
```

### 7.2 HTTP Status Code Mapping

| Scenario | Status Code |
|----------|-------------|
| Success — created | 201 Created |
| Success — no content | 204 No Content |
| Validation failure | 400 Bad Request |
| Not authenticated | 401 Unauthorized |
| Not authorized / not found (ownership) | 404 Not Found |
| Duplicate column name | 409 Conflict |
| Server error | 500 Internal Server Error |

Return 404 (not 403) when a user tries to access another user's resource — this prevents information leakage about resource existence.

---

## 8. Logging Strategy

| Log Type | Destination | When |
|----------|-------------|------|
| Application errors | `SysLogs` + console | Unhandled exceptions, critical failures |
| Request logging | Console / file (dev) | All API requests in development |
| Data changes | `SqlLogs` | INSERT, UPDATE, DELETE on business entities |
| Performance | Console (dev) | Slow queries (> 1 second) |

### SysLogs Fields

`Timestamp`, `LogLevel`, `LoggerName`, `Message`, `ExceptionDetails`, `UserId`, `Name`, `Error`

### SqlLogs Fields

`Name` (table name), `RecordId`, `OperationType`, `OldValues`, `NewValues`, `Error`, `CreatedBy`, `CreatedDate`

---

## 9. Deployment Architecture

### 9.1 Development Environment

```
Developer Machine
├── Visual Studio / VS Code / Cursor
├── SQL Server (LocalDB or Express)
├── DynaSheet API (localhost:5xxx)
└── React dev server (localhost:3000)
```

### 9.2 Production Environment (Target)

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Browser    │────▶│  Web Server  │────▶│  API Server  │
│              │     │  (React SPA) │     │  (.NET 10)   │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                                  ▼
                                           ┌──────────────┐
                                           │  SQL Server  │
                                           └──────────────┘
```

| Component | Recommendation |
|-----------|----------------|
| API hosting | IIS, Azure App Service, or Docker container |
| Frontend hosting | Static files on CDN or same web server |
| Database | SQL Server Standard or Azure SQL |
| Secrets | Environment variables or Azure Key Vault — not in `appsettings.json` committed to git |

---

## Appendix — Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Dapper over EF Core | Full SQL control, lightweight, aligns with team preference |
| Minimal API over Controllers | Less boilerplate for a focused API surface |
| EAV cell storage (`ExcelData`) | Supports dynamic columns without schema migrations (BR-028) |
| Soft delete | Enables future restore feature (UR-05) and audit compliance |
| Stateless JWT | Simple auth for Version 1; refresh tokens can be added later |
| `ExcelRow` scoped per table | Row numbers are not globally unique — application assigns sequentially |
