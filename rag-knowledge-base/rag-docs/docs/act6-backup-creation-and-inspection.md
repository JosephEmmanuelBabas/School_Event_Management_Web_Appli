# Activity 6 (Backup, Restore and Recovery)

Source: Group 2 Activity 6.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| Item | Details |
|---|---|
| Command used | pg_dump -U postgres -h localhost -p 5432 -F c -d dropboxed_db -f "C:\dropboxed_backups\dropboxed_backup.d ump" |
| Backup file name | dropboxed_backup.dump |
| File size | 49,802 bytes (~49 KB) |
| Checksum | ede9c90fc19807884d2bae35e2c6839f2b0e68 948470a161d515715dd98d9e8c |
| Date/time | 11/07/26 |
| Errors | N/A |
| Archive listing evidence |  |

Interpretation: The archive listing verifies that the custom dump file is valid and readable. The table of contents confirms complete backup of the dropboxed schema, all 8 relational tables, primary/foreign key constraints, and sequences without data corruption.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\pawpaw_backups pg_dump -U pawpaw_backup -h localhost -p 5432 -Fc -d group3_Pawpaw -f C:\pawpaw_backups\group3_Pawpaw_activit y6.dump Get-Item C:\pawpaw_backups\group3_Pawpaw_activit y6.dump / Select Name, Length, LastWriteTime Get-FileHash C:\pawpaw_backups\group3_Pawpaw_activit y6.dump -Algorithm SHA256 pg_restore --list C:\pawpaw_backups\group3_Pawpaw_activit y6.dump |
| Backup file name | group3_Pawpaw_activity6.dump |
| File size | 47kb |
| Date/time | Nov 07 11/7/2026 11:27:48 AM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation: The archive listing proves that the backup file is not corrupted and correctly contains the internal table definitions (like appointment and medical_record) that can be targeted for restoration.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 4 – HealthBridge Clinic Management System

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\healthbridge_backups .\pg_dump -U postgres -h localhost -p 5432 -Fc -d grp03_projectdb -f "C:\healthbridge_backups\healthbridge_back up.dump" Get-Item C:\healthbridge_backups\healthbridge_backu p.dump / Select Name, Length, LastWriteTime Get-FileHash C:\healthbridge_backups\healthbridge_backu p.dump -Algorithm SHA256 .\pg_restore --list C:\healthbridge_backups\healthbridge_backu p.dump |
| Backup file name | healthbridge_backup.dump |
| File size | 47,008 bytes (~46 KB) |
| Checksum | 4FC3D5F7B7A2A9114FE173C2601843EA4 317989204C6F04D67D3EDF8531B2525 |
| Date/time | 11/09/2026 12:07:10 AM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:. The archive listing verifies that the custom-format dump file is valid and readable. The table of contents (132 entries) confirms a complete backup of the grp03_projectdb database, including all 11 tables (such as patients, appointments, medical_notes, prescriptions, and billing), the 2 views (appointment_details and visit_records), the pgcrypto extension, primary/foreign key constraints, indexes, and sequences. The table data entries are present, so the backup was made without data corruption.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\shiori_backups .\pg_dump -U postgres -h localhost -p 5432 -Fc -d grp10_shioricafedb -f "C:\shiori_backups\shiori_backup.dump" Get-Item C:\shiori_backups\shiori_backup.dump / Select Name, Length, LastWriteTime Get-FileHash C:\shiori_backups\shiori_backup.dump -Algorithm SHA256 .\pg_restore --list C:\shiori_backups\shiori_backup.dump |
| Backup file name | shiori_backup.dump |
| File size | 85,911 bytes (~84 KB) |
| Checksum | A83B9AC4C3DBB2F5024023810F1C426E DB673D7C1858EAC78E9A0065CA996BC6 |
| Date/time | 11/09/2026 12:14:30 AM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:. The archive listing verifies that the custom-format dump file is valid and readable. The table of contents (197 entries) confirms a complete backup of the grp10_shioricafedb database and its shioricafe_schema schema, including all 17 tables (such as reservation, order, order_item, menu_item, and payment_transaction), the 3 views (v_order_summary, v_order_item_summary, v_payment_summary), the btree_gist extension, 3 functions, 4 triggers, primary/foreign key constraints, the reservation no-overlap exclusion constraint, indexes, and sequences. The table data entries are present, so the backup was made without data corruption.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 6 – Car Rental Management System

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\carrental_backups pg_dump -U carrental_backup -h localhost -p 5432 -Fc -d car_rental_db -f C:\carrental_backups\car_rental_db_activity6. dump Get-Item C:\carrental_backups\car_rental_db_activity6. dump / Select Name, Length, LastWriteTime Get-FileHash C:\carrental_backups\car_rental_db_activity6. dump -Algorithm SHA256 pg_restore --list C:\carrental_backups\car_rental_db_activity6. dump |
| Backup file name | car_rental_db_activity6.dump |
| File size | 87kb |
| Checksum | 4CC7D9E808FFA9394D019CAF3F99F72A6 4C3D410ED54872E7903782515C5A020 |
| Date/time | 11/8/2026 11:15:23 PM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:The archive listing shows that the backup file is readable by pg_restore and contains the internal definitions of the database objects, including the rental, customer, vehicle, and payment tables, which can be targeted for restoration.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 7 – Applicant Management System (AMS)

