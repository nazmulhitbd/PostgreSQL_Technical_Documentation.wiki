**PostgreSQL 15 – Master-Slave Replication Setup**

> * Primary (Master) Node: 192.168.128.2
> * Replica (Slave) Node: 192.168.128.3
> * PostgreSQL 15
> * Custom data directory: /pgdata
> * Database for replication: dbanazmul


Step 1 – Install PostgreSQL 15 on Both Nodes
# On Master & Replica

# Enable replication connections in postgresql.conf
-- Login as postgres
sudo -i -u postgres psql

-- Enable listening on all addresses
ALTER SYSTEM SET listen_addresses = '*';

-- WAL configuration for replication
ALTER SYSTEM SET wal_level = 'replica';
ALTER SYSTEM SET max_wal_senders = 10;
ALTER SYSTEM SET wal_keep_size = '1GB';

-- Archiving settings
ALTER SYSTEM SET archive_mode = 'on';
ALTER SYSTEM SET archive_command = '/bin/true';

-- Enable hot standby for replicas
ALTER SYSTEM SET hot_standby = 'on';

-- Reload PostgreSQL to apply changes
SELECT pg_reload_conf();



# Enable replication connections in postgresql.conf
sudo -u postgres tee -a /pgdata/postgresql.conf > /dev/null << EOF
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
wal_keep_size = '1GB'
archive_mode = on
archive_command = '/bin/true'
hot_standby = on
EOF

Restart PostgreSQL
sudo systemctl restart postgresql-15

Step 3 – Configure pg_hba.conf on Master
Allow replication from replica
host    replication    replica_user    192.168.128.3/32    scram-sha-256

sudo systemctl reload postgresql-15

Step 4 – Create Replication User
-- Login as postgres
sudo -i -u postgres psql

-- Create replication role
CREATE ROLE replica_user REPLICATION LOGIN ENCRYPTED PASSWORD 'replica_password';

Step 5 – Prepare Replica Node
Stop PostgreSQL on replica
sudo systemctl stop postgresql-15

Clean old data
sudo rm -rf /pgdata/*

# Base backup from master
sudo -u postgres pg_basebackup -h 192.168.128.2 -D /pgdata -U replica_user -Fp -Xs -P -R
/usr/pgsql-14/bin/pg_basebackup -h 192.168.111.58 -U replica -p 5432 -D /var/lib/pgsql/14/data/ -P -Xs -R -c fast --create-slot --slot=pt_poc_db02


-R automatically creates standby.signal and replication settings.

Step 6 – Configure Replica (Optional tuning)
# Edit postgresql.conf if needed
sudo -u postgres tee -a /pgdata/postgresql.conf > /dev/null << EOF
hot_standby = on
EOF


No need to manually configure recovery.conf in PostgreSQL 15 — pg_basebackup -R handles it by creating standby.signal.

Step 7 – Start Replica Node
sudo systemctl enable --now postgresql-15
sudo systemctl status postgresql-15

Step 8 – Verify Replication
-- On Master
sudo -i -u postgres psql -c "SELECT * FROM pg_stat_replication;"

-- On Replica
sudo -i -u postgres psql -c "SELECT pg_is_in_recovery();"

Master should show the replica connection
Replica should return true for pg_is_in_recovery()
Step 9 – Optional: Test Failover (Manual)
Stop master:
sudo systemctl stop postgresql-15

Promote replica:
sudo -u postgres pg_ctl -D /pgdata promote

Verify pg_is_in_recovery() now returns false on promoted node
✅ Result
PostgreSQL 15 master-slave replication is active.
Master serves writes; replica replicates in near real-time.
Failover can be performed manually for testing.