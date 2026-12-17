# Activity 6 (Backup, Restore and Recovery)

Source: Group 2 Activity 6.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore

### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | postgres | SELECT complaint_id, status FROM dropboxed.comp laints LIMIT 1; | Permitted | Permitted. Succeeded and returned row 1 (status: Resolved). |
| 2 | postgres | DROP TABLE dropboxed.comp laints; | Denied / Prevented | Blocked. Relational foreign key constraints prevented accidental table dropping. |
| 3 | dropboxed_repo rt | SELECT count(*) FROM dropboxed.comp laints; | Permitted | Permitted. Read-only access allowed; returned all 59 complaints; |
| 4 | dropboxed_repo rt | UPDATE dropboxed.comp laints SET status = ‘Resolved’ WHERE complaint_id = 1; | Denied | Denied. ERROR: permission denied for table complaints. Read-only role cannot modify data. |
| 5 | dropboxed_back up | SELECT count(*) FROM dropboxed_users ; | Permitted | Permitted. Backup role successfully read the table, returning all 10 user records. |

Evidence

### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | pawpaw_app | SELECT * FROM pet LIMIT 1; | Permitted | Permitted. Statement succeeded (PASS). |
| 2 | pawpaw_app | DELETE FROM audit_log; | Denied | Denied. ERROR: permission denied for table audit_log (PASS). |
| 3 | pawpaw_report | SELECT * FROM user_account; | Denied | Denied. ERROR: permission denied for table user_account (PASS). |
| 4 | pawpaw_auditor | SELECT * FROM audit_log; | Permitted | Permitted. Statement succeeded (PASS). |
| 5 | pawpaw_auditor | UPDATE audit_log SET action_descripti on='x'; | Denied | Denied. ERROR: permission denied for table audit_log (PASS). |
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 4 – HealthBridge Clinic Management System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | hb_staff | SELECT patient_id FROM patients LIMIT 1; | Permitted | SET patient_id ------------ 3 (1 row) |
| 2 | hb_staff | UPDATE doctors SET first_name = first_name; | Denied | SET ERROR: permission denied for table doctors |
| 3 | hb_staff | DROP TABLE patients; | Denied | SET ERROR: must be owner of table patients |
| 4 | hb_app | SELECT count(*) FROM appointments; | Permitted | SET count ------- 3 (1 row) |
| 5 | hb_admin | SELECT count(*) FROM patients; | Permitted | SET count ------- 3 (1 row) |
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | shioricafe_app_l ogin | SELECT * FROM shioricafe_sche ma.category LIMIT 1; | Permitted | SET category_id / category_name / is_drink_categor y / created_at / updated_at -------------+----- ----------+-------- -----------+------- -------------------- ----+-------------- ----------------- 7 / Hot Beverages / f / 2026-11-08 02:50:53.563493 +08 / 2026-11-08 02:50:53.563493 +08 (1 row) |
| 2 | shioricafe_app_l ogin | UPDATE shioricafe_sche ma.category SET category_name = category_name WHERE category_id = 1; | Permitted | SET UPDATE 0 |
| 3 | shioricafe_app_l ogin | DROP TABLE shioricafe_sche ma.category | Denied | SET ERROR: must be owner of table category |
| 4 | shioricafe_reado nly_login | SELECT count(*) FROM shioricafe_sche ma.reservation; | Permitted | SET count ------- 0 (1 row) |
| 5 | shioricafe_reado nly_login | INSERT INTO shioricafe_sche ma.category (category_name) VALUES ('ZZ_TEST'); | Denied | SET ERROR: permission denied for table category |
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 6 – Car Rental Management System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | carrental_app | SELECT * FROM rental LIMIT 1; | Permitted | fee / rental_status / estimated_cost / final_cost / rate_id / approved_at / created_at -----------+------- ------+------------ +------------------ ---+--------------- ------+------------ ------------+------ ----+-------------- ---+--------------- --+---------------- -+----------------- -----+------------- ---------+--------- ---+------------+-- -------------+----- -----------+------- -----+---------+--- ----------+-------- -------------------- 1 / 1 / 8 / 2026-11-07 00:00:00 / 2026-11-08 00:00:00 / / 0.00 / / / / / / 0.00 / 0.00 / Pending / 1500.00 / / 3 / / 2026-11-06 21:01:45.235398 (1 row) |
| 2 | carrental_app | DELETE FROM audit_log; | Denied | ERROR: permission denied for table audit_log |
| 3 | carrental_report | SELECT * FROM customer; | Denied | ERROR: permission denied for table customer |
| 4 | carrental_auditor | SELECT * FROM audit_log; | Permitted | audit_id / staff_id / action_type / table_name / record_id / action_descripti on / action_datetime ----------+-------- --+-------------+-- ----------+-------- ---+--------------- -----+------------- ---- (0 rows) |
| 5 | carrental_auditor | UPDATE audit_log SET action_descripti on='x'; | Denied | ERROR: permission denied for table audit_log |
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 7 – Applicant Management System (AMS)

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | hr_user | SELECT * FROM applicant; | Permitted. | Permitted. The Activity 4 roles and grants were successfully |

