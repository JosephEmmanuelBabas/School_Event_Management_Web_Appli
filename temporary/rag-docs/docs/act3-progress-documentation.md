# Activity 3 (Progress Documentation)

Source: Group 2 Activity 3.pdf (Group 2, BSIT 3-2, PUP San Pedro â€“ Eventer: High School Event Management System).

Progress Documentation - Activity 3 Eventer: A High School Event Management System (HSEMS) Group 2 | BSIT 3-2 Polytechnic University of the Philippines - San Pedro Campus

## Activity 3 (Progress Documentation) â€“ I. Team & Project Links

### Activity 3 (Progress Documentation) â€“ I. Team & Project Links â€“ A. Team

| Member | Role/Responsibility |
|---|---|
| Manzon, Mark Anthony D. | Project Manager |
| Magluyan, Allen Adrian A. | Frontend Developer |
| Babas, Joseph Emmanuel V. | Backend Developer & Database Administrator |
| Lumayno, James David L. | Quality Assurance |
| Manaloto, Neil Emmiel F. | Technical Documentation |

Note: Team members may take on multiple roles depending on project priorities and requirements.

### Activity 3 (Progress Documentation) â€“ I. Team & Project Links â€“ B. Project Links

● Repository Link:

https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Appli.git ● Tracker Link:

[Google Sheets link removed]

## Activity 3 (Progress Documentation) â€“ II. System Overview

### Activity 3 (Progress Documentation) â€“ II. System Overview â€“ A. Purpose

The High School Event Management System is a web-based application that centralizes school event information that is usually scattered across paper forms, spreadsheets, and messaging apps. It covers events, schedules, venues, staff assignments, participant attendance, and audit logs in one system.

(This system implements the approved Activity 2 proposal, including its requirements, business rules, ERD, and relational schema.)

### Activity 3 (Progress Documentation) â€“ II. System Overview â€“ B. Scope

1. Event Management - name, description, date, start/end time, status, organizer, venue, and assigned staff.

2. Attendance Management - event-based only

3. Scheduling Management - manage event schedules, view scheduled activities, and view schedule conflicts.

4. Venue and Staff Management - maintain records of available venues and assigned staff.

5. User and Account Management - role-based access control implemented for users.

6. Analytics - provides basic analytics related to events and attendance.

7. Administrative Dashboard - a dashboard that provides an overview of relevant event, attendance, user, and system information.

8. Audit Logs - maintain records of significant user activities.

9. Web-Based Platform - accessible through web browsers.

### Activity 3 (Progress Documentation) â€“ II. System Overview â€“ C. Functional Requirements

| # | Feature | Description | Priority |
|---|---|---|---|
| 1 | User Authentication (RBAC) | Allows authorized users to securely log in and provides access based on their assigned role. | High |
| 2 | Account Management | Allows users to manage basic account information such as name, username, password, and profile details. | Medium |
| 3 | Attendance Management | Allows authorized users to record, view, update, and monitor attendance for school events. | High |
| 4 | Scheduling Management | Allows organizers to create and manage event dates, times, schedules, and identify possible schedule conflicts. | High |
| 5 | Venue / Staff Management | Allows organizers to manage available venues and assign staff members to specific events. | Medium |
| 6 | Analytics (Attendance, Event) | Provides basic summaries and statistics regarding event participation and attendance. | Medium |
| 7 | Admin Dashboard | Provides the Super Admin with an overview of events, attendance, users, and other relevant system information. | High |
| 8 | Audit Logs | Records important actions performed within the system for monitoring and accountability. | High |
| 9 | User Management | Allows the Super Admin to create, update, deactivate, and manage authorized system users and their roles. | Medium |
| 10 | Event Lists | Provides a centralized list of upcoming, ongoing, completed, and other school events with relevant event information. | Low |
| 11 | Participant/Student Records Management | Allows authorized users to add, view, update, and manage participant (student) records used for attendance tracking. | Medium |

### Activity 3 (Progress Documentation) â€“ II. System Overview â€“ D. Tech Stack

