# Activity 4 (Cross-Group Project Setup and Access Control)

Source: Group 2 Activity 4.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 4 (Cross-Group Project Setup and Access Control) – VI. Issues and Fixes

### Activity 4 (Cross-Group Project Setup and Access Control) – VI. Issues and Fixes – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| # | Unexpected Result | Cause | How It Was Corrected |
|---|---|---|---|
| 1 | psql returned Did not find any tables when running \dt inside dropboxed_db. | PostgreSQL defaults the search path to the public schema. Group 1 placed all 8 tables and sequences inside a custom schema named dropboxed, leaving public empty. | Qualified the command with the schema name (\dt dropboxed.*) or ran SET search_path TO dropboxed, public;. In access scripts, explicitly granted USAGE ON SCHEMA dropboxed |
| 2 | dropboxed_app returned ERROR: permission denied for sequence complaints_complain t_id_seq on INSERT. | In PostgreSQL, granting INSERT on a table with a generated serial primary key does not automatically grant | Executed GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA dropboxed TO |

## Activity 4 (Cross-Group Project Setup and Access Control) – VII. Feedback to Owners

| Owning Group | Setup Problems | Security Recommendations | Date Sent |
|---|---|---|---|
| Group 1 – DropBoxed | Undocumented Schema Scope in Setup: README.md and basic setup guides do not explicitly mention that tables are in the dropboxed schema rather than public | Undocumented Schema Scope in Setup: README.md and basic setup guides do not explicitly mention that tables are in the dropboxed schema rather than public | 11/6/26 |

## Activity 4 (Cross-Group Project Setup and Access Control) – VIII. AI Usage Declaration

| AI Tool | Task Performed | How the Output Was Validated |
|---|---|---|
| Google Gemini / Claude | Assisted in reviewing and evaluating access control plans by analyzing the target repository's documented user roles, privilege scripts, and permission structures, determining if the setup was sufficient for subsequent administrative tasks. | Assisted in reviewing and evaluating access control plans by analyzing the target repository's documented user roles, privilege scripts, and permission structures, determining if the setup was sufficient for subsequent administrative tasks. |
