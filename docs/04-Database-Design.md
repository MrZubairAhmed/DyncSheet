# Database Design

**Project:** DynaSheet  
**Database Name:** `DyncSheet`  
**Document Version:** 1.0  
**Date:** July 2026  
**DBMS:** Microsoft SQL Server

---

## Table of Contents

1. [Design Principles](#1-design-principles)
2. [Entity Relationship Diagram](#2-entity-relationship-diagram)
3. [Table Definitions](#3-table-definitions)
4. [Foreign Key Relationships](#4-foreign-key-relationships)
5. [Recommended Constraints and Indexes](#5-recommended-constraints-and-indexes)
6. [Planned Tables (Version 1)](#6-planned-tables-version-1)
7. [Data Access Patterns](#7-data-access-patterns)
8. [Seed Data](#8-seed-data)

---

## 1. Design Principles

| Principle | Description |
|-----------|-------------|
| **Metadata-driven** | User-defined columns stored in `ExcelColumns`; cell values in `ExcelData` — no dynamic DDL |
| **Hierarchical ownership** | User → Workspace → Table → Column/Data |
| **Audit trail** | All business entities track who created/modified and when |
| **Soft delete** | `IsDeleted` flag instead of physical delete (BR-027) |
| **Active flag** | `IsActive` supports future deactivation without deletion |
| **Application-assigned rows** | `ExcelRow` is scoped per table and assigned by the application layer |

---

## 2. Entity Relationship Diagram

```
┌─────────────┐       ┌─────────────┐
│  Employees  │◀──────│    Users    │
└─────────────┘       └──────┬──────┘
                             │ 1
                             │
                             │ *
                      ┌──────▼──────────┐
                      │ ExcelWorkspaces │
                      └──────┬──────────┘
                             │ 1
                             │
                             │ *
                      ┌──────▼──────────┐
                      │   ExcelTables   │
                      └──────┬──────────┘
                             │ 1
                    ┌────────┼────────┐
                    │ *               │ *
             ┌──────▼──────┐   ┌──────▼──────┐
             │ ExcelColumns│   │  ExcelData  │
             └─────────────┘   └─────────────┘
                    │ 1               │
                    └─────────────────┘
                      (ExcelColumnId FK)

┌─────────────┐    ┌─────────────┐    ┌────────────────┐
│  SysLogs    │    │  SqlLogs    │    │ ExcelFormulas  │
│ (standalone)│    │ (standalone)│    │   (future)     │
└─────────────┘    └─────────────┘    └────────────────┘
```

---

## 3. Table Definitions

### 3.1 Employees

Stores employee profile information linked to user accounts.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(1,1) | Primary key |
| Name | NVARCHAR(250) | NO | — | Full name |
| CNIC | NVARCHAR(250) | NO | — | National ID number |
| PhoneNumber | NVARCHAR(24) | NO | — | Contact phone |
| Email | NVARCHAR(250) | NO | — | Contact email |
| CreatedBy | BIGINT | YES | — | Audit — creator user ID |
| CreatedDate | DATETIME | NO | GETDATE() | Audit — creation timestamp |
| ModifiedBy | BIGINT | YES | — | Audit — last modifier user ID |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit — last modification timestamp |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

---

### 3.2 Users

Authentication and ownership entity.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(10,10) | Primary key |
| EmployeeId | BIGINT | NO | — | FK → Employees.Id |
| Username | NVARCHAR(150) | NO | — | Login username |
| Email | NVARCHAR(250) | NO | — | Login email |
| Password | NVARCHAR(MAX) | NO | — | Hashed password (never plain text) |
| Token | NVARCHAR(MAX) | YES | — | Reserved — prefer stateless JWT in V1 |
| CreatedBy | BIGINT | YES | — | Audit |
| CreatedDate | DATETIME | NO | GETDATE() | Audit |
| ModifiedBy | BIGINT | YES | — | Audit |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

**Constraints (recommended):**
- `UQ_Users_Username` — UNIQUE on `Username`
- `UQ_Users_Email` — UNIQUE on `Email`
- `FK_Users_Employees` — FK on `EmployeeId`

---

### 3.3 ExcelWorkspaces

User-scoped container for spreadsheet tables.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(105,1) | Primary key |
| UserId | BIGINT | NO | — | FK → Users.Id (owner) |
| Name | NVARCHAR(250) | NO | — | Workspace display name |
| CreatedBy | BIGINT | NO | — | FK → Users.Id |
| CreatedDate | DATETIME | NO | GETDATE() | Audit |
| ModifiedBy | BIGINT | NO | — | FK → Users.Id |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

---

### 3.4 ExcelTables

Dynamic spreadsheet entity within a workspace.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(100,1) | Primary key |
| ExcelWorkspaceId | BIGINT | NO | — | FK → ExcelWorkspaces.Id |
| Name | NVARCHAR(250) | NO | — | Table display name |
| CreatedBy | BIGINT | NO | — | FK → Users.Id |
| CreatedDate | DATETIME | NO | GETDATE() | Audit |
| ModifiedBy | BIGINT | NO | — | FK → Users.Id |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

---

### 3.5 ExcelColumns

Column metadata for a dynamic table.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(105,5) | Primary key |
| ExcelTableId | BIGINT | NO | — | FK → ExcelTables.Id |
| Name | NVARCHAR(150) | NO | — | Column display name |
| DataType | NVARCHAR(20) | NO | — | Text, Number, Date, Boolean |
| SortOrder | BIGINT | NO | — | Display order (left to right) |
| CreatedBy | BIGINT | NO | — | FK → Users.Id |
| CreatedDate | DATETIME | NO | GETDATE() | Audit |
| ModifiedBy | BIGINT | NO | — | FK → Users.Id |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

**Constraints (recommended):**
- `UQ_Columns_Table_Name` — UNIQUE on `(ExcelTableId, Name)`

---

### 3.6 ExcelData

Individual cell values — one row per cell.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(10,1) | Primary key |
| ExcelColumnId | BIGINT | NO | — | FK → ExcelColumns.Id |
| ExcelTableId | BIGINT | NO | — | FK → ExcelTables.Id (denormalized for query performance) |
| ExcelRow | BIGINT | NO | — | Row number within the table (1-based) |
| Value | NVARCHAR(MAX) | NO | — | Cell value as string; empty string for blank cells |
| CreatedBy | BIGINT | NO | — | FK → Users.Id |
| CreatedDate | DATETIME | NO | GETDATE() | Audit |
| ModifiedBy | BIGINT | NO | — | FK → Users.Id |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

**Cell identity:** `(ExcelTableId, ExcelColumnId, ExcelRow)` — BR-020

---

### 3.7 ExcelFormulas

Reserved for future formula engine. Not implemented in Version 1.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(10,10) | Primary key |
| Name | NVARCHAR(150) | NO | — | Formula name |
| CreatedBy | BIGINT | NO | — | FK → Users.Id |
| CreatedDate | DATETIME | NO | GETDATE() | Audit |
| ModifiedBy | BIGINT | NO | — | FK → Users.Id |
| ModifiedDate | DATETIME | NO | GETDATE() | Audit |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

---

### 3.8 SysLogs

Application and system event log.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(10,10) | Primary key |
| Timestamp | DATETIME2(3) | NO | SYSUTCDATETIME() | Event timestamp (UTC) |
| LogLevel | VARCHAR(10) | NO | — | Error, Warning, Info, Debug |
| LoggerName | VARCHAR(255) | NO | — | Source class/component |
| Message | NVARCHAR(MAX) | NO | — | Log message |
| ExceptionDetails | NVARCHAR(MAX) | NO | — | Stack trace or exception detail |
| UserId | BIGINT | YES | — | Associated user (if authenticated) |
| Name | NVARCHAR(150) | NO | — | Event name or category |
| Error | NVARCHAR(150) | NO | — | Short error code or summary |

---

### 3.9 SqlLogs

Data change audit log for SQL operations.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| Id | BIGINT | NO | IDENTITY(10,10) | Primary key |
| Name | VARCHAR(150) | NO | — | Table or entity name |
| RecordId | VARCHAR(50) | NO | — | Primary key of affected record |
| OperationType | VARCHAR(10) | NO | — | INSERT, UPDATE, DELETE |
| OldValues | NVARCHAR(MAX) | NO | — | JSON snapshot before change |
| NewValues | NVARCHAR(MAX) | NO | — | JSON snapshot after change |
| Error | NVARCHAR(150) | NO | — | Error message if operation failed |
| CreatedBy | BIGINT | NO | — | FK → Users.Id |
| CreatedDate | DATETIME | NO | GETDATE() | Timestamp |
| IsActive | BIT | NO | 1 | Active flag |
| IsDeleted | BIT | NO | 0 | Soft delete flag |

---

## 4. Foreign Key Relationships

| FK Name | From Table.Column | To Table.Column |
|---------|-------------------|-----------------|
| FK_Users_Employees | Users.EmployeeId | Employees.Id |
| FK_Workspaces_User | ExcelWorkspaces.UserId | Users.Id |
| FK_Workspaces_CreatedBy | ExcelWorkspaces.CreatedBy | Users.Id |
| FK_Workspaces_ModifiedBy | ExcelWorkspaces.ModifiedBy | Users.Id |
| FK_Tables_Workspace | ExcelTables.ExcelWorkspaceId | ExcelWorkspaces.Id |
| FK_Tables_CreatedBy | ExcelTables.CreatedBy | Users.Id |
| FK_Tables_ModifiedBy | ExcelTables.ModifiedBy | Users.Id |
| FK_Columns_Table | ExcelColumns.ExcelTableId | ExcelTables.Id |
| FK_Columns_CreatedBy | ExcelColumns.CreatedBy | Users.Id |
| FK_Columns_ModifiedBy | ExcelColumns.ModifiedBy | Users.Id |
| FK_Data_Column | ExcelData.ExcelColumnId | ExcelColumns.Id |
| FK_Data_Table | ExcelData.ExcelTableId | ExcelTables.Id |
| FK_Data_CreatedBy | ExcelData.CreatedBy | Users.Id |
| FK_Data_ModifiedBy | ExcelData.ModifiedBy | Users.Id |
| FK_Formulas_CreatedBy | ExcelFormulas.CreatedBy | Users.Id |
| FK_Formulas_ModifiedBy | ExcelFormulas.ModifiedBy | Users.Id |
| FK_SqlLogs_CreatedBy | SqlLogs.CreatedBy | Users.Id |

---

## 5. Recommended Constraints and Indexes

Apply these in addition to the base script (`scripts/DBScripts.sql`):

```sql
-- Uniqueness
ALTER TABLE ExcelColumns
    ADD CONSTRAINT UQ_Columns_Table_Name UNIQUE (ExcelTableId, Name);

ALTER TABLE Users
    ADD CONSTRAINT UQ_Users_Username UNIQUE (Username);

ALTER TABLE Users
    ADD CONSTRAINT UQ_Users_Email UNIQUE (Email);

-- Performance indexes
CREATE INDEX IX_ExcelData_Table_Row
    ON ExcelData (ExcelTableId, ExcelRow)
    WHERE IsDeleted = 0;

CREATE INDEX IX_ExcelData_Table_Column
    ON ExcelData (ExcelTableId, ExcelColumnId)
    WHERE IsDeleted = 0;

CREATE INDEX IX_ExcelWorkspaces_User
    ON ExcelWorkspaces (UserId)
    WHERE IsDeleted = 0;

CREATE INDEX IX_ExcelTables_Workspace
    ON ExcelTables (ExcelWorkspaceId)
    WHERE IsDeleted = 0;

CREATE INDEX IX_ExcelColumns_Table
    ON ExcelColumns (ExcelTableId, SortOrder)
    WHERE IsDeleted = 0;
```

---

## 6. Planned Tables (Version 1)

Template support requires two additional tables not yet in the base script:

```sql
CREATE TABLE ExcelTemplates(
    Id              BIGINT PRIMARY KEY IDENTITY(1,1),
    UserId          BIGINT NOT NULL,
    Name            NVARCHAR(250) NOT NULL,
    CreatedBy       BIGINT NOT NULL,
    CreatedDate     DATETIME NOT NULL DEFAULT(GETDATE()),
    ModifiedBy      BIGINT NOT NULL,
    ModifiedDate    DATETIME NOT NULL DEFAULT(GETDATE()),
    IsActive        BIT NOT NULL DEFAULT(1),
    IsDeleted       BIT NOT NULL DEFAULT(0),
    CONSTRAINT FK_Templates_User       FOREIGN KEY(UserId) REFERENCES Users(Id),
    CONSTRAINT FK_Templates_CreatedBy  FOREIGN KEY(CreatedBy) REFERENCES Users(Id),
    CONSTRAINT FK_Templates_ModifiedBy FOREIGN KEY(ModifiedBy) REFERENCES Users(Id)
);

CREATE TABLE ExcelTemplateColumns(
    Id               BIGINT PRIMARY KEY IDENTITY(1,1),
    ExcelTemplateId  BIGINT NOT NULL,
    Name             NVARCHAR(150) NOT NULL,
    DataType         NVARCHAR(20) NOT NULL,
    SortOrder        INT NOT NULL,
    CONSTRAINT FK_TemplateColumns_Template
        FOREIGN KEY(ExcelTemplateId) REFERENCES ExcelTemplates(Id)
);
```

Templates store column structure only — no cell data.

---

## 7. Data Access Patterns

### 7.1 Get Full Table Grid

```sql
-- Columns ordered by SortOrder
SELECT Id, Name, DataType, SortOrder
FROM ExcelColumns
WHERE ExcelTableId = @TableId AND IsDeleted = 0
ORDER BY SortOrder;

-- All cell data for the table
SELECT ExcelColumnId, ExcelRow, Value
FROM ExcelData
WHERE ExcelTableId = @TableId AND IsDeleted = 0
ORDER BY ExcelRow, ExcelColumnId;
```

Pivot cell data into a grid structure in the service layer.

### 7.2 Assign Next Row Number

```sql
SELECT ISNULL(MAX(ExcelRow), 0) + 1
FROM ExcelData
WHERE ExcelTableId = @TableId AND IsDeleted = 0;
```

### 7.3 Cascade Soft-Delete Table

```sql
-- Step 1: Soft-delete all data
UPDATE ExcelData SET IsDeleted = 1, ModifiedBy = @UserId, ModifiedDate = GETDATE()
WHERE ExcelTableId = @TableId AND IsDeleted = 0;

-- Step 2: Soft-delete all columns
UPDATE ExcelColumns SET IsDeleted = 1, ModifiedBy = @UserId, ModifiedDate = GETDATE()
WHERE ExcelTableId = @TableId AND IsDeleted = 0;

-- Step 3: Soft-delete the table
UPDATE ExcelTables SET IsDeleted = 1, ModifiedBy = @UserId, ModifiedDate = GETDATE()
WHERE Id = @TableId AND IsDeleted = 0;
```

Execute within a single transaction.

### 7.4 Check Column Has Data (BR-013)

```sql
SELECT COUNT(1)
FROM ExcelData
WHERE ExcelColumnId = @ColumnId AND IsDeleted = 0;
```

---

## 8. Seed Data

Development seed script for initial testing:

```sql
INSERT INTO Employees (Name, CNIC, PhoneNumber, Email)
VALUES ('Admin User', '12345-1234567-1', '03001234567', 'admin@dynasheet.local');

INSERT INTO Users (EmployeeId, Username, Email, Password)
VALUES (1, 'admin', 'admin@dynasheet.local', '<bcrypt-hash-here>');
```

Replace `<bcrypt-hash-here>` with a hash generated by the application during setup. Never commit real password hashes to source control.

---

## Appendix — IDENTITY Seed Reference

| Table | IDENTITY Seed | Notes |
|-------|---------------|-------|
| Employees | (1, 1) | Standard |
| Users | (10, 10) | IDs: 10, 20, 30... |
| ExcelWorkspaces | (105, 1) | IDs: 105, 106, 107... |
| ExcelTables | (100, 1) | IDs: 100, 101, 102... |
| ExcelColumns | (105, 5) | IDs: 105, 110, 115... |
| ExcelData | (10, 1) | IDs: 10, 11, 12... |

Non-standard seeds appear intentional for ID range separation across entity types.