| Layer | Technology / Framework |
|---|---|
| Frontend | React 19, Node.js v24.22.0 |
| Backend | Java 25, Spring Boot 4.1 (Web MVC, Data JPA / Hibernate, Security, Validation), Maven wrapper |
| Database | PostgreSQL 18.6, Flyway 12 migrations |

## Activity 3 (Progress Documentation) â€“ III. User Roles

### Activity 3 (Progress Documentation) â€“ III. User Roles â€“ A. Application Roles and Database Role Mapping

| Application Role | Responsibilities in the Application | Functions and Data Access | Intended Database Role |
|---|---|---|---|
| Super Admin | Manages the overall system, user accounts, and roles; monitors system activity. | Create, read, update, and deactivate on user_account; read on role, event, attendance, participant, venue, and audit_log; read and update own account; dashboard and reports. Restricted to these functions by the application (Spring Security), not by a separate database role. | event_app |
| Event Organizer | Creates and manages events, schedules, venue and staff assignments, and attendance. | Create, read, update, and delete on event, event_schedule, event_assignment, participant, attendance, and venue; read and update own account (profile and password). All organizers can manage all events (Business Rule 11); organizer_id records ownership only. | event_app |
| Application Runtime (system account) | The account the application uses to connect to PostgreSQL. | Read on role and user_account (login and RBAC checks), the operations above on operational tables, and read/insert on audit_log. | event_app |
| Schema Owner (migrations) | Creates and changes tables when the backend starts (Flyway). | Owns schema school_event_manag ement_db; runs migrations V1 to V3. Not used for normal application operations. | event_owner |

### Activity 3 (Progress Documentation) â€“ III. User Roles â€“ B. Database Accounts

| Database Role | Type | Login Account | Intended Privileges |
|---|---|---|---|
| event_owner | Login role (schema owner, not a superuser) | event_owner | Owns schema school_event_manag ement_db; CREATE/ALTER on its objects through Flyway migrations only. |
| event_app | Login role (application runtime, not a superuser) | event_app | USAGE on schema school_event_manag ement_db; SELECT on role; SELECT, INSERT, UPDATE on user_account (no DELETE, accounts are only deactivated); SELECT, INSERT, UPDATE, DELETE on venue, participant, event, event_schedule, event_assignment, attendance; SELECT, INSERT on audit_log (append-only); USAGE on sequences. No CREATE, no CREATEDB, no CREATEROLE. |

## Activity 3 (Progress Documentation) â€“ IV. Development Progress Log

| Date | Milestone / Task | Member(s) | Key Commits |
|---|---|---|---|
| Oct. 20, 2026 | Created group repository and added all members as collaborators and Set Up Repositories | Joseph Babas | N/A |
| Oct. 21,2026 | Pushed Initial Setup of the project | Joseph Babas | Initial Set up of backend. |
| Oct. 24,2026 | Developed Backend logic for event, user, and venues | Joseph Babas | Initial SetUp V1.3 Added event,user,and venues backend logic. |
| Oct. 26,2026 | Developed Backend logic for schedules, staff, participants, attendance, dashboard and reports. | Joseph Babas | V1.4.1 Add schedules, staff, participants, attendance, dashboard and reports /Examples and script for testing |
| Oct. 27,2026 | Finished Developed the All the Backend Logics | Joseph Babas | V1.5 Finished Backend |
| Oct. 29,2026 | Developing Frontend | Joseph Babas | Add React frontend: login, session handling and protected routes Add shared UI components and the Venues page Add the Participants page with server-side paging |
| Nov. 1 ,2026 | Developing Frontend | Joseph Babas | Add the Events page: list, filters, sorting, form, status changes Add the event detail page: schedule, staff and attendance Add the Super Admin dashboard and attendance reports |
| Nov. 2 ,2026 | Developing Frontend | Joseph Babas | Add user management, my account, and the audit log viewer |
| Nov. 3 ,2026 | Developing Frontend and Creating READ ME Files and Documentations | Joseph Babas | Add a role-based Home page, page titles, skip link and small-screen layout Add README, API reference, database setup script, testing and limitations docs |

## Activity 3 (Progress Documentation) â€“ V. Database Implementation

### Activity 3 (Progress Documentation) â€“ V. Database Implementation â€“ A. Database Summary

