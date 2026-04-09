**PostgreSQL 15 – Applying Tuning Parameters**

**Once PostgreSQL is installed and the database is running, you can apply server-specific tuning parameters based on your hardware, workload, and application load.**


**Configure Client Authentication (pg_hba.conf) The pg_hba.conf file controls how clients authenticate with PostgreSQL. Edit the file:**

> sudo vim /var/lib/pgsql/15/data/pg_hba.conf

* `remote all host TCP connections`
* `host    all                       all                          0.0.0.0/0       scram-sha-256`

* `Replication user authentication`
* `Primary server IP`
* `host    replication               replica                      <Primary_Server_IP>/32    scram-sha-256`
* `Replica server IP`
* `host    replication               replica                      <Replica_Server_IP>/32    scram-sha-256`


> * **Login to PostgreSQL Shell**
> * Switch to the postgres Linux user
> * > sudo -i -u postgres
> * Log in to psql
> * > psql


**-- =========================**
**-- CONNECTION & SSL SETTINGS**
**-- =========================**
* `ALTER SYSTEM SET listen_addresses = '*';       -- Accept connections from all IPs`
* `ALTER SYSTEM SET ssl = 'on';                   -- Enable SSL`
* `ALTER SYSTEM SET ssl_ca_file = 'root.crt';     -- CA certificate for SSL`
* `ALTER SYSTEM SET ssl_ciphers = 'HIGH:!aNULL';  -- Secure ciphers only`

**-- =========================**
**-- WAL / ARCHIVING SETTINGS**
**-- =========================**
* `ALTER SYSTEM SET archive_mode = 'on';           -- Enable WAL archiving (required for PITR)`
* `ALTER SYSTEM SET archive_command = '/bin/true';-- Use real command in production, '/bin/true' is for testing`
* `ALTER SYSTEM SET wal_buffers = '<value>';      -- e.g., 16MB; memory for WAL writes`
* `ALTER SYSTEM SET min_wal_size = '<value>';     -- Minimum WAL size (e.g., 1GB)`
* `ALTER SYSTEM SET max_wal_size = '<value>';     -- Maximum WAL size before checkpoint (e.g., 4GB)`
* `ALTER SYSTEM SET checkpoint_completion_target = '<value>'; -- Spread I/O over checkpoint period (0.7–0.9)`

**-- =========================**
**-- MEMORY SETTINGS**
**-- =========================**
* `ALTER SYSTEM SET shared_buffers = '<value>';        -- ~25–40% of server RAM; PostgreSQL buffer cache`
* `ALTER SYSTEM SET effective_cache_size = '<value>';  -- ~50–75% of server RAM; for query planner`
* `ALTER SYSTEM SET work_mem = '<value>';              -- Memory per sort/hash operation; adjust based on max connections`
* `ALTER SYSTEM SET maintenance_work_mem = '<value>';  -- Memory for VACUUM, CREATE INDEX, ALTER TABLE`

**-- =========================**
**-- PARALLEL & WORKER SETTINGS**
**-- =========================**
* `ALTER SYSTEM SET max_worker_processes = '<value>';               -- Total background workers (default: 8)`
* `ALTER SYSTEM SET max_parallel_workers_per_gather = '<value>';   -- Parallel queries per statement (2–4 typical)`
* `ALTER SYSTEM SET max_parallel_workers = '<value>';              -- Maximum parallel workers across DB`
* `ALTER SYSTEM SET max_parallel_maintenance_workers = '<value>';  -- Parallel workers for maintenance (index build)`

**-- =========================**
**-- QUERY PLANNING & IO SETTINGS**
**-- =========================**
* `ALTER SYSTEM SET default_statistics_target = '<value>';  -- Higher = more accurate query plans (default 100)`
* `ALTER SYSTEM SET random_page_cost = '<value>';           -- SSD: 1.1, HDD: 4.0; cost of random I/O`
* `ALTER SYSTEM SET effective_io_concurrency = '<value>';   -- SSD: 200–300; concurrent I/O operations`
* `ALTER SYSTEM SET compute_query_id = 'on';               -- Assigns unique IDs to queries for tracking`

