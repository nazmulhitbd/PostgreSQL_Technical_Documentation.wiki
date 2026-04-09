* `OS: Rocky Linux 9.7 (ARM64)`
* `Database Name: dbanazmul`
* `Schemas: naifa, sadman, mishu`
* `Owner User: dbuser / appnode1`
* `Application User: db_app_user`
* `Tablespace Directory: /pgdata/tablespaces/pgdata_ts`

**Step 1: Prepare Tablespace Directory**
* `sudo mkdir -p /pgdata/tablespaces/pgdata_ts`
* `sudo chown -R postgres:postgres /pgdata`
* `sudo chmod 700 /pgdata`

**Step 2: Connect to PostgreSQL and Create Roles & Tablespace**
_-- Connect as superuser_
* `sudo su - postgres`
* `psql`

* `-- Create application login user`
* `CREATE ROLE appnode1 WITH LOGIN PASSWORD '123456';`

* `-- Tablespace for database objects`
* `CREATE TABLESPACE pgdata_ts OWNER appnode1 LOCATION '/pgdata/tablespaces/pgdata_ts';`

`-- CREATE Database using the tablespace`
> CREATE DATABASE dbapp WITH OWNER = appnode1 TABLESPACE = pgdata_ts ENCODING = 'UTF8' LC_COLLATE = 'en_US.UTF-8' LC_CTYPE = 'en_US.UTF-8' CONNECTION LIMIT = -1;

**Step 3: Create Schemas**
* `\c dbapp`
* `CREATE SCHEMA naifa;`
* `CREATE SCHEMA sadman;`
* `CREATE SCHEMA mishu;`
* `\dn`

**Step 4: Create Application Role Group & Grant Privileges**

`CREATE ROLE appgroup NOLOGIN;`

* `-- Grant privileges on existing objects`
* `GRANT USAGE ON SCHEMA public, naifa, sadman TO appgroup;`
* `GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public, naifa, sadman TO appgroup;`
* `GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public, naifa, sadman TO appgroup;`
* `GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA public, naifa, sadman TO appgroup;`

* `-- Default privileges for future objects`
* `ALTER DEFAULT PRIVILEGES IN SCHEMA public, naifa, sadman GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO appgroup;`
* `ALTER DEFAULT PRIVILEGES IN SCHEMA public, naifa, sadman GRANT USAGE, SELECT ON SEQUENCES TO appgroup;`
* `ALTER DEFAULT PRIVILEGES IN SCHEMA public, naifa, sadman GRANT EXECUTE ON FUNCTIONS TO appgroup;`

* `-- Assign role to application user`
* `GRANT appgroup TO appnode1;`

**Step 5: Create Test Tables for DML Validation**
* `-- Create sample tables in all schemas`
* `CREATE TABLE naifa.test_naifa (id BIGINT PRIMARY KEY, fname VARCHAR(100));`
* `CREATE TABLE sadman.test_sadman (id BIGINT PRIMARY KEY, fname VARCHAR(100));`

**Create Table in Specific Tablespace**
**-- Connect to your database**
> \c dbapp

-- Create table under schema naifa in tablespace pgdata_ts
> CREATE TABLE naifa.test_pgdata_ts (
>     id BIGINT PRIMARY KEY,
>     fname VARCHAR(100)
> ) TABLESPACE pgdata_ts;

-- Create table under schema sadman in tablespace pgdata_ts
> CREATE TABLE sadman.test_pgdata_ts (
>     id BIGINT PRIMARY KEY,
>     fname VARCHAR(100)
> ) TABLESPACE pgdata_ts;

**Verify Tablespace Using pg_class Properly**
> SELECT
>     c.relname AS table_name,
>     n.nspname AS schema_name,
>     COALESCE(t.spcname, d.spcname) AS tablespace_name
> FROM
>     pg_class c
> JOIN
>     pg_namespace n ON n.oid = c.relnamespace
> JOIN
>     pg_database db ON db.datname = current_database()
> LEFT JOIN
>     pg_tablespace t ON t.oid = c.reltablespace
> LEFT JOIN
>     pg_tablespace d ON d.oid = db.dattablespace
> WHERE
>     c.relname = 'test_pgdata_ts';

<img width="829" height="124" alt="image" src="https://github.com/user-attachments/assets/777a69a0-26e8-480c-8bd7-d39ad806b722" />


**Step 6: DML Testing as Application User**
* `-- Switch user`
* `SET ROLE appnode1;`

* `-- INSERT`
* `INSERT INTO naifa.test_naifa VALUES (1, 'Nazmul');`
* `INSERT INTO sadman.test_sadman VALUES (1, 'Sadman');`

* `-- SELECT`
* `SELECT * FROM naifa.test_naifa;`
* `SELECT * FROM sadman.test_sadman;`

* `-- UPDATE`
* `UPDATE naifa.test_naifa SET fname='Nazmul Bhuiyan' WHERE id=1;`
* `UPDATE sadman.test_sadman SET fname='Sadman Khan' WHERE id=1;`

* `-- DELETE`
* `DELETE FROM naifa.test_naifa WHERE id=1;`
* `DELETE FROM sadman.test_sadman WHERE id=1;`

**Step 7: Validation Commands**

* `-- List tablespaces`
* `\db`
<img width="841" height="178" alt="image" src="https://github.com/user-attachments/assets/0f37d546-baf6-4f12-9602-8f1f9c7fa38f" />

* `-- List databases`
* `\l+`

<img width="1488" height="206" alt="image" src="https://github.com/user-attachments/assets/e4552558-bdcd-40c0-8593-63465a7818f3" />

* `-- List schemas`
* `\dn`
<img width="841" height="178" alt="image" src="https://github.com/user-attachments/assets/7125701b-d86c-4d1e-a77b-b32be276972b" />


* `-- Check table privileges`
* `\dp`
<img width="841" height="196" alt="image" src="https://github.com/user-attachments/assets/6ff8e393-14bd-4c43-8bd8-22e1843c99c4" />


* `-- Verify role memberships`
* `\du+`
<img width="841" height="187" alt="image" src="https://github.com/user-attachments/assets/e33e81c6-facf-4bc1-aae9-19b2be90fa6e" />




✅ Notes for Production
* Tablespace /pgdata/tablespaces/pgdata_ts keeps data separate from OS/WAL directories.
* appnode1 owns all schemas.
* appnode1 has full DML privileges on naifa, sadman.
* Default privileges ensure future objects inherit permissions automatically.
* DML testing confirms proper application access before production deployment.


