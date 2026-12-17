# Activity 4 (Cross-Group Project Setup and Access Control)

Source: Group 2 Activity 4.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary

Scripts Folder Link:

https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Appli/tree/main/d b-access-control

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| File | Purpose |
|---|---|
| group-01/01_roles.sql | Creates NOLOGIN group roles (dropboxed_admin_grp, dropboxed_runtime_grp, dropboxed_readonly_grp) and individual login accounts. |
| group-01/02_privileges.sql | Grants CONNECT on dropboxed_db, USAGE on schema dropboxed, table-level DML permissions, and sequence privileges. |
| group-01/03_restrictions.sql | Revokes default CONNECT and CREATE on PUBLIC to enforce schema isolation and least privilege. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| File | Purpose |
|---|---|
| group-03/01_roles.sql | Creates the 3 group roles (runtime, read-only, auditor) with NOLOGIN, the 3 login accounts (pawpaw_app, pawpaw_report, pawpaw_auditor), and assigns each login to its group role. No superuser, CREATEDB or CREATEROLE rights. |
| group-03/02_privileges.sql | Revokes default PUBLIC access, then grants the minimum CONNECT, schema, table and sequence privileges to each group role. The app can’t delete most tables or modify audit_log, and the read-only and auditor roles can’t see password data. |
| group-03/04_cluster_hardening.sql | Revokes PUBLIC’s connect right on the postgres and template1 databases, so the app account can’t connect to unrelated databases. |
| group-03/03_verify.ps1 | Logs in as each account and runs 25 allowed and denied operations, printing PASS or FAIL (result: 25 PASS, 0 FAIL). |
| group-03/ACCESS_CONTROL_PLAN.md | Access-control plan: accounts, roles, responsibilities and the reasons for each privilege. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 4 – HealthBridge Clinic Management System

