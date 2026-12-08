# Activity 5 (Database Monitoring, Maintenance and Performance)

Source: Group 2 Activity 5.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM dropboxed.complaints WHERE status = 'Pending'; | Executed a Sequential Scan (Seq Scan) in 0.269 ms across 2 buffer hits. It evaluated all 59 rows, returning 4 matches and filtering out 55. A sequential scan is the fastest path here because reading 2 cached pages sequentially in RAM avoids the overhead of an index lookup. | Optimal for the current 59-row prototype. Once data scales to thousands of complaints in production, add a B-tree index (CREATE INDEX idx_complaints_status ON dropboxed.complaints(status) ;) to convert this to an Index Scan and avoid full-table scans. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN ANALYZE SELECT * FROM appointment WHERE | The query planner executed a Sequential Scan (Seq Scan), meaning it checked every | I recommend creating a B-Tree index on the appointment_date column to |
| appointment_date = CURRENT_DATE; | single row in the appointment table top-to-bottom to find today's dates. While acceptable for a small amount of test data, this will cause significant slow-downs as the veterinary clinic adds thousands of records over time. | change the execution plan from a slow Sequential Scan to a fast Index Scan. The command to fix this is: CREATE INDEX idx_appointment_date ON appointment(appointment_dat e);. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 4 – HealthBridge Clinic Management System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM appointments WHERE status = 'Scheduled'; | Executed a Sequential Scan in 0.332 ms with 1 buffer hit. It evaluated all 2 rows and returned 2 matches, with none filtered out. A sequential scan is the fastest path here because the whole table fits in a single cached page, so an index lookup would only add overhead. | Optimal for the current 2-row prototype. Once appointments grow to thousands of rows, add a B-tree index (CREATE INDEX idx_appointments_status ON appointments(status);) so status lookups, such as the staff queue, can use an Index Scan instead of reading the whole table. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM shioricafe_schema.menu_ite m WHERE stock_status = 'In Stock'; | Executed a Sequential Scan in 0.153 ms with 1 buffer hit. It evaluated the single row in the table and returned 1 match, with none filtered out. A sequential scan is the fastest path here because the whole table fits in one cached page, so an index lookup would only add overhead. | Optimal for the current small menu. Once the menu grows to hundreds of items, add a B-tree index (CREATE INDEX idx_menu_item_stock_status ON shioricafe_schema.menu_ite m(stock_status);) so the ordering page can find available items with an Index Scan instead of reading the whole table. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 6 – Car Rental Management System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN ANALYZE SELECT * FROM appointment WHERE appointment_date = CURRENT_DATE; | The query planner executed a Sequential Scan (Seq Scan), meaning it checked every single row in the appointment table top-to-bottom to find today's dates. While acceptable for a small amount of test data, this will cause significant slow-downs as the veterinary clinic adds thousands of records over time. | I recommend creating a B-Tree index on the appointment_date column to change the execution plan from a slow Sequential Scan to a fast Index Scan. The command to fix this is: CREATE INDEX idx_appointment_date ON appointment(appointment_dat e);. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 7 – Applicant Management System (AMS)

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN ANALYZE SELECT * FROM application WHERE status_id = 1; | The database performed a Sequential Scan (Seq Scan) because the table is extremely small (12 rows). Even though an index (idx_application_status) exists, Postgres intelligently ignored it because scanning a tiny table directly is faster than reading the index first. | No immediate action needed. The index is already present and will be utilized automatically once the application table grows to thousands of records. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 8 – Catering Management System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN ANALYZE SELECT * FROM reservation WHERE event_date = CURRENT_DATE; | The query planner executed a Sequential Scan (Seq Scan), meaning it checked every row in the reservation table to find events happening today. This is acceptable for the small amount of test data, because the table fits in a single page. It will slow down as the catering business accumulates hundreds or thousands of reservations over the years, since the schema has no index on event_date. | I recommend creating a B-Tree index on the event_date column so the planner can switch from a Sequential Scan to an Index Scan (or Bitmap Index Scan) when filtering by date. The command is: CREATE INDEX idx_reservation_event_date ON reservation(event_date); |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 9 – Batumbakal Gym Membership Management System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM memberships WHERE status = 'Active'; | Executed a Sequential Scan in 0.017 ms with 1 buffer hit. It evaluated all 5 rows, returning 4 matches and filtering out 1. A sequential scan is the fastest path here because the whole table fits in a single cached page, so an index lookup would only add overhead. | Optimal for the current 5-row prototype. The table already has a partial index (unique_active_membership on member_id WHERE status = 'Active'), which the planner can use for Active lookups once the table grows to thousands of rows. No new index is needed now. If reports on expiring memberships become slow, add a B-tree index on end_date. |
| Execution Plan |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 10 – UniSync

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| SELECT * FROM event_schedule WHERE venue_id = 1 AND event_date = '2026-10-17'; | Scan Type: Index Scan | None. The query is highly optimized. The owning group successfully anticipated this lookup pattern and created the necessary composite index. |
| Execution Plan Interpretation: The execution plan correctly utilized the idx_schedule_date_venue composite index created in init.sql. Instead of scanning the entire table sequentially, the database quickly pinpointed the exact schedule row. |  |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – VI. Query Performance Analysis – Group 11 – ReserveIT: Classroom and Material Reservation System

| Query Analyzed | Interpretation | Justified Recommendation |
|---|---|---|
| EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM reservation WHERE status = 'PENDING'; | The planner executed a Sequential Scan (Seq Scan) in 0.022 ms with a total execution time of 0.037 ms. It checked all 9 rows of the reservation table, returned 2 matches and filtered out 7, using a single buffer hit. A sequential scan is the fastest path here because the whole table fits in one cached page, so reading it directly avoids the overhead of using an index. The schema already has idx_reservation_status on this column, but the planner correctly ignores it at this small size. | No new index is needed. The existing idx_reservation_status index will be used automatically once the table grows enough for it to be cheaper than scanning every row. Keep planner statistics current by running ANALYZE reservation; after any large data load, and re-run this EXPLAIN when the table passes about 1,000 reservations to confirm the planner switches to an Index Scan or Bitmap Index Scan. |
| Execution Plan |  |  |
