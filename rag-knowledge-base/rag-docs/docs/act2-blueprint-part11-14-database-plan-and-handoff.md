# Activity 2 (Database Setup and Application Database Blueprint)

Source: Group 2 Activity 2 - DATABASE SETUP & APPLICATION DATABASE BLUEPRINT.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 2 (Database Setup and Application Database Blueprint) – Part 11. POSTGRESQL DATABASE PLAN

Prepare the database structure that will be used by the group for succeeding database

| administration activities. |  |
|---|---|
| Database Name | grp02_event_management_db |
| Schema Name | school_event_management_db |
| PostgreSQL Version | PostgresSQL 18.6 |
| Database Owner | Developer(Babas) |
| Number of Planned Tables | Approximately 9 tables |
| Expected Initial Data Volume | Small to moderate |
| Expected Growth / Future Data | Moderate to high growth as student, faculty, classroom, schedule, announcements, and booking records accumulate each academic year |
| Current Implementation Status | Planning and Requirements Analysis |

Database Naming Convention Use consistent, descriptive names. Suggested database format:

grpXX_projectdb Example:

grp03_librarydb Avoid generic names such as test, database1, finaldb, or other names that do not identify the project.

Initial SQL / DDL Plan

● Schema Creation: Create the school_event_management_db schema to organize the

| tables. |  |
|---|---|
| ● Table Creation (Ordered by Dependency): |  |
|  | ○ Create independent tables first: role, venue, participant. |

○ Create tables with foreign keys next: user_account (depends on role).

○ Create core transactional tables: event (depends on user_account, venue).

○ Create dependent/associative tables: event_schedule, event_assignment,

