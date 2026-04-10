Production-grade Step-by-Step SOP for pgBackrest installation:

Primary → Node1 (192.168.128.2)
Standby → Node2 (192.168.128.3)
Repository → pgbackrest (192.168.128.4)
PostgreSQL 15
Dedicated pgBackRest repo server
SSH secured with forced command

**STEP 1 — Install pgBackRest (ALL SERVERS)**
**On node1, node2, pgbackrest**
* `sudo dnf install epel-release -y`
* `sudo dnf install pgbackrest -y`
<img width="1919" height="757" alt="image" src="https://github.com/user-attachments/assets/0cdfe1e2-f0dd-4823-ba35-f8530501a75b" />

* > `[postgres@node1 .ssh]$ pgbackrest version`
* > `pgBackRest 2.58.0`
* > `[postgres@node1 .ssh]$`

**STEP 2 — Repository Server Setup (192.168.128.4)**
**2.1 Create pgbackrest User**
* > `sudo groupadd pgbackrest`
* > `sudo useradd -g pgbackrest -m -d /home/pgbackrest -s /bin/bash pgbackrest`

**2.2 Create Required Directories**
* > `sudo mkdir -p /var/lib/pgbackrest`
* > `sudo mkdir -p /var/log/pgbackrest`
* > `sudo chown -R pgbackrest:pgbackrest /var/lib/pgbackrest`
* > `sudo chown -R pgbackrest:pgbackrest /var/log/pgbackrest`
* > `sudo chmod 750 /var/lib/pgbackrest`
* > `sudo chmod 750 /var/log/pgbackrest`

* **2.3 Create SSH Directory**
* > `sudo -u pgbackrest mkdir -m 750 /home/pgbackrest/.ssh`
* **2.4 Generate Repo SSH Key**
* > `sudo -u pgbackrest ssh-keygen -f /home/pgbackrest/.ssh/id_rsa -t rsa -b 4096 -N ""`

**STEP 3 — Client SSH Setup (Node1 & Node2)**
**On BOTH node1 and node2:**
* > `sudo -u postgres mkdir -p -m 750 /var/lib/pgsql/.ssh`
<img width="705" height="358" alt="image" src="https://github.com/user-attachments/assets/ac7e98a9-ca33-47b0-bc82-5f682430acb3" />

* > `sudo -u postgres ssh-keygen -f /var/lib/pgsql/.ssh/id_rsa -t rsa -b 4096 -N ""`

<img width="705" height="358" alt="image" src="https://github.com/user-attachments/assets/1b52767b-812f-4ae6-8842-266b8a3d4f5c" />




**STEP 4 — Copy Client Keys to Repo Server**
* **From node1:**
* > `cat /var/lib/pgsql/.ssh/id_rsa.pub`
* **From node2:**
* > `cat /var/lib/pgsql/.ssh/id_rsa.pub`

Append BOTH public keys to:
* > `[pgbackrest@pgbackrest .ssh]$ cat authorized_keys`
* > `no-agent-forwarding,no-X11-forwarding,no-port-forwarding,command="/usr/bin/pgbackrest ${SSH_ORIGINAL_COMMAND#* }" ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDIFfnD5tZ+XQ1nJyE3NdP1ceqWNTOWT7s7Zyl+mbra1sP59ngzQ7+wagpQqdv2EBNbeKOlqtNLiubtn5+qsl+YOI7yWD7az4a2VOY/ywgw9yCR09HXTyV7EepUD+HEQgJKuSxUU5ZlvDb0sZ8luODYQ8euDXHJrmpH95nIkT2WdbLHI+WbU3G9NZnvemsBFPbIoFM684Z+/1bH/Gn3hy655YdjLh0hL8uIPL6QDIxrMQXt0Vazt6+gxSgwfokQxX6ALKfR1p36CGu0JHJNoRuGdg4F0IORIs52MtuQbNgXbSrclo/bMnpYl8nvBTON8wd/7Fzann3TAXIrO9P7WixOIEjp87ROHbwjVyZRoCzeJ+jcSGhdDQ9Stv3e4H3cOmqGFYAET/OnUECnP0fiyemKcXu2Yu5hZuHRi1bqD8TR7DgLXlXa3K6Z7+czkHWPjexZzsS1cHX3tw8TOizaYaBEDEtkZqjEUdSmkzEiQZWv/ZQL6LkwuEg0aDu+yfiIn1nkluv7v8FuFsJDPumCrYTmh/qj05x4DkK0FQcuxOhryAASmi14FUrFA9qR/Q/1apNJQCKQrSmR3qjqm3jLgATQOiOhUkMYGRGftDzNvcISTJ5DXUeeAY4lB+U/PdRCStBlIgsHuHDBcFhwqVhuBQWypUEB8/OwDpjEJts/h4O7WQ== postgres@node1`
* > `no-agent-forwarding,no-X11-forwarding,no-port-forwarding,command="/usr/bin/pgbackrest ${SSH_ORIGINAL_COMMAND#* }" ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDYYom2yq+mAaxA/aCjmrvdK/+bBsNc/vEN0xelRtVyJ5dQ6BUuhV9CnlIJcoGqBj7ZHsd/uvK6xubCFp6t3y0mxTwe6J0BMEzsPIwGcQX/I8wMIFwbWPA/6+eehu6fRNTdLQXqC2ZidWvyntXnwfxWJtltTmkTcBJGt8xvDlcaNuj/YLolxnbnLH5YrmaPLVbx9lITgoiB/PR+zRkk6fD5D9PXwNJ7WmrZQVuF4+NNOo2W/Lak1nRTgRZVeP3TlVQ3YsQAVGbqwi6VM6RL2iBKMboZfre7do1wLFUIu9SXCftO4MSDsQbkjg9ifOQzz7ETeNjnltPMdIf1NLdxvbCKE8hPn0xq9tXpDtX5B61YRPIcS6tf7dZNNByI/TOhacXh864Qoo5FyovQmTRNREcbe/N58GcaUAiTUGVyQcajx2EJhaL6vsk63t/JcMIsgsVqu4bNvn/+THE10ijE/ixsYdE0QQnGnDeBEExumsIrAkUivxZubAZOTTw5LnFIoLNTJ3fh9UtjAYcvTSeHCkknooHXiXFyQV+9W2O5tSxA6e+iDChtuNmvBgqhTcN3irMDDubhJcffZQStm5V7dzVYcwkm5xQ5x8ukOI5SoJB8DEc82EYH433V7FKWHhmxnwKfDAmxu7a2rlb9F7W8DRaN1gO8wS1wsE7bcCZaq5U3HQ== postgres@node2`

