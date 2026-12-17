# Activity 2 (Database Setup and Application Database Blueprint)

Source: Group 2 Activity 2 - DATABASE SETUP & APPLICATION DATABASE BLUEPRINT.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 2 (Database Setup and Application Database Blueprint) – Part 5. CONCEPTUAL DATABASE DESIGN

Create an ERD for your proposed application. The ERD should represent the entities, attributes, relationships, and cardinalities identified from your requirements and business rules.

Minimum ERD Requirements

● At least 5 meaningful entities.

● At least 1 one-to-many (1:N) relationship.

● At least 1 many-to-many (M:N) relationship.

● Primary keys identified.

● Foreign-key relationships identified where applicable.

● Cardinality clearly shown.

● Associative entity/table used where needed to resolve an M:N relationship.

● The ERD must be consistent with the requirements and business rules.

ERD Insert your ERD below. Use a separate page if necessary.

| ERD Design Notes |  |
|---|---|
| Explain three important design decisions made in your ERD. |  |
| 1. Decision: |  |

- EVENT_ASSIGNMENT stores staff information as plain attributes (staff_name,

|  | staff_role) instead of a foreign key to USER_ACCOUNT. |
|---|---|
| Reason: |  |

- Per Business Rule 5, staff/members assigned to an event are informational records only and are not system users. Only the Event Organizer requires an authenticated account.

Creating full user accounts for every helper (ushers, coordinators, etc.) would be

2. Decision:

- EVENT.organizer_id and EVENT.venue_id are both mandatory (NOT NULL) foreign

|  | keys. |
|---|---|
| Reason: |  |

- Per Business Rules 2 and 3, every event must have exactly one accountable organizer and exactly one assigned venue at the time it is created — neither can be left pending.

Enforcing NOT NULL at the schema level guarantees this rule cannot be bypassed by incomplete data entry.

- ATTENDANCE is modeled as an associative entity between EVENT and PARTICIPANT, with a composite uniqueness rule on (event_id, participant_id).

- Per Business Rule 6, an event can have many participants and a participant can attend many events, which is a many-to-many relationship that a relational database cannot represent directly. The associative entity resolves this M:N relationship while the uniqueness constraint ensures a participant cannot be recorded twice for the same

## Activity 2 (Database Setup and Application Database Blueprint) – Part 6. RELATIONAL SCHEMA

Translate the conceptual design into relational schemas. Clearly identify primary keys, foreign keys, important nullable fields, and important uniqueness requirements.

Use the following format as a guide:

CUSTOMER customer_id PK name email UQ ORDER order_id PK customer_id FK order_date status Your relational schemas:

ROLE role_id PK role_name UQ description USER_ACCOUNT user_id PK username UQ password_hash first_name last_name email UQ, NULLABLE role_id FK → ROLE.role_id account_status VENUE venue_id PK venue_name UQ location capacity EVENT event_id PK event_name description event_date start_time end_time event_status organizer_id fk → USER_ACCOUNT.user_id venue_id FK → VENUE.venue_id (NOT NULL) EVENT_SCHEDULE schedule_id PK event_id FK → EVENT.event_id activity_name start_time end_time EVENT_ASSIGNMENT assignment_id PK event_id FK → EVENT.event_id staff_name staff_role assignment_status PARTICIPANT participant_id PK student_number UQ first_name last_name grade_level ATTENDANCE attendance_id PK event_id FK → EVENT.event_id, UQ(event_id, participant_id) participant_id FK → PARTICIPANT.participant_id, UQ(event_id, participant_id) time_recorded attendance_status AUDIT_LOG log_id PK user_id FK → USER_ACCOUNT.user_id action_performed affected_table affected_record_id log_timestamp Schema Consistency Check

● Every table has an appropriate primary key.

● Foreign keys correspond to referenced primary keys.

● M:N relationships have been resolved appropriately.

● Attributes are assigned to the table/entity they describe.

● The relational schema is consistent with the ERD.

● The schema supports the stated requirements and business rules.

## Activity 2 (Database Setup and Application Database Blueprint) – Part 7. DATA DICTIONARY

Complete a data dictionary for every table in your proposed database.

