# PostgreSQL 15 Installation Guide
### # Rocky Linux 9.7 (Blue Onyx) – ARM64 (aarch64)

* OS: Rocky Linux 9.7 (Blue Onyx)
* Architecture: ARM64 (aarch64)
* Master IP: 192.168.128.2
* Replica IP: 192.168.128.3



**01. Install Base Utilities**

> `sudo dnf install -y cloud-utils-growpart wget vim gcc jq screen bash-completion \`
> `ca-certificates rsync parted telnet python3 python3-psycopg2 \`
> `lsof gpg sysstat iotop iftop net-tools unzip zip man psmisc curl parallel \`
> `atop tmux tcpdump hping3 htop acl`

**02. Install PGDG Repository (ARM64)**

> `sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-aarch64/pgdg-redhat-repo-latest.noarch.rpm`
 `sudo dnf -qy module disable postgresql`

**Enable CRB Repository (Required for Devel Packages)**

> `sudo dnf install -y dnf-plugins-core`
> `sudo dnf config-manager --set-enabled crb`

**03. Install PostgreSQL 15**
**Production Installation (Recommended)**

> `sudo dnf install -y postgresql15-server postgresql15-contrib`

**Install Development Packages (Optional)**

> `sudo dnf install -y perl-IPC-Run`
> `sudo dnf install -y postgresql15-devel gcc`

**03. Configure Linux Limits**

* > `sudo tee /etc/security/limits.d/postgresql.conf > /dev/null << EOF`
* > `postgres soft nofile 262144`
* > `postgres hard nofile 262144`
* > `root soft nofile 262144`
* > `root hard nofile 262144`
* > `EOF`

> `sudo chmod 644 /etc/security/limits.d/postgresql.conf`

**04. Prepare Directory Structure**

> * `sudo mkdir -p -m 755 /home/postgres/scripts`
> * `sudo mkdir -p -m 755 /home/postgres/outputs`
> * `sudo chown -R postgres:postgres /home/postgres`

**05 Optional: Custom Data Directory**

> * `sudo mkdir /pgdata`
> * `sudo chown -R postgres:postgres /pgdata`
> * `sudo chmod 700 /pgdata`

**06. Initialize Database Cluster**
> * sudo -u postgres /usr/pgsql-15/bin/initdb -D /var/lib/pgsql/15/data --data-checksums
<img width="1354" height="501" alt="image" src="https://github.com/user-attachments/assets/32fb548f-3851-4288-80ca-001954f1ef8f" />


**07. Configure PostgreSQL Environment Profile**

> * `sudo -u postgres tee -a /var/lib/pgsql/.pgsql_profile > /dev/null << EOF`
> * `export PGDATA=/var/lib/pgsql/15/data`
> * `export PG_COLOR=always`
> * `export PATH=/usr/pgsql-15/bin:$PATH`
> * `export LD_LIBRARY_PATH=/usr/pgsql-15/lib/`
> * `export PGHOME=/var/lib/pgsql`
> * `export PGOUTPUTS=/home/postgres/outputs`
> * `export PGSCRIPTS=/home/postgres/scripts`
> * `export PGHBA=\$PGDATA/pg_hba.conf`
> * `export PGCONF=\$PGDATA/postgresql.conf`
> * `export PGAUTOCONF=\$PGDATA/postgresql.auto.conf`
> * `export PGLOG=\$PGDATA/log`
> * `export PGWAL=\$PGDATA/pg_wal`
> * `EOF`


**08. Enable and Start PostgreSQL**
* > `sudo systemctl enable --now postgresql-15`
* > `sudo systemctl status postgresql-15`

**09. Verify Installation**
> `sudo -u postgres psql -c "SELECT version();"`


09. Install Optional Extensions
Search:
> `dnf search pg_repack`
> `dnf search pg_partman`

Install:
> `sudo dnf install -y pg_repack_15`
> `sudo dnf install -y pg_partman_15`


After reboot:
> `ps -ef | grep postgres`

<img width="1315" height="392" alt="image" src="https://github.com/user-attachments/assets/f6e19cdf-ff22-4bd9-a08c-ec509a2307f2" />

**Cheching PostgreSQL Version**
> sudo -u postgres psql -c "SELECT version();"

<img width="1350" height="113" alt="image" src="https://github.com/user-attachments/assets/31bc75df-36a0-4365-9346-9fe91b7f87b7" />

> ### **🔐 Production Recommendations**
> ### **Always initialize with --data-checksums**
> ### **Use separate mount points for:**
> ### **PGDATA**
> ### **WAL**
> ### **Avoid installing postgresql15-devel on production unless required**



✅ Installation Completed

PostgreSQL 15 is now successfully installed on Rocky Linux 9.7 (ARM64).