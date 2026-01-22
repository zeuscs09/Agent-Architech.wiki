# Skill: db_migration

## Overview
This skill defines the **recommended and safe approach** for making
database schema changes.

It focuses on **how to perform migrations correctly** —
not merely on achieving the desired outcome.

---

## When to Use
Use this skill when:
- Adding or modifying database schemas
- Adding indexes or constraints
- Changing table structures
- Updating column types or default values

Do NOT use this skill when:
- Performing read-only queries
- Inspecting data without schema changes

---

## Steps

### 01. Propose the schema change
- Clearly describe what will be changed
- Analyze potential impact
- Identify risks (e.g., table locks, downtime)

---

### 02. Create migrations (up / down)
- Implement the **upgrade** migration
- Implement the **rollback** migration
- Use clear and descriptive migration names

---

### 03. Add required indexes
- Consider actual query patterns
- Prevent performance regressions
- Avoid unnecessary indexes

---

### 04. Test locally and run tests
- Execute migrations in local or staging environments
- Run relevant tests
- Verify there are no errors or warnings

---

### 05. Summarize and document rollback notes
- Explain rollback procedures
- Define emergency conditions
- Prepare notes for production incidents

---

## Output / Deliverables
- Migration files (up / down)
- List of added or modified indexes
- Test results
- Rollback documentation

---

## Common Pitfalls
- Missing rollback migrations
- Adding indexes without understanding query usage
- Migrating large tables without lock or downtime analysis
- Testing only locally without staging validation

---

## Reminder
> **A skill defines the correct way to act — not just the ability to act.**

Agents should apply this skill whenever database schema changes are required.