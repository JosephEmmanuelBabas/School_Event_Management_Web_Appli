# Activity 2 (Database Setup and Application Database Blueprint)

Source: Group 2 Activity 2 - DATABASE SETUP & APPLICATION DATABASE BLUEPRINT.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

Activity 2 - DATABASE SETUP & APPLICATION DATABASE BLUEPRINT This activity serves as the planning and setup stage of your group's database project. You will establish and verify a PostgreSQL environment, propose an application, analyze its requirements, define business rules, develop its database design, and document the planned system architecture. The goal is not to rush into coding. The goal is to produce a design that is clear enough to guide implementation and future database administration.

Your group database will become a working database environment that can be used in subsequent Database Administration activities.

Learning Objectives

● Apply the database design process to a proposed application.

● Analyze requirements and translate them into data requirements and business rules.

|  | ● Develop a conceptual database model using an ERD. |
|---|---|
|  | ● Translate the conceptual model into a relational schema. |

● Apply normalization and integrity constraints to the proposed design.

● Plan the PostgreSQL database structure and initial SQL/DDL implementation.

● Design and justify an appropriate application architecture.

● Document the database so that another person can understand and manage it.

PLAN FIRST. BUILD SECOND. Your database design and architecture must be documented and approved before substantial application development.

AI tools may be used in this project. However, AI may assist with implementation; it does not

● You may use AI to generate source code, SQL, boilerplate, debugging suggestions,

● The group must decide and document the requirements, business rules, ERD, relational schema, normalization, constraints, architecture, and technology choices.

● All AI-generated code must be reviewed, tested, and understood by the group.

● During consultation or checking, members may be asked to explain their database design or

## Activity 2 (Database Setup and Application Database Blueprint) – Part 1. POSTGRESQL SETUP & VERIFICATION

Complete the following checklist for the group's development environment. Students may use Windows, Linux, macOS, or an available laboratory computer. If PostgreSQL is already installed, verify the existing installation instead of reinstalling it unnecessarily.

### Activity 2 (Database Setup and Application Database Blueprint) – Part 1. POSTGRESQL SETUP & VERIFICATION – A. Before Installation / Environment Planning

| Task / Requirement | Status | Evidence / Notes |
|---|---|---|
| Operating system identified | / | Windows 11 |
| PostgreSQL version selected/documented | / | Postgres 18.6 |
| CPU and RAM considered | / | Intel i5, 8GB RAM |
| Storage location considered | / | Default installation drive (C:) used, sufficient free space available. |
| PostgreSQL port identified | / | Default is 5432 |
| Installation/data location documented | / | The folder PostgreSQL installed to, C:\Program Files\PostgreSQL\18\ |
| Intended environment identified (personal computer, laboratory computer, VM, etc.) | / | Personal computer |

### Activity 2 (Database Setup and Application Database Blueprint) – Part 1. POSTGRESQL SETUP & VERIFICATION – B. Installation and Verification

| Task / Requirement | Status | Evidence / Notes |
|---|---|---|
| PostgreSQL installed or existing installation verified | / | Existing installation verified |
| PostgreSQL service is running | / | It’s running on background (check reference image) |
| psql command-line client is accessible | / | psql –version works in cmd |
| PostgreSQL version checked using psql --version | / | Works as well too |
| Connection to PostgreSQL server established | / | Password input in psql was easy and no blockages |
| PostgreSQL server version verified using SELECT version(); | / | It showed the full information of the postgres version |
| Database creation capability verified | / | Created successfully using a query viewed both in the tool and terminal command |
| Connection to the project database verified | / | Successfully created and can be accessed in the command line |

The Lesson 2 installation workflow specifically emphasizes considering the operating system, PostgreSQL version, resources, storage, port, installation/data location, and intended environment before installation; after installation, students verify psql, the service, a connection, and SELECT version().

### Activity 2 (Database Setup and Application Database Blueprint) – Part 1. POSTGRESQL SETUP & VERIFICATION – C. Evidence Required

|  | ● Screenshot of PostgreSQL version verification. |
|---|---|
|  | ● Screenshot showing the PostgreSQL service running. |
|  | ● Screenshot of a successful psql connection. |

● Screenshot showing SELECT version(); executing successfully.

● Screenshot showing the project database exists and can be accessed.

Do not include passwords or other sensitive credentials in screenshots.

PostgreSQL service is running psql command-line client is accessible Connection to PostgreSQL server established PostgreSQL server version verified using SELECT version();

Database creation capability verified Connection to the project database verified

## Activity 2 (Database Setup and Application Database Blueprint) – Part 2. APPLICATION PROPOSAL

Choose an application that requires a relational database. The group may propose its own idea.

Original ideas are encouraged as long as the scope is realistic for the group and suitable for PostgreSQL.

Minimum Application Requirements

● The application solves a recognizable problem or supports a real process.

● The application has identifiable users.

● The application stores persistent data.

● The application contains multiple related entities.

● The application supports meaningful CRUD operations.

● The application has identifiable business rules.

● The database can be implemented using PostgreSQL.

● The scope is realistic for the available time and group size.

### Activity 2 (Database Setup and Application Database Blueprint) – Part 2. APPLICATION PROPOSAL – A. Project Proposal

Application Name High School Event Management System Problem Statement Managing events in local high schools often involves manual and fragmented processes that can make event organization difficult and time-consuming. Event organizers may rely on paper-based documents, spreadsheets, messaging applications, and separate records to manage event details, schedules, attendance, venues, and assigned staff. Because information is stored across different sources, organizers may need to repeatedly check and cross-check records to ensure that the information is accurate and up to date.

