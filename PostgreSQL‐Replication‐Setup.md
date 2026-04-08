

<img width="1901" height="638" alt="image" src="https://github.com/user-attachments/assets/24a66b3b-09e0-4ee2-b6b3-06d82f200069" />

s




PostgreSQL 15 Installation Guide on CentOS 7 (Step by Step)

# Prerequisites
# Two CentOS 7 nodes (64-bit)
# Node1 (Master): 192.168.2.118
# Node2 (Slave): 192.168.2.185
# VirtualBox or physical machine with internet access
# OS user for PostgreSQL administration: nazmul.bhuiyan

**Step 0: OS User Setup**
**Create user**
**sudo useradd -m -d /home/nazmul.bhuiyan nazmul.bhuiyan**

**Set password**
**sudo passwd nazmul.bhuiyan**

**Optional: Give sudo privileges**
**sudo usermod -aG wheel nazmul.bhuiyan**

**Optional: Set default shell**
**sudo chsh -s /bin/bash nazmul.bhuiyan**

**Verify user**
**su - nazmul.bhuiyan**
**sudo whoami   # should return 'root'**

**Step 1: Install System Utilities (Optional but Recommended)**

**Install monitoring, network, and utility tools:**

**sudo yum install -y sudo wget vim bash-completion sysstat rsync net-tools \**
**tmux python3 python3-psycopg2 unzip zip man iotop iftop atop htop tcpdump \**
**hping3 parallel psmisc parted cloud-utils-growpart gcc acl telnet gpg**

**Step 2: Add PostgreSQL Official Repository**
**Install PGDG repository**
**sudo yum install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm**

**Clean cache & make yum cache**
**sudo yum clean all**
**sudo yum makecache**

**Disable CentOS default PostgreSQL module**
**sudo yum -qy module disable postgresql**

**Step 3: Install PostgreSQL 15 Packages**
**Server, Contrib, and Dev**
**sudo yum install -y postgresql15-server postgresql15-contrib postgresql15-devel**

**Optional: Install PostgreSQL 14 packages if needed**
**sudo yum install -y postgresql14-server postgresql14-contrib postgresql14-devel**

**Optional Extensions / Tools**
**sudo yum install -y pg_top pg_repack_15 pgaudit_15 pg_partman_15**

**pg_top → monitor DB processes**
**pg_repack → reclaim space without downtime**
**pgaudit → auditing**
**pg_partman → partition management**
**Step 4: Initialize PostgreSQL Database Cluster**
**sudo /usr/pgsql-15/bin/postgresql-15-setup initdb**

**Step 5: Enable & Start PostgreSQL**
**sudo systemctl enable postgresql-15**
**sudo systemctl start postgresql-15**

**Step 6: Verify Installation**
**psql --version**
**sudo systemctl status postgresql-15**
