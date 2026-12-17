# Activity 6 (Backup, Restore and Recovery)

Source: Group 2 Activity 6.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation

| Step / Time | Action | State / Result |
|---|---|---|
### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro Incident Scope: A disposable test record (title = 'ZZ_A6_TEST_COMPLAINT') was inserted into the dropboxed.complaints table of the test database (dropboxed_restore_test) and then deleted to simulate accidental data loss. The simulation was contained entirely within the disposable test environment; the live database (dropboxed_db) and original backup file remained untouched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Create Test Record: Baseline count verified, then inserted test row: INSERT INTO dropboxed.complaints (user_id, category_id, location_id, description, status) VALUES (1, 1, 1, 'ZZ_A6_TEST_COMPLAIN T: Activity 6 disposable test record', 'Pending'); | BEFORE STATE: 1 row inserted (complaint_id = 61, status = Pending). Total complaint count increased from 60 to 61. |
| 2 | Take Pre-Incident Backup: Created logical custom archive and verified file checksum: pg_dump -U postgres -F c -d dropboxed_restore_test -f "C:\dropboxed_backups\drop boxed_incident_test.dump" certutil -hashfile "C:\dropboxed_backups\drop boxed_incident_test.dump" SHA256 | Backup file created (49,226 bytes). SHA-256 Hash: f27020ce7f3d19e3891b6f192 9101d2e93aa0947df28874b0 1f6b74c7323981c. The test row is preserved in this archive. |
| 3 | Simulate Accidental Deletion: Deleted the targeted test complaint: DELETE FROM dropboxed.complaints WHERE description LIKE 'ZZ_A6_TEST_COMPLAIN T%'; | AFTER LOSS STATE: 1 row deleted. Query for test pattern returned (0 rows). Total complaint count dropped back to 60. |
| 4 | Create Recovery Database: Provisioned clean, separate database to prevent schema conflicts: dropdb -U postgres --if-exists dropboxed_recovery_test createdb -U postgres dropboxed_recovery_test | Database dropboxed_recovery_test created successfully and empty. The damaged database was left untouched for audit comparison. |
| 5 | Restore from Incident Backup: Restored archive into the recovery database: pg_restore -U postgres -d dropboxed_recovery_test -v "C:\dropboxed_backups\drop boxed_incident_test.dump" | Restoration completed with 0 errors. All schemas, tables, sequences, and table rows restored cl |
| 6 | Verify Recovered State: Checked recovery database for the missing record: SELECT complaint_id, description, status FROM dropboxed.complaints WHERE description LIKE 'ZZ_A6_TEST_COMPLAIN T%'; | RECOVERED STATE: complaint_id = 61 exists with original description and status = Pending. Total record count restored to 61 rows. |

|  | SELECT count(*) FROM dropboxed.complaints; |
|---|---|
| Evidence Step 1 Step 2 Step 3 |  |

Step 4 & 5

Step 6 Recovery method and why it was expected: The lost complaint was recovered by restoring the pre-incident custom dump (dropboxed_incident_test.dump) into a clean target database (dropboxed_recovery_test). Performing a full restore into a newly created database ensures that existing primary keys and foreign key constraints are not violated by duplicate key collisions, while leaving the affected database untouched for verification. This method was guaranteed to succeed because PostgreSQL custom-format dumps (-F c) preserve table schemas, dependencies, and row-level data as they existed at the exact moment the backup was captured.

Comparison with the expected state: Recovered. The deleted complaint record (complaint_id = 61, status = 'Pending') was restored completely with all foreign keys and column attributes matching the pre-incident baseline. Total table rows matched the expected count of 61.

If the incident occurred after the most recent backup: The deleted record could not be restored using the backup archive alone. A logical backup only reflects the state of the database up to the time it was generated; any records created after the scheduled backup run fall into the data loss window (up to 24 hours under a daily schedule). To bridge this gap in an operational environment, continuous Write-Ahead Log (WAL) archiving must be combined with Point-In-Time Recovery (PITR) to replay transactions right up to the minute prior to accidental deletion.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

