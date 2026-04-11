CREATE TABLE sales (
    sale_id        BIGINT,
    sale_date      DATE NOT NULL,
    country_code   VARCHAR(16),
    order_id       BIGINT,
    sale_amount    NUMERIC(12,2)
) PARTITION BY RANGE (sale_date);

CREATE TABLE sales_year_2022
PARTITION OF sales
FOR VALUES FROM ('2022-01-01') TO ('2023-01-01');

CREATE TABLE sales_year_2023
PARTITION OF sales
FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');

CREATE TABLE sales_year_2024
PARTITION OF sales
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');


-------
SELECT
    parent.relname  AS table_name,
    child.relname   AS partition_name,
    pg_get_expr(child.relpartbound, child.oid) AS partition_range
FROM pg_inherits
JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
JOIN pg_class child  ON pg_inherits.inhrelid = child.oid
WHERE parent.relname = 'sales'
ORDER BY child.relname;
-------
edbstore=# SELECT
    c.relname AS partition_name,
    pg_get_expr(c.relpartbound, c.oid) AS partition_range
FROM pg_class c
JOIN pg_inherits i ON c.oid = i.inhrelid
JOIN pg_class p ON i.inhparent = p.oid
WHERE p.relname = 'sales'
ORDER BY c.relname;
 partition_name  |                 partition_range
-----------------+--------------------------------------------------
 sales_year_2022 | FOR VALUES FROM ('2022-01-01') TO ('2023-01-01')
 sales_year_2023 | FOR VALUES FROM ('2023-01-01') TO ('2024-01-01')
 sales_year_2024 | FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')
(3 rows)



edbstore=# \d+ sales
                                              Partitioned table "edbuser.sales"
    Column    |         Type          | Collation | Nullable | Default | Storage  | Compression | Stats target | Description
--------------+-----------------------+-----------+----------+---------+----------+-------------+--------------+-------------
 sale_id      | bigint                |           |          |         | plain    |             |              |
 sale_date    | date                  |           | not null |         | plain    |             |              |
 country_code | character varying(16) |           |          |         | extended |             |              |
 order_id     | bigint                |           |          |         | plain    |             |              |
 sale_amount  | numeric(12,2)         |           |          |         | main     |             |              |
Partition key: RANGE (sale_date)
Partitions: sales_year_2022 FOR VALUES FROM ('2022-01-01') TO ('2023-01-01'),
            sales_year_2023 FOR VALUES FROM ('2023-01-01') TO ('2024-01-01'),
            sales_year_2024 FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')

edbstore=#
-----

edbstore=# INSERT INTO sales
SELECT
    generate_series(1, 10000),
    DATE '2022-01-20',
    'US',
    generate_series(1, 10000),
    2000;
INSERT 0 10000
edbstore=# INSERT INTO sales SELECT generate_series(10001, 20000), DATE '2023-01-20', 'CA', generate_series(10001, 20000), 5000;
INSERT 0 10000
edbstore=# INSERT INTO sales SELECT generate_series(20001, 30000), DATE '2024-01-20', 'UK', generate_series(20001, 30000), 2000;
INSERT 0 10000
edbstore=#

edbstore=# INSERT INTO sales SELECT generate_series(30001, 40000), DATE '2025-01-20', 'MX', generate_series(30001, 40000), 5000;
ERROR:  no partition of relation "sales" found for row
DETAIL:  Partition key of the failing row contains (sale_date) = (2025-01-20).

edbstore=# CREATE TABLE sales_default PARTITION OF sales DEFAULT;
CREATE TABLE
edbstore=#
edbstore=#
edbstore=# SELECT
    child.relname AS partition_name,
    pg_get_expr(child.relpartbound, child.oid) AS partition_range
FROM pg_inherits
JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
JOIN pg_class child  ON pg_inherits.inhrelid = child.oid
WHERE parent.relname = 'sales';
 partition_name  |                 partition_range
-----------------+--------------------------------------------------
 sales_year_2022 | FOR VALUES FROM ('2022-01-01') TO ('2023-01-01')
 sales_year_2023 | FOR VALUES FROM ('2023-01-01') TO ('2024-01-01')
 sales_year_2024 | FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')
 sales_default   | DEFAULT
(4 rows)

edbstore=#
edbstore=#
edbstore=# INSERT INTO sales SELECT generate_series(30001, 40000), DATE '2025-01-20', 'MX', generate_series(30001, 40000), 5000;
INSERT 0 10000
edbstore=#

edbstore=# DROP TABLE sales_default;
DROP TABLE
edbstore=# \d+ sales
                                              Partitioned table "edbuser.sales"
    Column    |         Type          | Collation | Nullable | Default | Storage  | Compression | Stats target | Description
--------------+-----------------------+-----------+----------+---------+----------+-------------+--------------+-------------
 sale_id      | bigint                |           |          |         | plain    |             |              |
 sale_date    | date                  |           | not null |         | plain    |             |              |
 country_code | character varying(16) |           |          |         | extended |             |              |
 order_id     | bigint                |           |          |         | plain    |             |              |
 sale_amount  | numeric(12,2)         |           |          |         | main     |             |              |
Partition key: RANGE (sale_date)
Partitions: sales_year_2022 FOR VALUES FROM ('2022-01-01') TO ('2023-01-01'),
            sales_year_2023 FOR VALUES FROM ('2023-01-01') TO ('2024-01-01'),
            sales_year_2024 FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')

edbstore=#

edbstore=# INSERT INTO sales SELECT generate_series(30001, 40000), DATE '2025-01-20', 'MX', generate_series(30001, 40000), 5000;
ERROR:  no partition of relation "sales" found for row
DETAIL:  Partition key of the failing row contains (sale_date) = (2025-01-20).
edbstore=#