● Primary Keys: Defined as unique SERIAL identifiers for all 9 tables (e.g., role_id,

● Foreign Keys: Enforced to maintain referential integrity (e.g., organizer_id linking to user_account, event_id linking schedules and attendance to events).

○ UNIQUE: Applied to role_name, username, email, venue_name, and student_number. A composite UNIQUE constraint is applied to (event_id, participant_id) in the attendance table to prevent double-logging.

○ NOT NULL: Applied to mandatory fields like password_hash, start_time, end_time, and all required foreign keys to prevent incomplete records.

○ CHECK: Applied to status columns (account_status, event_status, assignment_status, attendance_status) based on the permitted values outlined in

Here is the link for our Initial SQL Script : here

## Activity 2 (Database Setup and Application Database Blueprint) – Part 12. DATABASE HANDOFF SHEET

This sheet is intended for the database administrator who will work with the group's database.

| Project / Application | school_event_management_system |
|---|---|
| Group | Group 2 |
| Database Name | grp02_event_management_db |
| Schema Name | school_event_management_db |
| PostgreSQL Version | Postgres 18.6 |
| Database Owner | Developer (Babas) |
| Application Type | Web-based application |
| Number of Tables | 9 tables |
| Number of Relationships | 8 foreign key relationships |
| Important Database Objects | Primary Keys (SERIAL fields), Foreign Keys for referential integrity, UNIQUE constraints (including a composite constraint on attendance), and CHECK constraints for status fields (e.g., event_status, account_status). |
| Current Database Status | Planning and Requirements Analysis |
| Known Issues / Limitations | The system is strictly for event management and does not handle academic grading or financial transactions. Assigned event staff are recorded as plain text for reference rather than authenticated system users. Accuracy of scheduling and attendance relies entirely on user-provided data entry. |
| Future Administration Concerns | Moderate to high data growth is expected over time as event, attendance, and audit log records accumulate each academic year. The administrator will eventually need to plan for data archiving (e.g., for completed events in past school years) and routine monitoring of storage capacity. |

## Activity 2 (Database Setup and Application Database Blueprint) – Part 13. AI USAGE STATEMENT

AI assistance is permitted, but the group must transparently document how it was used.

| AI Tool | Purpose / Task | What the Group Changed / Verified | Member(s) Responsible |
|---|---|---|---|
| ChatGPT | All-purpose inquiries | Minor clarifications about the system’s feasibility | Babas |
| Claude | Cross-checking business rules, schema, and ERD consistency, PostgreSQL setup troubleshooting | Group reviewed each suggestion and made final decisions on wording, structure, and constraints | Manzon, Lumayno, Magluyan |
| Gemini | Research | Inquiries but much more in-depth for the planned system | Babas, Lumayno |
| Google Antigravity | AI-assisted development and code boilerplate generation | Not yet used | Manzon, Lumayno |
| Sample statement: |  |  |  |

“ChatGPT was used to generate an initial CRUD implementation and assist with debugging SQL. The group reviewed, modified, tested, and integrated the generated code. The database requirements, business rules, ERD, schema, constraints, and architecture were planned and

## Activity 2 (Database Setup and Application Database Blueprint) – Part 14. FINAL SUBMISSION CHECKLIST

| Task / Requirement | Status | Evidence / Notes |
|---|---|---|
| Group information completed | / | Documented Group 2 details and designated the database owner. |
| PostgreSQL installation/environment checklist completed | / | Documented Windows 11 OS, PostgreSQL 18.6, and verified the running service. |
| PostgreSQL verification screenshots included | / | Attached screenshots of the active PostgreSQL service and version verification. |
| Application proposal completed | / | Defined the High School Event Management System, problem statement, objectives, boundaries, and target users. |
| At least 8 functional requirements documented | / | Listed 11 prioritized features, including RBAC, Attendance Management, and Audit Logs. |
| Requirements sources documented | / | Identified existing documents and reference applications as the primary sources. |
| Data requirements identified | / | Specified 8 major data categories (e.g., User, Event, Venue, Attendance) with justifications. |
| At least 8 business rules documented | / | Detailed 11 business rules defining cardinality, constraints, and operational logic. |
| ERD completed and readable | / | Provided an ERD illustrating 9 entities, attributes, primary/foreign keys, and relationships. |
| Relational schema completed | / | Mapped the conceptual ERD to a logical schema with all PKs, FKs, and UQ constraints identified. |
| Data dictionary completed | / | Documented column names, data types, constraints, and descriptions for all 9 tables. |
| Normalization review completed | / | Verified compliance with 1NF, 2NF, and 3NF, and addressed potential update/redundancy anomalies. |
| Integrity constraints documented | / | Outlined the required PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, and CHECK constraints. |
| System architecture diagram completed | / | Included a diagram showing Web Browser Client, Application/API Server layers, and PostgreSQL Database. |
| Architecture justified | / | Explained the rationale for a layered client-server approach, centralized logic, and secure RBAC enforcement. |
| PostgreSQL database plan completed | / | Outlined the initial SQL/DDL requirements for grp02_event_management_d b and the school_event_management_d b schema. |
| Database handoff sheet completed | / | Summarized database metadata, current status, known limitations, and future administration concerns. |
| AI usage statement completed | / | Disclosed the usage of AI tools (e.g., ChatGPT, Claude, Gemini, and Google AntiGravity) and documented the group's review process. |
| Document reviewed for consistency | / | Cross-checked the ERD, data dictionary, schema, and rules to confirm all 9 tables and relationships align perfectly. |

Assessment Criteria

| Criteria | Weight | What Is Expected |
|---|---|---|
| PostgreSQL setup and verification | 10% | Environment is installed/verified and evidence is complete. |
| Requirements analysis | 10% | Requirements are specific, realistic, and traceable to the proposed system. |
| Business rules | 10% | Rules are meaningful and influence the design. |
| ERD / conceptual design | 15% | Entities, attributes, relationships, cardinality, and M:N resolution are appropriate. |
| Relational schema / normalization | 15% | Schema is consistent, normalized appropriately, and logically justified. |
| Data dictionary / constraints | 10% | Columns and integrity rules are clearly documented. |
| System architecture | 10% | Architecture is clear and appropriately justified. |
| PostgreSQL database planning | 10% | Database structure and implementation plan are realistic and manageable. |
| Documentation quality | 5% | Submission is organized, readable, complete, and consistent. |
| AI transparency / responsible use | 5% | AI use is disclosed and generated work is reviewed and understood. |

Important Reminders

● The application idea may be original; feasibility and database requirements matter more than complexity.

● Do not start by asking AI to “build the whole system.” Start with requirements and design.

● Your ERD, relational schema, data dictionary, and PostgreSQL implementation must agree with one another.

● Do not expose passwords, connection secrets, or other sensitive credentials in the submission.

● The assigned PostgreSQL database will be used for succeeding database administration activities, so keep your database organized and documented.

● A database is not an “install once and forget forever” system. Future activities will use the project database to practice administration tasks.

Project Flow PostgreSQL Setup → Requirements → Business Rules → ERD → Relational Schema → Normalization → Constraints → Architecture → Database Plan → Implementation → Database Administration Design carefully. Document everything. Then build.
