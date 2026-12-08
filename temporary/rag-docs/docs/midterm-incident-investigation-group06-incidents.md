# Midterm Examination (Integrated Database Administration Challenge)

Source: Group 2 Midterms.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

Status note (added 2026-12-08 from a check of the repository): the fixes below are the corrective actions proposed in the Midterm. They are not yet in the Eventer code. Login is still case-insensitive, grade_level is still free text, there is no student number format rule, and no trigger migration exists yet (only V1–V3).

## Midterm Examination (Integrated Database Administration Challenge) – IV. Incident Investigation per Incident (Owner Role)

Systematic 8-step investigation for each of the five incidents designed by Group 6.Incident 1: Student number format not enforced

| Step | Findings |
|---|---|
| 1. Identify | Add participant accepted a student number with letters only or in the wrong format. |
| 2. Reproduce | Submit the form with ABCDEF. Result: [Accepted] |
| 3. Gather evidence | Form, API and DB checks cover only presence, max 20 characters and uniqueness. Screenshot: |
| 4. Scope | participant.student_number, the form, the API validation and attendance data. |
| 5. Root cause | No format rule was ever defined, so none was enforced at any layer. |
| 6. Fix | Define one documented format, then enforce it in the form, the API and a DB CHECK. |
| 7. Verify | See Section VI. |
| 8. Prevent | Put every format rule in the data dictionary before coding. |

Incident 2: Grade level accepts invalid values

| Step | Findings |
|---|---|
| 1. Identify | A participant was saved with a grade level that doesn’t match the school’s grades. |
| 2. Reproduce | Insert grade_level = 'xyz'. Result: [Accepted ‘xyz’ ] |
| 3. Gather evidence | The column is VARCHAR(10) with no allowed-values rule. Screenshot: |
| 4. Scope | participant.grade_level and the Add/Edit forms. |
| 5. Root cause | Free text was allowed at every layer. |
| 6. Fix | Dropdown in the form, API validation, and a CHECK constraint listing the school’s grades. |
| 7. Verify | See Section VI. |
| 8. Prevent | Use fixed lists for every status or category column. |

Incident 3: Event start time in the past on the current date

| Step | Findings |
|---|---|
| 1. Identify | An event for today was accepted with a start time that had already passed. |
| 2. Reproduce | Create an event today with a start time earlier than now. Result: [Create Event Successfully even it is starting earlier the time. ] |
| 3. Gather evidence | Only the date was compared, in the API and the form. Screenshot: |
| 4. Scope | Event create and edit validation. |
| 5. Root cause | A date-only comparison. |
| 6. Fix | If the date is today, start time must not be earlier than now. Check on create, and on edit when date or start time changes. |
| 7. Verify | See Section VI. |
| 8. Prevent | Use one explicit time zone (Asia/Manila) for all “now” comparisons. |

Incident 4: Login accepts uppercase usernames

| Step | Findings |
|---|---|
| 1. Identify | ADMIN logged in as admin. |
| 2. Reproduce | Log in with an uppercase username. Result: [Login Success] |
| 3. Gather evidence | Login used case-insensitive matching, and a unique index exists on lower(username). |
| 4. Scope | Authentication logic and user_account.username. |
| 5. Root cause | The ignoreCase lookup. |
| 6. Fix | Make authentication strictly case-sensitive. Keep the lower(username) unique index, which also blocks look-alike duplicate accounts. |
| 7. Verify | See Section VI. |
| 8. Prevent | Document the username format as lowercase. |

Incident 5: Overlapping activity schedules saved despite an overlap warning (Partly accepted)

| Step | Findings |
|---|---|
| 1. Identify | Two activities with overlapping times were saved, and the screen showed “Overlaps another activity”. |
| 2. Reproduce | Add two activities in one event with overlapping times and save both. Result: [It Accepted and show Overlapping badge ] |
| 3. Gather evidence | The label appears after saving, with no confirmation step before. Screenshot: |
| 4. Scope | The activity form and the label in the schedule list. No schema change. |
| 5. Root cause | Overlap within one event is allowed by design (parallel workshops). The label is informational, so it reads like an ignored warning. Only venue overlap between events is blocked. |
| 6. Fix | Warn in the form before saving and ask for confirmation. Reword the label to “Runs in parallel with another activity”. |
| 7. Verify | See Section VI. |
| 8. Prevent | Label rules as “blocked” or “allowed with notice” in the business rules, and put warnings before the save. |

Incident 6: Deactivated account login shows a misleading error (Partly accepted)

| Step | Findings |
|---|---|
| 1. Identify | A deactivated user saw “Invalid Password or Username”. |
| 2. Reproduce | Deactivate a test user, then log in with the correct credentials. Result: [ Show “Invalid Password or Username” ] even it is deactivated |
| 3. Gather evidence | The login failure handler returns one message for every failure. |
| 4. Scope | The authentication failure handler and user_account.account_status. |
| 5. Root cause | The generic message is deliberate, to avoid revealing which usernames exist or are deactivated. But a user with the correct password gets no explanation. |
| 6. Fix | Only when the username and password are both correct and the account is deactivated, show “This account has been deactivated. Contact an administrator.” Keep the generic message in every other case. |
| 7. Verify | See Section VI. |
| 8. Prevent | Document which messages are intentionally generic and why. |

Incident 7: Notification does not refresh after event date and venue change (Could not reproduce)

| Step | Findings |
|---|---|
| 1. Identify | The reporter saw old same-day event information after editing the date and venue. |
| 2. Reproduce | Edit an event’s date and venue, then check the toast, Home and Dashboard. Result: [ ] (the reporter’s exact steps are still needed) |
| 3. Gather evidence | The app has no same-day notification. Toasts show only the event name. Lists reload when the page is opened. |
| 4. Scope | The Home and Dashboard lists when left open. |
| 5. Root cause | Not confirmed as described. The closest behavior is that open Home and Dashboard lists do not refresh. |
| 6. Fix | Request the exact steps and screen from Group 6. As an improvement, refresh the lists when the tab regains focus and on a timer. |
| 7. Verify | See Section VI. |
| 8. Prevent | Bug reports should include steps, the screen, and expected versus actual behavior. |

Incident 8: Schedule rows allowed outside the parent event’s time range

| Step | Findings |
|---|---|
| 1. Identify | A direct insert saved an activity outside its event’s times. |
| 2. Reproduce | Insert into event_schedule with the application database account. Result: [INSERT 1] |
| 3. Gather evidence | The rule existed only in application code. The runtime account can insert and update schedule rows and update event times. |
| 4. Scope | event_schedule, event, and the runtime account’s privileges. |
| 5. Root cause | No cross-table constraint exists in the database. A CHECK can’t compare two tables. |
| 6. Fix | A new migration adds triggers that reject schedule rows outside the event’s times and reject shrinking event times past existing schedules. |
| 7. Verify | See Section VI. |
| 8. Prevent | Enforce cross-table rules in the database, not only in the app. |
