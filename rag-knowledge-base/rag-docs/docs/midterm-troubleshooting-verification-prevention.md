# Midterm Examination (Integrated Database Administration Challenge)

Source: Group 2 Midterms.pdf (Group 2, BSIT 3-2, PUP San Pedro â€“ Eventer: High School Event Management System).

## Midterm Examination (Integrated Database Administration Challenge) â€“ V. Troubleshooting Plans and Corrective Actions (Owner Role)

| # | Immediate action | Permanent corrective action | Layers changed |
|---|---|---|---|
| 1 | Find existing bad rows with a query | Format CHECK plus API and form validation | DB, API, form |
| 2 | Find rows outside the allowed grades | Dropdown, API validation, CHECK | DB, API, form |
| 3 | Review today’s events already saved | Time comparison on create and edit | API, form |
| 4 | Check for existing accounts that differ only by case | Case-sensitive authentication | API |
| 5 | Confirm the overlap is intended behavior | Confirmation dialog before saving, label reworded | Form |
| 6 | Check how the login handler classifies failures | Distinct message only when credentials are valid and the account is deactivated | API, form |
| 7 | Ask Group 6 for exact steps | Refresh on tab focus and on a timer | Frontend |
| 8 | Query for schedules outside event times | Two triggers, in a new migration | DBA |

## Midterm Examination (Integrated Database Administration Challenge) â€“ VI. Verification and Privilege (Owner Role)

Verification. Each test should be a negative test that must fail, plus one valid case that must succeed. Paste the actual error in each

-- Incident 1 / 2: expect check_violation (SQLSTATE 23514) INSERT INTO school_event_management_db.participant (student_number, first_name, last_name, grade_level) VALUES ('ABCDEF', 'Test', 'User', 'xyz'); -- Result: [ INSERT 0 1]

-- Incident 5: expect the trigger's exception message INSERT INTO school_event_management_db.event_schedule (event_id, activity_name, start_time, end_time) VALUES (1, 'Test', '23:00', '23:59'); -- use a time outside event 1; Result: [ERROR: insert or update on table "event_schedule" violates foreign key constraint "event_schedule_event_id_fkey" DETAIL: Key (event_id)=(1) is not present in table "event". ] Incident 3 and Incident 4 are tested through the application: a past-time event (expect a rejection message) and an uppercase login (expect failure).

Privilege. Incident 5 is also a privilege finding. Verify the runtime account:

SELECT grantee, table_name, privilege_type FROM information_schema.role_table_grants WHERE table_schema = 'school_event_management_db' AND grantee = 'event_app';

-- Result:

● Incident 6: Save two overlapping activities. Expect a confirmation prompt before saving.

Cancel and confirm that nothing is saved, then confirm that it saves. Check that the label now reads “Runs in parallel with another activity”.

● Incident 7: Run four logins and record each message:

○ Deactivated user with the correct password: expect “This account has been deactivated…”.

○ Deactivated user with a wrong password: expect the generic message.

○ Unknown username: expect the generic message.

○ Active user with a wrong password: expect the generic message.

● Incident 8: Open the Dashboard in one tab and edit an event in another. Switch back and confirm the list updates on focus. Wait for the timer interval and confirm it updates again.

● Privilege: Incidents 6 to 8 need no new grants.

## Midterm Examination (Integrated Database Administration Challenge) â€“ VII. Prevention and Escalation (Owner Role)

Prevention ● Rules written in the data dictionary first, then enforced in the form, API and database.

● A review checklist for every new column: format, allowed values, nullability, cross-table dependency.

● Migration tests that attempt invalid inserts.

● Least-privilege runtime account, kept separate from the migration owner.

Escalation ● Level 1: the group developer fixes validation and data issues.

● Level 2: the database owner (Babas) handles constraints, triggers and privileges.

● Level 3: the instructor, for design conflicts such as changing a documented business rule.

● Escalate immediately if audit data is affected or if a privilege is found to be broader than documented.

● Incident 7 is a security trade-off. The message reveals deactivation only to someone who already knows the correct password, so it does not help username enumeration. Escalate to the instructor if the group wants to change that policy.

● Incident 8: if Group 6 cannot supply reproduction steps, record it as “not reproducible” with your evidence, and keep the refresh as an improvement.