| Item | Details |
|---|---|
| Database Platform | PostgreSQL 18.6 |
| Database Name | grp02_event_management_db |
| Schema Name | school_event_management_db |
| Number of Tables | 9 |
| Database Owner | Babas, Joseph Emmanuel V. |

### Activity 3 (Progress Documentation) â€“ V. Database Implementation â€“ B. Entity Relationship Diagram

### Activity 3 (Progress Documentation) â€“ V. Database Implementation â€“ C. Schema Summary

| Table | Primary Key | Foreign Keys | Key Constraints |
|---|---|---|---|
| role | role_id | - | role_name UNIQUE |
| user_account | user_id | role_id → role | username UNIQUE; email UNIQUE (nullable); account_status DEFAULT ‘Active’ |
| venue | venue_id | - | venue_name UNIQUE |
| event | event_id | organizer_id → user_account; venue_id → venue (both NOT NULL) | event_status CHECK (Upcoming, Ongoing, Completed, Cancelled) |
| event_schedule | schedule_id | event_id → event | - |
| event_assignment | assignment_id | event_id → event | assignment_status (Confirmed, Pending, Cancelled) |
| participant | participant_id | - | student_number UNIQUE |
| attendance | attendance_id | event_id → event; participant_id → participant | UNIQUE (event_id, participant_id); attendance_status CHECK (Present, Late, Absent); time_recorded DEFAULT CURRENT_TIMEST AMP |
| audit_log | log_id | user_id → user_account | action_performed, affected_table, affected_record_id, log_timestamp NOT NULL |

### Activity 3 (Progress Documentation) â€“ V. Database Implementation â€“ D. Migrations / SQL Scripts and Seed Data

### Activity 3 (Progress Documentation) â€“ V. Database Implementation â€“ E. Changes from the Approved Design

## Activity 3 (Progress Documentation) â€“ VI. Application Evidence

### Activity 3 (Progress Documentation) â€“ VI. Application Evidence â€“ A. Screenshots

### Activity 3 (Progress Documentation) â€“ VI. Application Evidence â€“ B. CRUD Test Results

| Entity | Create | Read | Update | Delete | Result |
|---|---|---|---|---|---|
| User account | Admin: Pass Organizer: 403 | Admin: Pass | Admin: Pass | Deactivated instead of deleted | Pass |
| Venue | Organizer: Pass Admin: 403 | Both: Pass | Organizer: Pass | Organizer: Pass | Pass |
| Event | Organizer: Pass | Both: Pass | Organizer: Pass | Organizer: Pass | Pass |
| Event schedule | Organizer: Pass | Both: Pass | Organizer: Pass | Organizer: Pass | Pass |
| Event assignment | Organizer: Pass | Both: Pass | Organizer: Pass | Organizer: Pass | Pass |
| Participant | Organizer: Pass | Both: Pass | Organizer: Pass | Organizer: Pass | Pass |
| Attendance | Organizer: Pass | Both: Pass | Organizer: Pass | Organizer: Pass | Pass |

Role and audit_log are not included in CRUD testing because role is seeded data and audit_log is generated automatically by the system.

## Activity 3 (Progress Documentation) â€“ VII. Setup and Configuration

### Activity 3 (Progress Documentation) â€“ VII. Setup and Configuration â€“ A. Installation Steps

1. Install the prerequisites: PostgreSQL 18.x, JDK 25, Maven (not needed; the project includes the Maven wrapper `mvnw`), Node.js 20.19+ / 22.12+ / 24 (LTS), and Git.

2. Clone the repository, then go into the project folder:

○ git clone https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Ap pli.git ○ cd School_Event_Management_Web_Appli

3. Install dependencies:

○ Backend: ./mvnw clean install -DskipTests (Windows PowerShell: .\mvnw.cmd clean install -DskipTests). This is optional, because ./mvnw spring-boot:run downloads them on first start.

○ Frontend: cd frontend, then npm install (use npm.cmd in PowerShell if scripts are disabled)

4. Configure the environment:

○ Backend: copy school_event_management/src/main/resources/application-local.properties.examp le to school_event_management/src/main/resources/application-local.properties and enter your local values.

○ Frontend: no .env file is needed. The Vite dev server proxies /api to http://localhost:8080.

