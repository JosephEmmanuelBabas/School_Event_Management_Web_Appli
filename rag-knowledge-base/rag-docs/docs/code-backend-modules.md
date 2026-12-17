# Eventer Codebase – Backend Modules and Business Rules (what each service does)

This file explains, service by service, the business rules implemented in the Eventer Spring Boot backend (Group 2). Every write method is @Transactional and writes an audit_log row in the same transaction.

## Backend modules – Audit logging (AuditService)

AuditService.log(action, table, recordId) records Created, Updated or Deleted, together with the table name, the record id and the logged-in user's id. It uses `Propagation.MANDATORY`, so it must run inside the caller's transaction: the change and its audit row are saved together, or neither is. If no user is logged in, logging throws an error.

The audit log can be read by the Super Admin only, in pages of at most 100 rows. Audit rows do not store old and new values. Login and logout are not audited.

## Backend modules – Events (EventService)

- **Creating an event.** End time must be after start time, the date cannot be in the past, the venue must exist, and the venue must be free. A new event always starts as Upcoming, and the logged-in organizer is recorded as organizer_id.
- **Status changes** follow fixed transitions:
  - Upcoming → Ongoing or Cancelled
  - Ongoing → Completed or Cancelled
  - Completed and Cancelled are final.
- **Editing** is allowed only while the event is Upcoming or Ongoing. The date cannot be moved into the past. The new start and end times cannot leave existing schedule entries outside the event window.
- **Searching.** Events can be filtered by status, venue, date range and text. They can be sorted by date, name or status, and are paged (at most 100 per page).
- **Deleting.** An event with attendance records cannot be deleted, because the foreign key refuses it. The API answers 409 with "Cancel it instead". Its schedule entries and staff are deleted by cascade.

## Backend modules – Venue double-booking protection (three layers)

A venue cannot host two overlapping events on the same date. This is checked in three places:
1. **In the form** on the frontend.
2. **In EventService.ensureVenueFree**, which counts conflicting events before saving and returns 409 with "The venue is already booked for an overlapping time on that date".
3. **In the database**, through the exclusion constraint ex_event_venue_no_overlap. If two requests race past the service check at the same moment, the database refuses the second one, and the service reports the same 409 message.

Cancelled events do not block a venue. Back-to-back events (one ending at 11:00, the next starting at 11:00) are allowed.

## Backend modules – Schedules and staff assignments (ScheduleService, AssignmentService, EventLock)

- **Schedule entries (activities).** Each activity must fall within its event's start and end time, and its end must come after its start. Several activities in one event may overlap on purpose, for parallel workshops. The schedule list shows an informational "Overlaps another activity" label. This behavior was Midterm incident 5.
- **Staff assignments.** A staff member is stored by name and role, not as a user account. The status is Confirmed, Pending or Cancelled, and defaults to Pending.
- **EventLock.** The schedule and staff of a Completed or Cancelled event are frozen. Changing them returns 400: "The schedule and staff of a completed event cannot be changed."

## Backend modules – Participants and attendance (ParticipantService, AttendanceService)

- **Participants** are students, identified by a unique student number (case-insensitive uniqueness, at most 20 characters), with a first name, a last name and an optional free-text grade level. They can be searched by name or number and filtered by grade, with paging. A participant who has attendance records cannot be deleted.
- **Attendance** can be recorded or changed only while the event is **Ongoing or Completed**, not while it is Upcoming or Cancelled.
- Each student can have only one attendance record per event. The service checks for this, and the database UNIQUE (event_id, participant_id) constraint is the safety net. A duplicate returns 409.
- The status is Present, Late or Absent. Saving the same status again is not logged, because nothing changed.
- The per-event summary counts Present, Late, Absent and the total.

## Backend modules – Dashboard and reports (DashboardService, ReportService)

- **The Super Admin dashboard** shows:
  - event counts by status
  - user counts by status (Active, Inactive, Suspended)
  - venue and participant totals
  - attendance totals (Present, Late, Absent)
  - the next 5 upcoming events
  - the 5 most recent audit log entries
- **Attendance by event** report: it can be filtered by date range, venue and event status, and gives Present, Late, Absent, total and an attendance rate per event.
- **Attendance by grade level** report: grades are sorted numerically (9 before 10), and a blank grade is shown as "Unspecified".
- **Attendance rate** = (Present + Late) ÷ total recorded attendance × 100, rounded to one decimal place. It is not measured against an invited list.

## Backend modules – Venues, users and own account (VenueService, UserService, AccountService)

- **Venues.** The name is unique. Capacity must be positive. A venue still used by an event cannot be deleted (409).
- **Users** are managed by the Super Admin. See code-security-and-roles.md for the rules: no delete, no self role or status change, and at least one active Super Admin must remain.
- **Own account (AccountService).** Any logged-in user can update their first name, last name and email, and change their password. Changing the password requires the current password and the 10-character minimum, and the new password must differ from the old one.
