# Eventer Codebase – Frontend (React) Pages and Behavior

This file describes the React frontend of Group 2's Eventer (High School Event Management System), page by page. The frontend lives in `frontend/src`, uses React 19, React Router and Vite, and talks to the backend only through `api/client.js`.

## Frontend – Structure and shared pieces

- **App.jsx** defines the routes. Every page except /login sits behind RequireAuth, which requires a logged-in user. The Super Admin pages are behind RequireAuth with roles=['Super Admin']. The server enforces the same rules.
- **auth/**: AuthProvider keeps the current user. It loads the user from /api/auth/me, and logs out locally when any request returns 401.
- **api/client.js**: the single HTTP layer. It handles the CSRF token (fetched once, then retried once on 403), JSON bodies, errors and field errors, and paged lists, where the total count comes from the X-Total-Count response header.
- **components/**: AppLayout (navigation by role and a small-screen layout), DataTable, Pagination, Modal, ConfirmDialog, Field, StatusBadge, and toast notifications.
- **hooks/**: useApiList, useApiPage and useApiResource, for loading data.

## Frontend – Pages for both roles

- **Login (/login)**: "Eventer: School Event Management" login form.
- **Home (/)**: a role-based home with Quick links, "Happening now" (ongoing events), "Coming up" (upcoming events) and "Needs attention" (for example, events still marked Upcoming after their date has passed, because status is set by hand).
- **Events (/events)**: an event list with filters (status, venue, date range, search), sorting and paging. Event Organizers can create and edit events (name, venue, date, start and end time, description), change an event's status through the Change event status dialog, and delete events after a confirmation.
- **Event detail (/events/:eventId)**: the event's details plus three sections:
  - **Schedule**: activities with start and end times; add, edit and delete.
  - **Staff**: name, role and status (Confirmed, Pending or Cancelled).
  - **Attendance**: record attendance (Present, Late or Absent), change it, and an attendance summary.
- **Venues (/venues)**: list, create, edit and delete venues (venue name, location, capacity).
- **Participants (/participants)**: a student list with server-side paging and search. Organizers can add, edit and delete students (student number, first name, last name, grade level).
- **My account (/account)**: edit your own profile (first name, last name, email) and change your password (current password, new password, confirm).

Read-only users (the Super Admin, on events, venues and participants) see the lists without the create, edit and delete buttons.

## Frontend – Super Admin only pages

- **Dashboard (/dashboard)**: tiles for Events, Active users, Venues, Participants and Attendance records; events by status; the next upcoming events; and recent activity from the audit log.
- **Reports (/reports)**: attendance reports with filters, in two tables: "Attendance by event" and "Attendance by grade level".
- **Users (/users)**: a user list with filters. Create a user (username, password, confirm password, first name, last name, email, role, account status), edit a user, and reset a user's password. The page explains that accounts are never deleted, only deactivated, so the audit log always stays complete. A deactivated user is signed out on their next click.
- **Audit log (/audit)**: a paged, read-only list of who created, updated or deleted which record, and when.

Any unknown path shows "Page not found".