|  | captured and restored by the backup. |
|---|---|
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 8 – Catering Management System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | catering_api | SELECT * FROM customer LIMIT 1; | Permitted | Permitted. Statement succeeded (PASS). |
| 2 | catering_api | DELETE FROM admin; | Denied | Denied. ERROR: permission denied for table admin (PASS). |
| 3 | catering_report | SELECT * FROM customer; | Denied | Denied. ERROR: permission denied for table customer (PASS). |
| 4 | catering_ops | SELECT * FROM reservation LIMIT 1; | Permitted | Permitted. Statement succeeded (PASS). |
| 5 | catering_ops | UPDATE inventory SET quantity = quantity; | Denied | Denied. ERROR: permission denied for table inventory (PASS). |
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 9 – Batumbakal Gym Membership Management System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | gym_app | SELECT * FROM members LIMIT 1; | Permitted | SET member_id / first_name / last_name / email / contact_number / emergency_cont act / status / trainer_id -----------+------- -----+-----------+- ------------------+ ----------------+-- -----------------+- -------+----------- - 2 / Michael / Torres / michael@gmail. com / 09221234567 / 09231234567 / Active / 2 (1 row) |
| 2 | gym_app | UPDATE membership_pla ns SET price = price WHERE plan_id = 1; | Permitted | SET UPDATE 1 |
| 3 | gym_app | DROP TABLE members; | Denied | SET ERROR: must be owner of table members |
| 4 | gym_readonly | SELECT count(*) FROM payments; | Permitted | SET count ------- 5 (1 row) |
| 5 | gym_readonly | UPDATE membership_pla ns SET price = price; | Denied | SET ERROR: permission denied for table membership_pla ns |

### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 10 – UniSync

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | unisync_app | SELECT * FROM account LIMIT 1; | Permitted | Permitted (Allowed by account_select policy USING (true)) |
| 2 | unisync_app | UPDATE account SET account_name = 'Updated Name' WHERE account_id = 1; | Permitted | Permitted (Allowed only for own row where account_id = app_account_id( )) |
| 3 | unisync_app | DELETE FROM event WHERE event_id = 1; | Denied | Denied (No DELETE privilege granted to unisync_runtime _grp; soft deletes via UPDATE are required) |
| 4 | unisync_auditor | SELECT organization_na me FROM organization LIMIT 1; | Permitted | Permitted (unisync_readon ly_grp holds explicit SELECT grants on organization tables) |
| 5 | unisync_auditor | INSERT INTO venue (account_id, venue_name, location) VALUES (1, 'Test', 'Test'); | Denied | Denied (unisync_readon ly_grp has no INSERT privileges; restricted to SELECT only) |
### Activity 6 (Backup, Restore and Recovery) – VI. Access Control After Restore – Group 11 – ReserveIT: Classroom and Material Reservation System

| # | Account | Statement | Expected (Permitted / Denied) | Actual Result |
|---|---|---|---|---|
| 1 | a4_app | SELECT * FROM room LIMIT 1; | Permitted | Permitted. Statement succeeded and returned 1 row. |
| 2 | a4_app | DELETE FROM reservation WHERE reservation_id = 1; | Denied | Denied. ERROR: permission denied for table reservation. |
| 3 | a4_report | SELECT password_hash FROM app_user; | Denied | Denied. ERROR: permission denied for table app_user. |
| 4 | a4_entry | INSERT INTO reservation (user_id, room_id, reservation_date, start_time, end_time, purpose) VALUES (1, 1, '2027-01-15', '09:00', '10:00', 'Test'); | Permitted | Permitted. INSERT 0 1 succeeded (rolled back, nothing saved). |
| 5 | a4_audit | DELETE FROM reservation WHERE reservation_id = 1; | Denied | Denied. ERROR: permission denied for table reservation. |
