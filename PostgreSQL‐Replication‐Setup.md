

<img width="1901" height="638" alt="image" src="https://github.com/user-attachments/assets/24a66b3b-09e0-4ee2-b6b3-06d82f200069" />





PostgreSQL 15 Installation Guide on CentOS 7 (Step by Step)

# Prerequisites
# Two CentOS 7 nodes (64-bit)
# Node1 (Master): 192.168.2.118
# Node2 (Slave): 192.168.2.185

PostgreSQL 15 Installation Steps

Rocky Linux 9.7 (Blue Onyx)

This guide explains how to install PostgreSQL 15 and perform the initial configuration on a new Rocky Linux 9.7 host.

Step 1 – Update Host Machine
sudo dnf update -y

Step 2 – Install Required Default Packages
sudo dnf install -y cloud-utils-growpart sudo wget vim gcc jq screen bash-completion \
    ca-certificates rsync parted telnet python3 python3-psycopg2 \
    lsof gpg sysstat iotop iftop net-tools unzip zip man psmisc curl parallel \
    atop tmux tcpdump hping3 htop acl

Step 3 – Install PostgreSQL 15 Repository (PGDG)

Rocky Linux 9 uses module streams, so first install the official PostgreSQL repository:

sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm

Step 4 – Disable Default PostgreSQL Module

This prevents modular filtering conflicts.

sudo dnf -qy module disable postgresql

Step 5 – Install PostgreSQL 15 Packages
sudo dnf install -y postgresql15-server postgresql15-contrib

<img width="1901" height="877" alt="image" src="https://github.com/user-attachments/assets/9eafb006-e62e-41b3-bb06-d1caecd856b3" />



NOTE: postgresql15-devel and gcc are required only on application/database build servers (e.g., paycore DB).

Step 6 – Configure Linux Limits for PostgreSQL

To prevent file descriptor limitations:

sudo tee /etc/security/limits.d/postgresql.conf > /dev/null << EOF
postgres soft nofile 262144
postgres hard nofile 262144
root soft nofile 262144
root hard nofile 262144
EOF

sudo chmod 644 /etc/security/limits.d/postgresql.conf

Step 7 – Create Required Directories
sudo mkdir -p -m 755 /home/postgres/scripts
sudo mkdir -p -m 755 /home/postgres/outputs
sudo chown -R postgres:postgres /home/postgres

Step 7a – Configure Custom Data Mount (If Using /bldata)
sudo chown -R postgres:postgres /bldata
sudo chmod 700 /bldata

Step 8 – Initialize PostgreSQL 15 Database

Rocky 9 uses /usr/pgsql-15/bin path.

sudo -u postgres /usr/pgsql-15/bin/initdb -D /var/lib/pgsql/15/data --data-checksums


<img width="1901" height="538" alt="image" src="https://github.com/user-attachments/assets/a9f58db2-4ae1-4e37-899b-78a2b745cac6" />



OR if you prefer manual initdb:

sudo -u postgres /usr/pgsql-15/bin/initdb -D /var/lib/pgsql/15/data --data-checksums

Step 9 – Set PostgreSQL User Profile
sudo -u postgres tee -a /var/lib/pgsql/.pgsql_profile > /dev/null << EOF
export PGDATA=/var/lib/pgsql/15/data
export PG_COLOR=always
export PATH=/usr/pgsql-15/bin:$PATH
export LD_LIBRARY_PATH=/usr/pgsql-15/lib/
export PGHOME=/var/lib/pgsql
export PGOUTPUTS=/home/postgres/outputs
export PGSCRIPTS=/home/postgres/scripts
export PGHBA=/var/lib/pgsql/15/data/pg_hba.conf
export PGCONF=/var/lib/pgsql/15/data/postgresql.conf
export PGAUTOCONF=/var/lib/pgsql/15/data/postgresql.auto.conf
export PGLOG=/var/lib/pgsql/15/data/log/
export PGWAL=/var/lib/pgsql/15/data/pg_wal
EOF

Step 10 – Enable and Start PostgreSQL 15 Service
sudo systemctl enable --now postgresql-15


Verify status:

sudo systemctl status postgresql-15
<img width="1901" height="506" alt="image" src="https://github.com/user-attachments/assets/e84ce6f5-7db7-4845-a49e-35624b3c14b0" />


Step 11 – Verify Installation
sudo -u postgres psql -c "SELECT version();"

<img width="1115" height="174" alt="image" src="https://github.com/user-attachments/assets/4896ffd5-9fd5-41c1-b830-efe272ea737d" />

Expected output should show:

PostgreSQL 15.x on x86_64-pc-linux-gnu

✅ PostgreSQL 15 on Rocky Linux 9.7 is now installed and running