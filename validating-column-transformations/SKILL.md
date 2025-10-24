---
name: validating-column-transformations
description: Use when validating that transformed columns in dbt models contain different data than source columns - streamlines database schema discovery, query optimization, and value distribution analysis for derived columns
---

# Validating Column Transformations

## Overview

When a dbt model transforms or derives a column (e.g., joining with a lookup table), you need to verify the transformation actually produces different data. This skill streamlines the validation workflow: discover the correct database/schema, write minimal queries to show differences, and analyze distribution patterns.

**Core principle:** Source column and transformed column differ only when transformation succeeds. Start by examining the model to understand the transformation, then query strategically to validate.

**REQUIRED PREREQUISITE:** Use searching-database-schema to locate the table and schema before running these validation queries.

## When to Use

**Symptoms that signal this skill applies:**
- Modified a dbt model to add a derived/transformed column
- Skeptical that old source value and new derived value are actually different
- Need to validate join logic is working (e.g., lookup returns different data)
- Want to verify NULL handling or edge cases in transformation
- Comparing "before" source column with "after" enriched column

**When NOT to use:**
- Validating correctness of aggregations (use dbt tests instead)
- Checking data quality of single column (write column tests)
- Testing cardinality relationships (use relationship tests)

## Core Pattern: The Validation Sequence

```
1. READ: Examine the dbt model SQL
2. LOCATE: Find correct database and schema
3. QUERY: Run 3 minimal queries (distribution, nulls, samples)
4. ANALYZE: Identify transformation pattern
```

**Why this sequence matters:**
- Reading the model prevents wasted queries on wrong assumptions
- Database discovery prevents authentication errors
- Three strategic queries show everything (one query rarely does)
- Pattern analysis explains WHY columns differ

## Implementation: 4-Step Workflow

### Step 1: Read the Model SQL
Find the dbt model file and locate both columns:
- **Old column:** Direct from source table (aliased as `_source`)
- **New column:** Result of join/transformation
- **Join logic:** What lookup table, what keys, what field returns?

**Example from project:**
```sql
pfe.worker as worker_source,          -- Direct from source
wrk.worker,                           -- From wrkctrtable join
left join {{ ref('d365_project__wrkctrtable') }} as wrk
    on rr.refrecid = wrk.recid
```

**Key questions answered by reading:**
- Is the new column a result of a join? (Should match lookup, not source)
- Is there any transformation (COALESCE, CASE, etc.)? (Explains different distributions)
- What happens when join fails? (Should create NULLs)
- Are there multiple source tables (CTEs) with different join logic? (Some sources might not have the join)

### Step 2: Locate Database and Schema
Most dbt models live in one of these locations:
- `wh_silver` database (staging/conformed)
- `wh_gold` database (fact/dimension tables)

Search for the table:
```sql
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME LIKE '%project_forecasts%'
```

Then set active database before querying.

### Step 3: Run Three Strategic Queries

**Minimum requirements:** These 3 queries are the baseline. If you need additional columns (resource IDs, project info, etc.) to understand WHY the columns differ, add them.

**Query 1: Distribution & Difference Count**
Shows overall pattern of how columns differ:
```sql
SELECT
    COUNT(*) as total_records,
    COUNT(DISTINCT new_column) as distinct_new_values,
    COUNT(DISTINCT old_column) as distinct_old_values,
    SUM(CASE WHEN CAST(new_column AS VARCHAR) = CAST(old_column AS VARCHAR)
        THEN 1 ELSE 0 END) as matching_values,
    SUM(CASE WHEN new_column IS NULL AND old_column IS NOT NULL
        THEN 1 ELSE 0 END) as only_old_populated,
    SUM(CASE WHEN new_column IS NOT NULL AND old_column IS NULL
        THEN 1 ELSE 0 END) as only_new_populated
FROM your_model
```

**Interpretation:**
- `matching_values = 0` → Transformation completely replaced values
- `only_new_populated > 0` → Join brought in new data
- `only_old_populated > 0` → Join failed for some records (NULLs expected)

