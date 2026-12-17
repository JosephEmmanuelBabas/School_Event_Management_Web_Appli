# Activity 4 (Cross-Group Project Setup and Access Control)

Source: Group 2 Activity 4.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

Progress Documentation - Activity 4 Eventer: A High School Event Management System (HSEMS) Group 2 | BSIT 3-2 Polytechnic University of the Philippines - San Pedro Campus

## Activity 4 (Cross-Group Project Setup and Access Control) – I. Team & Project Links

### Activity 4 (Cross-Group Project Setup and Access Control) – I. Team & Project Links – A. Team

| Member | Role/Responsibility |
|---|---|
| Manzon, Mark Anthony D. | Project Manager |
| Magluyan, Allen Adrian A. | Frontend Developer |
| Babas, Joseph Emmanuel V. | Backend Developer & Database Administrator |
| Lumayno, James David L. | Quality Assurance |
| Manaloto, Neil Emmiel F. | Technical Documentation |

### Activity 4 (Cross-Group Project Setup and Access Control) – I. Team & Project Links – B. Project Links

● Repository Link:

https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Appli.git

● Tracker Link:

[Google Sheets link removed]

## Activity 4 (Cross-Group Project Setup and Access Control) – II. Projects Set Up

| Project (Group # - Name) | Repository Link | Database Objects | Setup Result |
|---|---|---|---|
| Group [#] - projectName | Repo link | Tables, sequences, views, other | Success / Success with Issues / Failed |
| Group 1 - DropBoxed: An Environmental Complaint Application for Household Water Quality Monitoring in San Pedro | https://github.co m/joshxaaaaaa/ GRP1_Dropbox ed.git |  | Success |
| Group 3 - PAWPAW: Veterinary Appointment and Pet Management System | https://github.co m/rubiakylashan e/DBA_PAWPA W.git |  | Success |

| Group 4 - HealthBridge Clinic Management System | https://github.co m/RainneQuinta b/GRP03_PROJ ECTDB | Success |
|---|---|---|
| Group 5 – SHIORI Café: Study Café Reservation and Ordering System | https://github.co m/LeeJnsn27/S HIORIcafe-new | Success |

| Group 7 - Applicant Management System (AMS) | https://github.co m/mang2mas/gr p07-applicant-m anagement-syste m | Success with issues |
|---|---|---|
| Group 8 - Catering Management System | https://github.co m/yami-sumi/cat ering-manageme nt-system.git | Success |
| Group 9 - Batumbakal Gym Membership Management System | https://github.co m/louisandreidg/ Batumbakal-Gy m | Success |
| Group 10 - | https://github.co m/CoffyJosh/uni sync/tree/main | Success |
| Group 11 - ReserveIT-Classroom -and-Material-Reserv ation-System | https://github.co m/sev-villanuev a/ReserveIT-Cla ssroom-and-Mat erial-Reservatio n-System- | Success |

Database Setup Evidence

| Project | Evidence of Successful Initialization |
|---|---|
| Group [#] - [name] | [Screenshot] do not show passwords |
| Group 1 - DropBoxed: An Environmental Complaint Application for Household Water Quality Monitoring in San Pedro |  |

| Group 3 - PAWPAW: Veterinary Appointment and Pet Management System |
|---|
| Group 4 - HealthBridge Clinic Management System |
| Group 5 – SHIORI Café: Study Café Reservation and Ordering System |
| Group 6 - Car Rental Management System |
| Group 7 - Management System (Applicant AMS) |
| Group 8 - Catering Management System |
| Group 9 - Batumbakal Gym Membership Management System |
| Group 10 - UniSync: A University Event Scheduling and Registration System |
| Group 11 - ReserveIT: Classroom and Material Reservation System |

## Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan

Rationale: 1-2 sentences on why each group role gets only these privileges, what was revoked from PUBLIC, and why no superuser/CREATEDB/CREATEROLE.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| dropboxed_app | dropboxed_runti me_grp | Resident, Staff, Visitor | Normal application operations | See the matrix below |
| dropboxed_rep ort | dropboxed_rea donly_grp | Reports viewer / auditor | Inspect records and produce reports | SELECT on approved tables and columns |
| dropboxed_db a | dropboxed_db a_grp | Database administrator | Maintenance, monitoring, data correction | SELECT, INSERT, UPDATE, DELETE, MAINTAIN, pg_monitor |
| dropboxed_ba ckup | dropboxed_ba ckup_grp | Backup operator | pg_dump backups | SELECT on all tables and sequences |
| postgres | none | Database owner | Provisioning, DDL, restore | Superuser. Justified only for these tasks and never used by the running application. |

Rationale: Group roles (dropboxed_*_grp) are created with NOLOGIN to act as privilege templates that enforce role-based inheritance without permitting direct connections. Privileges are restricted strictly to the custom dropboxed schema and its sequences rather than public, and transactional tables (complaints, complaint_assignments, attachments) are isolated from administrative lookup tables (complaint_categories, locations). To prevent privilege escalation and preserve schema integrity, no account is granted SUPERUSER, CREATEDB, or CREATEROLE, and all default permissions on PUBLIC are revoked.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| Administrator | app_admin_grp | manage veterinary services; oversee appointments and records; view reports and audit logs. | Manages user accounts, system settings, and clinic operations. | Create, view, update, and delete user accounts as authorized; |
| Staff | app_runtime_grp | manage pet and owner information, and clinic services according to assigned permissions. Access to protected medical records is restricted. | Assists with appointment scheduling and daily clinic operations. | Create and view appointments; update appointment statuses; |
| Veterinarian | app_runtime_grp | record diagnoses, treatments, prescriptions, and vaccinations. | Handles veterinary consultations and maintains pet medical information. | View assigned appointments and pet information; create and update medical records; |
| Pet Owner | app_runtime_grp | view appointment history and relevant medical records, prescriptions, and vaccination records for their own pets. | Manages personal information, registered pets, and veterinary appointments. | Register and manage personal pet records; book, reschedule, and cancel appointments; |

Rationale: Group roles (app_admin_grp, app_runtime_grp) hold the privileges, so access is managed once per group instead of per user. The Express server connects through one login, pawpaw_app, which inherits app_runtime_grp. The differences between Staff, Veterinarian, and Pet Owner are currently enforced in the Node.js code, using the role stored in USER_ACCOUNT, and not by separate database logins. This includes keeping Staff out of protected medical records and limiting Pet Owners to their own pets and appointments. This follows the least-privilege principle. The runtime group can only read, add, and update clinic records. It can delete rows only in prescription, vaccination, and password_reset_code, and it can only insert into audit_log, so history can’t be edited or erased. Only app_admin_grp covers user-account management and audit-log review.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 4 – HealthBridge Clinic Management System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| Administrator | hb_admin | Oversee clinic records, billing, and the backup of deleted records. | Manages all records and can restore or permanently delete backed-up data. | Full access (ALL) on all tables and sequences. |
| Staff | hb_staff | Manage patient records, appointments, and billing at the front desk. | Assigns doctors and time slots, edits patients, and records payments. | Create, view, update, and delete patients, appointments, billing, notes, and prescriptions; view doctors and specialties. |
| Doctor | hb_staff | Handle consultations and visit records. | Views own appointment queue and completes visits with a diagnosis and prescriptions. | View appointments and patients; create and update medical notes and prescriptions. |
| Patient | hb_staff | Use the patient portal to book and track visits. | Requests appointments, views own visits and bills, and pays online. | Create and view own patient account and appointments; view own prescriptions and bills; update payment status. |

Rationale: Group roles (hb_admin, hb_staff) hold the privileges, so access is managed once per group instead of per user. The app connects through one login, hb_app, which inherits hb_staff.

Admin-only actions (backup, restore, permanent delete) are currently enforced in the PHP code, not by a separate database login. This follows the least-privilege principle: only hb_admin has full access.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| shioricafe_app_l ogin | app_runtime_grp | Guest, Customer, Cashier, and Manager (all go through the app backend). | Runs the app’s normal queries: reservations, orders, payments, menu, and accounts. | Connect to the database; use the schema; select, insert, and update application tables; use sequences. No superuser or ownership. |
| shioricafe_reado nly_login (optional) | app_readonly_grp | Authorized reporting, auditing, and database inspection. | Reads approved records and reports only. | Connect; use the schema; select on approved tables and views. No insert, update, delete, or structure changes. |
| shioricafe_migra tion_login | app_migration_grp | Database maintainers and deployment. | Runs approved migration scripts and maintains database structures. | Create and alter tables, indexes, constraints, functions, triggers, and views; create extensions. Not used by the app at runtime. |

Rationale: Privileges are granted to NOLOGIN group roles and inherited by the login accounts, so access is managed once per group. Guests, Customers, Cashiers, and Managers have no PostgreSQL logins. The backend connects through shioricafe_app_login and checks each user’s application role in the PHP code (for example, only Managers can authorize refunds or create Cashier accounts). This follows least privilege by keeping runtime, read-only, and migration access in separate accounts, with no superuser rights.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 6 – Car Rental Management System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| postgres (table owner) | none (owner) | Database administrator; not used by the app | Creates the database, tables and roles, and runs migrations | Ownership of car_rental_db objects; used for setup only |
| carrental_app | carrental_runtim e_grp | System Administrator, Administrator, Rental Staff, Finance, Customer (enforced by the Spring Boot backend) | The only login the running app uses | CONNECT; USAGE on public; SELECT on all tables; INSERT on 17 tables; UPDATE on 13 tables; DELETE on vehicle only; sequence USAGE/SELEC T; no UPDATE or DELETE on audit_log |
| carrental_report | carrental_readon ly_grp | Reporting and inspection | Reads non-sensitive records | SELECT on 12 operational tables; column-level SELECT on staff, customer, driver_license, payment; no audit_log |
| carrental_auditor | carrental_auditor _grp | Audit oversight | Reviews the audit trail without changing anything | SELECT on audit_log, rental, cancellation, damage_fee, damage_incident , vehicle_inspecti on, vehicle_mainten ance; limited columns of staff and payment |

Rationale: Privileges are granted to NOLOGIN group roles (carrental_runtime_grp, carrental_readonly_grp, carrental_auditor_grp) and inherited by the login accounts, so access is managed once per group. System Administrators, Administrators, Rental Staff, Finance users, and Customers have no PostgreSQL logins. The Spring Boot backend connects through carrental_app and checks each user’s application role in the Java code (for example, only Finance can process payments and only Administrators can manage vehicles). This follows least privilege by keeping runtime, read-only, and audit access in separate accounts, with no superuser rights. The app account cannot UPDATE or DELETE audit_log, so history cannot be edited from the application. Sensitive columns (password hashes, license numbers, payment proof) are hidden from the report and auditor accounts through column-level grants, and postgres is used only for setup and migrations.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 7 – Applicant Management System (AMS)

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| Administrator | app_admin_gr p | Full create, read, update and delete | Complete oversight of the HR system, including managing departments, job positions, and all applicant data. | CONNECT on database, USAGE on schema, SELECT, INSERT, UPDATE, DELETE on ALL TABLES, and USAGE on ALL SEQUENCES. |
| Staff | app_runtime_ grp | Full create, read, update and delete | Daily recruitment operations such as processing applicants, updating application statuses, and logging interview results. | CONNECT on database, USAGE on schema, SELECT, INSERT, UPDATE, DELETE on applicant, application, interview, and applicant_requir ement tables. |
| Viewer | app_readonly _grp | Read-only (no create, edit or delete) | Auditing recruitment records and viewing job postings or candidate profiles without making any modifications. | CONNECT on database, USAGE on schema, and strictly SELECT on ALL TABLES. |

Rationale: Default PUBLIC privileges were revoked to prevent unauthorized connections to the database and schema. Each group role receives only the exact SELECT, INSERT, UPDATE, or DELETE permissions required for their specific HR or auditing duties, and superuser, CREATEDB, or CREATEROLE attributes are excluded because standard application accounts must never possess cluster-wide administrative control.

. Group 8 - Catering Management System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| catering_admin | app_admin_grp | Manage database records and application operations | View catering packages, submit reservations, and check reservation status | Can Select, Insert, update, and delete . |
| catering_staff | app_runtime_grp | Access and update information needed for daily catering activities | View assigned events and assist with catering operations | Can Select, Limited Insert, Limited Update . |
| catering_custom er | app_runtime_grp | Access permitted customer-facing information | Manage customers, packages, reservations, payments, inventory, employees, and cancellations | Can Limited Select, Limited Insert, Limited Update |
| catering_readonl y | app_readonly_grp | View selected records for reports and verification | View selected records for reports | View Only; |

Rationale:

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 9 – Batumbakal Gym Membership Management System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| gym_app | None (privileges granted directly to the login) | Administrator | Manages members, trainers, plans, memberships, payments, classes, enrollments, and attendance. | Connect to the database; use the public schema; select, insert, update, and delete on all tables; use sequences. |
| gym_app | None (same login as above) | Staff | Handles day-to-day member records, check-ins, and class enrollments. | Same database privileges as Administrator. Restrictions must be enforced by the application, since PostgreSQL cannot tell the two apart. |
| gym_readonly | None | Reporting User | Views records and reports only. | Connect to the database; use the public schema; select on all tables. No insert, update, or delete. |

Rationale: The system uses two login accounts, so the privileges follow least privilege:

gym_app gets only data access (no superuser, no table creation), and gym_readonly can only select. Administrator and Staff share one database login because the application has no authentication yet. Separating them is a planned future feature that the application would enforce, not PostgreSQL.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 10 – UniSync: A University Event Scheduling and Registration System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| unisync_app | unisync_runtime_g rp | Application runtime for Guest, Student/Membe r, Organization Manager, and Organization Admin. | Runs the PHP app’s queries for accounts, organizations, events, registrations, and notifications. | Connect to the database; use the public schema; select, insert, and update on application tables; use and select on sequences. No DELETE, no DDL. |
| unisync_dba | unisync_admin_gr p | System Administrator. | Maintains the database and records outside the application. | All privileges on UniSync tables and sequences; CREATE on the schema. Not a superuser. |
| unisync_auditor | unisync_readonly_ grp | Viewer / Auditor. | Reviews records and reports only. | Connect to the database; use the schema; select on approved tables (password_hash excluded). No changes. |

Rationale: Privileges are granted to NOLOGIN group roles, and the login accounts inherit them, so access is managed once per group. End users have no PostgreSQL logins. The app connects through unisync_app, and the differences between Guest, Member, Manager, and Admin are enforced in the PHP code using the MEMBERSHIP table. The runtime group has no DELETE or DDL because the app uses soft deletes (rows are marked through status). The read-only group cannot see ACCOUNT.password_hash, and no role is a superuser.

### Activity 4 (Cross-Group Project Setup and Access Control) – III. Access-Control Plan – Group 11 – ReserveIT-Classroom-and-Material-Reservation-System

| Login Account | Group Role | Application Role Served | Responsibility | Required Privileges |
|---|---|---|---|---|
| a4_app | a4_runtime_grp | Requester, Staff, Administrator (the web app connects through one account) | Run the web app | CONNECT; USAGE on public; SELECT, INSERT on the main tables; UPDATE only on the status columns it needs; DELETE only on room and material; USAGE on the 7 ID sequences |
| a4_report | a4_readonly_grp | Report viewer | View usage and penalty data | SELECT on the reporting tables; SELECT on only the safe columns of app_user and staff (no email, no password hash) |
| a4_entry | a4_dataentry_gr p | Front-desk staff encoding requests | Add new requests | SELECT on the lookup tables; INSERT and SELECT on reservation and reservation_mat erial; no UPDATE or DELETE |
| a4_audit | a4_auditor_grp | Auditor | Inspect everything without changing it | SELECT on all tables except password-hash columns |

Rationale: Privileges are granted to NOLOGIN group roles (a4_runtime_grp, a4_readonly_grp, a4_dataentry_grp, a4_auditor_grp), and the login accounts (a4_app, a4_report, a4_entry, a4_audit) inherit them, so access is managed once per group. End users have no PostgreSQL logins. The web app connects through a single account, a4_app, and the differences between Requester, Staff, and Administrator are enforced in the application code, not by PostgreSQL. The runtime group gets SELECT and INSERT on the main tables, but UPDATE only on the status columns the app needs, so records are changed through status rather than rewritten. DELETE is granted only on room and material, and the group has no DDL rights, so the app cannot alter the schema. The read-only group (a4_report) sees only usage and penalty data and only the safe columns of app_user and staff, so email addresses and password hashes stay hidden. The data-entry group (a4_entry) can read the lookup tables and insert into reservation and reservation_material for front-desk encoding, with no UPDATE or DELETE, so it cannot change or remove existing requests. The auditor group (a4_audit) can read every table except password-hash columns, so it can inspect all records without modifying them or seeing credentials. No role is a superuser, and no role can create databases or other roles.
