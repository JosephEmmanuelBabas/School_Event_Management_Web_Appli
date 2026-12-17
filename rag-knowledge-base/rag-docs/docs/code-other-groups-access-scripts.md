# Repository folder db-access-control – Access-Control Scripts Group 2 Wrote for Other Groups (Activity 4)

The folder `db-access-control/` in Group 2's repository holds the least-privilege access-control scripts that Group 2 wrote for the other groups' databases in Activity 4. Each group has its own subfolder, group-01 to group-11 (there is no group-02, because Group 2 is the authors' own project). This file summarizes each one. Passwords are never included here.

## Access scripts – The common pattern used for most groups

Most group folders (03, 04, 05, 06, 08 and 11) follow the same layout:
- **01_roles.sql**: creates NOLOGIN group roles, such as runtime, read-only and auditor groups, plus login accounts that inherit them. It is run on the maintenance database.
- **02_privileges.sql**: run as the table owner. It revokes all default PUBLIC privileges on the database, schema, tables, sequences and functions, then grants each group only the CONNECT, USAGE, table and sequence privileges that the application code actually needs.
- **03_verify.ps1**: a PowerShell script that logs in as each account and checks that allowed statements succeed and forbidden ones (DROP TABLE, CREATE, DELETE on history tables, reading password hashes) are denied.
- **04_cluster_hardening.sql**: revokes PUBLIC CONNECT on the `postgres` and `template1` databases. Verification found that every login role could connect to them by default.
- **ACCESS_CONTROL_PLAN.md**: an accounts table with justifications drawn from reading each project's code, plus the run order.

The shared design ideas are:
- No account is a superuser, and none has CREATEDB or CREATEROLE.
- The runtime account gets DELETE only on the tables the code actually deletes from.
- audit_log is insert-only for the application.
- Read-only and auditor roles cannot see password hashes; column-level grants are used where needed.
- Passwords are set locally with `\password`, never in scripts.

## Access scripts – Group 1 DropBoxed (group-01)

Files: 01_roles.sql, 02_privileges.sql, 03_restrictions.sql.
- Group roles: dropboxed_admin_grp, dropboxed_runtime_grp, dropboxed_readonly_grp.
- Logins: dropboxed_admin, dropboxed_app (runtime), plus dropboxed_readonly, dropboxed_report and dropboxed_backup (all three read-only).
- Hardening: REVOKE ALL on the public schema and on the database dropboxed_db from PUBLIC, and REVOKE CREATE on schema dropboxed from PUBLIC.

## Access scripts – Group 3 PAWPAW Clinic (group-03)

Database group3_Pawpaw: 14 tables and 1 trigger function. The owner is group3_Pawpawa.
- **pawpaw_app** (pawpaw_runtime_grp) is the Express server's account. It gets SELECT, INSERT and UPDATE on the core tables. DELETE is allowed only on prescription, vaccination and password_reset_code, the only tables the code deletes from. audit_log is SELECT and INSERT only, and auth_session is not accessible.
- **pawpaw_report** (read-only) can read the non-sensitive clinical tables.
- **pawpaw_auditor** can read the audit log and clinical records.

## Access scripts – Group 4 HealthBridge (group-04)

Database grp03_projectdb: 11 tables, 2 views and the pgcrypto extension.
- **hb_app** inherits **hb_staff**. It has full CRUD on patients, appointments, medical_notes, prescriptions, billing and deleted_records, and only read access to doctors and specialties.
- **hb_admin** has ALL privileges but does not own the tables, so it cannot DROP them.
- Deleted clinical records are copied to deleted_records first.

## Access scripts – Group 5 SHIORI Café (group-05)

Database grp10_shioricafedb, schema shioricafe_schema: 17 tables, 3 views and btree_gist.
- **shioricafe_app_login** (app_runtime_grp) has SELECT, INSERT and UPDATE but **no DELETE**, because the code has no DELETE statements. This protects reservation and payment history.
- **shioricafe_readonly_login** cannot read customer, staff or provider_event.
- **shioricafe_migration_login** is used for migrations only.

## Access scripts – Group 6 Car Rental, ByaheRentals (group-06)

Database car_rental_db: 17 tables, a Spring Boot + JdbcTemplate backend.
- **carrental_app** has SELECT on all tables, INSERT on 17 and UPDATE on 13. DELETE is allowed only on vehicle, the only delete in the code. It has no UPDATE or DELETE on audit_log.
- **carrental_report** and **carrental_auditor** use column-level grants to hide password hashes, license numbers and payment proof.

## Access scripts – Group 7 AMS and Group 9 Batumbakal Gym (group-07, group-09)

These two folders contain the owners' own schema and seed files, plus a DB-Access-Control.txt script.
- **Group 7 (grp07_applicantdb).** Group roles hr_admin_grp, applicant_grp and readonly_auditor_grp, with logins hr_user, applicant_user and auditor_user. Row-Level Security is enabled on applicant, application and applicant_requirement: HR sees all rows, the auditor can only SELECT, and applicants see only their own rows.
- **Group 9 (gym database).** Group roles gym_admin_grp, trainer_grp, member_portal_grp and gym_auditor_grp. Row-Level Security is enabled on members, memberships, payments, class_enrollments and attendance: the admin sees all rows, the auditor can only read, and members see only their own rows. A migration 001_unique_member_contact_number.sql adds a unique contact number.
- **Note:** unlike the other folders, these two scripts (and Group 1's 01_roles.sql) put the login passwords inside the file instead of setting them with `\password`.

## Access scripts – Group 8 Catering, Group 10 UniSync, Group 11 ReserveIT

- **Group 8 Catering (catering_management_db).** catering_api is the only login the API uses. It has no write access to the admin table, and UPDATE on customer only for 5 columns. catering_report gets column-level reads. catering_ops is a proposed read-only operations account.
- **Group 10 UniSync (grp10_unisyncdb).** It has two layers:
  - Group roles unisync_admin_grp, unisync_runtime_grp and unisync_readonly_grp, with logins unisync_app, unisync_dba and unisync_auditor (all NOBYPASSRLS). The runtime has no DELETE (soft deletes only) and no DDL. The read-only role cannot see password_hash.
  - Row-Level Security per organization, using SECURITY DEFINER helper functions that the PHP app's acting user feeds.
- **Group 11 ReserveIT (ReserveIT database).**
  - a4_app (runtime) has DELETE only on room and material. Reservations and penalties are history and cannot be deleted.
  - a4_report has safe columns only.
  - a4_entry (front desk) can only SELECT and INSERT reservations.
  - a4_audit can read everything except password_hash.

  The a4_* names differ from the owners' reserveit_* accounts because PostgreSQL roles are cluster-wide.
