**Step 1 – Create Database & Users**
**Login to PostgreSQL**
> sudo -i -u postgres psql

**-- Create application user**
> CREATE ROLE bl_app_user LOGIN PASSWORD 'secure_password';

**-- Create owner role for DB**
> CREATE ROLE dbuser LOGIN PASSWORD 'secure_password';

**Step 2 – Create Database and Tablespace**
**-- Create tablespace for database objects**
> CREATE TABLESPACE pgdata_ts OWNER dbuser LOCATION '/pgdata';

**-- Create database using the tablespace**
> * CREATE DATABASE dbanazmul
> * OWNER dbuser
> * ENCODING 'UTF8'
> * LC_COLLATE 'en_US.UTF-8'
> * LC_CTYPE 'en_US.UTF-8'
> * TABLESPACE pgdata_ts
> * CONNECTION LIMIT -1;

**Step 3 – Create Schemas and Grant Permissions**
**-- Connect to dbanazmul**
> \c dbanazmul

> * -- Create schemas
> * CREATE SCHEMA IF NOT EXISTS naifa AUTHORIZATION dbuser;
> * CREATE SCHEMA IF NOT EXISTS sadman AUTHORIZATION dbuser;
> * CREATE SCHEMA IF NOT EXISTS mishu AUTHORIZATION dbuser;

> * -- Grant permissions to application user
> * GRANT USAGE ON SCHEMA naifa, sadman, mishu TO bl_app_user;
> * GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA naifa, sadman, mishu TO bl_app_user;
> * GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA naifa, sadman, mishu TO bl_app_user;

> * -- Ensure default privileges for future tables
> * ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA naifa, sadman, mishu
> * GRANT INSERT, SELECT, UPDATE, DELETE ON TABLES TO bl_app_user;
> * ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA naifa, sadman, mishu
> * GRANT SELECT, UPDATE, USAGE ON SEQUENCES TO bl_app_user;

**Step 4 – Generate SSL Certificates for Testing**
**Server Certificates**
> * sudo mkdir -p /home/postgres/ssl
> * cd /home/postgres/ssl

**Generate server key**
> * openssl genrsa -passout pass:test -des3 -out server.key 2048
> * openssl rsa -passin pass:test -in server.key -out server.key

**Generate self-signed certificate (replace IP with server IP)**
> openssl req -new -key server.key -days 3650 -out server.crt -x509 -subj "/C=US/ST=State/O=Organization/CN=$(hostname -i)"

**Copy to root.crt**
> * cp server.crt root.crt
> * chmod 400 server.key server.crt root.crt

**Move to PGDATA**
> sudo cp server.* root.* /pgdata/
> sudo chown postgres:postgres /pgdata/server.* /pgdata/root.*

**Client Certificates**
**Generate client key**
> * openssl genrsa -des3 -passout pass:test1 -out postgresql.key 2048
> * openssl rsa -passin pass:test1 -in postgresql.key -out postgresql.key

**Generate CSR for bl_app_user**
> openssl req -new -key postgresql.key -out postgresql_bl_app_user.csr -subj "/C=US/ST=State/O=Organization/CN=bl_app_user"

**Sign CSR with server root**
> openssl x509 -req -days 3650 -in postgresql_bl_app_user.csr -CA root.crt -CAkey server.key -out postgresql_bl_app_user.crt -CAcreateserial

**Convert for application use**
> * openssl x509 -in postgresql_bl_app_user.crt -out postgresql_bl_app_user.crt.der -outform der
> * openssl pkcs8 -topk8 -outform DER -in postgresql.key -out postgresql.key.pk8 -nocrypt

**Step 8 – Configure PostgreSQL for SSL**
**-- Enable SSL in PostgreSQL**
> * ALTER SYSTEM SET ssl = 'on';
> * ALTER SYSTEM SET ssl_cert_file = 'server.crt';
> * ALTER SYSTEM SET ssl_key_file = 'server.key';
> * ALTER SYSTEM SET ssl_ca_file = 'root.crt';
> * ALTER SYSTEM SET ssl_ciphers = 'HIGH:!aNULL';

> * sudo systemctl restart postgresql-15
> * sudo systemctl status postgresql-15

**Step 9 – Update pg_hba.conf for SSL**
**Enable SSL connection for app user**
> hostssl dbanazmul bl_app_user 0.0.0.0/0 scram-sha-256 clientcert=verify-full

> sudo systemctl reload postgresql-15

**Step 10 – Test Connection Using SSL**
> psql "host=<server_ip> port=5432 dbname=dbanazmul user=bl_app_user sslmode=verify-full sslcert=postgresql_bl_app_user.crt sslkey=postgresql.key sslrootcert=root.crt"


✅ If it connects successfully, SSL and database setup are working.