Incident Scope: A disposable test record (service_name = 'ZZ_A6_TEST_SERVICE') was inserted into the restored test database pawpaw_restore_test and then deleted to simulate accidental data loss. The scope is one row in the service table of the test database only. The original group3_Pawpaw database and the original backup file were not touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 – [00:10] | Inserted the test record into pawpaw_restore_test: INSERT INTO service (service_name, price, description) VALUES ('ZZ_A6_TEST_SERVICE', 1.00, 'Activity 6 disposable test record'); | Row exists. 12 / ZZ_A6_TEST_SERVICE / 1.00 / Activity 6 disposable test record This is the BEFORE state. |
| 2 – [00:10] | Took a backup of the test database: pg_dump -U postgres -Fc -d pawpaw_restore_test -f C:\pawpaw_backups\pawpaw _restore_test_incident.dump, then Get-FileHash | File created, 47kb bytes, SHA-256 D2F35D222A. The test row is included in this backup. |
| Step / Time | Action | State / Result |
| 3 – [00:10] | Simulated the incident: DELETE FROM service WHERE service_name = 'ZZ_A6_TEST_SERVICE'; then SELECT * FROM service WHERE service_name = 'ZZ_A6_TEST_SERVICE'; | 1 row deleted, and the SELECT returns 0 rows. This is the AFTER LOSS state. |
| 4 – [00:10] | Created a fresh recovery database: createdb -U postgres pawpaw_recovery_test | Database created, empty. The damaged test DB was left unchanged. |
| Step / Time | Action | State / Result |
| 5 – [00:10] | Restored the incident backup: pg_restore -U postgres -d pawpaw_recovery_test C:\pawpaw_backups\pawpaw _restore_test_incident.dump | Restore completed with no errors . |
| 6 – [00:10] | Checked the recovered state: SELECT * FROM service WHERE service_name = 'ZZ_A6_TEST_SERVICE'; and compared the service row count with the BEFORE state | Row is back with the same values as step 1. service |
Recovery method and why it was expected: The record was recovered by restoring the incident backup (pawpaw_restore_test_incident.dump, taken while the test record still existed) into a fresh database, pawpaw_recovery_test, using createdb and pg_restore. This was expected to work because the custom-format dump contains the full contents of every table at the time it was taken, including the deleted service row, so restoring it reproduces that state. A full restore into a new database was chosen over a table-level restore into the damaged database because it never writes to the damaged database, which keeps the evidence of the incident intact, and it avoids duplicate-key conflicts with the rows that still exist.

Comparison with the expected state: Recovered. The service row ZZ_A6_TEST_SERVICE exists in pawpaw_recovery_test with the same values as before the incident ([service_id = ], price = 1.00, description “Activity 6 disposable test record”), and the service row count matches the BEFORE state ([] rows).

If the incident occurred after the most recent backup: The record could not be recovered from that backup. A backup only contains the data that existed when it was taken, so anything inserted or changed afterwards is missing from the dump, and restoring it would return the database to the state at backup time. This is the data-loss window, and it is bounded by the backup interval: with a daily dump, up to about 24 hours of changes could be lost, which is the RPO of this plan. To shorten it, the project would need more frequent backups, or continuous WAL archiving with point-in-time recovery, so the database can be replayed up to just before the incident.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 4 – HealthBridge Clinic Management System

Incident Scope: A disposable test record (specialty_name = ‘ZZ_A6_TEST_SPECIALTY’) was inserted into the specialties table of the restored test database healthbridge_restore_test and then deleted to simulate accidental data loss. The scope is one row in the specialties table of the test database only. The original grp03_projectdb database and the original backup file were not touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Inserted the test record into healthbridge_restore_test: INSERT INTO specialties (specialty_name) VALUES ('ZZ_A6_TEST_SPECIALT Y'); then SELECT * FROM specialties WHERE specialty_name = 'ZZ_A6_TEST_SPECIALTY' ; | Row exists: 5 / ZZ_A6_TEST_SPECIALTY. Row count rose from 4 to 5. This is the BEFORE state. |
| Step / Time | Action | State / Result |
| 2 | Took a backup of the test database: pg_dump -U postgres -Fc -d healthbridge_restore_test -f C:\healthbridge_backups\heal thbridge_restore_test_inciden t.dump then Get-FileHash ... -Algorithm SHA256 | File created, 45.6 KB, SHA-256. The test row is included in this backup. |
| Step / Time | Action | State / Result |
| 3 | Simulated the incident: DELETE FROM specialties WHERE specialty_name = 'ZZ_A6_TEST_SPECIALTY' ; then SELECT the same row | 1 row deleted, and the SELECT returns 0 rows. Count dropped back to 4. This is the AFTER LOSS state. |
| Step / Time | Action | State / Result |
| 4 | Created a fresh recovery database: createdb -U postgres healthbridge_recovery_test | Database created, empty. The damaged test database was left unchanged. |
| 5 | Restored the incident backup: pg_restore -U postgres -d healthbridge_recovery_test -v C:\healthbridge_backups\heal thbridge_restore_test_inciden t.dump | Restore completed with no errors. |
| Step / Time | Action | State / Result |
| 6 | Checked the recovered state: SELECT * FROM specialties WHERE specialty_name = 'ZZ_A6_TEST_SPECIALTY' ; and SELECT count(*) FROM specialties; | Row is back with the same values as step 1 (specialty_id = 5). Row count matches the BEFORE state (5 rows). |

