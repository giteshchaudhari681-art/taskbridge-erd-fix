# TaskBridge ERD Fix

This submission fixes the flawed TaskBridge ER diagram and converts the corrected design into a PostgreSQL schema.

## 1. Problems in the Original ERD

Based on the flawed ERD provided in the challenge, the main design problems were:

- Relationships were not enforced with clear foreign keys.
- The task entity mixed relationship data and descriptive data in a way that created redundancy.
- Some attributes were likely stored in the wrong table, such as keeping project or user details inside `tasks`.
- Primary keys were not clearly defined for every entity.
- Uniqueness rules were missing for values that should be unique, especially user emails.
- Mandatory relationships were not enforced with `NOT NULL` constraints.
- The design did not cleanly express the required one-to-many relationships:
  - one user can have many tasks
  - one project can have many tasks
  - each task belongs to exactly one user and one project

## 2. Corrected Design

The corrected model uses three normalized tables:

- `users`
- `projects`
- `tasks`

Fixes applied:

- Each table has a single primary key.
- `tasks.assigned_user_id` references `users.user_id`.
- `tasks.project_id` references `projects.project_id`.
- Redundant text fields such as copied user or project names are removed from `tasks`.
- Required fields use `NOT NULL`.
- `users.email` is marked `UNIQUE`.
- Task status is constrained with a `CHECK` clause.

## 3. Database Schema Explanation

### users

Stores each system user once.

- `user_id` is the primary key.
- `email` is unique to prevent duplicate user accounts.

### projects

Stores project-level information.

- `project_id` is the primary key.

### tasks

Stores work items and connects users to projects.

- `task_id` is the primary key.
- `assigned_user_id` is a foreign key to `users`.
- `project_id` is a foreign key to `projects`.

This matches the required relationships:

- One user can be assigned many tasks.
- One project can contain many tasks.
- Each task belongs to one user.
- Each task belongs to one project.

## Files

- `corrected_erd.png` - corrected ER diagram
- `schema.sql` - PostgreSQL schema
- `README.md` - analysis and explanation

## PostgreSQL Verification

Use these commands in PostgreSQL:

```sql
psql -U username -d database_name -f schema.sql
\dt
\d users
\d projects
\d tasks
```

Expected result:

- All three tables are created successfully.
- Primary keys exist on all tables.
- Foreign keys from `tasks` correctly reference `users` and `projects`.
- Constraints such as `NOT NULL`, `UNIQUE`, and `CHECK` are present.
