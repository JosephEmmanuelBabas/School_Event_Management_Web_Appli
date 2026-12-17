# Eventer Codebase – Security, Login, Roles and Account Rules

This file explains how Eventer (Group 2's High School Event Management System) handles login, sessions, CSRF, role checks and account rules. It is written from SecurityConfig.java and the classes in the security/ package.

## Security – Login and session

Login is session-based, using Spring Security form login, not JWT tokens:
- The frontend first calls `GET /api/auth/csrf` to get a CSRF token.
- It then posts the username and password as a normal form to `POST /api/auth/login`.
- On success the server returns 204 and sets a session cookie. The session times out after 30 minutes, and the cookie uses SameSite=Lax.
- `POST /api/auth/logout` ends the session.
- `GET /api/auth/me` returns the current user.

On any login failure the server returns 401 with one generic message: "Invalid username or password." This happens whether the user is unknown, the password is wrong or the account is inactive, so attackers cannot tell which usernames exist. (Midterm incident 6 proposed showing a clearer message only when the password is correct but the account is deactivated. That change is not implemented.)

Passwords are hashed with bcrypt (BCryptPasswordEncoder) and the hash is never returned by the API.

## Security – CSRF protection

CSRF protection is ON, which is the Spring default. Every POST, PUT, PATCH and DELETE must carry the CSRF token in a header. The frontend's `api/client.js` fetches the token once, attaches it to every write, and refetches it once and retries if a write comes back 403 (the token went stale). A new CSRF token is issued after login.

## Security – Role checks on the server (who can call what)

SecurityConfig enforces roles on every request. Spring role names are SUPER_ADMIN and EVENT_ORGANIZER.
- `/api/auth/csrf` and `/api/auth/login`: open to everyone.
- **Venues, events (including schedules, assignments and attendance under /api/events/...), and participants:** both roles can GET (read). Only EVENT_ORGANIZER can create, update or delete.
- **`/api/dashboard/**` and `/api/reports/**`:** SUPER_ADMIN only.
- **`/api/audit-logs/**`:** SUPER_ADMIN only, read-only.
- **`/api/users/**` (user management):** SUPER_ADMIN only.
- **`/api/account/**` (own profile and password):** any logged-in user.

Anonymous requests to protected URLs get a plain 401 rather than a redirect. A logged-in user with the wrong role gets 403. The React app hides buttons by role, but that is only a convenience: the server check is what enforces access.

## Security – ActiveAccountFilter (instant cut-off)

ActiveAccountFilter runs before every authorization decision. It reloads the logged-in account's status and role from the database. If the account is no longer Active, or its role has changed since login, the filter invalidates the session and returns 401. Deactivating a user therefore ends their access on their next click.

## Security – Password policy

PasswordPolicy requires at least 10 characters and at most 72 bytes, because bcrypt only uses the first 72 bytes. There are no complexity rules. Changing your own password requires the current password, and the new one must differ from it.

## Security – First accounts (AccountBootstrap)

There is no sample-data script. On application start, AccountBootstrap reads the `app.bootstrap.admin.*` and `app.bootstrap.organizer.*` settings from application-local.properties. It creates the first Super Admin (named "System Administrator") and the first Event Organizer, but only if no account with that role exists yet. A configured bootstrap password must be at least 10 characters. These first accounts are not audited, because nobody is logged in at start-up.

## Security – User management rules (UserService)

- Users are never deleted, only deactivated. Status can be Active, Inactive or Suspended. This keeps the audit log history valid. The database backs this up: event_app has no DELETE on user_account.
- Usernames and emails are unique case-insensitively. Usernames must match `^[A-Za-z0-9._-]{3,50}$`.
- Nobody can change their own role or account status, so an admin cannot lock themselves out.
- At least one active Super Admin must always remain.
- A Super Admin can reset another user's password. The reset does not end that user's open session, but deactivation does.
- Login lookup uses `findByUsernameIgnoreCase`, so "ADMIN" logs in as "admin". Midterm incident 4 proposed making login case-sensitive; this is not implemented yet.

## Security – Database-level least privilege

The app connects as event_app, never as a superuser and never as the schema owner. event_app cannot change the schema, cannot delete user accounts, and can only SELECT and INSERT on audit_log. The schema owner event_owner is used only by Flyway migrations.

The earlier planning document `docs/user_roles.md` (copied as repo-user-roles.md) names group roles app_admin_grp and app_runtime_grp. The implemented and documented setup in Activity 3 and in the code uses the two login roles event_owner and event_app instead.