Recovery method and why it was expected: The record was recovered by restoring the incident backup (healthbridge_restore_test_incident.dump, taken while the test record still existed) into a fresh database, healthbridge_recovery_test, using createdb and pg_restore. This was expected to work because the custom-format dump contains the full contents of every table at the time it was taken, including the deleted specialties row, so restoring it reproduces that state. A full restore into a new database was chosen over a table-level restore into the damaged database because it never writes to the damaged database, which keeps the evidence of the incident intact, and it avoids duplicate-key conflicts with the rows that still exist.

Comparison with the expected state:Recovered. The specialties row ZZ_A6_TEST_SPECIALTY exists in healthbridge_recovery_test with the same values as before the incident (specialty_id =

5), and the row count matches the BEFORE state (5 rows).

If the incident occurred after the most recent backup: The record could not be recovered from that backup. A backup only contains the data that existed when it was taken, so anything inserted or changed afterwards is missing from the dump, and restoring it would return the database to the state at backup time. This is the data-loss window, and it is bounded by the backup interval: with a daily dump, up to about 24 hours of changes could be lost, which is the RPO of this plan. To shorten it, the project would need more frequent backups, or continuous WAL archiving with point-in-time recovery, so the database can be replayed up to just before the incident.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

Incident Scope:A disposable test record (category_name = ‘ZZ_A6_TEST_CATEGORY’) was inserted into the category table of the restored test database shiori_restore_test and then deleted to simulate accidental data loss. The scope is one row in the shioricafe_schema.category table of the test database only. The original grp10_shioricafedb database and the original backup file were not touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Inserted the test record into shiori_restore_test: INSERT INTO shioricafe_schema.category (category_name) VALUES ('ZZ_A6_TEST_CATEGORY '); then SELECT the row | Row exists: 14 / ZZ_A6_TEST_CATEGORY. Row count rose from 3 to 4. This is the BEFORE state. |
| Step / Time | Action | State / Result |
| 2 | Took a backup of the test database: pg_dump -U postgres -Fc -d shiori_restore_test -f C:\shiori_backups\shiori_rest ore_test_incident.dump then Get-FileHash C:\shiori_backups\shiori_rest ore_test_incident.dump -Algorithm SHA256 | File created, 83.6 KB, SHA-256 BA8F96188B46F33846D7A0 34517782B26A0CE95BDBD E667AB546F6DC7A396FFD . The test row is included in this backup. |
| Step / Time | Action | State / Result |
| 3 | Simulated the incident: DELETE FROM shioricafe_schema.category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; then SELECT * FROM shioricafe_schema.category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; | 1 row deleted, and the SELECT returns 0 rows. Count dropped back to 3. This is the AFTER LOSS state. |
| Step / Time | Action | State / Result |
| 4 | Created a fresh recovery database: createdb -U postgres shiori_recovery_test | Database created, empty. The damaged test database was left unchanged. |
| 5 | Restored the incident backup: pg_restore -U postgres -d shiori_recovery_test -v C:\shiori_backups\shiori_rest ore_test_incident.dump | Restore completed with no errors. |
| Step / Time | Action | State / Result |
| 6 | Checked the recovered state: SELECT category_id, category_name FROM shioricafe_schema.category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; and SELECT count(*) FROM shioricafe_schema.category; | Row is back with the same values as step 1 (category_id = 14). Row count matches the BEFORE state (4 rows). |
Recovery method and why it was expected: The record was recovered by restoring the incident backup (shiori_restore_test_incident.dump, taken while the test record still existed) into a fresh database, shiori_recovery_test, using createdb and pg_restore. This was expected to work because the custom-format dump contains the full contents of every table at the time it was taken, including the deleted category row, so restoring it reproduces that state. A full restore into a new database was chosen over a table-level restore into the damaged database because it never writes to the damaged database, which keeps the evidence of the incident intact, and it avoids duplicate-key conflicts with the rows that still exist.

