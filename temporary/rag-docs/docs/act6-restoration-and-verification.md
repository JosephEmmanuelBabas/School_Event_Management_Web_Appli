# Activity 6 (Backup, Restore and Recovery)

Source: Group 2 Activity 6.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification

### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro Restoration evidence: Created isolated target database dropboxed_restore_test using createdb and executed clean logical restore from C:\dropboxed_backups\dropboxed_backup.dump using pg_restore -U postgres -d dropboxed_restore_test without errors.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Record count verification on primary transactional entity | SELECT count(*) FROM dropboxed.comp laints; | 59 rows | Count: 59 (1 row) |
| 2 | Primary key, foreign key, and index constraint verification | \d dropboxed.comp laints | Columns, pk_complaints, foreign keys (fk_complaints_l ocation, fk_complaints_c ategory, fk_complaints_u ser), and indexes exist | Verified all constraints and B-tree indexes restored intact |
| # | Check | Command / Query | Expected | Actual |
| 3 | Representative transactional SELECT query | SELECT complaint_id, status FROM dropboxed.comp laints WHERE status = 'Pending' LIMIT 4; | 4 pending complaint records | 4 pending records returned matching pre-backup state |
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

Restoration evidence: Created isolated target database pawpaw_restore_test using createdb and executed a clean logical restore from C:\pawpaw_backups\group3_Pawpaw_activity6.dump using pg_restore -U postgres -h localhost -p 5432 -d pawpaw_restore_test -v without errors. All 14 tables and 61 records were restored.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 pawpaw_restore_test pg_restore -U postgres -h localhost -p 5432 -d pawpaw_restore_test -v C:\pawpaw_backups\group 3_Pawpaw_activity6.dump | No ERROR lines; command finishes normally | Restores all completed |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE'; | 14, same as the original DB | count ------- 14 (1 row) |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY 1; | Every table’s count equals the original. | table_name / row_count ---------------------+------ ----- appointment / 1 appointment_service / 1 audit_log / 35 auth_session / 0 medical_record / 0 notification / 6 owner / 2 password_reset_code / 0 pet / 1 prescription / 0 service / 9 user_account / 5 vaccination / 0 veterinarian / 1 (14 rows) |
| 4 | Related data is queryable | SELECT a.appointment_id, p.name AS pet, o.name AS owner, s.service_name, aps.quantity, aps.unit_price FROM appointment a JOIN pet p USING (pet_id) JOIN owner o USING (owner_id) JOIN appointment_service aps USING (appointment_id) JOIN service s USING (service_id) LIMIT 5; | Returns rows with the expected pet, owner, service and unit_price | appointment_id / pet / owner / service_name / quantity / unit_price ----------------+------+---- ---------------+------------ ----------+----------+------ ------ 1 / Asta / Tester Beta Alpha / General Consultation / 1 / 500.00 (1 row) |
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 4 – HealthBridge Clinic Management System

Restoration evidence: Created isolated target database healthbridge_restore_test using createdb and executed a clean logical restore from C:\healthbridge_backups\healthbridge_backup.dump using pg_restore -U postgres -d healthbridge_restore_test without errors. The restored database contained all 11 tables in the public schema, matching the original database. The row counts matched the original (appointments 3, billing 0, deleted_records 0, doctors 3, medical_notes 2, patient_password_resets 0, patients 3, prescriptions 2, specialties 4, staff_password_resets 0, staff_users 5). The appointment-patient-doctor-specialty join query returned the expected 3 rows (Ana/Maria/General Practice/Scheduled, Pedro/Juan/Pediatrics/Scheduled, James/Carlo/Cardiology/Pending).

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 healthbridge_restore_test pg_restore -U postgres -h localhost -p 5432 -d healthbridge_restore_test -v C:\healthbridge_backups\he althbridge_backup.dump | No ERROR lines; command finishes normally | Restore completed without errors |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE'; | 11, same as the original DB | count = 11 |
| # | Check | Command / Query | Expected | Actual |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY table_name; | Every table’s count equals the original | table_name / row_count -------------------------+-- --------- appointments / 3 billing / 0 deleted_records / 0 doctors / 3 medical_notes / 2 patient_password_resets / 0 patients / 3 prescriptions / 2 specialties / 4 staff_password_resets / 0 staff_users / 5 (11 rows) |
| # | Check | Command / Query | Expected | Actual |
| 4 | Related data is queryable | SELECT a.appointment_id, p.first_name AS patient, d.first_name AS doctor, s.specialty_name, a.status FROM appointments a JOIN patients p USING (patient_id) JOIN doctors d USING (doctor_id) JOIN specialties s USING (specialty_id) LIMIT 5; | Returns rows with the expected patient, doctor, specialty, and status | appointment_id / patient / doctor / specialty_name / status ----------------+---------+- -------+------------------+- ---------- 1 / Ana / Maria / General Practice / Scheduled 2 / Pedro / Juan / Pediatrics / Scheduled 3 / James / Carlo / Cardiology / Pending (3 rows) |
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

