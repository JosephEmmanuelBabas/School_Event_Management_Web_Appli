# Activity 6 (Backup, Restore and Recovery)

Source: Group 2 Activity 6.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

Progress Documentation - Activity 6 Eventer: A High School Event Management System (HSEMS) Group 2 | BSIT 3-2 Polytechnic University of the Philippines - San Pedro Campus

## Activity 6 (Backup, Restore and Recovery) – I. Team & Project Links

### Activity 6 (Backup, Restore and Recovery) – I. Team & Project Links – A. Team

| Member | Role/Responsibility |
|---|---|
| Manzon, Mark Anthony D. | Project Manager |
| Magluyan, Allen Adrian A. | Frontend Developer |
| Babas, Joseph Emmanuel V. | Backend Developer & Database Administrator |
| Lumayno, James David L. | Quality Assurance |
| Manaloto, Neil Emmiel F. | Technical Documentation |

### Activity 6 (Backup, Restore and Recovery) – I. Team & Project Links – B. Project Links

● Repository Link:

https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Appli.git

● Tracker Link:

[Google Sheets link removed]

## Activity 6 (Backup, Restore and Recovery) – II. Projects Covered

| Project (Group # - Name) | Repository Link | Database Name | Account(s) Used |
|---|---|---|---|
| Group 1 - DropBoxed: An Environmental Complaint Application for Household Water Quality Monitoring in San Pedro | https://github.com/jos hxaaaaaa/GRP1_Dro pboxed | dropboxed_db | postgres (cluster administration/backu p) and dropboxed_backup (dedicated Activity 4 backup role) |
| Group 3 - PAWPAW: Veterinary Appointment and Pet Management System | https://github.com/ru biakylashane/DBA_P AWPAW.git | group3_Pawpaw | postgres |
| Group 4 - HealthBridge: Clinic Management System | https://github.com/Ra inneQuintab/GRP03_ PROJECTDB.git | grp03_projectdb | postgres (health checks, maintenance and query analysis) and hb_app (permission limit checks) |
| Group 5 - SHIORI Café: Study Café Reservation and Ordering System | https://github.com/Le eJnsn27/SHIORIcafe -new.git | grp10_shioricafedb | postgres (health checks, maintenance and query analysis) and shioricafe_app_login (permission limit checks) |
| Group 6 - Car Rental Management System | https://github.com/12 3airabels/Car_Rental _Management_Syste m | car_rental_db | postgres |
| Group 7 - Applicant Management System (AMS) | [https://github.com/m ang2mas/grp07-appli cant-management-sys tem](https://github.co m/mang2mas/grp07-a pplicant-management -system) | grp07_applicantdb | postgres |
| Group 8 - Catering Management System | https://github.com/ya mi-sumi/catering-ma nagement-system.git | catering_managemen t_db | postgres |
| Group 9 - Batumbakal Gym: Membership Management System | https://github.com/lo uisandreidg/Batumba kal-Gym.git | grp99_gymdb | postgres (health checks, maintenance and query analysis) and gym_app (permission limit checks) |
| Group 10 - UniSync | https://github.com/Co ffyJosh/unisync | grp10_unisyncdb | postgres (Superuser for backup/restore) unisync_auditor (For verification) |
| Group 11 - ReserveIT: Classroom and Material Reservation System | https://github.com/se v-villanueva/Reserve IT-Classroom-and-M aterial-Reservation-S ystem- | ReserveIT | postgres for maintenance tasks, and a4_report for read-only health queries |

## Activity 6 (Backup, Restore and Recovery) – III. Backup Plan

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| Item | Plan |
|---|---|
| Objects to back up | Complete database cluster slice: dropboxed schema, all 8 relational tables (users, staff, locations, complaint_categories, complaints, complaint_assignments, attachments, status_logs), sequences, primary/foreign keys, and privileges. |
| Backup method (and why) | Logical backup using pg_dump -F c (custom archive format). Provides compression, portability, and granular object/table-level selective restoration via pg_restore. |
| Storage location | Dedicated directory outside repository (C:\dropboxed_backups\). Access secured using OS-level permissions (icacls) restricted to administrative users. |
| Access (Activity 4 roles/accounts) | Restricted strictly to postgres and dropboxed_backup. Application runtime (dropboxed_app) and reporting (dropboxed_report) accounts are denied access. |
| Verification approach | 1. Run pg_restore --list to verify archive header and TOC validity. 2. Restore into a separate test database (dropboxed_restore_test) to verify table definitions, 59 complaint records, 104 status log rows, and constraints. |
| Schedule (real deployment) | Automated daily full logical backup at 2:00 AM (off-peak hours) alongside continuous Write-Ahead Log (WAL) archiving for Point-In-Time Recovery (PITR). |
| Retention (real deployment) | Grandfather-Father-Son retention policy: retain 7 daily backups, 4 weekly backups, and 12 monthly backups. |
| RPO | 1 Hour: Maximum tolerable data loss threshold for citizen environmental complaint submissions. |
| RTO | 30 Minutes: Target time required to restore the full schema, seed data, and resume web service connectivity. |
| Recreating Activity 4 roles after restore | Global cluster roles are excluded from single-database dumps. Recreate roles before restoration using database/03_roles.sql and |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| Item | Plan |
|---|---|
| Objects to back up | all 14 tables, data, the sequences, the set_appointment_service_price function and trigger, the index, and the grants. |
| Backup method (and why) | pg_dump -Fc, restored with pg_restore. |
| Storage location | a folder outside the repo, for example C:\pawpaw_backups\. Restrict it with icacls to your admin and backup accounts. The dump holds password hashes and owner and pet medical data, so treat it as sensitive. |
| Access (Activity 4 roles/accounts) | pawpaw_backup and the owner or admin account only. The app, report and auditor roles get no access. |
| Verification approach | Run pg_restore --list to inspect the archive. Then, restore the file into an isolated test database (e.g., pawpaw_db_test) to verify table row counts, primary/foreign key constraints, and application queries. |
| Schedule (real deployment) | daily full dump at 2 AM |
| Retention (real deployment) | kept 7 daily, 4 weekly and 12 monthly. |
| RPO | 1 Hour: In the event of a total failure, the system must not lose more than one hour's worth of transactional data. |
| RTO | 30 Minutes: The database service must be fully restored and operational within 30 minutes of declaring a failure incident. |
| Recreating Activity 4 roles after restore | 01_roles.sql, the owner-role creation, 05_backup_role.sql, then restore, then re-apply 02_privileges.sql, then run 04_cluster_hardening.sql (cluster-level, once). |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 4 – HealthBridge: Clinic Management System

| Item | Plan |
|---|---|
| Objects to back up | The full grp03_projectdb database: all 11 tables (specialties, doctors, patients, appointments, medical_notes, prescriptions, billing, staff_users, staff_password_resets, patient_password_resets, deleted_records), the appointment_details and visit_records views, sequences, keys, constraints and privileges. |
| Backup method (and why) | Logical backup using pg_dump -F c -f hb_backup.dump grp03_projectdb (custom archive format). It is compressed, portable across PostgreSQL versions, and allows table-level restores with pg_restore. |
| Storage location | Dedicated directory outside the repository (C:\hb_backups\), with OS-level permissions (icacls) restricted to administrative users. |
| Access (Activity 4 roles/accounts) | Restricted to postgres. The application runtime account (hb_app) and the group roles hb_staff and hb_admin are not given access to the backup files. |
| Verification approach | 1. Run pg_restore --list to check the archive header and table of contents (11 TABLE DATA entries). 2. Restore into a separate test database (grp03_projectdb_restore_test) and compare row counts: patients 2, appointments 2. |
| Schedule (real deployment) | Automated daily full logical backup at 2:00 AM (off-peak hours), alongside continuous WAL archiving for point-in-time recovery. |
| Retention (real deployment) | Retain 7 daily, 4 weekly and 12 monthly backups. |
| RPO | 1 hour. Maximum tolerable loss of appointments and visit records, achieved with WAL archiving. |
| RTO | 30 minutes. Target time to restore the schema and data and resume the clinic application. |
| Recreating Activity 4 roles after restore | Roles are cluster-wide and not included in a single-database dump. Before pg_restore, recreate hb_admin, hb_staff and hb_app with database/roles.sql (replace CHANGE_ME with a local password). The restore then re-applies the privileges and ownership recorded in the dump. Confirm with \du and \dp. |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| Item | Plan |
|---|---|
| Objects to back up | The full grp10_shioricafedb database: all 17 tables in shioricafe_schema (including reservation, order, order_item, menu_item, customer, staff and the payment tables), sequences, keys, constraints, triggers, views and privileges. |
| Backup method (and why) | Logical backup using pg_dump -F c -f shiori_backup.dump grp10_shioricafedb (custom archive format). It is compressed and allows selective restore of single tables with pg_restore. |
| Storage location | Dedicated directory outside the repository (C:\shiori_backups\), with OS-level permissions (icacls) restricted to administrative users. |
| Access (Activity 4 roles/accounts) | Restricted to postgres. The application runtime login (shioricafe_app_login) and read-only login (shioricafe_readonly_login) are denied access to backup files. |
| Verification approach | 1. Run pg_restore --list to check the archive (17 TABLE DATA entries). 2. Restore into a separate test database (grp10_shioricafedb_restore_test) and compare row counts: customer 3, menu_item 1. |
| Schedule (real deployment) | Automated daily full logical backup at 2:00 AM, alongside continuous WAL archiving, because café orders and payments change throughout the day. |
| Retention (real deployment) | Retain 7 daily, 4 weekly and 6 monthly backups. |
| RPO | 1 hour. Maximum tolerable loss of orders and payment records, achieved with WAL archiving. |
| RTO | 1 hour. Target time to restore the database and resume reservations and ordering. |
| Recreating Activity 4 roles after restore | Roles are not included in a single-database dump, and the repository documents them without a script. Before pg_restore, recreate app_runtime_grp, app_readonly_grp and app_migration_grp and their three login accounts from the reviewed role-setup script, and keep that script with the backups. The restore then re-applies the recorded privileges. |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 6 – Car Rental Management System

| Item | Plan |
|---|---|
| Objects to back up | The entire database schema, including all tables, views, data records, and constraints. |
| Backup method (and why) | Logical backup using pg_dump with the custom archive format (-Fc). This format is compressed, allows for selective object restoration using pg_restore, and is highly portable across different architectures. |
| Storage location | A secure, isolated local directory (e.g., ~/db-backup-recovery/secure_backups/) on the database server or a dedicated backup server, kept strictly separate from the Git repository. |
| Access (Activity 4 roles/accounts) | Restricted exclusively to the dedicated administrative or backup roles created in Activity 4. Application runtime accounts will be explicitly denied access to these files. |
| Verification approach | Run pg_restore --list to inspect the archive. Then, restore the file into an isolated test database (e.g., pawpaw_db_test) to verify table row counts, primary/foreign key constraints, and application queries. |
| Schedule (real deployment) | Automated daily full database backups executed during off-peak hours (e.g., 2:00 AM) to minimize performance impact on the live application. |
| Retention (real deployment) | Retain daily backups for 7 days, weekly backups for 1 month, and monthly backups for 1 year to balance storage costs with compliance requirements. |
| RPO | 1 Hour: In the event of a total failure, the system must not lose more than one hour's worth of transactional data. |
| RTO | 30 Minutes: The database service must be fully restored and operational within 30 minutes of declaring a failure incident. |
| Recreating Activity 4 roles after restore | Because roles are cluster-wide and not included in a single-database dump, they will |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 7 – Management System (Applicant AMS)

| Item | Plan |
|---|---|
| Objects to back up | The entire grp07_applicantdb database, including all schema structures, roles, and seeded data. |
| Backup method (and why) | Logical backup using pg_dump in custom format (-Fc). Reason: Custom format allows for compressed backups and granular, object-level restoration using pg_restore |
| Storage location | Local disk (C:\backups\). |
| Access (Activity 4 roles/accounts) | Strictly restricted to the Database Administrator (postgres or OS-level admin). |
| Verification approach | The backup will be verified by inspecting the archive listing (pg_restore --list) and restoring it into a separate, isolated test database to check record integrity. |
| Schedule (real deployment) | Automated daily full backup at an off-peak hour (e.g., 2:00 AM) using Windows Task Scheduler running a pg_dump script. The task should read the password from %APPDATA%\postgresql\pgpass.conf so no password sits in the script. |
| Retention (real deployment) | Keep daily backups for 7 days, weekly backups for 1 month and monthly backups for 1 year. |
| RPO | 24 Hours. |
| RTO | 4 to 8 Hours. |
| Recreating Activity 4 roles after restore | Because pg_dump performs a single-database logical backup, cluster-wide roles are not included. Group 07's roles (from Activity 4) will be recreated on the test server by running their initial setup script prior to restoration. |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 8 – Catering Management System

| Item | Plan |
|---|---|
| Objects to back up | The entire catering_management_db database: the 11 business tables in public (admin, cancellation, customer, employee, event_assignment, inventory, menu_item, package, payment, reservation, reservation_menu), their data, constraints and identity columns, plus the session table (admin login sessions, which can be excluded because it only holds temporary data). The project has no views, functions or triggers. The grants from 02_privileges.sql are stored in the dump. |
| Backup method (and why) | Logical backup using pg_dump with the custom archive format: pg_dump -U postgres -h localhost -Fc -d catering_management_db -f catering_management_db_YYYYMMDD.du mp. This format is compressed, allows selective restoration with pg_restore, and is portable across machines. A logical dump suits this project because the database is small (a few MB) and restores quickly. |
| Storage location | A secure local directory outside the Git repository, for example C:\db-backup-recovery\secure_backups\ on the database host, with a second copy on a separate drive or backup server. The dump contains customer personal data and password hashes, so it must never be committed to GitHub or stored in backend/. |
| Access (Activity 4 roles/accounts) | Restricted to the table owner / DBA account (postgres) and to the Windows user who runs the backup task. Backups run as the owner because pg_dump needs read access to every table and to the identity sequences, which the Activity 4 roles do not have. catering_api, catering_report and catering_ops do not run or read backups, and the folder’s file permissions deny access to the application’s service account. |
| Verification approach | Run pg_restore --list catering_management_db_YYYYMMDD.du mp to inspect the archive contents. Then create an isolated test database and restore into it: CREATE DATABASE catering_management_db_test; followed by pg_restore -U postgres -d catering_management_db_test <file>. In the test database, compare row counts with the original (for example SELECT count(*) FROM reservation;), check primary and foreign keys with \d reservation, and run a few application queries such as the customer portal’s reservation list. Drop the test database afterwards. |
| Schedule (real deployment) | Automated daily full backup at an off-peak hour (e.g., 2:00 AM) using Windows Task Scheduler running a pg_dump script. The task should read the password from %APPDATA%\postgresql\pgpass.conf so no password sits in the script. |
| Retention (real deployment) | Keep daily backups for 7 days, weekly backups for 1 month and monthly backups for 1 year. Delete older files automatically and check periodically that the retained files still restore. |
| RPO | 24 hours with the daily dump: in a total failure, up to one day of reservations and payments entered since the last backup could be lost. If the business needs a 1-hour RPO, add hourly dumps or WAL archiving with point-in-time recovery. |
| RTO | 30 minutes. The database is small, so a restore from the latest dump should take a few minutes. The rest of the time covers locating the file, recreating roles and checking the application. |
| Recreating Activity 4 roles after restore | Roles belong to the cluster, not the database, so they are not in a single-database dump. On the new server, run 01_roles.sql first to recreate catering_runtime_grp, catering_readonly_grp, catering_ops_grp and the three login accounts, with new passwords. Then run pg_restore, which also reapplies the grants stored in the dump. Re-run 02_privileges.sql and 04_cluster_hardening.sql afterwards to confirm the permissions, and run 03_verify.ps1. Alternatively, pg_dumpall --roles-only can export the roles, but it also writes password hashes, so keep that file as protected as the dump. |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 9 – Batumbakal Gym: Membership Management System

| Item | Plan |
|---|---|
| Objects to back up | The full grp99_gymdb database: all 8 tables (trainers, members, membership_plans, memberships, payments, classes, class_enrollments, attendance), sequences, keys, the unique active-membership index and privileges. |
| Backup method (and why) | Logical backup using pg_dump -F c -f gym_backup.dump grp99_gymdb (custom archive format). It is compressed, portable, and allows restoring a single table, such as payments, if needed. |
| Storage location | Dedicated directory outside the repository (C:\gym_backups\), with OS-level permissions (icacls) restricted to administrative users. |
| Access (Activity 4 roles/accounts) | Restricted to postgres. The application account (gym_app) and the read-only account (gym_readonly) are denied access to backup files. |
| Verification approach | 1. Run pg_restore --list to check the archive (8 TABLE DATA entries). 2. Restore into a separate test database (grp99_gymdb_restore_test) and compare row counts: members 5, payments 4. |
| Schedule (real deployment) | Automated daily full logical backup at 2:00 AM (off-peak hours). |
| Retention (real deployment) | Retain 7 daily, 4 weekly and 3 monthly backups. |
| RPO | 24 hours. Memberships, payments and check-ins can be re-entered from the day’s records, so a daily backup is acceptable. |
| RTO | 1 hour. Target time to restore the database and resume the Spring Boot application. |
| Recreating Activity 4 roles after restore | Roles are not included in a single-database dump. Before pg_restore, recreate gym_app and gym_readonly using the CREATE ROLE and GRANT statements in docs/ROLES.md, with local passwords. The restore then re-applies the recorded privileges. |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 10 – UniSync

| Item | Plan |
|---|---|
| Objects to back up | The entire grp10_unisyncdb database (schemas, tables, functions, RLS policies). |
| Backup method (and why) | Logical backup via pg_dump using the custom archive format (-Fc). |
| Storage location | Locally in the db-backup-recovery/group-10/ |
| Access (Activity 4 roles/accounts) | Stored locally in db-backup-recovery/group-10/. Accessible only to the OS admin. |
| Verification approach | Inspect via pg_restore --list and perform a full test restoration to an isolated database. |
| Schedule (real deployment) | Automated daily backups at 2:00 AM; |
| Retention (real deployment) | 30-day retention period. |
| RPO | RTO is 2 hours. |
| RTO | RPO is 24 hours |
| Recreating Activity 4 roles after restore | Cluster-wide group and login roles (unisync_admin_grp, unisync_app, etc.) will be recreated manually using Group 10's access-control.sql prior to restoration, as pg_dump does not export the |

### Activity 6 (Backup, Restore and Recovery) – III. Backup Plan – Group 11 – ReserveIT: Classroom and Material Reservation System

| Item | Plan |
|---|---|
| Objects to back up | The whole ReserveIT database: all 8 tables (department, app_user, staff, room, material, reservation, reservation_material, penalty), the 7 ID sequences, primary and foreign keys, indexes, the no_overlapping_approved_reservations exclusion constraint and the btree_gist extension it needs, and the table privileges. |
| Backup method (and why) | Logical backup with pg_dump -F c (custom archive format). It is compressed, portable, and allows selective restore with pg_restore. The database is small, so a logical dump is fast and simple. |
| Storage location | C:\reserveit_backups\, outside the project repository, so the dump (which holds account emails and password hashes) is never committed to Git. Folder access is limited to administrators. |
| Access (Activity 4 roles/accounts) | Only postgres (superuser) and the table owner reserveit_owner can run the backup. The application and report accounts (a4_app, a4_report, a4_entry, a4_audit) cannot read all tables, so a dump taken with them would be incomplete. |
| Verification approach | 1. Run pg_restore --list to check the archive’s table of contents. 2. Restore into a separate database reserveit_restore_test. 3. Compare table counts, row counts, constraints and a representative query with the original. |
| Schedule (real deployment) | Automated full logical backup daily at 2:00 AM (off-peak), plus WAL archiving for point-in-time recovery. |
| Retention (real deployment) | 7 daily, 4 weekly and 12 monthly backups. |
| RPO | 1 hour: the most reservation and penalty data the school can afford to lose. |
| RTO | 30 minutes: the time to restore the database and resume the web application. |
| Recreating Activity 4 roles after restore | Roles are cluster-wide and are not in a single-database dump. Back them up with pg_dumpall --globals-only, or recreate them with 01_roles.sql and 02_privileges.sql before restoring, otherwise ownership and grants cannot be applied. |
