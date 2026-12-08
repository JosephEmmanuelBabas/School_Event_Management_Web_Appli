# Activity 6 (Backup, Restore and Recovery)

Source: Group 2 Activity 6.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 6 (Backup, Restore and Recovery) – X. Feedback to Owners

| Owning Group | Findings | Recommendations | Date Sent |
|---|---|---|---|
| Group 1 - DropBoxed: An Environmental Complaint | The backup restored all 8 tables and 59 complaint records cleanly without | 1. Automate daily backups using a scheduled task or cron job so backups | 11/06/26 |

| Application for Household Water Quality Monitoring in San Pedro | errors. Role permissions work as intended (dropboxed_report is strictly read-only), and foreign key constraints prevent accidental table deletion. However, backups are run manually, and database dumps do not include user accounts and passwords. | do not rely on manual execution. 2. Save global user roles separately (pg_dumpall --globals-only) to recreate login accounts quickly on a new system. 3. Set up continuous archiving (WAL archiving) to avoid losing up to 24 hours of complaint data between daily backups. |
|---|---|---|
| Group 11 - ReserveIT: Classroom and Material Reservation System | 1. A pg_dump -F c backup of ReserveIT (about 45 KB) restored into a separate test database with no errors. All 8 tables, their row counts, the table relationships and the table privileges came back correctly, and a deleted test row was recovered from a dump into a fresh database. 2. The Activity 4 permissions still worked after the restore (for example, the application account could not delete reservations and the report account could not | 1. Add a short Backup and restore section to the README with the pg_dump -F c and pg_restore commands, and say that the restore database must be empty because the dump creates the btree_gist extension. 2. Back up the roles separately with pg_dumpall --globals-only (or document re-running setup-roles first), so the grants can be applied when restoring on a new server. 3. Automate the backup with |

## Activity 6 (Backup, Restore and Recovery) – XI. AI Usage Declaration

| AI Tool | Task Performed | How the Output Was Validated |
|---|---|---|
| Google Gemini/Claude | Assisted in structuring section deliverables, generating backup and recovery CLI commands (pg_dump, pg_restore, certutil), formulating SQL queries for database inspection and troubleshooting, and guiding the integration of roles and access-control techniques from prior activities. | Executed and verified all suggested commands and SQL statements directly in Command Prompt and psql on local test databases (dropboxed_restore_test, dropboxed_recovery_test), confirming actual row counts, file hashes, and error behaviors before documenting the results. |