* > `sudo chown pgbackrest:pgbackrest /home/pgbackrest/.ssh/authorized_keys`
* > `sudo chmod 600 /home/pgbackrest/.ssh/authorized_keys`


**STEP 5 — Copy Repo Key to Clients**
[postgres@node1 .ssh]$ cat authorized_keys
* > `no-agent-forwarding,no-X11-forwarding,no-port-forwarding,command="/usr/bin/pgbackrest ${SSH_ORIGINAL_COMMAND#* }" ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDq/gzDEsUbZBx3kF6rWHppT7vHAR2ZZfart0LP9L2TWV7cTTgcfMVILkfjGuzkQ8r6YEE//8J/4RLRCE+yPHdvYK3TU5AFIYr7deoSnPHnTbsbJQhbPb8DLPWceD8i0902U8n1Fc3UnBpv1ChihK2616DxZyXCFJfkRGh+KVXZJ5mYZivoLzNKjH3NGkX3k3iJrpwdYrlzS9UnNuXGY4bJHMCNnVbtNNVW26WO3XtC8xn9DkqOpEx8LBQs1EXvJ8j989XnTQKKt2IPn20XTi2WVQThz0gOdg/KRiM2qfvw7d17q7RjJMHWqtWGmYltu8BiwcRB2nud9YDQ4GGpbZ14IjuRyMIrBegIWHkWtQ8Is5zRhcuu/Z3sb7aHe0K84IqHcGxDwsvUSMrB38up/NhmTEckvDNlYuWzCYstRYUhu4PQ4ucOQElpVgqtl9YLzZiar/d9/GwK5oB+xOptpidY7PVZREvoNqZYgFEaWjXsqO1Ps3XRBUIewQ7U9mJ4QUsJce0PzZwxTDFf9B1hWL4RtwReB4hDNShGD+nnyEbU77yIUR4xkdsOaAJDg2WAwZoOoK4ubnoL/plOE0ODF1ZMqHT7tr9g9lABfGd3qTJqHU5Ng8PrUFYewL1KpNgU2FtlE1u61YCgmGVg+rK7OyHBicqins/1WtEyJMCTfa0yJw== pgbackrest@pgbackrest`

**STEP 6 — Test SSH Connectivity**
* > `sudo -u postgres ssh pgbackrest@192.168.128.4`
<img width="700" height="614" alt="image" src="https://github.com/user-attachments/assets/bf4006a7-2305-42b4-bffc-aed4c2e8c436" />
<img width="700" height="614" alt="image" src="https://github.com/user-attachments/assets/84acc6c6-4c92-48fa-b146-55e99f1dce19" />


**From repo:**
* > `sudo -u pgbackrest ssh postgres@192.168.128.2`
<img width="700" height="518" alt="image" src="https://github.com/user-attachments/assets/012b9bac-bbfc-46d8-8859-19d16361ffd9" />