The absence of a centralized event management system can also lead to difficulties in monitoring upcoming and ongoing school events. Event schedules may overlap, venues may be assigned to multiple activities, and assigned staff may not have a clear or accessible record of their responsibilities. Attendance records can also be difficult to organize when they are collected manually, especially when handling a large number of students or participants.

Another concern is the difficulty of maintaining organized and reliable event records.

Important information such as event schedules, attendance records, assigned venues, staff assignments, and event status may become difficult to retrieve when records are scattered across different files or documents. This can increase the amount of time required for event organizers and administrators to verify information and prepare reports.

Furthermore, school administrators may have limited visibility into the overall status of school events because there is no centralized dashboard for monitoring event activities and attendance. The lack of proper activity records and audit logs can also make it difficult to determine when important information was created, modified, or managed.

Therefore, there is a need for a web-based High School Event Management System that can centralize event-related information and provide authorized users with tools for managing events, schedules, attendance, venues, staff assignments, and records in one system.

General Objective The general objective of the High School Event Management System is to develop a web-based system that centralizes and improves the management of high school events by reducing manual processes, organizing event-related information, and providing authorized users with an accessible platform for managing and monitoring school activities.

Target Users

1. Event Organizer The Event Organizer is responsible for managing school events and their related information. Their responsibilities may include creating events, managing schedules, recording attendance, assigning venues and staff, and monitoring event details.

2. Super Admin The Super Admin is responsible for managing the overall system. This includes managing user accounts and roles, monitoring system activities, viewing event and attendance information, and accessing administrative functions.

Scope The proposed High School Event Management System will focus on the management and organization of events conducted within a high school environment.

The system will include the following areas:

1. Event Management The system will allow authorized users to create, view, update, and manage school event information such as:

● Event name

● Event description

● Event date

● Start and end time

● Event status

● Event organizer

● Assigned venue

● Assigned staff

2. Attendance Management The system will provide functionality for recording and monitoring attendance related to school events. Authorized users will be able to view attendance records and use the collected information for event monitoring and reporting.

3. Scheduling Management The system will allow event organizers to manage event schedules and view scheduled activities. It will help organizers identify scheduling conflicts and provide a centralized view of upcoming events.

4. Venue and Staff Management The system will maintain records of available venues and assigned staff. Event organizers can associate venues and staff members with specific events.

5. User and Account Management The system will provide account management functions for authorized users. User access will be controlled according to their assigned roles through Role-Based Access Control (RBAC).

6. Analytics The system will provide basic analytics related to events and attendance, such as event participation and attendance records. These analytics will be intended for administrative monitoring and reporting.

7. Administrative Dashboard The Super Admin will have access to a dashboard that provides an overview of relevant event, attendance, user, and system information.

8. Audit Logs The system will maintain records of significant user activities, such as creating, updating, or deleting selected records. These logs will support accountability and monitoring of system activities.

9. Web-Based Platform The system will be developed as a web-based application that can be accessed through a compatible web browser. Users will need appropriate system credentials and permissions to access protected functions.

Boundaries To keep the project manageable and focused, the following boundaries will apply:

1. High School Scope Only The system is specifically designed for high school event management. It will not initially cover universities, colleges, elementary schools, or other educational institutions.

2. Web-Based System Only The project will be developed as a web-based application. A dedicated Android or iOS mobile application will not be included in the initial version.

3. No AI Features The system will not include artificial intelligence, machine learning, predictive analytics, AI-generated recommendations, or AI-based automation.

4. Limited User Roles The initial system will primarily support the defined user roles of Event Organizer and Super Admin. Additional roles may not be included unless required by the project.

5. Event Management Focus The system will focus on school event-related activities. It will not function as a complete School Information System or Student Information System.

6. No Academic Management The system will not manage student grades, subjects, examinations, class schedules, enrollment, or other academic records.

7. No Financial Management The system will not handle school accounting, payroll, tuition payments, event budgeting, or financial transactions.

8. Attendance is Event-Based Attendance functionality will be limited to participation in school events and will not replace the school's regular classroom attendance system.

9. No Online Payment System The system will not process online payments, ticket purchases, or financial transactions related to events.

10. Basic Analytics Only Analytics will be limited to information generated from the system's event and attendance records. Advanced predictive or AI-based analytics are outside the project's scope.

11. Dependent on User-Provided Information The accuracy of event schedules, attendance records, venue information, and staff assignments will depend on the information entered and maintained by authorized users.

| B. Proposed Features |  |  |
|---|---|---|
| List at least 8 major functional requirements/features. |  |  |
| # | Functional Requirement / Feature | Priority |
| 1. User Authentication (RBAC) | Allows authorized users to securely log in and provides access based on their assigned role. | High |
| 2 Account Management | Allows users to manage basic account information such as name, username, password, and profile details. | Medium |
| 3 Attendance Management | Allows authorized users to record, view, update, and monitor attendance for school events. | High |
| 4 Scheduling Management | Allows organizers to create and manage event dates, times, schedules, and identify possible schedule conflicts. | High |
| 5 Venue / Staff Management | Allows organizers to manage available venues and assign staff members to specific events. | Medium |
| 6 Analytics (Attendance, Event) | Provides basic summaries and statistics regarding event participation and attendance. | Medium |
| 7 Admin Dashboard | Provides the Super Admin with an overview of events, attendance, users, and other relevant system information. | High |
| 8 Audit Logs | Records important actions performed within the system for monitoring and accountability. | High |
| 9 User Management | Allows the Super Admin to create, update, deactivate, and manage authorized system users and their roles. | Medium |
| 10 Event Lists | Provides a centralized list of upcoming, ongoing, completed, and other school events with relevant event information. | Low |
| 11 Participant/Student Records Management | Allows authorized users to add, view, update, and manage participant (student) records used for attendance tracking. | Medium |
