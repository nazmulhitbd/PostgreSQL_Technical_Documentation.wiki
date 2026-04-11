[root@node1 tmp]# dnf install -y pgbouncer
Last metadata expiration check: 2:41:49 ago on Sat 11 Apr 2026 01:36:25 PM +06.
Dependencies resolved.
==============================================================================================================================================================================================================================================
 Package                                               Architecture                                        Version                                                              Repository                                               Size
==============================================================================================================================================================================================================================================
Installing:
 pgbouncer                                             aarch64                                             1.25.1-42PGDG.rhel9.7                                                pgdg-common                                             257 k

Transaction Summary
==============================================================================================================================================================================================================================================
Install  1 Package

Total download size: 257 k
Installed size: 599 k
Downloading Packages:
pgbouncer-1.25.1-42PGDG.rhel9.7.aarch64.rpm                                                                                                                                                                   559 kB/s | 257 kB     00:00
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                                         557 kB/s | 257 kB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                                      1/1
  Running scriptlet: pgbouncer-1.25.1-42PGDG.rhel9.7.aarch64                                                                                                                                                                              1/1
Creating group 'pgbouncer' with GID 995.
Creating user 'pgbouncer' (PgBouncer Server) with UID 995 and GID 995.

  Installing       : pgbouncer-1.25.1-42PGDG.rhel9.7.aarch64                                                                                                                                                                              1/1
  Running scriptlet: pgbouncer-1.25.1-42PGDG.rhel9.7.aarch64                                                                                                                                                                              1/1
  Verifying        : pgbouncer-1.25.1-42PGDG.rhel9.7.aarch64                                                                                                                                                                              1/1

Installed:
  pgbouncer-1.25.1-42PGDG.rhel9.7.aarch64

Complete!
[root@node1 tmp]# pgbouncer --version
PgBouncer 1.25.1
libevent 2.1.12-stable
adns: c-ares 1.19.1
tls: OpenSSL 3.5.1 1 Jul 2025
systemd: yes
[root@node1 tmp]#




[databases]
edbstore = host=127.0.0.1 port=5432 dbname=edbstore user=

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432

auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

logfile = /var/log/pgbouncer/pgbouncer.log
pidfile = /var/run/pgbouncer/pgbouncer.pid

admin_users = postgres
stats_users = stats, postgres

pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20



[root@node1 tmp]# vim /etc/pgbouncer/pgbouncer.ini
[root@node1 tmp]#
[root@node1 tmp]#
[root@node1 tmp]# cat /etc/pgbouncer/pgbouncer.ini
[databases]
mydb = host=127.0.0.1 port=5432 dbname=dbapp

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432

auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

logfile = /var/log/pgbouncer/pgbouncer.log
pidfile = /var/run/pgbouncer/pgbouncer.pid

admin_users = postgres
stats_users = stats, postgres

pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20

[root@node1 tmp]# vim /etc/pgbouncer/pgbouncer.ini
[root@node1 tmp]# vim /etc/pgbouncer/pgbouncer.ini
[root@node1 tmp]# echo '"postgres" "md5$(echo -n '12345678' | md5sum | awk '{print $1}')"'
"postgres" "md5$(echo -n 12345678 | md5sum | awk {print })"
[root@node1 tmp]#
[root@node1 tmp]# echo "\"postgres\" \"md5$(echo -n '12345678postgres' | md5sum | awk '{print $1}')\""
"postgres" "md5067ac55252970a27e3158d918448c59c"
[root@node1 tmp]# useradd -r -s /sbin/nologin pgbouncer
useradd: user 'pgbouncer' already exists
[root@node1 tmp]# systemctl enable pgbouncer
Created symlink /etc/systemd/system/multi-user.target.wants/pgbouncer.service → /usr/lib/systemd/system/pgbouncer.service.
[root@node1 tmp]# systemctl start pgbouncer
[root@node1 tmp]# systemctl status pgbouncer
● pgbouncer.service - A lightweight connection pooler for PostgreSQL
     Loaded: loaded (/usr/lib/systemd/system/pgbouncer.service; enabled; preset: disabled)
     Active: active (running) since Sat 2026-04-11 16:27:46 +06; 4s ago
   Main PID: 2758 (pgbouncer)
      Tasks: 3 (limit: 22656)
     Memory: 1.7M (peak: 1.7M)
        CPU: 3ms
     CGroup: /system.slice/pgbouncer.service
             └─2758 /usr/bin/pgbouncer /etc/pgbouncer/pgbouncer.ini

Apr 11 16:27:46 node1 systemd[1]: Starting A lightweight connection pooler for PostgreSQL...
Apr 11 16:27:46 node1 pgbouncer[2758]: could not open auth_file /etc/pgbouncer/userlist.txt: No such file or directory
Apr 11 16:27:46 node1 pgbouncer[2758]: kernel file descriptor limit: 1024 (hard: 524288); max_client_conn: 1000, max expected fd use: 1032
Apr 11 16:27:46 node1 pgbouncer[2758]: listening on 0.0.0.0:6432
Apr 11 16:27:46 node1 pgbouncer[2758]: listening on unix:/tmp/.s.PGSQL.6432
Apr 11 16:27:46 node1 pgbouncer[2758]: process up: PgBouncer 1.25.1, libevent 2.1.12-stable (epoll), adns: c-ares 1.19.1, tls: OpenSSL 3.5.1 1 Jul 2025
Apr 11 16:27:46 node1 systemd[1]: Started A lightweight connection pooler for PostgreSQL.
[root@node1 tmp]# su - postgres
Last login: Sat Apr 11 13:37:55 +06 2026 on pts/0
[postgres@node1 ~]$
[postgres@node1 ~]$ psql -h localhost p 6432 -U postgres -d edbstore
psql: warning: extra command-line argument "p" ignored
psql: warning: extra command-line argument "6432" ignored
psql (15.17)
Type "help" for help.

edbstore=#
edbstore=# \dt
Did not find any relations.
edbstore=# \l
                                                 List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    | ICU Locale | Locale Provider |   Access privileges
-----------+----------+----------+-------------+-------------+------------+-----------------+-----------------------
 dbapp     | appnode1 | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            |
 edbstore  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            |
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            |
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =c/postgres          +
           |          |          |             |             |            |                 | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =c/postgres          +
           |          |          |             |             |            |                 | postgres=CTc/postgres
(5 rows)

edbstore=# \dt+
Did not find any relations.
edbstore=#
edbstore=#
edbstore=# \dn
       List of schemas
  Name   |       Owner
---------+-------------------
 edbuser | postgres
 public  | pg_database_owner
(2 rows)

edbstore=# \l
                                                 List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    | ICU Locale | Locale Provider |   Access privileges
-----------+----------+----------+-------------+-------------+------------+-----------------+-----------------------
 dbapp     | appnode1 | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            |
 edbstore  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            |
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            |
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =c/postgres          +
           |          |          |             |             |            |                 | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =c/postgres          +
           |          |          |             |             |            |                 | postgres=CTc/postgres
(5 rows)

edbstore=# \c dbapp
You are now connected to database "dbapp" as user "postgres".
dbapp=# \dt
                  List of relations
 Schema |          Name           | Type  |  Owner
--------+-------------------------+-------+----------
 public | t_fraud_rules_triggered | table | postgres
 public | test_naifa              | table | postgres
 public | test_sadman             | table | postgres
(3 rows)

dbapp=#
dbapp=#
dbapp=#