* > `sudo -u pgbackrest ssh postgres@192.168.128.3`
<img width="675" height="618" alt="image" src="https://github.com/user-attachments/assets/0eceda75-b390-455a-bcee-0f1ab48f3ff4" />


**STEP 7 — Configure Repo Server pgbackrest.conf**

* * > `sudo vi /etc/pgbackrest.conf`
* > [global]
* > repo1-path=/var/lib/pgbackrest
* > repo1-retention-full=7
* > repo1-retention-diff=14
* > start-fast=y
* > backup-standby=y
* > compress-type=zst
* > process-max=4
* > log-level-console=info
* > log-level-file=detail

* > [prod]
* > pg1-host=192.168.128.2
* > pg1-path=/var/lib/pgsql/15/data
* > pg2-host=192.168.128.3
* > pg2-path=/var/lib/pgsql/15/data


**For Client:Node1 and Node2**
**sudo vi /etc/pgbackrest.conf **
* > [global]
* > repo1-host=192.168.128.4
* > repo1-host-user=pgbackrest
* > start-fast=y
* > process-max=4
* > log-level-file=detail
* > [prod]
* > pg1-path=/var/lib/pgsql/15/data

> chown pgbackrest.pgbackrest /etc/pgbackrest.conf
> sudo chmod 640 /etc/pgbackrest.conf

`vi /home/pgbackrest/scripts/backup.sh`

`chmod +x /home/pgbackrest/scripts/backup.sh`

`/home/pgbackrest/scripts/backup.sh -c dbapp --dbname dbapp --type full -p 2 -m nazmulitbd@gmail.com && \`
`/home/pgbackrest/scripts/backup.sh -c dbapp --dbname dbapp --type diff -p 2 -m nazmulitbd@gmail.com`


**STEP 9 — Enable WAL Archiving (Primary)**
* > `sudo -u postgres `
* > `psql`

* > `ALTER SYSTEM SET archive_mode = 'on';`
* > `ALTER SYSTEM SET archive_command = 'pgbackrest --stanza=dbcluster archive-push %p';`
* > `ALTER SYSTEM SET archive_timeout = '60';`
* > `SELECT pg_reload_conf();`

* > `SHOW archive_mode;`
* > `SHOW archive_command;`

**STEP 10 — Create Stanza**
> `[pgbackrest@pgbackrest ~]$ pgbackrest --stanza=prod stanza-create`

<img width="1914" height="124" alt="image" src="https://github.com/user-attachments/assets/53bca1fd-0e76-4ca9-85b7-c5d8dc3fbe3f" />

> `[pgbackrest@pgbackrest ~]$ pgbackrest --stanza=prod check`

<img width="1914" height="176" alt="image" src="https://github.com/user-attachments/assets/19e4f14d-1a59-4f89-94a0-c2ad278fdc58" />


**STEP 11 — Take First Full Backup**
**Take first backup. Take full and diff backup consecutively**
> `pgbackrest --stanza=prod --type=full backup --log-level-console=info   --process-max=2 &&  pgbackrest --stanza=prod backup --type=diff --log-level-console=info   --process-max=2`

<img width="1914" height="571" alt="image" src="https://github.com/user-attachments/assets/75646fea-5764-418e-b0c8-f5a4870d1e2b" />

**Check backup:**
> `pgbackrest --stanza=prod info`
<img width="1914" height="345" alt="image" src="https://github.com/user-attachments/assets/160ce3e9-30c8-4e8d-8b88-cd400c8f9edb" />


**STEP 12 — Verify WAL Archive**
* > `ls /var/lib/pgbackrest/archive`
* > `On primary:`
* > `SELECT archived_count, failed_count`
* > `FROM pg_stat_archiver;`


**pgBackRest logging database + user**
**Create User & Database**

* > `CREATE USER pgbackrest WITH LOGIN PASSWORD 'pgBack123';`
* > `CREATE DATABASE pgbackrest OWNER pgbackrest;`

**Connect to DB**
> `\c pgbackrest`

**Create Schema**
> `CREATE SCHEMA pgbackrest AUTHORIZATION pgbackrest;`

**Create Table**
* `CREATE TABLE pgbackrest.backup_job_logs`
* `(`
*     `id SERIAL PRIMARY KEY,`
*     `client VARCHAR(100),`
*     `database VARCHAR(100),`
*     `run_date TIMESTAMP DEFAULT now(),`
*     `backup_type VARCHAR(100),`
*     `duration INT,`
*     `status SMALLINT,`
*     `message TEXT`
* `);`




**Set Ownership**
> ALTER TABLE pgbackrest.backup_job_logs OWNER TO pgbackrest;

> CREATE INDEX idx_backup_run_date ON pgbackrest.backup_job_logs(run_date);



* `Production Best Practice`
* `Take backups from standby (node2)`
* `Modify primary config:`
* `backup-standby=y`
* `This reduces load on primary.`