5. Create the database, schema, extension, and database users by running the setup script as the postgres superuser. It creates grp02_event_management_db; there is no separate CREATE DATABASE step:

○ psql -U postgres -h localhost -f docs/database-setup.sql ○ Choose your own passwords for event_owner and event_app when prompted.

6. Run the schema migrations: they run automatically (Flyway V1 to V3: create tables, seed roles, app privileges) the first time the backend starts in step 8. No manual command is needed.

7. Database role setup: already done by docs/database-setup.sql in step 5 (event_owner for migrations, event_app for the application). Put your own local passwords in application-local.properties (spring.flyway.password for event_owner, spring.datasource.password for event_app).

8. Start the backend (Terminal 1):

○ cd school_event_management ○ ./mvnw spring-boot:run (Windows PowerShell: .\mvnw.cmd spring-boot:run) ○ Wait for "Successfully applied 3 migrations" and "Started SchoolEventManagementApplication".

9. Load the initial data: there is no sample-data script. The roles are seeded by migration V2, and the first Super Admin and Event Organizer are created automatically on the first start from the app.bootstrap.* values in application-local.properties.

10. Start the frontend (Terminal 2), then open the app:

○ cd frontend ○ npm run dev ○ Open http://localhost:5173 and log in with the admin from application-local.properties.

### Activity 3 (Progress Documentation) â€“ VII. Setup and Configuration â€“ B. Environment Variables

Note: Never expose secret keys and password (This project has no .env files. Settings are in application.properties (committed, no secrets) and application-local.properties (Git-ignored, holds passwords).) Backend (application.properties):

spring.datasource.url=jdbc:postgresql://localhost:5432/grp02_event_management_db?cur rentSchema=school_event_management_db spring.datasource.username=event_app spring.flyway.user=event_owner spring.flyway.schemas=school_event_management_db Backend (application-local.properties, local only, not committed):

spring.datasource.password=<event_app password> spring.flyway.password=<event_owner password> app.bootstrap.admin.username=admin app.bootstrap.admin.password=<at least 10 characters> app.bootstrap.organizer.username=organizer1 app.bootstrap.organizer.password=<at least 10 characters> Mapping to the template's variables:

DB_HOST=localhost, DB_PORT=5432, DB_NAME=grp02_event_management_db, DB_SCHEMA=school_event_management_db (all inside the datasource URL), DB_USER=event_app, DB_PASSWORD=spring.datasource.password.

Frontend:

None. The API URL is not configured in a .env file; vite.config.js proxies /api to http://localhost:8080 (frontend runs on port 5173).

### Activity 3 (Progress Documentation) â€“ VII. Setup and Configuration â€“ C. Database User and Role Setup

Run docs/database-setup.sql (Step 5) as the postgres superuser. It creates the database, the schema school_event_management_db owned by event_owner, the btree_gist extension, and two login roles:

- event_owner: owns the schema; used by Flyway to create and change tables.

- event_app: the application runtime login; read/write on data tables, read-only on role, no DELETE on user_account, and only SELECT and INSERT on audit_log. It cannot change the schema.

The privileges for event_app are applied by migration V3__app_privileges.sql when the backend first starts.

Set your own local passwords when prompted and put them in application-local.properties. The application connects as event_app (the runtime login) and never as a superuser.

Sample application accounts: the Super Admin and Event Organizer are created on first start from the app.bootstrap.* values you set locally (example usernames: admin, organizer1). Their passwords are not stored in the repository.

## Activity 3 (Progress Documentation) â€“ VIII. Issues and Resolutions

## Activity 3 (Progress Documentation) â€“ IX. Cross-Group Verifications

### Activity 3 (Progress Documentation) â€“ IX. Cross-Group Verifications â€“ A. Projects Tested by Our Group

