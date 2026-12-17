# Eventer Codebase – Database Schema, Migrations and Database Roles

This file describes Eventer's PostgreSQL database as it is actually implemented in the code: Flyway migrations V1–V3 and `docs/database-setup.sql`. Database: grp02_event_management_db. Schema: school_event_management_db. PostgreSQL 18.

## Database schema – One-time setup script (docs/database-setup.sql)

`docs/database-setup.sql` is run once as the postgres superuser:
```
psql -U postgres -h localhost -f docs/database-setup.sql
```
It is safe to run again. It does five things:
1. Creates the database grp02_event_management_db if it is missing.
2. Creates two login roles, event_owner and event_app, and prompts for their passwords with `\password`, so no password is stored in the file.
3. Creates the schema school_event_management_db, owned by event_owner.
4. Installs the btree_gist extension in the public schema. It is needed for the venue double-booking exclusion constraint.
5. Prints a check with `\du`, `\dn` and `\dx`.

It creates no tables. Tables come from the Flyway migrations, which the backend applies at startup.

## Database schema – Flyway migrations V1, V2, V3

- **V1__create_tables.sql** creates the 9 tables, their constraints and their indexes. It runs as event_owner.
- **V2__seed_roles.sql** inserts the two application roles: "Super Admin" and "Event Organizer".
- **V3__app_privileges.sql** grants least privilege to event_app, the runtime account:
  - USAGE on the schema
  - SELECT only on role
  - SELECT, INSERT and UPDATE on user_account (no DELETE: accounts are only deactivated)
  - SELECT, INSERT, UPDATE and DELETE on venue, participant, event, event_schedule, event_assignment and attendance
  - SELECT and INSERT only on audit_log, so it is append-only: no UPDATE and no DELETE
  - USAGE on all sequences

There are no further migrations. The triggers proposed in the Midterm are not implemented.

## Database schema – Tables role, venue, participant, user_account

All primary keys are `INT GENERATED ALWAYS AS IDENTITY`.
- **role**: role_id, role_name (VARCHAR 50, UNIQUE), description.
- **venue**: venue_id, venue_name (VARCHAR 100, UNIQUE), location (VARCHAR 150, NOT NULL), capacity (INT, CHECK capacity > 0).
- **participant** (a student): participant_id, student_number (VARCHAR 20, UNIQUE, NOT NULL), first_name, last_name, grade_level (VARCHAR 10, free text, nullable). There is no format rule on student_number and no allowed-values list for grade_level. The Midterm incidents 1 and 2 were about exactly this.
- **user_account**: user_id, username (VARCHAR 50), password_hash (bcrypt), first_name, last_name, email (nullable), role_id (FK → role), account_status (CHECK: Active, Inactive, Suspended; default Active). Uniqueness is case-insensitive through unique indexes on lower(username) and lower(email), so "Admin" and "admin" count as the same account. Several NULL emails are allowed.

## Database schema – Table event and the venue double-booking exclusion constraint

**event**: event_id, event_name (VARCHAR 100), description (TEXT), event_date (DATE), start_time and end_time (TIME), event_status, organizer_id (FK → user_account, NOT NULL), venue_id (FK → venue, NOT NULL).

Constraints on event:
- `ck_event_status`: the status must be one of Upcoming, Ongoing, Completed or Cancelled.
- `ck_event_time_order`: end_time must be after start_time.
- `ex_event_venue_no_overlap`: an EXCLUDE USING gist constraint. One venue cannot host two events whose time ranges overlap: `tsrange(event_date + start_time, event_date + end_time)` with `&&`, on the same venue_id. Ranges are half-open, so 09:00–11:00 and 11:00–12:00 do not conflict. Cancelled events are excluded (`WHERE event_status <> 'Cancelled'`), so cancelling an event frees the venue. This is why the btree_gist extension is needed.

## Database schema – Tables event_schedule, event_assignment, attendance, audit_log

- **event_schedule**: schedule_id, event_id (FK → event, ON DELETE CASCADE), activity_name, start_time, end_time, CHECK end > start. The rule that an activity must fall inside its event's time range is enforced only in the application (ScheduleService), not in the database. This was Midterm incident 8.
- **event_assignment** (staff assigned to an event, as plain names rather than user accounts): assignment_id, event_id (FK, ON DELETE CASCADE), staff_name, staff_role, assignment_status (CHECK: Confirmed, Pending, Cancelled).
- **attendance**: attendance_id, event_id (FK → event, no cascade), participant_id (FK → participant), time_recorded (TIMESTAMP, default now), attendance_status (CHECK: Present, Late, Absent), and UNIQUE (event_id, participant_id), so there is one record per student per event. Because the foreign keys don't cascade, an event or participant that has attendance cannot be deleted.
- **audit_log**: log_id, user_id (FK → user_account), action_performed (CHECK: Created, Updated, Deleted), affected_table, affected_record_id, log_timestamp (default now).

## Database schema – Indexes

PostgreSQL does not index foreign keys automatically, so V1 adds indexes on:
- user_account(role_id)
- event(organizer_id), event(venue_id) and event(event_date)
- event_schedule(event_id) and event_assignment(event_id)
- attendance(participant_id)
- audit_log(user_id) and audit_log(log_timestamp)

attendance(event_id) is already covered by the UNIQUE (event_id, participant_id) index.