**Query 2: Null Distribution** (if applicable)
Understand NULL patterns by source:
```sql
SELECT
    source as forecast_type,
    COUNT(*) as count,
    SUM(CASE WHEN old_column IS NULL THEN 1 ELSE 0 END) as old_nulls,
    SUM(CASE WHEN new_column IS NULL THEN 1 ELSE 0 END) as new_nulls
FROM your_model
GROUP BY source
ORDER BY count DESC
```

**Interpretation:**
- If certain `source` types have all NULLs in new column → Those don't have join logic
- If new column has NULLs but old doesn't → Join failed for those records

**Query 3: Sample Records**
Show actual value differences:
```sql
SELECT TOP 20
    old_column,
    new_column,
    source
FROM your_model
WHERE CAST(new_column AS VARCHAR) != CAST(old_column AS VARCHAR)
   OR (new_column IS NULL AND old_column IS NOT NULL)
   OR (new_column IS NOT NULL AND old_column IS NULL)
ORDER BY source
```

**Interpretation:**
- Are new values from a real lookup table? (recognizable data)
- Are they consistently different or scattered?
- Which sources contribute most differences?

## Common Patterns

### Pattern: Old Column = All NULLs/0s
Indicates source data isn't populated; transformation brings in real data via join.

**Validation:** New column should have high cardinality, old should be empty
```
old_column: 0 (30 rows), NULL (0 rows)
new_column: 0 (30 rows), NULL (0 rows)
↓ INTERPRETATION: Join returned same values as source (unexpected)
```

vs.

```
old_column: 0 (30 rows), NULL (0 rows)
new_column: Various worker IDs (30 rows), NULL (3 rows)
↓ INTERPRETATION: Join succeeded and brought in real data (expected)
```

### Pattern: Left Join with NULLs
When new column has NULLs but old doesn't = join failed for those records (normal).

### Pattern: Transformation + Join
If new column has CASE/COALESCE logic, compare after understanding the formula.

## Quick Reference Checklist

- [ ] Read the dbt model - understand join/transformation logic
- [ ] Find correct database (wh_silver, wh_gold) and schema (d365_project, etc.)
- [ ] Set active database before queries
- [ ] Run Query 1 (Distribution) - shows overall difference pattern
- [ ] Run Query 2 (Nulls by source) - if NULL patterns matter
- [ ] Run Query 3 (Sample records) - see actual values
- [ ] Compare counts: distinct_new vs distinct_old
- [ ] Document pattern: "Old has only 0s, new has real worker IDs from join"

## Common Mistakes

**❌ Writing complex queries first**
Skip reading the model → write 5-table join query → get permission errors or wrong schema
**Fix:** Always read dbt model first. It tells you exactly what tables and joins exist.

**❌ Wrong database assumption**
Assume wh_gold when table is in wh_silver
**Fix:** Use INFORMATION_SCHEMA to search, don't guess.

**❌ Comparing columns without type casting**
Integer 0 vs NULL vs string '0' look the same but compare differently
**Fix:** Use CAST AS VARCHAR for comparison, check data types in model file.

**❌ Ignoring source/forecast_type filtering**
Some sources might not have join logic (should be all NULLs)
**Fix:** Always check distribution by source first (Query 2).

**❌ One query tells the whole story**
Run one query, see matching_values=30, conclude "columns are the same"
**Fix:** Run all 3 queries. Sample records (Query 3) often reveal why they differ.

## Red Flags: When to Escalate

**High data loss (>50% of records become NULL in new column):**
- This may indicate the join keys don't match your source data
- Don't proceed with deprecating the old column without business review
- Consider COALESCE(new_column, old_column) as fallback
- Investigate why join is failing (resource IDs invalid? lookup table incomplete?)

**Zero difference between columns:**
- The transformation didn't actually transform anything
- Check if new column was accidentally aliased to old column
- Verify join actually executed (not being filtered out)
- Review transformation logic for bugs

**Inconsistent NULL patterns across sources:**
- Some forecast types have NULLs, others don't?
- Indicates different source tables have different join logic
- Document which sources support the new column

## Real-World Impact

Catching transformation failures early prevents:
- Silent data quality issues (downstream users get 0s instead of real values)
- Wrong business metrics (reporting on placeholder values)
- Massive data loss from joins that silently fail
- Missed dependencies on invalid source data

This workflow takes ~5 minutes and saves hours of troubleshooting downstream.
