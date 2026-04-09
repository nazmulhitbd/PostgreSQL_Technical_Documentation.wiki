step-by-step PostgreSQL 15 streaming replication setup on Rocky Linux 9 with:
Node1 Master: 192.168.128.2
Node2 Standby: 192.168.128.3

We’ll use physical streaming replication (primary → standby).

Step 0: Pre-requisites
PostgreSQL 15 installed on both nodes.
postgres user exists.
Firewall allows port 5432 between nodes.
Both servers synchronized in time (NTP recommended).
SELinux either permissive or properly configured.


Step 1: Configure Master (Primary)
1.1 Update postgresql.conf

Edit /var/lib/pgsql/15/data/postgresql.conf:
listen_addresses = '*'            # Allow connections from standby
wal_level = replica               # Needed for streaming replication
max_wal_senders = 10              # Number of standby connections
wal_keep_size = '2GB'             # Size of WAL to keep
archive_mode = on
archive_command = '/bin/true'     # If using WAL archiving
hot_standby = on                  # For standby, not required on primary but harmless

1.2 Update pg_hba.conf

Add replication permission for standby:
# Allow replication connection from standby IP
host replication replicator 192.168.128.3/32 md5
replicator is a replication user we will create next.

1.3 Create Replication User

Connect to PostgreSQL on master:
CREATE ROLE replicator REPLICATION LOGIN PASSWORD 'replica123';

1.4 Restart PostgreSQL
sudo systemctl restart postgresql-15
sudo systemctl status postgresql-15


Step 2: Prepare Standby (Replica)
2.1 Stop PostgreSQL on Standby
sudo systemctl stop postgresql-15

2.2 Clear old data (if any)
sudo rm -rf /var/lib/pgsql/15/data/*

2.3 Base Backup from Master
sudo -u postgres pg_basebackup -h 192.168.128.2 -D /var/lib/pgsql/15/data -U replicator -v -P --wal-method=stream

Enter password: replica123
This copies all data files from master to standby.

2.4 Create standby.signal
cd /var/lib/pgsql/15/data
sudo touch standby.signal

2.5 Configure postgresql.conf on Standby
Edit /var/lib/pgsql/15/data/postgresql.conf:
hot_standby = on           # Allow queries on standby
primary_conninfo = 'host=192.168.128.2 port=5432 user=replicator password=replica123 application_name=standby1'

Optional (for logs/monitoring):
wal_receiver_status_interval = 10s

2.6 Start PostgreSQL on Standby
sudo systemctl start postgresql-15
sudo systemctl status postgresql-15

Step 3: Validate Replication

On Master:
-- Check WAL senders
SELECT * FROM pg_stat_replication;

On Standby:
-- Check if standby is in recovery
SELECT pg_is_in_recovery(); -- should return 't'

Test replication:
-- On master
CREATE TABLE test_rep (id INT, name TEXT);
INSERT INTO test_rep VALUES (1, 'nazmul');

-- On standby
SELECT * FROM test_rep;  -- Should return the row inserted on master



✅ Notes / Best Practices

Replication user should be replication-only (NO superuser).
WAL archiving can be enabled for PITR (Point-in-Time Recovery).
pg_stat_replication shows connected standbys and WAL streaming status.
Regularly monitor pg_wal directory on primary to avoid filling disk.