| File | Purpose |
|---|---|
| database/schema.sql | Creates the pgcrypto extension and all tables (specialties, doctors, patients, appointments, medical_notes, prescriptions, staff_users, password reset tables, deleted_records) with keys, check constraints, and unique indexes. |
| database/seed.sql | Inserts starter specialties, doctors, sample patients, appointments, notes, and prescriptions, plus bcrypt-hashed admin, staff, and doctor logins. |
| database/roles.sql | Creates roles hb_admin and hb_staff and the login user hb_app. Grants CONNECT and schema USAGE, full privileges to admin, read/write on clinical tables and read-only on reference tables to staff, and sequence privileges. hb_app inherits hb_staff. |
| database/create_views.sql | Creates the views appointment_details and visit_records, which join patients, doctors, specialties, notes, and prescriptions for reporting. |
| database/demo_accounts.sql | Adds a demo cardiologist and sets one shared test password for the demo staff, doctor, and patient accounts. Safe to rerun. |
| database/update_appointments.sql | Adds a partial unique index so a doctor cannot have two active appointments at the same time. |
| database/update_backup.sql | Grants hb_staff access to deleted_records and DELETE on the clinical tables so deleted records can be backed up. |
| database/update_billing.sql | Creates the billing table and grants hb_staff DML and sequence privileges on it. |
| database/update_note_unique.sql | Adds the one_note_per_visit constraint, limiting each appointment to one medical note. |
| database/update_patient_reset.sql | Creates patient_password_resets, grants hb_staff and hb_admin access to it, and gives the sample patients logins. |
| database/update_reason.sql | Adds a reason column to appointments. |
| database/legacy/*.sql | Old one-off patch scripts (signup_setup, staff_doctor_role, staff_reset, staff_users), kept for reference only because schema.sql now includes their changes. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| File | Purpose |
|---|---|
| migrations/001_core_schema.sql | Creates the shioricafe_schema schema and the btree_gist extension. Defines the customer, staff, table, category, menu_item, and reservation tables with check constraints and unique indexes. Adds an exclusion constraint that prevents double-booking a table. |
| migrations/002_order_tables.sql | Creates the order and order_item tables with foreign keys to reservations, tables, and menu items. Stores item name and price at purchase, a generated line total, and indexes for lookups. |
| migrations/003_order_discount_tables.sql | Creates order_discount and order_discount_allocation to record order-level discounts and how much of each applies to each item. |
| migrations/004_financial_tables.sql | Creates the store credit ledger, payment attempt, transaction, refund, refund item allocation, reversal, and provider event tables. Marked in the script as a proposed schema. |
| migrations/005_triggers_and_views.sql | Adds a set_updated_at trigger, a trigger that recalculates the order total from its items, and a trigger that stops refund allocations from exceeding the refund amount. Creates the views v_order_summary, v_order_item_summary, and v_payment_summary. Marked as a draft. |
| seed.sql | Inserts starter categories, menu items, manager and cashier accounts, test customers, and the nine study tables (TBL-01 to TBL-09). |
| archive/*.sql | Early schema, orders schema, and reservation-time migration scripts from an older design, kept for reference. They are replaced by the numbered migrations. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 6 – Car Rental Management System

| File | Purpose |
|---|---|
| group-03/01_roles.sql | Creates the three NOLOGIN group roles (carrental_runtime_grp, carrental_readonly_grp, carrental_auditor_grp) and the three login accounts (carrental_app, carrental_report, carrental_auditor), then assigns each account to its group. Run as postgres while connected to the postgres database. |
| group-03/02_privileges.sql | Applies least-privilege access on car_rental_db. It revokes all PUBLIC access, then grants the runtime group SELECT, INSERT, UPDATE and DELETE only where the code needs them (DELETE on vehicle only, no UPDATE/DELETE on audit_log). It gives the read-only and auditor groups SELECT with column-level limits that hide password hashes, license numbers and payment proof. It also sets default privileges for future objects. Run as the table owner. |
| group-03/03_verify.ps1 | PowerShell script that tests the access-control setup by logging in as each account and checking what it can and cannot do. The plan reports 31 checks (31 PASS on the PostgreSQL 16 test copy). Run it and screenshot the output as evidence. |
| group-03/04_cluster_hardening.sql | Revokes PUBLIC’s CONNECT on the postgres and template1 databases. Verification found that any login role could connect to them by default. Run once per cluster as a superuser, and it is safe to repeat. |
| group-03/ACCESS_CONTROL_PLAN.md | Documents the design: the accounts and group roles, the privileges each needs, the justification for each grant from the Java code, the run order, how to connect the app with environment variables, and the verification summary. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 7 – Management System (Applicant AMS)

| File | Purpose |
|---|---|
| 01_schema.sql | Initializes the database structure for the Applicant Management System in PostgreSQL |
| 02_seed.sql | Populates the database with fictional mock data for testing purposes. |
| 03_roles.sql | Secures the database by implementing role-based access control and the principle of least privilege |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 8 – Catering Management System

| File | Purpose |
|---|---|
| group-08/01_roles.sql | Creates the three no-login group roles (catering_runtime_grp, catering_readonly_grp, catering_ops_grp) and the three login accounts (catering_api, catering_report, catering_ops). None of the accounts can act as superuser, create databases or create roles, and each has a connection limit. Passwords are prompted for, never stored in the file. |
| group-08/02_privileges.sql | Removes all default PUBLIC access, then grants each group only the privileges the backend code needs. The API account can read admin but not write it, and can update only five columns of customer. Column-level grants hide password hashes, contact details and payment references from the read-only roles. It also creates the session table so the app never needs permission to create tables. |
| group-08/04_cluster_hardening.sql | Revokes the default PUBLIC right to connect to the postgres and template1 databases, so the application accounts cannot log in to unrelated databases. Run once per cluster. |
| group-08/03_verify.ps1 | PowerShell script that logs in as each of the three accounts and runs 57 allow/deny checks. Examples: the API cannot write admin or drop tables, and the report account cannot read password hashes. It prints PASS/FAIL per check and a total, and is used for the verification screenshot. |
| group-08/ACCESS_CONTROL_PLAN.md | Documents the access-control design. It covers the accounts and group roles, the privilege matrix, the justification for each grant from the code, the findings from reviewing the repo, the run order, how to connect the app as catering_api, and the verification results. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 9 – Batumbakal Gym Membership Management System

| File | Purpose |
|---|---|
| database/schema.sql | Creates the trainers, members, membership_plans, memberships, payments, classes, class_enrollments, and attendance tables with primary and foreign keys and CHECK constraints. Adds a partial unique index so a member can have only one Active membership. |
| database/seed.sql | Inserts sample trainers, membership plans, members, memberships, payments, classes, class enrollments, and attendance check-ins. |
| database/migrations/001_unique_member_co ntact_number.sql | Adds a unique constraint on members.contact_number for databases created before the constraint existed. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 10 – UniSync: A University Event Scheduling and Registration System

| File | Purpose |
|---|---|
| db/init.sql | Drops and recreates the eight UniSync tables (ACCOUNT, ORGANIZATION, MEMBERSHIP, EVENT, VENUE, EVENT_SCHEDULE, REGISTRATION, NOTIFICATION) inside one transaction, with primary and foreign keys, CHECK constraints, and indexes. |
| db/seed.sql | Inserts fake sample data into the tables for testing. Run after init.sql. |

### Activity 4 (Cross-Group Project Setup and Access Control) – IV. SQL Scripts Summary – Group 11 – ReserveIT: Classroom and Material Reservation System

| File | Purpose |
|---|---|
| group-11/01_roles.sql | Creates the 3 group roles (runtime, read-only, auditor) with NOLOGIN, the 3 login accounts (rsv_app, rsv_report, rsv_auditor), and assigns each login to its group role. No superuser, CREATEDB or CREATEROLE rights. |
| group-11/02_privileges.sql | Revokes default PUBLIC access, then grants the minimum CONNECT, schema, table and sequence privileges to each group role. The app can only update the status and payment columns it needs and can’t delete reservations or penalties. The read-only and auditor roles can’t see email addresses or password hashes. |
| group-11/03_verify.ps1 | Logs in as each account and runs allowed and denied operations, printing PASS or FAIL (result: PASS). |
| group-11/04_cluster_hardening.sql | Revokes PUBLIC’s connect right on the postgres and template1 databases, so the app account can’t connect to unrelated databases. |
| group-11/ACCESS_CONTROL_PLAN.md | Access-control plan: accounts, roles, responsibilities and the reasons for each privilege. |
