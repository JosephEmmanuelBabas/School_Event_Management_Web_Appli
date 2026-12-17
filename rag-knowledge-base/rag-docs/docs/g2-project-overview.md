# Group 2 Project Overview – Eventer: A High School Event Management System (HSEMS)

This file is the starting point for questions about Group 2's project. It summarizes the project, the team, the course activities and where each topic is documented in more detail.

## Project overview – What Eventer (HSEMS) is

Eventer, also called the High School Event Management System (HSEMS), is a web-based system built by Group 2 of BSIT 3-2 at the Polytechnic University of the Philippines (PUP) San Pedro Campus. It was made for the Database Administration course. It centralizes school event information that is usually scattered across paper forms, spreadsheets and messaging apps. It covers events, schedules, venues, staff assignments, participant (student) attendance, a dashboard, reports and an audit log, all in one place.

The guiding principle the course set for the project was "Plan first, build second": the database design (requirements, business rules, ERD, relational schema, normalization, constraints, architecture) was documented in Activity 2 before the application was built.

## Project overview – Group 2 team members and roles

| Member | Role / Responsibility |
|---|---|
| Manzon, Mark Anthony D. | Project Manager |
| Magluyan, Allen Adrian A. | Frontend Developer |
| Babas, Joseph Emmanuel V. | Backend Developer & Database Administrator (also the database owner) |
| Lumayno, James David L. | Quality Assurance |
| Manaloto, Neil Emmiel F. | Technical Documentation |

Team members may take on multiple roles depending on project priorities. The repository is https://github.com/JosephEmmanuelBabas/School_Event_Management_Web_Appli.

## Project overview – Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router, Vite (dev server on port 5173), plain CSS |
| Backend | Java 25, Spring Boot 4.1 (Web MVC, Data JPA / Hibernate, Security, Validation), Maven wrapper (port 8080) |
| Database | PostgreSQL 18.6, Flyway 12 migrations |

The database is grp02_event_management_db with schema school_event_management_db. It has 9 tables: role, user_account, venue, participant, event, event_schedule, event_assignment, attendance and audit_log. Two database login roles are used: event_owner (owns the schema, runs Flyway migrations) and event_app (the application runtime account with least privilege).

## Project overview – Application roles

Eventer has two application roles:
- **Super Admin**: manages user accounts and roles, views the dashboard, attendance reports and the audit log, and can read events, venues, participants and attendance. A Super Admin cannot create or edit events.
- **Event Organizer**: creates and manages events, schedules, venue and staff assignments, participants and attendance. Organizers cannot see the dashboard, reports, audit log or user management.

Both roles can view and edit their own profile and change their own password. The role is checked on the server for every request; the React app only hides buttons as a convenience.

## Project overview – Main features

- **Events.** Create, view, update, filter, sort and page events, with the statuses Upcoming, Ongoing, Completed and Cancelled.
- **Scheduling.** An event can have several schedule entries (activities). A venue cannot be double-booked. This is checked in the form, in the service, and by a PostgreSQL exclusion constraint.
- **Venues and staff.** Venues are recorded with a capacity. Staff are assigned to an event as plain records, not as user accounts.
- **Participants and attendance.** Student records are kept, with one attendance record per student per event (Present, Late or Absent) and a per-event summary.
- **Dashboard and reports.** The Super Admin gets an overview plus attendance reports by event and by grade level.
- **User management.** Accounts are created, edited, deactivated and re-activated. They are never deleted.
- **Audit log.** Every create, update and delete is recorded with the user and time. It is written in the same transaction as the change, and it is append-only.

## Project overview – The course activities and where to find them

| Activity | What it was about | Whose database | Files to look in |
|---|---|---|---|
| Activity 2 | Database Setup & Application Database Blueprint: PostgreSQL setup, proposal, requirements, business rules, ERD, schema, data dictionary, normalization, constraints, architecture, handoff sheet | Group 2 (our own project) | act2-blueprint-*.md |
| Activity 3 | Progress Documentation: team, system overview, roles, database accounts, development log, schema, CRUD tests, setup, cross-group verification of other groups' projects | Group 2, plus testing other groups' setups | act3-progress-documentation.md |
| Activity 4 | Cross-group project setup and access control: Group 2 set up other groups' databases and designed least-privilege roles and grants for them | Groups 1, 3–11 | act4-*.md, code-other-groups-access-scripts.md |
| Activity 5 | Database monitoring, maintenance and query performance on other groups' databases | Groups 1, 3–11 | act5-*.md |
| Activity 6 | Backup, restore and recovery: pg_dump backups, restore tests, access control after restore, recovery simulation | Groups 1, 3–11 | act6-*.md |
| Midterm | Integrated Database Administration Challenge. As Designer, Group 2 reviewed flaws in Group 9's Batumbakal Gym and designed incidents for it. As Owner, Group 2 investigated incidents that Group 6 designed against Eventer | Group 9 (designer) and Group 2 (owner) | midterm-*.md |
| Final exam preparation | Local RAG agent with Ollama (llama3.1:8b + nomic-embed-text), built over this knowledge base | Group 2 | g2-timeline.md |

The other groups' projects that appear in Activities 3 to 6 are:
- Group 1 – DropBoxed (environmental complaint app for household water quality in San Pedro)
- Group 3 – PAWPAW (veterinary appointment and pet management)
- Group 4 – HealthBridge (clinic management)
- Group 5 – SHIORI Café (study café reservation and ordering)
- Group 6 – Car Rental Management System (ByaheRentals)
- Group 7 – Applicant Management System (AMS)
- Group 8 – Catering Management System
- Group 9 – Batumbakal Gym Membership Management System
- Group 10 – UniSync (university event scheduling and registration)
- Group 11 – ReserveIT (classroom and material reservation)

## Project overview – Midterm findings versus the current code

The Midterm documented eight incidents against Eventer (designed by Group 6) and proposed fixes:
- a student number format rule
- a grade-level allowed-values list
- rejecting start times in the past for events on today's date, using the Asia/Manila time zone
- case-sensitive login
- confirming overlapping activities before saving
- a clearer message for deactivated accounts
- refreshing lists
- database triggers that keep schedule rows inside the event's time range

As of the repository check on 2026-12-08, these fixes are proposals documented in the Midterm. They are **not** yet in the code. The repository still has only migrations V1–V3, login still matches usernames case-insensitively, grade_level is still free text (VARCHAR(10)), and the schedule-time rule is still enforced only in the application (ScheduleService), not by a database trigger.