| Project Tested | Repository / Branch | Setup Result | Roles Checked | Issues Found | Feedback Sent |
|---|---|---|---|---|---|
| Group 1 - DropBoxed: An Environment al Complaint Application for Household Water Quality Monitoring in San Pedro | https://github. com/joshxaaa aaa/GRP1_Dr opboxed.git | Success | Admin - Success Resident - Success Visitor - Success | No Issue | 11/06/2026 |
| Group 3 - PAWPAW: Veterinary Appointment and Pet | https://github. com/rubiakyl ashane/DBA_ PAWPAW.git | Success | Pet Owner - Success Staff - Success | No Issue | 11/05/2026 |
| Management System |  |  | Veterinarian - Success Admin - Success |  |  |
| Group 4 - HealthBridge Clinic Management System | https://github. com/kishaop/ GRP03_PRO JECTDB | Success | Patient - Success Staff - Success Doctor - Success Admin - Success | No Issue | 11/06/2026 |
| Group 5 – SHIORI Café: Study Café Reservation and Ordering System | https://github. com/LeeJnsn 27/SHIORIca fe-new | Success with issue | Customer – Success Cashier – Success Manager – Success | seed.sql fails: it inserts base_price but the schema defines current_price. README says the setup is not verified, and migrations 004 and 005 are drafts. | 11/06/2026 |
| Group 6 - Car Rental Management System | https://github. com/123airab els/Car_Rent al_Managem ent_System | Success | System Administrator - Success Administrator - Success Rental Staff -Success Finance - Success Customer - Success | No Issue | 11/06/2026 |
| Group 7 - Applicant | https://github. com/mang2m as/grp07-appl | Failed |  |  |  |
| Management System (AMS) | icant-manage ment-system |  |  |  |  |
| Group 8 – Catering Business Management System | https://github. com/yami-su mi/catering- management- system | Success | Customer – Success Staff – Success Administrator – Succcess | No Issue | 11/06/2026 |
| Group 9 - Batumbakal Gym Membership Management System | https://github. com/louisand reidg/Batumb akal-Gym | Success | gym_app - Success gym_readonl y - Success | No Issue | 11/05/2026 |
| Group 10 - UniSync: A University Event Scheduling and Registration System | https://github. com/CoffyJos h/unisync.git | Success | unisync_app - success unisync _db - success unisync_audit or - success | No Issue | 11/05/2026 |
| Group 11 - ReserveIT-Cl assroom-and- Material-Res ervation-Syst em | https://github. com/sev-villa nueva/Reserv eIT-Classroo m-and-Materi al-Reservatio n-System- | Success | Student / Facility - Success Staff - Success Admin - Success | No Issue | 11/05/2026 |

### Activity 3 (Progress Documentation) â€“ IX. Cross-Group Verifications â€“ B. Feedback Received on Our Project

| Testing Group | Result | Issue Reported | Fix Made |
|---|---|---|---|
| Group 1 - DropBoxed: An Environmental Complaint Application for Household Water Quality Monitoring in San Pedro | Pass with issue | No SQL sample data; event_app has no explicit CONNECT. | Adding Sample Data SQL script for testing. |
| Group 3 - PAWPAW: Veterinary Appointment and Pet Management System | Pass | N/A | N/A |
| Group 4 - HealthBridge Clinic Management System | Pass | N/A | N/A |
| Group 5 – SHIORI Café: Study Café Reservation and Ordering System | Pass | N/A | N/A |
| Group 6 - Car Rental Management System | Pass | N/A | N/A |
| Group 7 - Applicant Management System (AMS) | Pass | N/A | N/A |
| Group 8 – Catering Business Management System | Pass | N/A | N/A |
| Group 9 - Batumbakal Gym Membership Management System | Pass | N/A | N/A |
| Group 10 - UniSync: A University Event | Pass | N/A | N/A |
| Scheduling and Registration System |  |  |  |
| Group 11 - ReserveIT-Classroom -and-Material-Reserv ation-System | Pass with Issue | The server shutsdown when inside the website | Fail to set up right. |

## Activity 3 (Progress Documentation) â€“ X. AI Usage Declaration

| AI Tool | Task Performed | How the Group Validated or Corrected the Output |
|---|---|---|
| Gemini | Generated SQL scripts from the approved schema | Compared against the ERD and data dictionary; tested on a clean database |
| Gemini/Claude | e.g., Generated application code | Reviewed and tested role restrictions; removed hard-coded credentials |
| Gemini/Claude | Troubleshooting and documentation drafts | Verified fixes locally; tested the README steps on another machine |
