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
