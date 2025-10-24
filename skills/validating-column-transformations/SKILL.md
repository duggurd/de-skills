---
name: validating-column-transformations
description: Use when validating that transformed columns in dbt models contain different data than source columns - compares old vs new column distributions with 3 strategic queries to identify transformation success
---

# Validating Column Transformations

## Overview

Verify dbt transformations produce different data by comparing old (source) and new (derived) columns. This skill applies the pattern: read model → locate table (see searching-database-schema) → run 3 queries → analyze.

**Core principle:** Transformation succeeds only if columns differ when both exist.

## When to Use

**Symptoms:**
- Modified dbt model to add derived/enriched column
- Need to verify join or lookup logic worked
- Skeptical old and new column are actually different
- Validating NULL handling in transformations

**Not for:** Aggregation validation, single-column data quality, relationship tests (use dbt tests instead)

## Pattern: 3 Queries

After identifying database/schema (REQUIRED: use searching-database-schema):

**Query 1 - Distribution:**
- Count distinct values in old vs new
- Identify records where both columns differ
- Interpretation: 0 matches = full replacement, >0 = partial overlap

**Query 2 - Nulls by source:**
- Group by source/type to find which paths have join logic
- Interpretation: All NULLs in new = no join for this source

**Query 3 - Sample records:**
- Show TOP 20 where columns differ
- Interpretation: Are new values recognizable (from lookup)? Consistent?

**Template approach:** Build each query with `COUNT()`, `SUM()` CASE statements, and `CAST AS VARCHAR` for safe comparison.

## Common Patterns

| Pattern | Meaning |
|---------|---------|
| Old = 0/NULL, New = real values | Join succeeded, brought in real data |
| Both populated, always matching | Transformation failed, check join logic |
| New has NULLs, old doesn't | Join failed for those records (normal) |
| Inconsistent NULLs by source | Different source paths have different join logic |

## Red Flags

- **>50% data loss:** Join keys don't match source data, needs business review
- **Zero differences:** Check if new column was aliased to old column by accident
- **Inconsistent NULLs across sources:** Document which sources support new column

## Real-World Impact

Detects: Silent data loss from failed joins, placeholder values replacing real data, incorrect transformation logic. Takes ~5 minutes.