| Table | Column | Data Type | PK | FK | Nullable | Description |
|---|---|---|---|---|---|---|
| role | role_id | INT | PK |  | NO | Unique identifier for a role |
|  | role_name | VARCHAR(5 0) |  |  | NO | Name of the role (Super Admin, Event Organizer). Unique. |
|  | description | VARCHAR(2 55) |  |  | YES | Explanation of the role’s responsibility |
| Table | Column | Data Type | PK | FK | Nullable | Description |
| user_account | user_id | INT | PK |  | NO | Unique identifier for a user account. |
|  | username | VARCHAR(5 0) |  |  | NO | Login username. Unique. |
|  | password_ha sh | VARCHAR(2 55) |  |  | NO | Hashed Password Credential |
|  | first_name | VARCHAR(5 0) |  |  | NO | User’s first name. |
|  | last_name | VARCHAR(5 0) |  |  | NO | User’s last name |
|  | email | VARCHAR(1 00) |  |  | YES | Optional contact email. Unique if provided |
| Table | Column | Data Type | PK | FK | Nullable | Description |
|  | role_id | INT |  | FK→ROLES .role_id | NO | Role assigned to the user for RBAC. |
|  | account_statu s | VARCHAR(2 0) |  |  | NO | Current status of the account (Active, Inactive, Suspended). |
| Table | Column | Data Type | PK | FK | Nullable | Description |
| venue | venue_id | INT | PK |  | NO | Unique identifier for a venue. |
|  | venue_name | VARCHAR(1 00) |  |  | NO | Name of the venue.Unique. |
|  | location | VARCHAR(1 50) |  |  | NO | Physical location of the venue |
|  | capacity | INT |  |  | YES | Maximum number of people the venue can accommodate. |
| Table | Column | Data Type | PK | FK | Nullable | Description |
| event | event_id | INT | PK |  | NO | Unique identifier for an event. |
|  | event_name | VARCHAR(1 00) |  |  | NO | Name/title of the event. |
|  | description | TEXT |  |  | YES | Detailed description of the event |
|  | event_date | DATE |  |  | NO | Date the event takes place |
|  | start_time | TIME |  |  | NO | Scheduled start time of the event |
|  | end_time | TIME |  |  | NO | Scheduled end time of the event |
|  | event_status | VARCHAR(2 0) |  |  | NO | Current status (Upcoming, Ongoing, Completed, Cancelled. |
|  | organizer_id | INT |  | FK→USER_ ACCOUNT.u ser_id | NO | Event Organizer who created/owns the event. Every event must have exactly one organizer. |
| Table | Column | Data Type | PK | FK | Nullable | Description |
|  | venue_id | INT |  | FK→VENUE S.venue_id | NO | Venue assigned to the event. Required, every event must have a venue at creation. |
| Table | Column | Data Type | PK | FK | Nullable | Description |
| event_sched ule | schedule_id | INT | PK |  | NO | Unique identifier for a scheduled activity. |
|  | event_id | INT |  | FK→EVENT S.event_id | NO | Event the activity belongs to. |
|  | activity_name | VARCHAR(1 00) |  |  | NO | Name of the specific activity/segme nt within the event. |
|  | start_time | TIME |  |  | NO | Start time of the activity |
|  | end_time | TIME |  |  | NO | End time of the activity |
| Table | Column | Data Type | PK | FK | Nullable | Description |
| event_assign ment | assignment_i d | INT | PK |  | NO | Unique identifier for a staff-event assignment. |
|  | event_id | INT |  | FK→EVENT S.event_id | NO | Event the staff member is assigned to. |
|  | staff_name | VARCHAR(1 00) |  |  | NO | Name of the staff/member assigned, entered by the Organizer for reference. Not a system user. |
|  | staff_role | VARCHAR(5 0) |  |  | YES | The staff member's role/position for this event (e.g. Usher, Sound Team, Coordinator). |
|  | assignment_s tatus | VARCHAR(2 0) |  |  | NO | Status of the assignment (Confirmed, Pending, Cancelled). |

| Table | Column | Data Type | PK | FK | Nullable |  | Description |
|---|---|---|---|---|---|---|---|
| participant | participant_id | INT | PK |  | NO |  | Unique identifier for a participant. |
|  | student_numb er | VARCHAR(2 0) |  |  | NO |  | School-Issued student ID, Unique |
|  | first_name | VARCHAR(5 0) |  |  | NO |  | Participant’s first name |
|  | last_name | VARCHAR(5 0) |  |  | NO |  | Participant’s last name |
|  | grade_level | VARCHAR(1 0) |  |  | YES |  | Participant’s grade/year level. |
| Table | Column | Data Type | PK | FK | Nullable | Description |  |
| attendance | attendance_id | INT | PK |  | NO | Unique identifier for an attendance record. |  |
|  | event_id | INT |  | FK→EVENT S.event_id | NO | Event the attendance record refers to. Combined with participant_id, must be unique, a participant cannot have two attendance records for the same event. |  |
|  | participant_id | INT |  | FK→PARTIC IPANTS.parti cipant_id | NO | Participant whose attendance is recorded. See event_id for UNIQUE(event_id , participant_id) constraint. |  |
|  | time_recorded | TIMESTAMP |  |  | NO | Date/time the attendance entry is logged. |  |
|  | attendance_st atus | VARCHAR(2 0) |  |  | NO | Attendance status (Present, Late, Absent) |  |
| Table | Column | Data Type | PK | FK | Nullable |  | Description |
| audit_log | log_id | INT | PK |  | NO |  | Unique identifier for an audit log entry. |
|  | user_id | INT |  | FK→USER_ ACCOUNTS. user_id | NO |  | User who perform log action |
|  | action_perfor med | VARCHAR(1 00) |  |  | NO |  | Description of an action |

| Table | Column | Data Type | PK | FK | Nullable | Description |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  | (Created, Updated, Deleted) |
|  | affected_table | VARCHAR(5 0) |  |  | NO | Name of the table affected by acton |
|  | affected_recor d_id | INT |  |  | NO | Primary key value of the affected row |
|  | log_timestam p | TIMESTAMP |  |  | NO | Date/time the action has occured, |
