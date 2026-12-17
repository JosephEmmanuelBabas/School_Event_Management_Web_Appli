# Activity 4 (Cross-Group Project Setup and Access Control)

Source: Group 2 Activity 4.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | dropboxed_app | SELECT * FROM dropboxed.comp laints LIMIT 1; | Allowed: Retrieves authorized complaint records. | Returned 1 row successfully (200 OK / tuples displayed). |
| Evidence: |  |  |  |  |
| 2 | dropboxed_app | INSERT INTO dropboxed.comp laints (user_id, category_id, location_id, description, status) VALUES (1, 1, 1, 'Tap water is discolored and yellowish', 'Pending'); | Allowed: Inserts new complaint using serial sequence. | INSERT 0 1 executed successfully. |
| Evidence: |  |  |  |  |
| 3 | dropboxed_repo rt | SELECT category_name, description FROM dropboxed.comp laint_categories; | Allowed: Reads category lookup data. | Displayed seeded categories. |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | pawpaw_app | SELECT * FROM user_account; | Allowed: Retrieves authorized user_accounts records. | Returned all records row successfully from user_accounts table |
| Evidence: |  |  |  |  |
| 2 | pawpaw_app | DROP TABLE user_account; | Denied: Permission error (DDL statement not granted). | Denied:ERROR: must be owner of table user_account |
| Evidence: |  |  |  |  |
| 3 | pawpaw_app | SELECT * FROM pet; | Allowed: Retrieves registered pet profiles. | Returned records of pet profiles that is registered |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 4 – HealthBridge Clinic Management System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | hb_app | SELECT patient_id, first_name, last_name FROM patients; | Allowed: Retrieves patient records. | Allowed: Returned the patient records (2 rows). |
| Evidence: |  |  |  |  |
| 2 | hb_app | DROP TABLE patients; | Denied: Permission error (DDL statement not granted). | Denied: ERROR: must be owner of table patients |
| Evidence: |  |  |  |  |
| 3 | hb_app | INSERT INTO doctors (first_name, last_name, specialty_id, email) VALUES ('Test', 'Doc', 1, 't@x.com'); | Denied: doctors is read-only for hb_staff/hb_app. | Denied: ERROR: permission denied for table doctors |
| 4 | hb_app | DELETE FROM doctors WHERE doctor_id = 1; | Denied: DELETE is not granted on doctors. | Denied: ERROR: permission denied for table doctors |
| 5 | hb_app | TRUNCATE TABLE appointments; | Denied: TRUNCATE is not granted. | Denied: ERROR: permission denied for table appointments |
| 6 | hb_app | CREATE TABLE test_tbl (id int); | Denied: CREATE is not granted on schema public. | Denied: ERROR: permission denied for schema public |
| 7 | hb_app | INSERT INTO staff_users (first_name, last_name, email, password_hash, role) VALUES ('A', 'B', 'a@b.com', 'x', 'admin'); | Denied: Only SELECT and UPDATE are granted on staff_users. | Denied: ERROR: permission denied for table staff_users |
| 8 | hb_app | UPDATE staff_users SET role = 'admin' WHERE email = 'staff@healthbri dge.com'; | Allowed: UPDATE is granted on staff_users. | Allowed: UPDATE 1 |
| 9 | hb_staff | ALTER TABLE patients ADD COLUMN test_col text; | Denied: Only the table owner can alter it. | Denied: ERROR: must be owner of table patients |
| 10 | hb_admin | DROP TABLE staff_users; | Denied: hb_admin has table privileges but is not the owner. | Denied: ERROR: must be owner of table staff_users |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | shioricafe_app_l ogin | SELECT menu_item_id, item_name, current_price FROM shioricafe_sche ma.menu_item; | Allowed: Retrieves menu items. | Allowed: Returned the menu item records. |
| Evidence: |  |  |  |  |
| 2 | shioricafe_app_l ogin | DROP TABLE shioricafe_sche ma.customer; | Denied: Permission error (DDL statement not granted). | Denied: ERROR: must be owner of table customer |
| Evidence: |  |  |  |  |
| 3 | shioricafe_reado nly_login | INSERT INTO shioricafe_sche ma.category (category_name) VALUES ('Test'); | Denied: Read-only role cannot insert. | Denied: ERROR: permission denied for table category |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 6 – Car Rental Management System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | carrental_app | SELECT * FROM customer; | Allowed: Retrieves authorized customers records. | It successfully retrieves customer records |
| Evidence: |  |  |  |  |
| 2 | carrental_app | DROP TABLE customer; | Denied: Permission error (DDL statement not granted). | Denied:ERROR must be owner of table user_account |
| Evidence: |  |  |  |  |
| 3 | carrental_app | CREATE USER test_user WITH PASSWORD '123'; | Denied: permission denied to create role | Denied: ERROR: permission denied to create role |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 7 – Management System (Applicant AMS)

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | hr_user | SELECT * FROM interview LIMIT 1; | Allowed | Allowed |
| Evidence: |  |  |  |  |
| 2 | applicant_user | SELECT * FROM position LIMIT 1; | Allowed | Allowed |
| Evidence: |  |  |  |  |
| 3 | applicant_user | INSERT INTO applicant (first_name, last_name, email, phone) VALUES ('Test', 'User', 'test@test.com', '09123456789'); | allowed | Allowed |
| 4 | applicant_user | SELECT * FROM interview; | Denied | Denied (Permission denied) |
| 5 | applicant_user | DELETE FROM application WHERE application_id = 1; ; | Denied | Denied (Permission denied) |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 8 – Catering Management System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | catering_api | SELECT * FROM customer; | Allowed: retrieves customer records (the customer portal login needs every column). | It successfully retrieves customer records. |
| Evidence: |  |  |  |  |
| 2 | catering_api | DROP TABLE customer; | Denied: permission error (DDL not granted, account is not the table owner). | Denied: ERROR: must be owner of table customer |
| Evidence: |  |  |  |  |
| 3 | catering_api | CREATE USER test_user WITH PASSWORD '123'; | Denied: permission denied to create role. | Denied: ERROR: permission denied to create role |
| Evidence: |  |  |  |  |
| 4 | catering_api | INSERT INTO admin(username , password_hash) VALUES ('x','x'); | Denied: the API can only read admin; accounts are created by create-admin.js as the owner. | Denied: ERROR: permission denied for table admin |
| Evidence: |  |  |  |  |
| 5 | catering_report | SELECT password_hash FROM customer; | Denied: password hashes are hidden from the read-only role by column-level grants. | Denied: ERROR: permission denied for table customer |
| Evidence: |  |  |  |  |
| 6 | catering_report | UPDATE reservation SET status = status; | Denied: the read-only role has SELECT only. | Denied: ERROR: permission denied for table reservation |
| Evidence: |  |  |  |  |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 9 – Batumbakal Gym Membership Management System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | gym_app | SELECT member_id, first_name, last_name, status FROM members; | Allowed: Retrieves member records. | Allowed: Returned the member records (5 rows). |
| Evidence: |  |  |  |  |
| 2 | gym_app | DROP TABLE members; | Denied: Permission error (DDL statement not granted). | Denied: ERROR: must be owner of table members |
| Evidence: |  |  |  |  |
| 3 | gym_readonly | INSERT INTO trainers (first_name, last_name) VALUES ('Test', 'Trainer'); | Denied: Read-only role cannot insert. | Denied: ERROR: permission denied for table trainers |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 10 – UniSync: A University Event Scheduling and Registration System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | unisync_app | SELECT account_id, account_name, email FROM account LIMIT 3; | Allowed: Retrieves account records. | Allowed: Returned 3 account records. |
| Evidence: |  |  |  |  |
| 2 | unisync_app | DELETE FROM registration WHERE registration_id = 1; | Denied: Runtime group has no DELETE (soft deletes only). | Denied: ERROR: permission denied for table registration |
| Evidence: |  |  |  |  |
| 3 | unisync_auditor | SELECT password_hash FROM account LIMIT 1; | Denied: password_hash is excluded from the read-only group. | Denied: ERROR: permission denied for table account |

### Activity 4 (Cross-Group Project Setup and Access Control) – V. Verification Results – Group 11 – ReserveIT: Classroom and Material Reservation System

| # | Account | Statement | Expected Result | Actual Result |
|---|---|---|---|---|
| 1 | a4_app | DROP TABLE room; | Denied: permission error (DDL not granted, the account is not the table owner). | Denied: ERROR: must be owner of table room |
| Evidence: |  |  |  |  |
| 2 | a4_report | SELECT password_hash FROM app_user; | Denied: password hashes are hidden from the read-only role by column-level grants. | Denied: ERROR: permission denied for table app_user |
| Evidence: |  |  |  |  |
| 3 | a4_entry | INSERT INTO reservation (user_id, room_id, reservation_date, start_time, end_time, purpose) VALUES (1, 1, '2027-01-15', '09:00', '10:00', 'Test'); | Allowed: the data-entry account can add new reservation requests. | INSERT 0 1 executed successfully (rolled back, nothing saved). |
| Evidence: |  |  |  |  |
| 4 | a4_audit | DELETE FROM reservation WHERE reservation_id = 1; | Denied: the auditor can inspect records but cannot change them. | Denied: ERROR: permission denied for table reservation |
| Evidence: |  |  |  |  |
