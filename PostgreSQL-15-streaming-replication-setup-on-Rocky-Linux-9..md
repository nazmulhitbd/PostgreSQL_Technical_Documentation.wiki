**Step-by-step PostgreSQL 15 streaming replication setup on Rocky Linux 9 with:**

**Node1 Master: 192.168.128.2**
**Node2 Standby: 192.168.128.3**

**We’ll use physical streaming replication (primary → standby).**

* **Step 0: Pre-requisites**
* **PostgreSQL 15 installed on both nodes.**
* **postgres user exists.**
* **Firewall allows port 5432 between nodes.**
* **Both servers synchronized in time (NTP recommended).**
* **SELinux either permissive or properly configured.**


**Step 1: Configure Master (Primary)**

**Set necessary parameters (you can use ALTER SYSTEM):**
> * ALTER SYSTEM SET listen_addresses = '*';
> * ALTER SYSTEM SET wal_level = 'replica';
> * ALTER SYSTEM SET max_wal_senders = 10;
> * ALTER SYSTEM SET wal_keep_size = '2GB';
> * ALTER SYSTEM SET max_replication_slots = 10;  -- important for slots
> * ALTER SYSTEM SET archive_mode = 'on';
> * ALTER SYSTEM SET archive_command = '/bin/true';

**Optional**
**1.1 Update postgresql.conf**
**Edit /var/lib/pgsql/15/data/postgresql.conf:**

* **listen_addresses = '*'            # Allow connections from standby**
* **wal_level = replica               # Needed for streaming replication**
* **max_wal_senders = 10              # Number of standby connections**
* **wal_keep_size = '2GB'             # Size of WAL to keep**
* **archive_mode = on**
* **archive_command = '/bin/true'     # If using WAL archiving**
* **hot_standby = on                  # For standby, not required on primary but harmless**


**1.2 Update pg_hba.conf**
**Add replication permission for standby:**
* `Allow replication connection from standby IP`
* `host replication replicator 192.168.128.3/32 md5`
* `replicator is a replication user we will create next.`


> SELECT pg_reload_conf();

<img width="1241" height="263" alt="image" src="https://github.com/user-attachments/assets/ec6e8ded-fffc-4c33-b2cd-1531a717fcc3" />


**1.3 Create Replication User**
**Connect to PostgreSQL on master:**
* `CREATE ROLE replicator REPLICATION LOGIN PASSWORD 'replica123';`

**1.4 Restart PostgreSQL**
* `sudo systemctl restart postgresql-15`
* `sudo systemctl status postgresql-15`


**Step 2: Prepare Standby (Replica)**
**2.1 Stop PostgreSQL on Standby**
> sudo systemctl stop postgresql-15

**2.2 Clear old data (if any)**
> sudo rm -rf /var/lib/pgsql/15/data/*

**2.3 Base Backup from Master**
**Test Connection:**
> * psql -h 192.168.128.2 -U replicator -p 5432 -d postgres --password
> * Password: replica123

**Passwordless Authenticaiton for replicator user:**
* `vi ~/.pgpass`
* `192.168.128.2:5432:*:replicator:replica123`
* `chmod 0600 ~/.pgpass`


> `/usr/pgsql-15/bin/pg_basebackup \`
>   `-h 192.168.128.2 \`
>   `-U replicator \`
>   `-p 5432 \`
>   `-D /var/lib/pgsql/15/data/ \`
>   `-P -Xs -R -c fast \`
>   `--create-slot \`
>   `--slot=node2-db-standby`

> Enter password: replica123
> This copies all data files from master to standby.

<img width="654" height="203" alt="image" src="https://github.com/user-attachments/assets/a782a672-22a5-40c8-9660-477de538f983" />


**2.4 Create standby.signal**
* `cd /var/lib/pgsql/15/data`
* `sudo touch standby.signal`

**2.5 Configure postgresql.conf on Standby**
* > `Edit /var/lib/pgsql/15/data/postgresql.conf:`
* > `hot_standby = on           # Allow queries on standby`
* > `primary_conninfo = 'host=192.168.128.2 port=5432 user=replicator password=replica123 application_name=standby1'`

**Optional (for logs/monitoring):**
> `wal_receiver_status_interval = 10s`

**2.6 Start PostgreSQL on Standby**
* `sudo systemctl start postgresql-15`
* `sudo systemctl status postgresql-15`

**Master Node1: ps -ef|grep postgres**

<img width="999" height="212" alt="image" src="https://github.com/user-attachments/assets/966d3d82-b8c9-45fb-9ec4-c4c32ad26a75" />

**Standby Node2: ps -ef|grep postgres**

<img width="999" height="162" alt="image" src="https://github.com/user-attachments/assets/8b82c494-4d75-4beb-ae58-5e2e90a3e068" />


**Step 3: Validate Replication**

**On Master:**
**-- Check WAL senders**
> `SELECT * FROM pg_stat_replication;`
<img width="688" height="532" alt="image" src="https://github.com/user-attachments/assets/202b37f4-827a-4e6c-950a-5d037a26ff1f" />

> SELECT * FROM pg_replication_slots;
<img width="678" height="343" alt="image" src="https://github.com/user-attachments/assets/d7ee91a3-b6c2-4189-bc09-cbbc83250e5a" />


**On Standby:**
**-- Check if standby is in recovery**
> SELECT pg_is_in_recovery(); -- should return 't'

<img width="533" height="235" alt="image" src="https://github.com/user-attachments/assets/a65bf9f2-4b07-4b63-af79-0c525f2bcd91" />


**Test replication:**
**-- On master**
* `CREATE TABLE test_rep (id INT, name TEXT);`
* `INSERT INTO test_rep VALUES (1, 'nazmul');`



✅ Notes / Best Practices

> * Replication user should be replication-only (NO superuser).
> * WAL archiving can be enabled for PITR (Point-in-Time Recovery).
> * pg_stat_replication shows connected standbys and WAL streaming status.
> * Regularly monitor pg_wal directory on primary to avoid filling disk.
