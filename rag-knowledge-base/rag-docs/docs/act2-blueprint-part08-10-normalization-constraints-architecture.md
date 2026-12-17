# Activity 2 (Database Setup and Application Database Blueprint)

Source: Group 2 Activity 2 - DATABASE SETUP & APPLICATION DATABASE BLUEPRINT.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 2 (Database Setup and Application Database Blueprint) – Part 8. NORMALIZATION REVIEW

Review the proposed design for unnecessary redundancy and modification anomalies. Briefly explain how the design addresses 1NF, 2NF, and 3NF. A formal decomposition algorithm is not

| required. |  |  |  |  |  |  |
|---|---|---|---|---|---|---|
| 1NF — First Normal Form |  |  |  |  |  |  |

Are values atomic? Are there repeating groups or multi-valued fields that should be

Yes, indeed, all the values in the schema are atomic. There are no repeating groups or multi-valued attributes in any of the tables. Instead of having a comma separated list of assigned employees in the EVENT table, the design separates it out in the

| EVENT_ASSIGNMENT table. |  |  |  |  |  |  |
|---|---|---|---|---|---|---|
| 2NF — Second Normal Form |  |  |  |  |  |  |

For tables with composite keys, do non-key attributes depend on the whole key? The design has avoided the problem of partial dependency because each table is designed with the single-column surrogate primary key (e.g., event_id, user_id, attendance_id). There is not any composite key used in this design; therefore, the remaining attributes depend on the only one key of that table, thus meeting 2NF criteria automatically. (ATTENDANCE has composite UNIQUE key constraint, but still, its PK is of single column.)

Are there non-key attributes that depend on another non-key attribute? No, there are no transitive dependencies in this schema. All non-key attributes depend solely on the primary key, not on other non-key attributes. For example, in the EVENT table, the event_name, date, and time depend only on the event_id, while details about the venue are kept in the VENUE table and linked via the venue_id foreign key.

Potential Redundancy / Anomaly Check

1. Risk: Storing participant details (like name and grade level) directly in the attendance record.

If a student's grade level changes, we would have to update multiple attendance records, causing an update anomaly.

Solution: Participant details are isolated in the PARTICIPANT table. The ATTENDANCE table only acts as a bridge using the participant_id foreign key, so if a student's information changes, it only needs to be updated in one place.

2. Risk: Allowing event organizers to type in venue names manually every time they create an event could lead to data inconsistency and redundancy (e.g., "Gym", "Main Gym", "Gymnasium").

Solution: Venues are stored in their own separate VENUE table. The EVENT table simply uses a venue_id foreign key, ensuring the venue name and location are standardized and only stored once.

## Activity 2 (Database Setup and Application Database Blueprint) – Part 9. INTEGRITY CONSTRAINTS

Identify the constraints your PostgreSQL implementation should use to protect data integrity.

| Constraint Type | Where It Will Be Used | Why It Is Needed |
|---|---|---|
| PRIMARY KEY | In every table (e.g., event_id in EVENT, user_id in USER_ACCOUNT) | To uniquely identify each specific record within a table, ensuring no two rows are exactly the same. |
| FOREIGN KEY | organizer_id and venue_id in EVENT; role_id in USER_ACCOUNT. | To enforce referential integrity, ensuring that events are linked to valid, existing users and venues. |
| NOT NULL | Essential fields like event_name and start_time in EVENT, and username in USER_ACCOUNT. | To prevent critical data fields from being left blank during data entry. |
| UNIQUE | username and email in USER_ACCOUNT, venue_name in VENUE, and (event_id, participant_id) in ATTENDANCE. | To prevent duplicate accounts, duplicate venues, and to ensure a student isn't marked present twice for the same event. |
| CHECK | event_status in EVENT (Upcoming, Ongoing, Completed, Cancelled); attendance_status in ATTENDANCE. | To restrict input values to an approved, predefined list, preventing invalid data entries. |
| DEFAULT | account_status in USER_ACCOUNT (e.g., default to 'Active'); | To automatically populate standard or current values, |

## Activity 2 (Database Setup and Application Database Blueprint) – Part 10. SYSTEM ARCHITECTURE

Design the overall architecture of the proposed application. Identify how users, the application, and PostgreSQL interact.

A common reference model is:

Users → Presentation / Client → Application / API → PostgreSQL Database Your actual architecture may differ if you have a valid reason. The group must justify the architecture.

Architecture Diagram Architecture Components

| Component / Layer | Technology / Tool | Purpose |
|---|---|---|
| Users | Event Organizers / Admin | The two authorised roles; access is differentiated via RBAC |
| Presentation / Client | Web Browser (using HTML/CSS/JS) | Renders dashboards, attendance forms, and schedules; communicates with the backend over HTTPS. |
| Application / API – Auth & RBAC | Backend Framework | Authenticates users and enforces role-based permissions before any request reaches the database. |
| Application / API – Event & Scheduling | Backend Framework | Implements event CRUD and schedule-conflict detection described in Feature #4, which is Scheduling Management. |
| Application / API – Attendance & Venues | Backend Framework | Handles attendance recording and venue/staff assignment |
| Application / API – Audit Logging | Backend Framework | Writes an audit record for every create/update/delete on tracked tables, Independent of the business logic modules so logging can’t be bypassed. |
| Database | PostgreSQL | Centralized, persistent storage for all the entities, which are events, users, attendance, venues, and audit logs, which can be accessed only through the API Layer, never directly by the client. |

| Architecture Justification |  |
|---|---|
| Why is this architecture appropriate for your application? |  |

This system uses a layered client-server architecture — a web browser client, a backend Application/API layer split into four functional modules, and a single PostgreSQL database — rather than a flat two-tier design where the browser talks to the database directly.

The split matters for three reasons tied directly to the proposal. First, the "Web-Based System Only" boundary is satisfied by the Presentation layer alone; no native app is needed, which keeps the client thin and the logic centralized on the server. Second, RBAC can only be trustworthy if it's enforced somewhere the client can't tamper with — putting the Auth & RBAC module in the backend, ahead of every other module, means a request is checked against the user's role before it can touch scheduling, attendance, or venue data. Third, the Audit Logging module is deliberately separated from the business-logic modules: if logging happened inside each feature module individually, it would be easy for a future change to accidentally skip it.

Centralizing it means every write that passes through the API is logged the same way, which is what Feature #8 and the "accountability" language in your problem statement actually require.

Finally, having the client only ever talk to the API 2 never directly to PostgreSQL — is what makes the schedule-conflict checks in Event & Scheduling reliable: conflicts are detected in one place, server-side, instead of being re-implemented (and possibly done inconsistently) in the browser. This directly resolves the "fragmented, paper-based records" problem of your proposal names, by guaranteeing there's exactly one code path that can write event,
