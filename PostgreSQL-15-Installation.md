PostgreSQL 15 Installation Guide
Rocky Linux 9.7 (Blue Onyx) – ARM64 (aarch64)
📌 Overview

This document describes the standard operating procedure (SOP) for installing PostgreSQL 15 on:

Rocky Linux 9.7
ARM64 (aarch64)
Using PGDG official repository

This guide is production-ready and follows enterprise best practices.

1️⃣ Verify Operating System
cat /etc/os-release
uname -m


Expected Output:

Rocky Linux 9.7
aarch64

2️⃣ Update System
sudo dnf update -y
sudo reboot

3️⃣ Install Base Utilities
sudo dnf install -y cloud-utils-growpart wget vim gcc jq screen bash-completion \
    ca-certificates rsync parted telnet python3 python3-psycopg2 \
    lsof gpg sysstat iotop iftop net-tools unzip zip man psmisc curl parallel \
    atop tmux tcpdump hping3 htop acl

4️⃣ Configure Repositories
4.1 Install PGDG Repository (ARM64)
sudo dnf install -y \
https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-aarch64/pgdg-redhat-repo-latest.noarch.rpm

4.2 Disable Default PostgreSQL Module
sudo dnf -qy module disable postgresql

4.3 Enable CRB Repository (Required for Devel Packages)
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --set-enabled crb


Verify:

dnf repolist enabled


You should see:

baseos
appstream
crb
pgdg15
5️⃣ Install PostgreSQL 15
5.1 Production Installation (Recommended)
sudo dnf install -y postgresql15-server postgresql15-contrib

5.2 Install Development Packages (Optional)

⚠️ Only required if compiling extensions.

sudo dnf install -y perl-IPC-Run
sudo dnf install -y postgresql15-devel gcc

6️⃣ Configure Linux Limits

Create limits configuration:

sudo tee /etc/security/limits.d/postgresql.conf > /dev/null << EOF
postgres soft nofile 262144
postgres hard nofile 262144
root soft nofile 262144
root hard nofile 262144
EOF


Set permissions:

sudo chmod 644 /etc/security/limits.d/postgresql.conf

7️⃣ Prepare Directory Structure
sudo mkdir -p -m 755 /home/postgres/scripts
sudo mkdir -p -m 755 /home/postgres/outputs
sudo chown -R postgres:postgres /home/postgres

8️⃣ Optional: Custom Data Directory

If using a dedicated mount (Recommended for Production):

sudo mkdir /pgdata
sudo chown -R postgres:postgres /pgdata
sudo chmod 700 /pgdata

9️⃣ Initialize Database Cluster
Default Location
sudo /usr/pgsql-15/bin/postgresql-15-setup initdb --data-checksums

Custom Directory
sudo -u postgres /usr/pgsql-15/bin/initdb \
    -D /pgdata \
    --data-checksums

🔟 Configure PostgreSQL Environment Profile
sudo -u postgres tee -a /var/lib/pgsql/.pgsql_profile > /dev/null << EOF
export PGDATA=/var/lib/pgsql/15/data
export PG_COLOR=always
export PATH=/usr/pgsql-15/bin:$PATH
export LD_LIBRARY_PATH=/usr/pgsql-15/lib/
export PGHOME=/var/lib/pgsql
export PGOUTPUTS=/home/postgres/outputs
export PGSCRIPTS=/home/postgres/scripts
export PGHBA=\$PGDATA/pg_hba.conf
export PGCONF=\$PGDATA/postgresql.conf
export PGAUTOCONF=\$PGDATA/postgresql.auto.conf
export PGLOG=\$PGDATA/log
export PGWAL=\$PGDATA/pg_wal
EOF


Reload profile:

sudo su - postgres


Verify:

echo $PGDATA

1️⃣1️⃣ Enable and Start PostgreSQL
sudo systemctl enable --now postgresql-15


Check status:

sudo systemctl status postgresql-15

1️⃣2️⃣ Verify Installation
sudo -u postgres psql -c "SELECT version();"


Expected:

PostgreSQL 15.x on aarch64-redhat-linux-gnu

1️⃣3️⃣ Install Optional Extensions

Search:

dnf search pg_repack
dnf search pg_partman


Install:

sudo dnf install -y pg_repack_15
sudo dnf install -y pg_partman_15

1️⃣4️⃣ Reboot Validation
sudo reboot


After reboot:

ps -ef | grep postgres

🔐 Production Recommendations
Always initialize with --data-checksums
Use separate mount points for:
PGDATA
WAL
Avoid installing postgresql15-devel on production unless required
Use tuned profile:
sudo tuned-adm profile throughput-performance

✅ Installation Completed

PostgreSQL 15 is now successfully installed on Rocky Linux 9.7 (ARM64).