Comparison with the expected state: Recovered. The category row ZZ_A6_TEST_CATEGORY exists in shiori_recovery_test with the same values as before the incident (category_id = 14), and the row count matches the BEFORE state (4 rows).

If the incident occurred after the most recent backup: The record could not be recovered from that backup. A backup only contains the data that existed when it was taken, so anything inserted or changed afterwards is missing from the dump, and restoring it would return the database to the state at backup time. This is the data-loss window, and it is bounded by the backup interval: with a daily dump, up to about 24 hours of changes could be lost, which is the RPO of this plan. To shorten it, the project would need more frequent backups, or continuous WAL archiving with point-in-time recovery, so the database can be replayed up to just before the incident.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 6 – Car Rental Management System

Incident Scope: A disposable test record (category_name = 'ZZ_A6_TEST_CATEGORY') was inserted into the restored test database car_rental_restore_test and then deleted to simulate accidental data loss. The scope is one row in the vehicle_category table of the test database only.

The original car_rental_db database and the original backup file were not touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Inserted the test record into car_rental_restore_test: INSERT INTO vehicle_category (category_name) VALUES ('ZZ_A6_TEST_CATEGORY '); then SELECT * FROM vehicle_category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; | Row exists: 6 / ZZ_A6_TEST_CATEGORY / / Active. This is the BEFORE state. Also record SELECT count(*) FROM vehicle_category; = 5. |
| 2 | Took a backup of the test database: pg_dump -U postgres -Fc -d car_rental_restore_test -f C:\carrental_backups\car_rent al_restore_test_incident.dump then Get-FileHash C:\carrental_backups\car_rent al_restore_test_incident.dump -Algorithm SHA256 | File created, 86 KB, SHA-256 193D114C1552F0065090CA 3BA4359890B25B753EF11D 4017879BDC8E8EDF8926. The test row is included in this backup. |
| 3 | Simulated the incident: DELETE FROM vehicle_category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; then SELECT * FROM vehicle_category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; | 1 row deleted, and the SELECT returns 0 rows. This is the AFTER LOSS state. |
| 4 | Created a fresh recovery database: createdb -U postgres car_rental_recovery_test | Database created, empty. The damaged test database was left unchanged. |
| 5 | Restored the incident backup: pg_restore -U postgres -d car_rental_recovery_test C:\carrental_backups\car_rent al_restore_test_incident.dump | Restore completed with no errors, or paste any error. |
| 6 | Checked the recovered state in car_rental_recovery_test: SELECT * FROM vehicle_category WHERE category_name = 'ZZ_A6_TEST_CATEGORY' ; and SELECT count(*) FROM vehicle_category;, then compared the count with the BEFORE state | Row is back with the same values as step 1. The count matches the BEFORE state. |
Recovery method and why it was expected: The record was recovered by restoring the incident backup (car_rental_restore_test_incident.dump, taken while the test record still existed) into a fresh database, car_rental_recovery_test, using createdb and pg_restore. This was expected to work because the custom-format dump contains the full contents of every table at the time it was taken, including the deleted vehicle_category row, so restoring it reproduces that state. A full restore into a new database was chosen over a table-level restore into the damaged database because it never writes to the damaged database, which keeps the evidence of the incident intact, and it avoids duplicate-key conflicts with rows that still exist.

Comparison with the expected state: Recovered. The vehicle_category row ZZ_A6_TEST_CATEGORY exists in car_rental_recovery_test with the same values as before the incident (category_id = 6), and the vehicle_category row count matches the BEFORE state ( 1 rows).

