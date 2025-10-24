---
name: searching-database-schema
description: Use when discovering tables and columns in multi-database environments without knowing the database or schema - applies 3-phase discovery (find database → verify schema → get columns) using naming patterns and tier prioritization
---

# Searching Database Schema

## Overview

Efficiently discover tables and columns across databases using wildcard search, naming patterns, and tier-based disambiguation. Three-phase workflow: identify database → locate schema → find columns.

**Core principle:** Database discovery has predictable patterns (tiers, naming conventions). Use these instead of guessing or iterating blindly.

## When to Use

**Symptoms:**
- Need to find a table's database/schema but don't know which one
- Multiple databases might contain the table
- Unsure of environment tier (wh_silver, wh_gold, ax2012data)
- Planning to compose with other database operations

**Not for:** Already know database/schema (just query), building dynamic SQL discovery (use dbt tests)

## Database Tiers

| Database | Purpose | Contents |
|----------|---------|----------|
| `wh_silver*` | Staging/conformed | Source-aligned transformations |
| `wh_gold*` | Analytics-ready | Facts, dimensions, aggregations |
| `ax2012data` | Raw source | Unchanged source system data |
| `Staging*`, `Dataflows*` | Temporary/ephemeral | Auto-generated, avoid querying |

**Pattern:** Name infers tier: `/models/staging/` → wh_silver, `/models/core/` or `//models/marts/` → wh_gold

## 3-Phase Discovery Workflow

**Phase 1: Identify Database**
```
search_tables(table_name="your_table", use_wildcard=true)
→ Single result? Use it. Multiple? Continue to Phase 2.
```

**Phase 2: Disambiguate (if multiple matches)**
- Check dbt model directory: `/staging/` → wh_silver, `/core/` → wh_gold
- Or examine data: source-aligned → silver, aggregated → gold
- Or check database name for hints: `production` > `staging` > `test`

**Phase 3: Get Columns**
```
set_active_database(identified_database)
search_columns_by_table(table_name, schema_name)
get_active_database()  # Verify context
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Search without wildcards | Use `project%`, `%forecast%` to find naming variations |
| Assume wrong database | Search first, don't guess based on table name |
| Forget to set active database | Call `set_active_database()` before queries, verify with `get_active_database()` |
| Missing schema in column search | Always include `schema_name` parameter |
| Query ephemeral staging databases | Use `wh_silver`/`wh_gold`, avoid `Staging*` databases |

## Red Flags

- **Table in 3+ databases:** Likely production/staging/backup duplication. Prefer `production` versions.
- **Schema is "dbo" with cryptic name:** Might be system table or staging artifact. Verify with sample data.
- **Wildcard returns 0 results:** Try partial matches `forecast%`, `%project%`, check git for dbt model spelling.

## Composition

**Use BEFORE:** validating-column-transformations, running validation queries, building dynamic queries

**Example workflow:**
```
1. Use searching-database-schema → get database, schema, table
2. Use validating-column-transformations → validate columns
```

## Real-World Impact

Prevents: Querying wrong database (production vs staging), permission errors from unset active database, silent schema mismatches. Takes ~1-2 minutes.
