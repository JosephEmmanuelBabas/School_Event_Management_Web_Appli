# Midterm Examination (Integrated Database Administration Challenge)

Source: Group 2 Midterms.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Midterm Examination (Integrated Database Administration Challenge) – VIII. Designer Review (Designer Role)

| Incident ID | Incident Area | Owner Group (Group 9) Result | Designer Comments (Group 2 Evaluation) |
|---|---|---|---|
| G09-INC1 | Roles & Privileges | Waiting for response | Waiting for response |
| G09-INC2 | Configuration & Connection | Waiting for response | Waiting for response |
| G09-INC3 | Performance & Maintenance | Waiting for response | Waiting for response |
| G09-INC4 | Backup & Recovery | Waiting for response | Waiting for response |
| G09-INC5 | Sequence Limit / Integer Overflow | Waiting for response | Waiting for response |

## Midterm Examination (Integrated Database Administration Challenge) – IX. Feedback to Project Owners (Designer Role)

To: Group 9 (Batumbakal Gym Development Team) From: Group 2 (Eventer) We appreciate your team’s efforts in developing a well-organized application with a clear and consistent entity-relationship model. However, during our detailed review of the repository’s architecture and security, we identified several critical infrastructure vulnerabilities that need to be addressed before the application can be deployed to production.

1. Database Connection Security (PUBLIC Role Exposure): Your newly initialized database (grp99_gymdb) retains the PostgreSQL default behavior of allowing CONNECT access to the PUBLIC pseudo-role. We highly recommend running REVOKE CONNECT ON DATABASE grp99_gymdb FROM PUBLIC; and explicitly granting access only to your authorized runtime group to prevent connection-exhaustion (DoS) attacks.

2. Sequence Manipulation Vulnerability: Your runtime application role (gym_app) was granted UPDATE privileges on all sequences. This allows the application to maliciously or accidentally execute setval(), pushing primary keys to their 32-bit integer limit and crashing the system. Limit your runtime roles to USAGE and SELECT on sequences.

3. Unrestricted Destructive Privileges: The gym_app role currently holds unconstrained DELETE privileges across all tables. We recommend implementing soft-deletes (e.g., is_active boolean columns) or applying Row-Level Security (RLS) policies to prevent accidental mass-data deletion if the application is compromised.

4. Hardcoded Application Secrets: While you provided an excellent .env.example file, your Spring Boot application.properties file bypasses it by hardcoding the database URL and credentials. Update your properties file to leverage environment variable injection (e.g., spring.datasource.url=${DB_URL}).

5. Missing Foreign Key Indexes: We noticed a lack of explicit B-Tree indexes on your foreign key columns (such as member_id in attendance). Adding these indexes will significantly optimize your query performance as your gym's historical data grows.

## Midterm Examination (Integrated Database Administration Challenge) – X. Contribution Record

| Member | Assigned Role | Midterm Contributions (Designer & Owner Roles) |
|---|---|---|
| Manzon, Mark Anthony D. | Project Manager | Managed the overall assessment timeline and coordinated Google Sheets tracker updates. Oversaw the alignment of the 5 designed incidents against midterm guidelines and finalized the executive summaries for the PDF report. |
| Magluyan, Allen Adrian A. | Frontend Developer | Analyzed Group 9’s repository structure, identifying the configuration flaws within the Spring Boot application.properties vs .env.example. Mapped out the public incident design sheets and symptoms. |
| Babas, Joseph Emmanuel V. | Backend Developer / DBA | Led the database review of Group 9 and developed scripts to simulate and resolve database issues, such as too many active connections and sequence number overflow. Led Group 6’s incident investigation, identified possible causes, and developed SQL solutions to address the issues while serving as team owner. |
| Lumayno, James David L. | Quality Assurance | Executed isolated testing of the Designer fault and reset scripts on a local disposable database. Ensured all injected faults safely reproduced the intended symptoms without causing irreversible data corruption. |
| Manaloto, Neil Emmiel F. | Technical Documentation | Authored and compiled the Flaw Register, Incident Register, and troubleshooting plans. Structured the final Midterm PDF report, ensuring all evidence, logs, and root-cause analyses were documented professionally and clearly. |