If the incident occurred after the most recent backup: The record could not be recovered from that backup. A backup only contains the data that existed when it was taken, so anything inserted or changed afterwards is missing from the dump, and restoring it would return the database to the state at backup time. This is the data-loss window, and it is bounded by the backup interval. If ByaheRentals takes a daily dump, up to about 24 hours of rentals, payments, damage fees, inspections and customer changes could be lost, which is the RPO of the backup plan. To shorten it, the project would need more frequent dumps, or continuous WAL archiving with point-in-time recovery, so the database can be replayed up to just before the incident.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 7 – Applicant Management System (AMS)

Incident Scope: An HR staff member accidentally deleted a critical department record (DELETE FROM department WHERE department_id = 5;), which cascaded or caused data loss.

| 1 | Identified the lost record. | The department table was confirmed to be missing department_id = 5 (Operations), causing associated position queries to fail or show missing data. |
|---|---|---|
| 2 | Used pg_restore targeting only the department table data from the daily backup file. | The missing department was re-inserted into the database successfully without overwriting new applications that came in today. |

Recovery method and why it was expected: Object-level restoration using pg_restore -t department. Expected to work because custom-format backups (-Fc) allow selecting specific tables rather than dropping the whole database.

Comparison with the expected state: [recovered / partly recovered / not recovered, with note] If the incident occurred after the most recent backup: [what would be different]

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 8 – Catering Management System

Incident Scope: A disposable test record (package_name = 'ZZ_A6_TEST_PACKAGE') was inserted into the restored test database catering_restore_test and then deleted to simulate accidental data loss. The scope is one row in the package table of the test database only. The original catering_management_db database and the original backup file were not touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Inserted the test record into catering_restore_test: INSERT INTO package (package_name, description, price_per_guest) VALUES ('ZZ_A6_TEST_PACKAGE', 'Activity 6 disposable test record', 1.00); then SELECT * FROM package WHERE package_name = 'ZZ_A6_TEST_PACKAGE'; | . Row exists: <package_id> / ZZ_A6_TEST_PACKAGE / Activity 6 disposable test record / 1.00. This is the BEFORE state. |
| Step / Time | Action | State / Result |
| 2 | Took a backup of the test database: pg_dump -U postgres -Fc -d catering_restore_test -f C:\catering_backups\catering _restore_test_incident.dump, then Get-FileHash C:\catering_backups\catering _restore_test_incident.dump -Algorithm SHA256 | File created, 34 KB, SHA-256 2D47A809E9A8DC3A3A02 E845F3D529C625C7120DC E18CC29D20F8655849603F 3 . The test row is included in this backup |
| Step / Time | Action | State / Result |
| 3 | Simulated the incident: DELETE FROM package WHERE package_name = 'ZZ_A6_TEST_PACKAGE'; then SELECT * FROM package WHERE package_name = 'ZZ_A6_TEST_PACKAGE'; | 1 row deleted, and the SELECT returns 0 rows. This is the AFTER LOSS state. |
| Step / Time | Action | State / Result |
| 4 | Created a fresh recovery database: createdb -U postgres catering_recovery_test | Database created, empty. The damaged test database was left unchanged. |
| Step / Time | Action | State / Result |
| 5 | Restored the incident backup: pg_restore -U postgres -d catering_recovery_test C:\catering_backups\catering _restore_test_incident.dump | Restore completed with no errors. |
| Step / Time | Action | State / Result |
| 6 | Checked the recovered state in catering_recovery_test: SELECT * FROM package WHERE package_name = 'ZZ_A6_TEST_PACKAGE'; | Row is back with the same values as step 1. The package row count matches the BEFORE state. |

|  | and SELECT count(*) FROM package;, then compared the count with the BEFORE state |
|---|---|
Recovery method and why it was expected: The record was recovered by restoring the incident backup (catering_restore_test_incident.dump, taken while the test record still existed) into a fresh database, catering_recovery_test, using createdb and pg_restore. This was expected to work because the custom-format dump contains the full contents of every table at the time it was taken, including the deleted package row, so restoring it reproduces that state. A full restore into a new database was chosen over a table-level restore into the damaged database because it never writes to the damaged database, which keeps the evidence of the incident intact, and it avoids duplicate-key conflicts with the rows that still exist (package_name is unique).

Comparison with the expected state: Recovered. The package row ZZ_A6_TEST_PACKAGE exists in catering_recovery_test with the same values as before the incident (package_id = <id>, price_per_guest = 1.00, description “Activity 6 disposable test record”), and the package row count matches the BEFORE state (<n> rows).

