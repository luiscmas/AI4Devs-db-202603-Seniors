# Plan: ATS Database Expansion via Prisma Migrations

## Context
The project is **LTI – Talent Tracking System**, a full-stack ATS (Express + Prisma + PostgreSQL).  
The current database has 4 tables: `Candidate`, `Education`, `WorkExperience`, `Resume`.  
The mission is to expand it by converting a Mermaid ERD (to be provided by the user) into Prisma migrations that enable a **full job-application flow**. Best practices (indexes, normalization) must be applied even if the ERD omits them.

> **Scope assumption:** The database and API are only consumed by this project (no external clients). This means column/table renames and structural changes are safe as long as the frontend code is updated atomically in the same migration cycle.

---

## Non-Destructive Migration Constraint

Any migration that could break the existing frontend **must be handled safely**. Since the DB and API are used exclusively by this project, destructive changes are allowed but must follow these rules:

| Change type | Rule |
|---|---|
| **Add new table / column** | Safe — always allowed |
| **Add index** | Safe — always allowed |
| **Rename column or table** | Must update all Prisma model references and any raw SQL/queries in the backend in the same PR |
| **Drop column** | Only if confirmed unused by grepping the entire codebase; add a deprecation step if uncertain |
| **Change column type** | Only with an explicit data migration step; never change type in-place on a populated column |
| **Add NOT NULL column** | Must provide a `@default(...)` value or backfill existing rows before removing the default |
| **Drop table** | Only after confirming zero references in `schema.prisma`, backend services, and frontend API calls |

**Before any destructive migration step**, run a grep across `backend/src/` to confirm the affected column/table is not referenced:
```bash
grep -r "columnOrTableName" backend/src/
```

---

## Current DB State (confirmed via MCP)

| Table | Columns | FK Indexes missing |
|---|---|---|
| `Candidate` | id, firstName, lastName, email*, phone, address | — |
| `Education` | id, institution, title, startDate, endDate, candidateId | `candidateId` |
| `WorkExperience` | id, company, position, description, startDate, endDate, candidateId | `candidateId` |
| `Resume` | id, filePath, fileType, uploadDate, candidateId | `candidateId` |

*email has a unique index but no general lookup index (covered by unique constraint — fine).  
The three FK columns (`Education.candidateId`, `WorkExperience.candidateId`, `Resume.candidateId`) **lack indexes** and must be added in the new migration.

---

## Proposed Workflow

### Step 1 — Receive & Parse the Mermaid ERD
When the user provides the ERD:
- Use an **Explore subagent** to cross-reference new entities against the existing Prisma schema
- Identify: new tables, new relationships, enum candidates, missing normalisation

### Step 2 — Design the Prisma Schema (Plan subagent)
Spawn a **Plan subagent** with:
- The full Mermaid ERD
- The current `backend/prisma/schema.prisma` content
- The normalisation and indexing gaps identified above

The agent must output the complete set of additions to `schema.prisma`, including:
- New models (e.g., `Company`, `Position`, `Application`, `Interview`, `InterviewType`, etc.)
- Enums for status/type fields (avoid free-text columns)
- `@@index` directives on every FK column and any frequently filtered column
- Relation definitions with correct `onDelete`/`onUpdate` semantics

### Step 3 — Apply Best Practices Checklist
Before writing the migration, verify:
- [ ] Every FK column has an `@@index` (or `@unique` where applicable)
- [ ] Status/type columns use Prisma `enum`, not `String`
- [ ] Timestamps use `@default(now())` for `createdAt` and `@updatedAt` where applicable
- [ ] No data duplication (e.g., `InterviewType` is a lookup table, not embedded string)
- [ ] Existing FK indexes missing on `Education`, `WorkExperience`, `Resume` are added
- [ ] No destructive change targets a column/table still referenced in `backend/src/` (grep check)
- [ ] Any new NOT NULL column has a `@default(...)` to avoid breaking existing rows

### Step 4 — Generate the Migration
```bash
cd backend
npx prisma migrate dev --name <descriptive_name>
```
This creates a timestamped SQL file under `backend/prisma/migrations/`.

### Step 5 — Verify with MCP
After migration, use `mcp__LTIdb__search_objects` and `mcp__LTIdb__execute_sql` to confirm:
- All new tables exist with correct columns
- All indexes are present
- FK constraints are wired correctly

### Step 6 — Use `simplify` skill
Run `/simplify` on the updated `schema.prisma` to check for unnecessary complexity or missed patterns.

### Step 7 — Commit
Each logical unit gets its own conventional commit:
```
feat(db): add ATS entities from ERD (Position, Application, Interview, ...)
feat(db): add missing FK indexes on Education, WorkExperience, Resume
```

---

## Files to Modify
- `backend/prisma/schema.prisma` — add new models and enums
- `backend/prisma/migrations/<timestamp>_<name>/migration.sql` — auto-generated by Prisma
- `prompts/prompts-LCMVDM.md` — auto-saved via hook

## Skills to Use
| Skill | When |
|---|---|
| `/simplify` | After updating `schema.prisma` to review for quality |

## Subagents to Use
| Agent type | When | Purpose |
|---|---|---|
| `Explore` | After ERD arrives | Map ERD entities to schema, find gaps |
| `Plan` | After Explore | Design full Prisma schema additions with indexes and enums |

## Verification
1. `mcp__LTIdb__search_objects` → confirm all tables + indexes exist
2. `mcp__LTIdb__execute_sql` → run a sample JOIN query across new tables
3. `npx prisma validate` → schema passes Prisma validation
4. `npx prisma generate` → client generates without errors

---

## Awaiting: Mermaid ERD from user
Once the ERD is shared, Steps 1–7 above will be executed in sequence.
