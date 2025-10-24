---
name: searching-database-schema
description: Use when discovering tables and columns in MS Fabric/SQL Server databases without knowing the exact database or schema - provides patterns for efficient schema discovery using INFORMATION_SCHEMA and tool prioritization
---

# Searching Database Schema

## Overview

When working with dbt models or data transformations, you often need to find tables and columns in a large multi-database environment. This skill streamlines discovery using MS Fabric MCP tools, naming patterns, and priority-based searching to avoid wasted queries.

**Core principle:** Database discovery has predictable patterns. Leverage naming conventions and database tiers to search efficiently instead of blindly iterating.

## When to Use

**Symptoms that signal this skill applies:**
- Need to find a table's database/schema but don't know which one
- Looking for specific columns in a table you've identified
- Unsure which environment/tier (wh_silver, wh_gold, production, staging)
- Want to avoid wrong database assumptions and permission errors
- Planning to compose this with other database operations

**When NOT to use:**
- You already know the database and schema (just query directly)
- Writing queries that don't need schema exploration
- Building dynamic SQL that discovers schema at runtime (use dbt tests instead)

## Quick Reference: Database Tiers

MS Fabric environments follow a predictable structure:

| Database | Purpose | Typical Contents |
|----------|---------|------------------|
| `wh_silver*` | Staging/conformed | Source-aligned transformations, CTE building blocks |
| `wh_gold*` | Analytics-ready | Fact tables, dimensions, aggregations |
| `ax2012data` | Raw source | D365/AX2012 source data (unchanged) |
| `LH_OtherSources` | External data | Third-party, unstructured sources |
| `Staging*`, `Dataflows*` | Temporary | Auto-generated, ephemeral, avoid using |

**Naming pattern:** `{tier}_{layer}` or `{tier}_{environment}` (e.g., `wh_silver_production`)

**Wildcard search tips:**
- Looking for fact/dimension tables → start with `wh_gold*`
- Looking for source-aligned transformations → start with `wh_silver*`
- Unsure → search all (`project_forecasts` will find it anywhere)

## Core Pattern: 3-Phase Discovery

### Phase 1: Identify the Database (1-2 operations)

**Fastest approach:** Use wildcard search across all databases

```sql
-- Search for table by name (MS Fabric MCP)
search_tables(table_name="project_forecasts", use_wildcard=true)

-- Returns: database, schema, table_type, and other matches
```

**Result interpretation:**
- **Single match** → Done! Use that database
- **Multiple matches** → Choose based on tier (gold > silver > staging)
- **No match** → Try wildcards: `project%`, `%forecast%`, check naming

**If search fails (permission issue):**
1. Check `get_active_database()` - verify you're connected
2. Switch database: `set_active_database("wh_silver")`
3. Retry search

### Phase 2: Locate the Schema

**Schema comes from Phase 1 results** - no extra query needed!

The `search_tables` result includes `TABLE_SCHEMA` column (usually `dbo` or custom schema like `d365_project`).

**If no schema in results:**
- Query system views:
```sql
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME LIKE '%forecast%'
```

### Phase 3: Find Columns

**Now that you have database + schema + table:**

```sql
-- Search for columns in the identified table
search_columns_by_table(table_name="project_forecasts", schema_name="d365_project")

-- Returns: column_name, data_type, is_nullable, character_max_length
```

**If you need additional metadata (defaults, constraints):**
```sql
-- More detailed column information
SELECT column_name, data_type, is_nullable, column_default
FROM INFORMATION_SCHEMA.COLUMNS
WHERE table_schema = 'd365_project'
  AND table_name = 'project_forecasts'
ORDER BY ordinal_position
```

## Implementation Workflow

**Quick decision tree:**
```
Found table in one database?
  ├─ YES → Use it, set_active_database(), get columns
  └─ NO (multiple matches)
      ├─ Check dbt model location
      │  ├─ /staging/ → use wh_silver
      │  └─ /core/ or /marts/ → use wh_gold
      └─ Or check data: source-aligned → silver, aggregated → gold
```

**Step-by-step:**

1. **Search for table:**
   ```
   search_tables("your_table_name", use_wildcard=true)
   ```
   Note: database, schema, table_type from result

2. **Single match?** Jump to step 4. **Multiple matches?** Continue to step 3.

3. **Disambiguate by tier** (from dbt model directory or data characteristics):
   - Source-aligned transformations? → `wh_silver`
   - Fact/dimension tables? → `wh_gold`
   - Raw source data? → `ax2012data`

