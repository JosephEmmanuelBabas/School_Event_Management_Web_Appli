# Activity 5 (Database Monitoring, Maintenance and Performance)

Source: Group 2 Activity 5.pdf (Group 2, BSIT 3-2, PUP San Pedro – Eventer: High School Event Management System).

## Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 1 – DropBoxed: An Environmental Complaint Application for Household Water Quality

Monitoring in San Pedro

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that dropboxed_db is online and operational, verifies the physical storage space occupied on the cluster, and monitors active client connections. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'dropboxed' GROUP BY table_schema; |
| Output or Screenshot |  |
| Interpretation Verifies schema integrity by confirming that all 8 relational tables (users, staff, locations, complaint_categories, complaints, complaint_assignments, attachments, status_logs) exist under Group 1's isolated dropboxed schema. |  |
| # | Command / Check |
| 3 | SELECT pid, usename, client_addr, state, query_start, query FROM pg_stat_activity WHERE datname = current_database() ORDER BY query_start NULLS LAST; |
| Output or Screenshot Interpretation |  |
| Inspects current database sessions to confirm that client processes are executing normally without locking bottlenecks, transaction deadlocks, or long-running stalled queries. |  |
| # | Command / Check |
| 4 | \du dropboxed* |
| Output or Screenshot Interpretation Confirms that the Activity 4 role hierarchy (dropboxed_runtime_grp, dropboxed_readonly_grp, dropboxed_dba_grp) remains active and enforced on the PostgreSQL instance. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 3 – PAWPAW: Veterinary Appointment and Pet Management System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot |  |
| Interpretation Confirms that group3_Pawpaw is online and operational, verifies the physical storage space occupied on the cluster, and monitors active client connections. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'public' GROUP BY table_schema; |
| Output or Screenshot Interpretation Verifies schema integrity by confirming that all 14 relational tables (appointment, appointment_service, audit_log, auth_session, medical_record, notification, owner, password_reset_code,pet,prescription,service,user_account,vaccination,veterinarian) exist under Group 3's public schema |  |
| # | Command / Check |
| 3 | SELECT pid, usename, client_addr, state, query_start, query FROM pg_stat_activity WHERE datname = current_database() ORDER BY query_start NULLS LAST; |
| Output or Screenshot |  |

Interpretation Inspects current database sessions to confirm that client processes are executing normally without locking bottlenecks, transaction deadlocks, or long-running stalled queries.

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 4 – HealthBridge Clinic Management System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_database())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that grp03_projectdb is online and operational, shows the storage space it uses, and shows how many clients are connected. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' GROUP BY table_schema; |
| Output or Screenshot Interpretation Confirms the 11 HealthBridge tables exist in the public schema, so the full schema was built. |  |
| # | Command / Check |
| 3 | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' ORDER BY table_name; |
| Output or Screenshot Interpretation Shows how many records each table holds, which tells you the database contains data and is in use. |  |
| # | Command / Check |
| 4 | SELECT relname AS table_name, pg_size_pretty(pg_total_relation_size(relid)) AS total_size FROM pg_stat_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 5; |
| Output or Screenshot Interpretation Lists the five largest tables, which helps with spotting growth and planning storage |  |
| # | Command / Check |
| 5 | SELECT rolname, rolcanlogin, rolsuper FROM pg_roles WHERE rolname LIKE 'hb_%' ORDER BY rolname; |
| Output or Screenshot Interpretation Confirms hb_admin, hb_staff and hb_app exist, only hb_app can log in, and none is a superuser. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 5 – SHIORI Café: Study Café Reservation and Ordering System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_database())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that grp10_shioricafedb is online and operational, shows the storage space it uses, and shows how many clients are connected. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'shioricafe_schema' AND table_type = 'BASE TABLE' GROUP BY table_schema; |
| Output or Screenshot Interpretation Confirms the 17 SHIORI Café tables exist in shioricafe_schema, so all five migrations were applied. |  |
| # | Command / Check |
| 3 | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'shioricafe_schema' AND table_type = 'BASE TABLE' ORDER BY table_name; |
| Output or Screenshot |  |
| Interpretation Shows how many records each table holds. Tables with data show the database is in use, and empty ones (such as orders or payments) mean those features haven’t been used yet. |  |
| # | Command / Check |
| 4 | SELECT relname AS table_name, pg_size_pretty(pg_total_relation_size(relid)) AS total_size FROM pg_stat_user_tables WHERE schemaname = 'shioricafe_schema' ORDER BY pg_total_relation_size(relid) DESC LIMIT 5; |
| Output or Screenshot Interpretation Lists the five largest tables, which helps with spotting growth and planning storage. |  |
| # | Command / Check |
| 5 | SELECT rolname, rolcanlogin, rolsuper FROM pg_roles WHERE rolname LIKE 'app\_%' OR rolname LIKE 'shioricafe\_%' ORDER BY rolname; |
| Output or Screenshot Interpretation Confirms the three group roles (no login) and three login accounts exist, and that none is a superuser. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 6 – Car Rental Management System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that dropboxed_db is online and operational, verifies the physical storage space occupied on the cluster, and monitors active client connections. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'dropboxed' GROUP BY table_schema; |
| Output or Screenshot Interpretation Verifies schema integrity by confirming that all 17 relational tables (audit_log, cancellation, customer, damage_fee, damage_incident, driver_license, inspection_item, inspection_photo,payment,rental,rental_rate,rental_terms,staff,vehicle,vehicle_category,vehicl e_inspection,vehicle_maintenance) exist under Group 6's public schema. |  |
| # | Command / Check |
| 3 | SELECT pid, usename, client_addr, state, query_start, query FROM pg_stat_activity WHERE datname = current_database() ORDER BY query_start NULLS LAST; |
| Output or Screenshot Interpretation Inspects current database sessions to confirm that client processes are executing normally without locking bottlenecks, transaction deadlocks, or long-running stalled queries. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 7 – Applicant Management System (AMS)

