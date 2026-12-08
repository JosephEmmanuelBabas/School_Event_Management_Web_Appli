# Activity 5 (Database Monitoring, Maintenance and Performance)

Source: Group 2 Activity 5.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 5 (Database Monitoring, Maintenance and Performance) – IX. Feedback to Owners

| Owning Group | Findings | Recommendations | Date Sent |
|---|---|---|---|
| Group 1 - DropBoxed: An Environmental Complaint Application for Household Water Quality Monitoring in San Pedro | 1. Tables are placed in schema dropboxed, leaving default \dt empty. 2. src/db/pool.js connects as superuser postgres. 3. status column lacks indexing. | 1. Add SET search_path TO dropboxed, public; to README.md. 2. Change connection pool user to dropboxed_app. 3. Add CREATE INDEX idx_complaints_statu s ON dropboxed.complaint s(status); in 01_schema.sql. | 11/6/26 |
| Group 11 - ReserveIT: Classroom and Material Reservation System | 1. roles_setup.sql revokes PUBLIC's CONNECT only on the ReserveIT database. On a fresh cluster, any login role | 1. Add these lines to roles_setup.sql (they are cluster-wide, so mention that in the README): REVOKE | 11/08/2026 |

## Activity 5 (Database Monitoring, Maintenance and Performance) – X. AI Usage Declaration

| AI Tool | Task Performed | How the Output Was Validated |
|---|---|---|
| Google Gemini/ Claude | Assisted in designing database health check workflows, drafting administrative maintenance | Executed all recommended diagnostic queries and maintenance procedures in PostgreSQL (psql) across the |
