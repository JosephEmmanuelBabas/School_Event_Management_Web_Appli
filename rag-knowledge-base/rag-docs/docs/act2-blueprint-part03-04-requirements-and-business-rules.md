# Activity 2 (Database Setup and Application Database Blueprint)

Source: Group 2 Activity 2 - DATABASE SETUP & APPLICATION DATABASE BLUEPRINT.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 2 (Database Setup and Application Database Blueprint) – Part 3. REQUIREMENTS ANALYSIS

Requirements analysis determines what the database needs to represent and what operations it needs to support. Do not rely entirely on assumptions. Consider how information would actually be collected, stored, updated, and used.

### Activity 2 (Database Setup and Application Database Blueprint) – Part 3. REQUIREMENTS ANALYSIS – A. Requirements Sources

| Task / Requirement | Status | Evidence / Notes |
|---|---|---|
| Interviews or consultation with intended users | NO | No direct interview has been conducted yet. |
| Existing documents | YES | Reviewed school event-related documents, announcements, schedules, attendance forms, or related records. |
| Business forms | YES | Provides a school event registration form with student name, class, parent contact, activities, transportation, and medical information. |
| Spreadsheets | YES | This is an actual Google Sheets event-planning template covering event planning, timelines, resources, communication, and post-event evaluation. |
| Reports | YES | Eventify capstone paper presents the results and outcomes of the developed event management and attendance monitoring system, including the evaluation results gathered from its users. |
| Existing applications | YES | Researched existing event management systems and school event management applications for common functions. |
| Observation | NO | Not yet observe how school events are currently planned, scheduled, recorded, or monitored. |
| Subject-matter expert discussion | NO | Not yet consulted a teacher, school staff member, event coordinator, or other person knowledgeable about school event management. |
| Identify the sources your group actually used: |  |  |
| Sources: |  |  |

- Existing document

| https://scimatic.org/index.php/show_manuscript/5173 |  |
|---|---|
|  | - Existing Application |

https://www.researchgate.net/publication/391712860_Eventify_A_Web-based_Event_Managem

| ent_and_Attendance_Monitoring_System_with_Data_Analytics |  |
|---|---|
|  | - Business form |

https://surveyheart.com/templates/school-event-registration-form/?utm_source=chatgpt.com

[Google Sheets link removed]

|  | - Reports |
|---|---|
| https://share.google/wdQoLuhRiDBUesVjy |  |
| B. Data Requirements |  |

Identify the major categories of information the system must store.

1. User and Account Information Stores user credentials, personal information, roles, and account status. This is necessary for user authentication and role-based access control.

2. Event Information Stores event details such as event name, description, date, time, status, organizer, and venue. This is necessary because events are the primary records managed by the system.

3. Attendance Information Stores attendance records associated with school events, including participant information, attendance status, and time records. This is necessary for monitoring event participation and generating attendance reports.

4. Schedule Information Stores event schedules, activities, dates, times, and related venues. This is necessary for organizing activities and identifying potential scheduling conflicts.

5. Venue Information Stores information about school venues, including venue name, location, capacity, and availability. This is necessary for assigning appropriate locations to school events.

6. Organizer Information Stores information about the Event Organizer (system user account) responsible for creating and managing an event. This is necessary because every event requires exactly one accountable, authenticated organizer.

7. Staff / Assignment Information Stores descriptive, non-account information about staff or members assigned to an event (name and role), for reference purposes only. This is necessary for organizers to record who is helping with an event without creating full user accounts for every helper.

8. Audit Log Information Stores important system activities performed by users, including the action performed, affected record, user, and date/time. This is necessary for monitoring system activity and supporting accountability.

## Activity 2 (Database Setup and Application Database Blueprint) – Part 4. BUSINESS RULES

Write at least 8 business rules. Each rule should describe how data should behave in the real-world process. Your rules should help determine relationships, cardinality, keys, foreign

| keys, and constraints. |  |  |
|---|---|---|
| # | Business Rule | Design Impact |
| 1 | Each user account must have exactly one role, either Event Organizer or Super Admin. | FK role_id in USER_ACCOUNT table (NOT NULL) referencing ROLE table; ROLE table constrains valid role values; supports RBAC. |
| 2 | An Event Organizer may create many events, but each event has exactly one creating organizer. | 1:N relationship between User (Organizer) and Event; FK organizer_id in Event table. |
| 3 | Each event must be assigned to exactly one venue at a time. A venue may host multiple events on the same day, provided their time ranges do not overlap (see Rule 4). | 1:N relationship between Venue and Event; FK venue_id in Event table, NOT NULL (a venue must be assigned, not optional/pending). |
| 4 | A venue cannot be assigned to two events that overlap in date and time. | Enforced via CHECK/trigger logic or application-level validation on Event's date/time + venue_id; prevents double-booking. |
| 5 | An event may have multiple staff/members listed for reference (name and duty), but these are informational records, not system user accounts. Only the Event Organizer (Rule 2) is an actual logged-in system user. | EVENT_ASSIGNMENT stores staff_name and role as plain attributes, NOT an FK to USER_ACCOUNT, this is a 1:N relationship (Event → Assignment records), not M:N. |
| 6 | A participant may attend multiple events, and an event may have multiple participants, but a participant can only have one attendance record per event. | M:N relationship between Participant and Event, resolved via Attendance associative table; UNIQUE constraint on (event_id, participant_id). |
| 7 | Every event must have a status of Upcoming, Ongoing, Completed, or Cancelled. | CHECK constraint on status column in Event table. |
| 8 | Every audit log entry must be linked to exactly one user and must record the action performed and the timestamp. | FK user_id in Audit_Log table; action and timestamp columns set to NOT NULL. |
| 9 | A user's email/username must be unique across the system. | UNIQUE constraint on email/username in User/Account table; supports authentication. |
| 10 | An event may have multiple schedule entries (e.g., multi-day or multi-session events), but each schedule entry belongs to exactly one event. | 1:N relationship between Event and Schedule; FK event_id in Schedule table. |
| 11 | All Event Organizer accounts share visibility and management access over all events in the system, not restricted to events they personally created; organizer_id records accountability/ownership only, for audit and reporting purposes. | No additional FK/constraint beyond organizer_id (Rule 2), access is granted at the application/role level (any Event Organizer role has full CRUD on Event, Event_Schedule, Event_Assignment tables), not row-restricted by organizer_id. |