| # | Command / Check |
|---|---|
| 1 | SELECT pg_size_pretty(pg_database_size('grp07_appli cantdb')) AS db_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = 'grp07_applicantdb') AS active_connections; |
| Output or Screenshot Query complete 00:00:00.837 Interpretation Shows the total disk space the database occupies and the number of active sessions currently connected, proving the database is online and accessible. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 8 – Catering Management System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation |  |
| .Confirms that catering_management_db is online and operational, verifies the storage space it occupies on the cluster, and monitors active client connections. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'public' GROUP BY table_schema; |
| Output or Screenshot Interpretation Verifies schema integrity by confirming that all 12 tables (admin, cancellation, customer, employee, event_assignment, inventory, menu_item, package, payment, reservation, reservation_menu, session) exist under the public schema. The first 11 come from schema.sql, and session is the admin login session store. |  |
| # | Command / Check |
| 3 | SELECT pid, usename, client_addr, state, query_start, query FROM pg_stat_activity WHERE datname = current_database() ORDER BY query_start NULLS LAST; |
| Output or Screenshot Interpretation |  |

Inspects current database sessions to confirm that client processes are executing normally, with no locking bottlenecks, deadlocks or long-running stalled queries. Sessions should be idle or briefly active, and catering_api should appear as the application’s login instead of postgres.

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 9 – Batumbakal Gym Membership Management System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that grp99_gymdb is online and operational, shows the storage space it uses, and shows how many clients are connected. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' GROUP BY table_schema; |
| Output or Screenshot Interpretation Confirms the 8 gym tables exist in the public schema, so the full schema was built. |  |
| 3 | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' ORDER BY table_name; |
| Output or Screenshot Interpretation Shows how many records each table holds, which tells you the database contains data and is in use. |  |
| # | Command / Check |
| 4 | SELECT relname AS table_name, pg_size_pretty(pg_total_relation_size(relid)) AS total_size FROM pg_stat_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 5; |
| Output or Screenshot Interpretation Lists the five largest tables, which helps with spotting growth and planning storage. |  |
| 5 | SELECT rolname, rolcanlogin, rolsuper FROM pg_roles WHERE rolname LIKE 'gym\_%' ORDER BY rolname; |
| Output or Screenshot Interpretation Confirms the gym_app and gym_readonly accounts exist, can log in, and are not superusers. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 10 – UniSync: A University Event Scheduling and Registration System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that grp10_unisyncdb is online and operational, shows the storage space it uses, and shows how many clients are connected. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' GROUP BY table_schema; |
| Output or Screenshot Interpretation Confirms the 8 UniSync tables exist in the public schema, so init.sql ran completely. |  |
| # | Command / Check |
| 3 | SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' ORDER BY table_name; |
| Output or Screenshot Interpretation Shows how many records each table holds. The sample data is loaded, and notification is empty because no notifications have been generated. |  |
| # | Command / Check |
| 4 | SELECT relname AS table_name, pg_size_pretty(pg_total_relation_size(relid)) AS total_size FROM pg_stat_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 5; |
| Output or Screenshot Interpretation Lists the five largest tables, which helps with spotting growth and planning storage. registration is the largest because it grows with every event sign-up. |  |
| # | Command / Check |
| 5 | SELECT rolname, rolcanlogin, rolsuper FROM pg_roles WHERE rolname LIKE 'unisync\_%' ORDER BY rolname; |
| Output or Screenshot Interpretation Confirms the three group roles (no login) and three login accounts exist, and that none is a superuser. |  |

### Activity 5 (Database Monitoring, Maintenance and Performance) – III. Health and Activity Evidence – Group 11 – ReserveIT: Classroom and Material Reservation System

| # | Command / Check |
|---|---|
| 1 | SELECT current_database() AS db_name, pg_size_pretty(pg_database_size(current_data base())) AS total_size, (SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()) AS active_connections; |
| Output or Screenshot Interpretation Confirms that ReserveIT is online and operational, verifies the physical storage space the database occupies on the cluster, and monitors the number of active client connections. |  |
| # | Command / Check |
| 2 | SELECT table_schema, count(*) AS table_count FROM information_schema.tables WHERE table_schema = 'public' GROUP BY table_schema; |
| Output or Screenshot Interpretation Verifies schema integrity by confirming that all 8 relational tables (department, app_user, staff, room, material, reservation, reservation_material, penalty) exist under ReserveIT’s public schema. |  |
| # | Command / Check |
| 3 | SELECT pid, usename, client_addr, state, query_start, query FROM pg_stat_activity WHERE datname = current_database() ORDER BY query_start NULLS LAST; |

Output or Screenshot

Interpretation Inspects the current database sessions to confirm that client processes are running normally, with no locking bottlenecks or stalled queries. The sessions shown are in active or idle state only.