4. **Set active database:**
   ```
   set_active_database("identified_database")
   ```

5. **Search for columns:**
   ```
   search_columns_by_table(table_name, schema_name)
   ```

6. **Verify context before next operation:**
   ```
   get_active_database()  # Confirm it's still set correctly
   ```

## Common Naming Patterns

dbt models → Database table naming:

| dbt Model Pattern | Database Table | Likely Database |
|-------------------|----------------|-----------------|
| `d365_project__*.sql` | `d365_project.table` | `wh_silver` |
| `fact_*.sql` | `fact_*.sql` | `wh_gold` |
| `dim_*.sql` | `dim_*.sql` | `wh_gold` |
| `staging_*.sql` | `staging_*.sql` | `wh_silver` |
| Source table name | Same as source | `ax2012data` |

**Use dbt model directory in git to infer database:**
- `/models/staging/` → `wh_silver`
- `/models/core/` or `/models/marts/` → `wh_gold`

## Common Mistakes

**❌ Searching without wildcard**
Only search for exact name "project_forecasts" → misses "d365_project_forecasts" or "ProjectForecasts"
**Fix:** Use `use_wildcard=true` and try partial matches: `project%`, `%forecast%`

**❌ Wrong database assumption**
Assume table is in `wh_gold` because it's called a "fact" table → actually in `wh_silver`
**Fix:** Use wildcard search first, don't assume based on naming alone

**❌ Forgetting to set active database**
Find table in `wh_silver` but forget to switch database → permission errors or wrong results
**Fix:** Call `set_active_database()` before querying that database

**❌ Missing schema in column search**
Search for columns without schema name → gets columns from all tables with that name
**Fix:** Always include `schema_name` parameter in `search_columns_by_table()`

**❌ Treating staging databases as queryable**
Query `StagingLakehouseForDataflows_*` tables → ephemeral, deleted automatically
**Fix:** Use `wh_silver` or `wh_gold`, avoid auto-generated staging databases

**❌ Not composing with next operation**
Discover schema but don't remember which database was active → errors on next query
**Fix:** Store database name from discovery, use `set_active_database()` before next operation

## Composition Patterns

**Use this skill BEFORE:**
- Running validation queries (know the database first)
- Building dynamic queries
- Writing SQL queries that reference specific tables
- Validating column transformations

**Example composition with validating-column-transformations skill:**
```
1. Use searching-database-schema to find table location
2. Use validating-column-transformations to validate the columns
```

## Red Flags: When to Escalate or Reconsider

**Table exists in 3+ databases:**
- Indicates duplication (production, staging, backup, test)
- Check database name for hints: `production`, `staging`, `test`, `backup`
- When in doubt, prefer `production` versions over `staging`

**Schema name is "dbo" (default) with cryptic table name:**
- Might be a low-level system table or staging artifact
- Check `TABLE_TYPE` - prefer `VIEW` or `TABLE` over `SYSTEM_VIEW`
- Verify with sample data before using

**Column names don't match expected pattern:**
- Wrong table (same name, different schema)
- Schema has been refactored but documentation wasn't updated
- Use `search_columns_by_table()` to verify column list before proceeding

**Wildcard search returns 0 results:**
- Table might not exist (typo in name)
- Try partial matches: `forecast%`, `%project%`
- Check if it's in an ephemeral/staging database that's auto-deleted
- Last resort: write a full INFORMATION_SCHEMA query manually

## Error Handling

**"Table not found"**
- Try wildcards: `search_tables("%forecast%")`
- Check if it's a view, not a table: `search_tables("project_forecasts")` shows table_type
- Verify spelling against dbt model files

**"Invalid column name"**
- Wrong database active: use `get_active_database()` to verify, then `set_active_database()`
- Schema mismatch: use full qualified name `schema.table_name` in queries

**"Permission denied"**
- Some databases may be restricted
- Try a different database tier (silver before gold)
- Contact DBA if system views are restricted

**"Multiple matches found"**
- Prioritize by tier: gold > silver > staging
- Use schema name to disambiguate: `search_columns_by_table(table_name, schema_name="d365_project")`
- Check git for dbt model location to infer correct database

## Real-World Impact

Systematic schema discovery prevents:
- Querying wrong database (e.g., production vs staging)
- Permission errors from unset active database
- Silent column mismatches from wrong schema
- Wasted time on manual database iteration

This workflow takes ~1-2 minutes per discovery and eliminates trial-and-error.
