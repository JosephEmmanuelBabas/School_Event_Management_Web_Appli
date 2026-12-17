# Group 2 Project Timeline – Eventer (HSEMS), from Activity 2 to the Final Exam

This file lists the order of Group 2's Database Administration project work and the dates found as evidence in the documents and the Git history. Where no official due date was documented, the date shown is the date of the work's evidence (commits, logs, backup timestamps), not a deadline.

## Timeline – Order of the project phases

1. **Activity 2: Database Setup & Application Database Blueprint.** Planning stage: PostgreSQL setup and verification, the application proposal (High School Event Management System), requirements, business rules, ERD, relational schema, data dictionary, normalization, integrity constraints, system architecture, the PostgreSQL database plan and the database handoff sheet. The course's project flow was: PostgreSQL Setup → Requirements → Business Rules → ERD → Relational Schema → Normalization → Constraints → Architecture → Database Plan → Handoff.
2. **Activity 3: Progress Documentation.** Group 2 built and documented the working Eventer application, and tested the setups of the other groups' projects.
3. **Activity 4: Cross-Group Project Setup and Access Control.** Group 2 set up other groups' projects and wrote least-privilege access-control scripts (roles, grants, verification) for them.
4. **Activity 5: Database Monitoring, Maintenance and Performance.** Health checks, log review, VACUUM/ANALYZE maintenance and EXPLAIN ANALYZE query analysis on other groups' databases.
5. **Activity 6: Backup, Restore and Recovery.** pg_dump custom-format backups, restore tests into separate databases, access-control checks after restore, and a simulated accidental-deletion recovery for each group.
6. **Midterm Examination: Integrated Database Administration Challenge.** As Designer, Group 2 reviewed flaws in and designed incidents for Group 9's Batumbakal Gym. As Owner, Group 2 investigated eight incidents that Group 6 designed against Eventer.
7. **Final Exam preparation: Local RAG Agent with Ollama.** A RAG chatbot over the project's knowledge, using llama3.1:8b (chat) and nomic-embed-text (embeddings). The class demonstration was on Saturday, December 5, 2026.

## Timeline – Eventer development log (Activity 3 and Git history)

| Date | Milestone | By |
|---|---|---|
| Oct 20, 2026 | Group repository created; all members added as collaborators | Joseph Babas |
| Oct 21, 2026 | Initial setup of the backend pushed (V1.2) | Joseph Babas |
| Oct 24, 2026 | Backend logic for events, users and venues (V1.3) | Joseph Babas |
| Oct 26, 2026 | Backend for schedules, staff, participants, attendance, dashboard and reports (V1.4, V1.4.1) | Joseph Babas |
| Oct 27, 2026 | Backend finished (V1.5) | Joseph Babas |
| Oct 29, 2026 | React frontend: login, session handling, protected routes, shared UI components, Venues and Participants pages | Joseph Babas |
| Nov 1, 2026 | Events page, event detail page (schedule, staff, attendance), Super Admin dashboard and attendance reports | Joseph Babas |
| Nov 2, 2026 | User management, My Account and the audit log viewer | Joseph Babas |
| Nov 3, 2026 | Role-based Home page, small-screen layout; README, API reference, database setup script, testing and limitations docs | Joseph Babas |
| Nov 4, 2026 | User roles document added | Lemaoo (GitHub account) |
| Nov 5, 2026 | README revisions | Joseph Babas |
| Nov 7–10, 2026 | Activities and db-access-control folder (cross-group access-control scripts) added and updated | Joseph Babas, Mark Anthony Manzon |
| Dec 8, 2026 | Activity PDFs added to the repository as source material for the RAG chatbot | Mark Anthony Manzon |

## Timeline – Dates found in the cross-group activities

- **Activity 3 cross-group verification.** Group 2 tested the other groups' setups on November 5–6, 2026: Groups 3, 9, 10 and 11 on Nov 5; Groups 1, 4, 5, 6 and 8 on Nov 6. Group 7's setup failed.
- **Activity 5 monitoring.** The server log evidence for Group 1 is timestamped November 6, 2026. Feedback to project owners is dated November 8, 2026.
- **Activity 6 backups.** The backup files for the other groups were created between November 7 and November 9, 2026, according to the timestamps in the backup creation evidence.
- **Midterm.** The document carries no explicit date. It came after Activity 6 and before the December 5, 2026 RAG class.