Restoration evidence: Created isolated target database shiori_restore_test using createdb and executed a clean logical restore from C:\shiori_backups\shiori_backup.dump using pg_restore -U postgres -d shiori_restore_test without errors. The restored database contained all 17 tables in the shioricafe_schema schema, matching the original database. The row counts matched the original (category 3, with the remaining 16 tables at 0 rows). The reservation-customer-table join query executed successfully and returned 0 rows, which is consistent with the original database, where the reservation, customer, and table tables are empty.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 shiori_restore_test pg_restore -U postgres -h localhost -p 5432 -d shiori_restore_test -v C:\shiori_backups\shiori_ba ckup.dump | No ERROR lines; command finishes normally | Restore completed without errors |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='shioricafe_s chema' AND table_type='BASE TABLE'; | 17, same as the original DB | count ------- 17 (1 row) |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='shioricafe_s chema' AND table_type='BASE TABLE' ORDER BY table_name; Every table’s count equals | Every table’s count equals the original | table_name / row_count ----------------------------- ---+----------- category / 3 customer / 0 menu_item / 0 order / 0 order_discount / 0 order_discount_allocati on / 0 order_item / 0 payment_attempt / 0 payment_refund / 0 payment_refund_item_a llocation / 0 payment_reversal / 0 payment_transaction / 0 provider_event / 0 reservation / 0 staff / 0 store_credit_ledger / 0 table / 0 (17 rows) |
| # | Check | Command / Query | Expected | Actual |
| 4 | Related data is queryable | SELECT r.reservation_id, c.full_name AS customer, t.table_number, r.status FROM | Returns rows with the expected customer, | reservation_id / customer / table_number / status ----------------+----------+ |

|  | shioricafe_schema.reservati on r JOIN shioricafe_schema.custome r c ON c.customer_id = r.customer_id JOIN shioricafe_schema."table" t ON t.table_id = r.table_id LIMIT 5; | table, and reservation status | --------------+-------- (0 rows) |
|---|---|---|---|
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 6 – Car Rental Management System

Restoration evidence: test database car_rental_restore_test, created with createdb and restored with pg_restore from C:\carrental_backups\car_rental_db_activity6.dump.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 car_rental_restore_test pg_restore -U postgres -h localhost -p 5432 -d car_rental_restore_test -v C:\carrental_backups\car_re ntal_db_activity6.dump | No ERROR lines; command finishes normally. | No ERROR lines. |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE'; | 17, same as the original DB. | count ------- 17 (1 row) |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY 1; | Every table’s count equals the original. The 17 tables are: audit_log, cancellation, customer, damage_fee, damage_incid ent, driver_license , inspection_ite m, inspection_ph oto, payment, rental, rental_rate, rental_terms, staff, vehicle, vehicle_categ ory, vehicle_inspe ction, vehicle_maint enance. | table_name / row_count ---------------------+------ ----- audit_log / 0 cancellation / 0 customer / 3 damage_fee / 0 damage_incident / 0 driver_license / 1 inspection_item / 0 inspection_photo / 0 payment / 0 rental / 1 rental_rate / 4 rental_terms / 1 staff / 4 vehicle / 8 vehicle_category / 4 vehicle_inspection / 0 vehicle_maintenance / 0 (17 rows) |
| 4 | Related data is queryable | SELECT r.rental_id, c.first_name // ' ' // c.last_name AS customer, r.rental_status, p.amount, p.payment_status FROM rental r JOIN customer c USING (customer_id) JOIN payment p USING (rental_id) LIMIT 5; | Returns rows with the expected customer, rental status, payment amount and payment status. | rental_id / customer / rental_status / amount / payment_status -----------+----------+----- ----------+--------+-------- -------- (0 rows) |
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 7 – Applicant Management System (AMS)