If the incident occurred after the most recent backup: The record could not be recovered from that backup. A backup only contains the data that existed when it was taken, so anything inserted or changed afterwards is missing from the dump, and restoring it would return the database to the state at backup time. This is the data-loss window, and it is bounded by the backup interval: with the planned daily dump, up to about 24 hours of reservations, payments and customer changes could be lost, which is the RPO of the catering backup plan. To shorten it, the project would need more frequent dumps, or continuous WAL archiving with point-in-time recovery, so the database can be replayed up to just before the incident.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 9 – Batumbakal Gym Membership Management System

Incident Scope: A disposable test record (plan_name = ‘ZZ_A6_TEST_PLAN’) was inserted into the membership_plans table of the restored test database batumbakal_restore_test and then deleted to simulate accidental data loss. The scope is one row in the membership_plans table of the test database only. The original grp99_gymdb database and the original backup file were not touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Inserted the test record into batumbakal_restore_test: INSERT INTO membership_plans (plan_name, duration_months, price) VALUES ('ZZ_A6_TEST_PLAN', 1, 1.00); then SELECT * FROM membership_plans WHERE plan_name = 'ZZ_A6_TEST_PLAN'; | Row exists: 4 / ZZ_A6_TEST_PLAN / 1 / 1.00. Row count rose from 3 to 4. This is the BEFORE state. |
| 2 | Took a backup of the test database: pg_dump -U postgres -Fc -d batumbakal_restore_test -f C:\batumbakal_backups\batu mbakal_restore_test_incident. dump then Get-FileHash C:\batumbakal_backups\batu mbakal_restore_test_incident. dump -Algorithm SHA256 | File created, 26,733 bytes (~26 KB), SHA-256 270CC17380CAB0AEA4550 8CB717FF5020A1F5B8D71 C7C6B79ABBF4C6D84D30 DE. The test row is included in this backup. |
| 3 | Simulated the incident: DELETE FROM membership_plans WHERE plan_name = 'ZZ_A6_TEST_PLAN'; then SELECT * FROM membership_plans WHERE plan_name = 'ZZ_A6_TEST_PLAN'; | 1 row deleted, and the SELECT returns 0 rows. Count dropped back to 3. This is the AFTER LOSS state. |
| Step / Time | Action | State / Result |
| 4 | Created a fresh recovery database: createdb -U postgres batumbakal_recovery_test | Database created, empty. The damaged test database was left unchanged. |
| 5 | Restored the incident backup: pg_restore -U postgres -d batumbakal_recovery_test -v C:\batumbakal_backups\batu mbakal_restore_test_incident. dump | Restore completed with no errors. |
| Step / Time | Action | State / Result |
| 6 | Checked the recovered state: SELECT * FROM membership_plans WHERE plan_name = 'ZZ_A6_TEST_PLAN'; and SELECT count(*) FROM membership_plans; | Row is back with the same values as step 1 (plan_id = 4). Row count matches the BEFORE state (4 rows). |
Recovery method and why it was expected: The record was recovered by restoring the incident backup (batumbakal_restore_test_incident.dump, taken while the test record still existed) into a fresh database, batumbakal_recovery_test, using createdb and pg_restore. This was expected to work because the custom-format dump contains the full contents of every table at the time it was taken, including the deleted membership_plans row, so restoring it reproduces that state. A full restore into a new database was chosen over a table-level restore into the damaged database because it never writes to the damaged database, which keeps the evidence of the incident intact, and it avoids duplicate-key conflicts with the rows that still exist.

Comparison with the expected state: Recovered. The membership_plans row ZZ_A6_TEST_PLAN exists in batumbakal_recovery_test with the same values as before the incident (plan_id = 4, duration_months = 1, price = 1.00), and the row count matches the BEFORE state (4 rows).

If the incident occurred after the most recent backup: The record could not be recovered from that backup. A backup only contains the data that existed when it was taken, so anything inserted or changed afterwards is missing from the dump, and restoring it would return the database to the state at backup time. This is the data-loss window, and it is bounded by the backup interval: with a daily dump, up to about 24 hours of changes could be lost, which is the RPO of this plan. To shorten it, the project would need more frequent backups, or continuous WAL archiving with point-in-time recovery, so the database can be replayed up to just before the incident.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 10 – uniSync

