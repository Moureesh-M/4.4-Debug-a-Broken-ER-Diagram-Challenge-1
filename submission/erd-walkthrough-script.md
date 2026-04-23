# TaskSphere ER Redesign: Short Walkthrough Script

Hello everyone,

In this update, I will quickly explain four things:
1. The problems in the original ER diagram
2. The improvements made
3. The redesigned schema
4. A walkthrough of the corrected ER diagram

## 1) Problems in the Original ER Diagram

The original design had several structural issues:
- No primary keys in core tables, which made records hard to identify uniquely.
- Relationships were based on names like `owner_name`, `project_name`, and `assigned_user`, instead of stable IDs.
- Invalid or weak data types, such as `email ID(100)`, `VAR(100)`, and `task_name INT(100)`.
- No foreign key constraints, so tasks could reference users or projects that do not exist.
- Redundancy and inconsistency risk from repeated name values across tables.
- No integrity checks for status values, allowing uncontrolled task states.

## 2) Improvements Made

The corrected design focuses on integrity, clarity, and scalability:
- Added proper primary keys to all major entities.
- Replaced name-based links with ID-based foreign keys.
- Introduced a junction table for project membership.
- Added NOT NULL, UNIQUE, CHECK, and foreign key constraints.
- Added indexes on common foreign key lookup columns in tasks.
- Applied a structure close to Third Normal Form to reduce redundancy.

## 3) Redesigned Schema (Summary)

The redesigned schema includes these tables:
- `Users`:
  - `user_id` (PK)
  - `name`, `email` (UNIQUE), `created_at`
- `Projects`:
  - `project_id` (PK)
  - `project_name`
  - `owner_user_id` (FK -> Users.user_id)
  - `created_at`
- `ProjectMembers`:
  - Composite PK: (`project_id`, `user_id`)
  - `project_id` (FK -> Projects.project_id)
  - `user_id` (FK -> Users.user_id)
  - `role`, `joined_at`
- `Tasks`:
  - `task_id` (PK)
  - `task_name`
  - `project_id` (FK -> Projects.project_id)
  - `assigned_user_id` (FK -> Users.user_id, nullable)
  - `status` with CHECK constraint: `todo`, `in_progress`, `done`, `blocked`
  - `created_at`, `due_date`

## 4) ER Diagram Walkthrough

Here is how to read the corrected ER diagram:
- `Users` to `Projects` (owner relationship): one user can own many projects.
- `Users` to `ProjectMembers`: one user can be in many project memberships.
- `Projects` to `ProjectMembers`: one project can include many users.
- Together, `ProjectMembers` models a many-to-many relationship between users and projects.
- `Projects` to `Tasks`: one project can have many tasks.
- `Users` to `Tasks` (assignee relationship): one user can be assigned many tasks; assignment is optional.

In short, the redesigned ER model enforces valid references, removes duplication from name-based joins, and supports growth with cleaner relational structure.

Thank you.
