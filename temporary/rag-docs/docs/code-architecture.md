# Eventer Codebase – Architecture (how the system is built)

This file explains, in prose, how Group 2's Eventer (High School Event Management System) codebase is organized. It is written from the actual source code in the repository (checked 2026-12-08).

## Code architecture – The three parts and how they talk

Eventer has three parts:

1. **React frontend** (folder `frontend/`, React 19 + Vite, port 5173). This is what the user sees in the browser.
2. **Spring Boot REST API** (folder `school_event_management/`, Java 25, Spring Boot 4.1, port 8080). It holds all business rules and security checks.
3. **PostgreSQL 18 database** `grp02_event_management_db`, schema `school_event_management_db`.

The browser never talks to PostgreSQL directly. In development, Vite proxies every `/api/*` request to `http://localhost:8080`. The browser therefore sees one origin, and the session cookie works without CORS configuration. The backend connects to PostgreSQL over JDBC as the limited user `event_app`.

## Code architecture – Backend layers (controller → service → repository)

The backend follows a classic layered design inside the package `com.school_event.school_event_management`:
- **controller/**: REST endpoints under `/api/...`. Controllers translate HTTP into service calls and return DTOs: AuthController, EventController, ScheduleController, AssignmentController, AttendanceController, ParticipantController, VenueController, UserController, AccountController, DashboardController, ReportController and AuditLogController.
- **service/**: the business rules, one service per area. Every write runs in a `@Transactional` method: EventService, ScheduleService, AssignmentService, AttendanceService, ParticipantService, VenueService, UserService, AccountService, DashboardService and ReportService.
- **repository/**: Spring Data JPA repositories, including custom JPQL queries for search, paging, venue-conflict counting and reports.
- **entity/**: the JPA entities mapping the 9 tables: Role, userAccount, Venue, Participant, Event, EventSchedule, EventAssignment, Attendance and AuditLog.
- **dto/**: request and response records. Entities are never returned directly, and password hashes are never sent to the client.
- **audit/**: AuditService and AuditAction (Created, Updated, Deleted).
- **security/**: login user lookup, the active-account filter, the password policy and the first-account bootstrap.
- **exception/**: GlobalExceptionHandler turns exceptions into clean JSON errors.

## Code architecture – Error handling (HTTP status codes)

GlobalExceptionHandler maps errors to consistent JSON responses (status, error, message, and field errors for validation):
- ResourceNotFoundException → **404 Not Found**
- DuplicateResourceException → **409 Conflict** (duplicate names, venue double-booking, records still in use)
- Bean validation failures → **400 Bad Request**, with a per-field error map
- Unreadable or malformed JSON body → **400**
- InvalidRequestException (business-rule violations) → **400**
- DataIntegrityViolationException (the database refused a change) → **409**, as a safety net

No stack traces are returned to the client. Not logged in gives 401; logged in but wrong role gives 403.

## Code architecture – Configuration and the "schema only through Flyway" rule

`application.properties` (committed, no secrets) holds these settings:
- The runtime connection uses the user `event_app`.
- Flyway migrations run as `event_owner` on the schema `school_event_management_db`.
- `spring.jpa.hibernate.ddl-auto=validate`: Hibernate is never allowed to change the schema. Flyway is the only thing that does.
- The session times out after 30 minutes, and the session cookie uses SameSite=Lax.

Passwords live only in `application-local.properties`, which Git ignores. It holds the two database passwords and the `app.bootstrap.*` values used to create the first Super Admin and Event Organizer.

## Code architecture – How to run the project

1. Run `docs/database-setup.sql` once as the postgres superuser. It creates the database, the schema, the btree_gist extension and the two login roles.
2. Copy `application-local.properties.example` to `application-local.properties` and fill in the passwords.
3. Backend: `cd school_event_management`, then `.\mvnw.cmd spring-boot:run` on Windows (or `./mvnw spring-boot:run`). Flyway applies migrations V1–V3 automatically on first start.
4. Frontend: `cd frontend`, then `npm install` once, then `npm run dev`. Open http://localhost:5173.

The Maven wrapper is inside the `school_event_management` folder, not the repository root.

## Code architecture – Tests

The backend has unit tests under `school_event_management/src/test/java`, one per service: AuditServiceTest, AssignmentServiceTest, AttendanceServiceTest, DashboardServiceTest, EventServiceTest, ParticipantServiceTest, ReportServiceTest, ScheduleServiceTest, UserServiceTest and VenueServiceTest. There is also SchoolEventManagementApplicationTests (the start-up test).

`docs/testing.md` (copied as repo-testing.md) lists six layers of testing and their results:
1. database constraint tests
2. backend unit tests
3. the start-up test
4. an end-to-end API script
5. frontend build and lint
6. manual screen checks
