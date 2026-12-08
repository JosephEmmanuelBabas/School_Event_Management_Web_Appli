# Midterm Examination (Integrated Database Administration Challenge)

Source: Group 2 Midterms.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

Midterms Examination - Integrated Database Administration Challenge Eventer: A High School Event Management System (HSEMS) Group 2 | BSIT 3-2 Polytechnic University of the Philippines - San Pedro Campus

## Midterm Examination (Integrated Database Administration Challenge) – I. Team & Project Links

### Midterm Examination (Integrated Database Administration Challenge) – I. Team & Project Links – A. Team

| Member | Role/Responsibility |
|---|---|
| Manzon, Mark Anthony D. | Project Manager |
| Magluyan, Allen Adrian A. | Frontend Developer |
| Babas, Joseph Emmanuel V. | Backend Developer & Database Administrator |
| Lumayno, James David L. | Quality Assurance |
| Manaloto, Neil Emmiel F. | Technical Documentation |

### Midterm Examination (Integrated Database Administration Challenge) – I. Team & Project Links – B. Project Links

● Repository Link:

https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Appli.git

● Tracker Link:

[Google Sheets link removed]

### Midterm Examination (Integrated Database Administration Challenge) – I. Team & Project Links – C. Assigned Roles

● Designer Group: Group 2 (Reviewing & Designing for Group 9 – Batumbakal Gym)

● Owner Group: Group 2 (Investigating Incidents Designed by Group 6 – Car Rental Management System)

## Midterm Examination (Integrated Database Administration Challenge) – II. Flaw Review (Designer Role)

| Flaw ID | Area & Activity | Description & Symptom | Severity | Evidence | Recommend ed Fix |
|---|---|---|---|---|---|
| G09-F1 | Access Control & Roles | Unrevoked PUBLIC Database Connect Privilege: grp99_gymd b allows CONNECT to pseudo-role PUBLIC. Unauthorized cluster roles can establish sessions and exhaust available connection slots. | High | Execution of CREATE ROLE hacker LOGIN PASSWORD 'password'; followed by psql -U hacker -d grp99_gymd b connects successfully despite table denials. | Execute REVOKE CONNECT ON DATABASE grp99_gymd b FROM PUBLIC; and explicitly GRANT CONNECT only to authorized group roles (gym_runtim e_grp). |
| G09-F2 | Data Security & Permissions | Unrestricted Bulk Deletion Rights on gym_app: The runtime service user possesses blanket DELETE privileges across all production tables without soft-deletes, Row-Level Security, or trigger safety nets. | High | docs/ROLES. md grants unconditional DELETE ON ALL TABLES; executing DELETE FROM members; wipes the table without constraint checks. | Restrict DELETE privileges on production tables; implement an is_active soft-delete column or restrict destructive DML via BEFORE DELETE triggers. |
| G09-F3 | Schema & Sequences | Sequence Exhaustion via 32-Bit Integer Limits (setval): Primary keys use 32-bit SERIAL. gym_app has UPDATE sequence grants, allowing setval() to max out at 2,147,483,64 , breaking subsequent inserts. | High | SELECT setval('memb ers_member_ id_seq', 2147483647) ; causes subsequent INSERT to fail with ERROR: nextval: reached maximum value of sequence | Revoke UPDATE on sequences from runtime accounts (GRANT USAGE, SELECT only), and migrate sequences to 64-bit BIGSERIAL in database/sche ma.sql. |
| G09-F4 | Maintenance & Performance | Missing Foreign Key Indexes on High-Churn Tables: High-volume foreign key references (attendance. member_id, memberships .plan_id) lack explicit B-Tree indexes, triggering full sequential | Medium | EXPLAIN ANALYZE SELECT * FROM attendance WHERE member_id = 5; indicates a sequential scan across all heap pages. | Add explicit B-Tree indexes (CREATE INDEX idx_attendan ce_member_i d ON attendance(m ember_id);) in schema migration files. |

## Midterm Examination (Integrated Database Administration Challenge) – III. Incident Scenario Design (Designer Role)

| Incident ID & Linked Flaw ID | Variant & Related Activity Area | Difficulty & Estimated Time | Incident Brief | Evidence Available | Design Justification |
|---|---|---|---|---|---|
| G09-INC1 & G09-F1 | Roles & Privileges (Activity 4) | Medium / 25 mins | Front-desk staff report that the Batumbakal Gym web portal intermittently crashes with HTTP 500: Unable to acquire JDBC Connection and Connection refused. Database administrator s notice that local connection attempts time out due to slot saturation. | PostgreSQL server logs (postgresql-*. log), SELECT count(*) FROM pg_stat_activi ty;, SHOW max_connecti ons;, and database access permissions on grp99_gymdb . | Tests whether the owner group understands PostgreSQL pseudo-roles (PUBLIC) and connection capacity management without resorting to premature service restarts. |
| G09-INC2 & G09-F4 | Performance & Maintenance (Activity 5) | Medium / 30 mins | Members checking in at the gym scanner experience long delays. Query response times on attendance lookups have slowed down noticeably, taking seconds rather than milliseconds. | EXPLAIN (ANALYZE, BUFFERS) execution plans on attendance queries, pg_stat_user_ tables (n_dead_tup), and table storage parameters in pg_class. | Evaluates the owner group's ability to diagnose dead tuple accumulation and sequential scan degradation from Activity 5 maintenance baselines. |
| G09-INC3 & G09-F1 | Backup & Recovery | Hard / 35 mins | An administrator executing a test restoration of the daily backup dump into an isolated test database (grp99_gymd b_test) reports that pg_restore fails with ERROR: role "gym_admin " does not exist and leaves table permissions missing. | Backup dump TOC header (pg_restore -l), error output from pg_restore, and cluster roles list (\du). | Tests understandin g of logical backup limitations (global roles are excluded from single-databa se pg_dump archives) and how to handle restore ownership. |
| G09-INC4 & G09-F3 | Free Choice (Sequence Limit / Integer Overflow ) | Easy / 15 mins | Front-desk receptionists can search and view member profiles, but attempting to register any new member or walk-in client immediately fails with HTTP 500: could not execute statement; SQL [n/a]; nested exception is org.hibernate. exception.Ge nericJDBCEx ception | Backend stack trace, PostgreSQL log stating ERROR: nextval: reached maximum value of sequence "members_m ember_id_seq " (2147483647 ), and catalog inspection via SELECT * FROM pg_sequences ;. | Directly exploits the excessive UPDATE privilege on sequences granted to gym_app combined with 32-bit SERIAL constraints. |
| G09-INC5 & G09-F2 | Configuration & Connection (Activities 3-5) | Easy / 15 mins | Spring Boot backend terminates immediately on startup with org.postgresq l.util.PSQLE xception: Connection to localhost:543 3 refused and HikariPool-1 - Exception during pool initialization. | Application startup console logs, src/main/reso urces/applicat ion.properties , and active cluster listening sockets (SHOW port; in psql). | Validates whether the owners check basic connectivity variables and application properties before making unwarranted schema changes. |