| Item | Details |
|---|---|
| Command used | pg_dump -U postgres -h localhost -p 5432 -Fc -d grp07_applicantdb -f grp07_applicant_activity6.dump pg_restore --list grp07_applicant_activity6.dump |
| Backup file name | grp07_applicant_activity6.dump |
| File size | 25kb |
| Date/time | Nov 06 2026 22:21:39 GMT+0800 |
| Errors | N/A |

Archive listing evidence: pg_restore -l grp07_backup.dump and take a screenshot of the table of contents output.

Interpretation: The archive listing proves that the backup file is not corrupted and correctly contains the internal table definitions (like applicant and position) that can be targeted for restoration.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 8 – Catering Management System

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\catering_backups pg_dump -U postgres -h localhost -p 5432 -Fc -d catering_management_db -f C:\catering_backups\catering_management_d b_activity6.dump Get-Item C:\catering_backups\catering_management_d b_activity6.dump / Select Name, Length, LastWriteTime Get-FileHash C:\catering_backups\catering_management_d b_activity6.dump -Algorithm SHA256 pg_restore --list C:\catering_backups\catering_management_d b_activity6.dump |
| Backup file name | catering_management_db_activity6.dump |
| File size | 34 KB Expect a small file, a few tens of KB, because the database holds only seed data. |
| Checksum | 1BF373323884D |
| Date/time | 11/8/2026 9:22:54 PM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:The backup completed without errors and produced a valid custom-format archive of catering_management_db. The non-zero file size, current timestamp and SHA-256 checksum confirm the file was written and can be checked for corruption later. pg_restore --list shows the tables, data and constraints are inside the archive. A restore test into a separate database is the next step to prove full recoverability.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 9 – Batumbakal Gym Membership Management System

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\batumbakal_backups .\pg_dump -U postgres -h localhost -p 5432 -Fc -d grp99_gymdb -f "C:\batumbakal_backups\batumbakal_backup .dump" Get-Item C:\batumbakal_backups\batumbakal_backup. dump / Select Name, Length, LastWriteTime Get-FileHash C:\batumbakal_backups\batumbakal_backup. dump -Algorithm SHA256 .\pg_restore --list C:\batumbakal_backups\batumbakal_backup. dump |
| Backup file name | batumbakal_backup.dump |
| File size | 26,911 bytes (~26 KB) |
| Checksum | AD3547C381D38C7A4CDA9C3188EBB979 97E0E515D4B5D26D4916E8CB71DDECBB |
| Date/time | 11/09/2026 12:20:24 AM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:. The archive listing verifies that the custom-format dump file is valid and readable. The table of contents (83 entries) confirms a complete backup of the grp99_gymdb database, including all 8 tables (members, memberships, membership_plans, payments, trainers, classes, class_enrollments, and attendance), their table data entries, primary/foreign key constraints, the unique_active_membership index, and sequences, with no signs of data corruption.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 10 – UniSync

| Item | Details |
|---|---|
| Command used | New-Item -ItemType Directory C:\unisync_backups .\pg_dump -U postgres -h localhost -p 5432 -Fc -d grp10_unisyncdb -f "C:\unisync_backups\unisync_backup.dump" Get-Item C:\unisync_backups\unisync_backup.dump / Select Name, Length, LastWriteTime Get-FileHash C:\unisync_backups\unisync_backup.dump -Algorithm SHA256 .\pg_restore --list C:\unisync_backups\unisync_backup.dump |
| Backup file name | unisync_backup.dump |
| File size | 64,731 bytes (~63 KB) |
| Checksum | E69E003DBF64B4A8D33380F44BAB9D4E 6A96D8F8441F1C78504BFC4AEC65B795 |
| Date/time | 11/09/2026 12:24:27 AM |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:. The archive listing verifies that the custom-format dump file is valid and readable. The table of contents (107 entries) confirms a complete backup of the grp10_unisyncdb database, including all 8 tables (account, organization, membership, event, venue, event_schedule, registration, and notification), their table data entries, primary/foreign key constraints, unique constraints, indexes, and sequences, with no signs of data corruption.

### Activity 6 (Backup, Restore and Recovery) – IV. Backup Creation and Inspection – Group 11 – ReserveIT: Classroom and Material Reservation System

| Item | Details |
|---|---|
| Command used | pg_dump -U postgres -h localhost -p 5432 -F c -d ReserveIT -f "C:\reserveit_backups\ReserveIT_activity6.du mp" |
| Backup file name | ReserveIT_activity6.dump |
| File size | 45,564 bytes (~44.5 KB) |
| Checksum | BC33279A3E4469FDA12CBA67DC8BB20 B350A49CBEF808D89262F10E2DF980F8E |
| Date/time | 11/09/26 |
| Errors | N/A |
| Archive listing evidence: |  |

Interpretation:The archive listing confirms that the custom-format dump file ReserveIT_activity6.dump was created successfully and is valid and readable by pg_restore. The command pg_dump -U postgres -h localhost -p 5432 -F c -d ReserveIT completed with no errors, which indicates that the ReserveIT database (Classroom and Material Reservation System) was backed up in full. The resulting file is 45,564 bytes (~44.5 KB), a reasonable size for a small development database, and its SHA-256 checksum (BC33279A...DF980F8E) was recorded so the file’s integrity can be verified later against corruption or tampering. The archive’s table of contents lists the database’s tables along with their table data entries, primary and foreign key constraints, unique constraints, indexes, and sequences, showing that both the structure and the data were captured. There are no signs of data corruption, so the backup was completed on 11/09/26 and can be used for restoration.