Restoration evidence: Connect to grp07_database_test and run a SELECT query on a core table (like applicants or users) to ensure the sample records, primary keys, and constraints transferred successfully.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | SELECT count(*) FROM applicant; | SELECT count(*) FROM applicant; | 10 | applicant; count ------- 10 (1 row) |
| # | Check | Command / Query | Expected | Actual |
| 2 | \d application | \d application | Foreign key constraints (e.g., fk_applicatio n_applicant) exist. | Application_id, applicant_id, Position_id, Status_id, application_date |
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 8 – Catering Management System

Restoration evidence: test database catering_restore_test, created with createdb and restored with pg_restore from C:\catering_backups\catering_management_db_activity6.dump.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 catering_restore_test pg_restore -U postgres -h localhost -p 5432 -d catering_restore_test -v C:\catering_backups\caterin g_management_db_activity 6.dump | No ERROR lines; command finishes normally. | restore completed without errors |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE'; | 12, same as the original DB. | TABLE'; count ------- 12 (1 row) |
| # | Check | Command / Query | Expected | Actual |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY 1; | Every table’s count equals the original. Expected from your earlier output: admin 0, cancellation 1, customer 4, employee 3, event_assign ment 3, inventory 5, menu_item 5, package 3, payment 2, reservation 3, reservation_ menu 3, session 0. | table_name / row_count ------------------+--------- -- admin / 0 cancellation / 1 customer / 4 employee / 3 event_assignment / 3 inventory / 5 menu_item / 5 package / 3 payment / 2 reservation / 3 reservation_menu / 3 session / 0 (12 rows) |
| # | Check | Command / Query | Expected | Actual |
| 4 | Related data is queryable | SELECT r.reservation_id, c.first_name // ' ' // c.last_name AS customer, p.package_name, m.item_name, rm.quantity, m.price FROM reservation r JOIN customer c USING (customer_id) JOIN package p USING (package_id) JOIN reservation_menu rm USING (reservation_id) JOIN menu_item m USING (menu_item_id) LIMIT 5; | Returns rows with the expected customer, package, menu item, quantity and price. | reservation_id / customer / package_name / item_name / quantity / price ----------------+----------- ---+------------------+----- -----------+----------+----- --- 1 / Maria Santos / Classic Filipino / Chicken Adobo / 50 / 180.00 1 / Maria Santos / Classic Filipino / Leche Flan / 50 / 85.00 2 / Paolo Reyes / Celebration / Beef Caldereta / 80 / |

|  | 240.00 (3 rows) |
|---|---|
### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 9 – Batumbakal Gym Membership Management System

Restoration evidence: Created isolated target database batumbakal_restore_test using createdb and executed a clean logical restore from C:\batumbakal_backups\batumbakal_backup.dump using pg_restore -U postgres -d batumbakal_restore_test without errors. The restored database contained all 8 tables, and the row counts matched the original (attendance 4, class_enrollments 4, classes 3, members 5, membership_plans 3, memberships 5, payments 5, trainers 3). The member-plan-membership join query returned the expected rows.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 batumbakal_restore_test pg_restore -U postgres -h localhost -p 5432 -d batumbakal_restore_test -v C:\batumbakal_backups\bat umbakal_backup.dump | No ERROR lines; command finishes normally | Restore completed without errors |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE'; | 8, same as the original DB | E TABLE'; count ------- 8 (1 row) |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY table_name; | Every table’s count equals the original | table_name / row_count -------------------+-------- --- attendance / 4 class_enrollments / 4 classes / 3 members / 5 membership_plans / 3 memberships / 5 payments / 5 trainers / 3 (8 rows) |
| 4 | Related data is queryable | SELECT m.member_id, m.first_name, p.plan_name, ms.start_date, ms.end_date, ms.status FROM members m JOIN memberships ms USING (member_id) JOIN membership_plans p USING (plan_id) LIMIT 5; | Returns rows with the expected member, plan, dates, and status | member_id / first_name / plan_name / start_date / end_date / status -----------+------------+--- --------+------------+------ ------+--------- 1 / Daniel / Monthly / 2026-11-01 / 2026-12-01 / Active 2 / Michael / Quarterly / 2026-10-15 / 2027-01-15 / Active 3 / Sarah / Annual / 2026-09-01 / 2027-09-01 / Active 4 / Kevin / Monthly / 2026-11-01 / 2026-12-01 / Active 5 / Angela / Quarterly / 2026-08-01 / 2026-11-01 / Expired |

### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 10 – UniSync

Restoration evidence:Created a pre-incident custom-format backup of grp10_unisyncdb at C:\unisync_backups\unisync_activity6.dump using pg_dump -U postgres -Fc. Simulated accidental data loss by deleting the Test Venue record from public.venue, and confirmed the loss with a verification query that returned 0 rows. Created isolated target database unisync_recovery_test using createdb and restored the dump using pg_restore -U postgres -d unisync_recovery_test without errors. The Test Venue record was recovered with its original column values (venue_id, account_id, location, status), with referential integrity and foreign key constraints intact, and the live database was not affected.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Pre-Incident Backup Creation | pg_dump -U postgres -h localhost -p 5432 -Fc -d grp10_unisyncdb -f "C:\unisync_backups\unisy nc_activity6.dump" Backup file generated s | Backup file generated successfully without errors. | Backup file generated successfully without errors. |
| File Size & Checksum: SHA-256 verification confirmed valid custom archive format (-Fc) containing all schema definitions, tables (venue, account, event), and seed data. |  |  |  |  |
| 2 | Simulated Accidental Deletion | DELETE FROM public.venue WHERE venue_name = 'Test Venue'; SELECT * FROM public.venue WHERE venue_name = 'Test Venue'; | Target record removed from the live/test database, returning 0 rows. | 1 row successfully deleted, and verification query returned 0 rows, confirming simulated data loss. |
| State Change: Row deleted successfully, leaving all other production tables intact while creating a targeted data-loss condition. |  |  |  |  |
| # | Check | Command / Query | Expected | Actual |
| 3 | Recovery via Restore & Verification | createdb -U postgres unisync_recovery_test pg_restore -U postgres -d unisync_recovery_test "C:\unisync_backups\unisy nc_activity6.dump" SELECT * FROM public.venue WHERE venue_name = 'Test Venue'; | The deleted Test Venue record is fully restored to its pre-incident state with all constraints intact. | Test Venue record successfully restored with original column values (venue_id, account_id, location, status). Query matched pre-incident baseline. |
| Verification: Complete restoration into an isolated test database preserved referential integrity and foreign key constraints without duplicating keys or affecting production systems. |  |  |  |  |

### Activity 6 (Backup, Restore and Recovery) – V. Restoration and Verification – Group 11 – ReserveIT: Classroom and Material Reservation System

Restoration evidence: The backup of the ReserveIT database was restored into a separate test database named reserveit_restore_test with no errors, and the restored database has all 8 tables, the same row counts as the original, and working relationships between its tables.

| # | Check | Command / Query | Expected | Actual |
|---|---|---|---|---|
| 1 | Restore completes without errors | createdb -U postgres -h localhost -p 5432 reserveit_restore_test and pg_restore -U postgres -h localhost -p 5432 -d reserveit_restore_test -v C:\reserveit_backups\Reser veIT_activity6.dump | No ERROR lines; the command finishes normally | Restore completed without errors |
| # | Check | Command / Query | Expected | Actual |
| 2 | All tables exist | SELECT count(*) FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE'; | 8, same as the original DB | count = 8 (1 row) |
| # | Check | Command / Query | Expected | Actual |
| 3 | Row counts match the original | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SEL ECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY 1; | Every table’s count equals the original | All 8 tables match: app_user 4, department 6, material 6, penalty 3, reservation 9, reservation_material 8, room 7, staff 3 |
| 4 | Related data is queryable | SELECT r.reservation_id, u.first_name, u.last_name, rm.room_name, r.reservation_date, r.status FROM reservation r JOIN app_user u ON u.user_id = r.user_id JOIN room rm ON rm.room_id = r.room_id ORDER BY r.reservation_id LIMIT 5; | Returns reservations with the expected requester, room and status | 5 rows returned, joining reservation, app_user and room correctly |