**-- =========================**
**-- LOGGING SETTINGS**
**-- =========================**
> * -- Reset debug / syslog settings (production safe)
* ` ALTER SYSTEM RESET syslog_facility;`
*  `ALTER SYSTEM RESET syslog_ident;`
*  `ALTER SYSTEM RESET syslog_sequence_numbers;`
*  `ALTER SYSTEM RESET syslog_split_messages;`
*  `ALTER SYSTEM RESET event_source;`
*  `ALTER SYSTEM RESET log_min_messages;`
*  `ALTER SYSTEM RESET log_min_error_statement;`
*  `ALTER SYSTEM RESET log_min_duration_sample;`
*  `ALTER SYSTEM RESET log_statement_sample_rate;`
*  `ALTER SYSTEM RESET log_transaction_sample_rate;`
*  `ALTER SYSTEM RESET log_startup_progress_interval;`
*  `ALTER SYSTEM RESET debug_print_parse;`
*  `ALTER SYSTEM RESET debug_print_rewritten;`
*  `ALTER SYSTEM RESET debug_print_plan;`
*  `ALTER SYSTEM RESET debug_pretty_print;`
*  `ALTER SYSTEM RESET log_duration;`
*  `ALTER SYSTEM RESET log_error_verbosity;`
*  `ALTER SYSTEM RESET log_hostname;`
*  `ALTER SYSTEM RESET log_parameter_max_length;`
*  `ALTER SYSTEM RESET log_parameter_max_length_on_error;`
*  `ALTER SYSTEM RESET log_replication_commands;`

> * -- Recommended production logging
* ` ALTER SYSTEM SET log_destination = 'stderr';   -- Logs written to files`
*  `ALTER SYSTEM SET logging_collector = 'on';     -- Enable logging collector`
*  `ALTER SYSTEM SET log_rotation_age = '1d';      -- Rotate logs daily`
*  `ALTER SYSTEM SET log_rotation_size = '0';      -- Do not rotate by size`
*  `ALTER SYSTEM SET log_truncate_on_rotation = 'on'; -- Overwrite logs on rotation`
*  `ALTER SYSTEM SET log_checkpoints = 'on';      -- Log checkpoints`
*  `ALTER SYSTEM SET log_connections = 'on';      -- Log successful connections`
*  `ALTER SYSTEM SET log_disconnections = 'off';  -- Optional: skip disconnections`
*  `ALTER SYSTEM SET log_lock_waits = 'on';       -- Log long lock waits`
*  `ALTER SYSTEM SET log_temp_files = 0;          -- Log all temp files`
*  `ALTER SYSTEM SET log_min_duration_statement = '8s'; -- Log queries > 8s`
*  `ALTER SYSTEM SET log_autovacuum_min_duration = '1s'; -- Log autovacuum actions`
*  `ALTER SYSTEM SET log_line_prefix = '< time=%m app=%a host=%h user=%u db=%d pid=%p line=%l trx=%x query_id=%Q> '; `
*  `ALTER SYSTEM SET log_recovery_conflict_waits = 'on'; `
*  `ALTER SYSTEM SET log_statement = 'mod';       -- Logs DML statements`
*  `ALTER SYSTEM SET log_filename = 'postgresql-<hostname>-%a.log'; -- Replace <hostname> with server hostname`

**-- =========================**
**-- EXTENSIONS & SECURITY**
**-- =========================**
* ` ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements,auto_explain'; -- Useful for monitoring & query analysis`
*  `ALTER SYSTEM SET password_encryption = 'scram-sha-256';  -- Use modern encryption for user passwords`

**-- =========================**
**-- CONNECTION LIMITS**
**-- =========================**
* ` ALTER SYSTEM SET max_connections = '2000';                 -- Max allowed connections`
*  `ALTER SYSTEM SET superuser_reserved_connections = '10';   -- Reserved for superusers`
*  `ALTER SYSTEM SET track_activity_query_size = '32768';     -- Track query text length`

**-- =========================**
**-- REPLICATION / HOT STANDBY (if building replicas)**

* ` ALTER SYSTEM SET statement_timeout TO '1h';  -- Avoid runaway queries`
*  `ALTER SYSTEM SET hot_standby_feedback = on;  -- Prevent replication conflicts`

**Create extension:**
> CREATE EXTENSION pg_stat_statements;


**=======Auto explain============**
* `ls /usr/pgsql-15/lib | grep auto_explain`

* `ALTER SYSTEM SET auto_explain.log_min_duration = '1s';`
* `ALTER SYSTEM SET auto_explain.log_analyze = on;`
* `ALTER SYSTEM SET auto_explain.log_buffers = on;`
* `ALTER SYSTEM SET auto_explain.log_timing = on;`
* `ALTER SYSTEM SET auto_explain.log_verbose = on;`
* `ALTER SYSTEM SET auto_explain.log_nested_statements = on;`

**You cannot use ALTER SYSTEM for most auto_explain parameters unless the module is already loaded via shared_preload_libraries.**


**Apply Changes Without Restart**
> SELECT pg_reload_conf();