Incident Scope: Accidental deletion of a specific venue record from the venue table.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Created database backup (pg_dump). | Backup file unisync_activity6.dump successfully generated with custom format (-Fc) |
| 2 | Inserted dummy venue 'Test Venue'. | Record successfully added to the venue table with a unique venue_id. |
| 3 | Simulated incident: DELETE FROM venue WHERE venue_name = 'Test Venue'; | Command executed successfully; 1 row affected. |
| 4 | Verified record was gone. | Query (SELECT * FROM venue WHERE venue_name = 'Test Venue';) returned 0 rows, confirming the simulated data loss. |

Recovery method and why it was expected:Dropped the grp10_unisyncdb_test database entirely, recreated it, and performed a full pg_restore using the backup file. This method was selected because a full database restoration completely rolls back unintended deletions by restoring the entire schema and data state to the exact point in time when the backup was taken.

Comparison with the expected state: The 'Test Venue' record should exist in the restored database. Comparison Result: Successful. Querying the restored test database confirmed that 'Test Venue' was fully recovered and present, perfectly matching the pre-incident recorded state.

If the incident occurred after the most recent backup: Any data modifications, new venue registrations, or user account actions created after the timestamp of the backup file would be permanently lost (data gap), as logical backups only restore data up to the exact moment the dump was executed.

### Activity 6 (Backup, Restore and Recovery) – VII. Recovery Simulation – Group 11 – ReserveIT: Classroom and Material Reservation System

Incident Scope: The incident was limited to one row in one table: the test department ZZ_A6_TEST_DEPARTMENT (department_id 9) was deleted from the department table of the disposable test database reserveit_restore_test, which dropped the department count from 7 to 6.

No other table was affected, and the real ReserveIT database was never touched.

| Step / Time | Action | State / Result |
|---|---|---|
| 1 | Inserted a test record into reserveit_restore_test: INSERT INTO department (department_name) VALUES ('ZZ_A6_TEST_DEPARTME NT'); | BEFORE STATE: 1 row inserted. The department count rose from 6 to 7. |
| 2 | Took a backup of the test database: pg_dump -U postgres -F c -d reserveit_restore_test -f "C:\reserveit_backups\reserve it_incident_test.dump", then Get-FileHash | File created ([45071] bytes), SHA-256 [A8727A39266DB65AB516 EB7856C20BCE30DC02534 EEF1D8A5F6677B111325A9 4]. The test row is included in this backup. |
| 3 | Simulated the incident: DELETE FROM department WHERE department_name = 'ZZ_A6_TEST_DEPARTME NT'; then a SELECT for the same row | AFTER LOSS STATE: 1 row deleted and the SELECT returns 0 rows. The count dropped back to 6. |
| 4 | Created a fresh recovery database: createdb -U postgres reserveit_recovery_test | Database created, empty. The damaged test database was left unchanged. |
| 5 | Restored the incident backup: pg_restore -U postgres -d reserveit_recovery_test -v "C:\reserveit_backups\reserve it_incident_test.dump" | Restore completed with no errors. |
| 6 | Checked the recovered state in the recovery database: SELECT department_id, department_name FROM department WHERE department_name = 'ZZ_A6_TEST_DEPARTME NT'; and SELECT count(*) FROM department; | RECOVERED STATE: the row is back with department_id = 9 and the same name as step 1. The count is restored to 7, matching the BEFORE state. |
Recovery method and why it was expected: The incident backup, a custom-format pg_dump taken before the deletion, was restored with pg_restore into a fresh, empty database. A logical backup is a snapshot of the data at the moment it was taken, and the test record existed at that moment, so restoring it into a separate database was expected to bring the record back without touching the damaged one.

Comparison with the expected state: The recovered database matches the expected BEFORE state. The row ZZ_A6_TEST_DEPARTMENT (department_id 9) exists again and the department count is 7, as it was before the deletion. The damaged test database was left unchanged, with the row missing and a count of 6, so the loss and the recovery can be compared side by side.

If the incident occurred after the most recent backup: Any data changed after the most recent backup would be lost, because a dump contains only the data that existed when it was taken.

With a daily backup, up to 24 hours of reservations and penalties could be lost, which does not meet the planned 1-hour RPO. To close that gap, ReserveIT would need hourly dumps or WAL archiving with point-in-time recovery, so the database can be restored to just before the incident.
