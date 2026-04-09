**PostgreSQL 15 – Database, Tablespace & Schema Setup for dbanazmul**
* **OS: Rocky Linux 9.7 (ARM64)**
* **Database Name: dbanazmul**
* **Schemas: naifa, sadman, mishu**
* **Owner User: dbuser**
* **Application User: db_app_user**
* **Tablespace Directory: /pgdata**

**Step 1: Prepare Tablespace Directory**
**# Create base directory for PostgreSQL tablespace**
* `sudo mkdir -p /pgdata/tablespaces/pgdata_ts`
* `chown postgres.postgres tablespaces/ -R`
* `chmod 700 tablespaces/ -R`

**Set ownership and permissions**
> * sudo chown -R postgres:postgres /pgdata
> * sudo chmod 700 /pgdata

**Step 2: Create Tablespace in PostgreSQL**
> * sudo su - postgres
> * psql

**Create tablespace:**
**-- Tablespace for database objects**
> * CREATE TABLESPACE pgdata_ts OWNER dbuser LOCATION '/pgdata/tablespaces/pgdata_ts';

**Step 3: Create Database on Tablespace**
> CREATE DATABASE dbanazmul
>     WITH OWNER = dbuser
>     TABLESPACE = pgdata_ts
>     ENCODING = 'UTF8'
>     LC_COLLATE = 'en_US.UTF-8'
>     LC_CTYPE = 'en_US.UTF-8'
>     CONNECTION LIMIT = -1;



**Step 4: Create Schemas**
> \c dbanazmul

> CREATE SCHEMA IF NOT EXISTS naifa;
> ALTER SCHEMA naifa OWNER TO dbuser;

> CREATE SCHEMA IF NOT EXISTS sadman;
> ALTER SCHEMA sadman OWNER TO dbuser;

> CREATE SCHEMA IF NOT EXISTS mishu;
> ALTER SCHEMA mishu OWNER TO dbuser;


**Step 5: Grant Privileges to Application User**

-- naifa schema privileges
> GRANT USAGE ON SCHEMA naifa TO db_app_user;
> GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA naifa TO db_app_user;
> GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA naifa TO db_app_user;

> ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA naifa
> GRANT INSERT, SELECT, UPDATE, DELETE ON TABLES TO db_app_user;
> ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA naifa
> GRANT SELECT, UPDATE, USAGE ON SEQUENCES TO db_app_user;

-- sadman schema privileges
> GRANT USAGE ON SCHEMA sadman TO db_app_user;
> GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA sadman TO db_app_user;
> GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA sadman TO db_app_user;

> ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA sadman
> GRANT INSERT, SELECT, UPDATE, DELETE ON TABLES TO db_app_user;
> ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA sadman
> GRANT SELECT, UPDATE, USAGE ON SEQUENCES TO db_app_user;

-- mishu schema privileges
> GRANT USAGE ON SCHEMA mishu TO db_app_user;
> GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA mishu TO db_app_user;
> GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA mishu TO db_app_user;

> ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA mishu
> GRANT INSERT, SELECT, UPDATE, DELETE ON TABLES TO db_app_user;
> ALTER DEFAULT PRIVILEGES FOR ROLE dbuser IN SCHEMA mishu
> GRANT SELECT, UPDATE, USAGE ON SEQUENCES TO db_app_user;


**Step 6: Validation**
**-- List tablespaces**
> \db

**-- List databases**
> \l

**-- List schemas in dbanazmul**
> \dn

**-- Check privileges for db_app_user**
> \dp


✅ Notes
> * Tablespace /pgdata/tablespaces/pgdata_ts keeps your data separate from OS or WAL directories.
> * dbuser owns all schemas and tables.
> * db_app_user has full DML privileges in naifa, sadman, and mishu.
> * Default privileges ensure future tables and sequences inherit permissions.
> * Ideal for production PostgreSQL 15 deployments.
