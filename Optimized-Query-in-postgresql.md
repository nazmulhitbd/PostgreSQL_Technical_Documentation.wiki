

edbstore=# create table test1(i int, v text);
CREATE TABLE
edbstore=# insert into test1 values(generate_series(1,500000),md5(random()::text));
INSERT 0 500000
edbstore=# insert into test1 values(generate_series(500001,1000000),md5(random()::text));
INSERT 0 500000
edbstore=# insert into test1 values(generate_series(1000001,1500000),md5(random()::text));
INSERT 0 500000
edbstore=# explain select * from test1;
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on test1  (cost=0.00..27500.00 rows=1500000 width=37)
(1 row)

edbstore=# analyze test1;
ANALYZE
edbstore=# show seq_page_cost;
 seq_page_cost
---------------
 1
(1 row)

edbstore=# show cpu_tuple_cost ;
 cpu_tuple_cost
----------------
 0.01
(1 row)

edbstore=# select relpages,reltuples from pg_class where relname='test1';
 relpages | reltuples
----------+-----------
    12500 |   1.5e+06
(1 row)

edbstore=# select relpages,reltuples::int from pg_class where relname='test1';
 relpages | reltuples
----------+-----------
    12500 |   1500000
(1 row)

edbstore=# select 12500*1500000*0.01;
ERROR:  integer out of range
edbstore=# select 12500*1+1500000*0.01;
 ?column?
----------
 27500.00
(1 row)

edbstore=# analyze test1;
ANALYZE
edbstore=# explain select * from test1;
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on test1  (cost=0.00..27500.00 rows=1500000 width=37)
(1 row)

edbstore=# explain analyze select * from test1;
                                                   QUERY PLAN
-----------------------------------------------------------------------------------------------------------------
 Seq Scan on test1  (cost=0.00..27500.00 rows=1500000 width=37) (actual time=0.011..82.822 rows=1500000 loops=1)
 Planning Time: 0.044 ms
 Execution Time: 125.551 ms
(3 rows)

edbstore=# explain (analyze,buffer) select * from test1;
ERROR:  unrecognized EXPLAIN option "buffer"
LINE 1: explain (analyze,buffer) select * from test1;
                         ^
edbstore=# explain (analyze,buffers) select * from test1;
                                                   QUERY PLAN
-----------------------------------------------------------------------------------------------------------------
 Seq Scan on test1  (cost=0.00..27500.00 rows=1500000 width=37) (actual time=0.011..77.214 rows=1500000 loops=1)
   Buffers: shared hit=12500
 Planning Time: 0.049 ms
 Execution Time: 119.246 ms
(4 rows)

edbstore=# explain (analyze,buffers) select * from orders;
                                                QUERY PLAN
-----------------------------------------------------------------------------------------------------------
 Seq Scan on orders  (cost=0.00..220.00 rows=12000 width=30) (actual time=0.586..3.681 rows=12000 loops=1)
   Buffers: shared read=100
 Planning:
   Buffers: shared hit=20 read=2 dirtied=2
 Planning Time: 0.752 ms
 Execution Time: 4.304 ms
(6 rows)

edbstore=# set max_parallel_workers_per_gather = 0;
SET
edbstore=# set max_parallel_workers_per_gather = 2;
SET
edbstore=#
edbstore=# show max_parallel_workers_per_gather;
 max_parallel_workers_per_gather
---------------------------------
 2
(1 row)

edbstore=# explain analyze select* from test1 where i=50000;
                                                     QUERY PLAN
---------------------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..21312.60 rows=1 width=37) (actual time=4.984..53.180 rows=1 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on test1  (cost=0.00..20312.50 rows=1 width=37) (actual time=23.593..39.222 rows=0 loops=3)
         Filter: (i = 50000)
         Rows Removed by Filter: 500000
 Planning Time: 0.172 ms
 Execution Time: 53.203 ms
(8 rows)

edbstore=# set max_parallel_workers_per_gather = 0;
SET
edbstore=# explain analyze select* from test1 where i=50000;
                                             QUERY PLAN
-----------------------------------------------------------------------------------------------------
 Seq Scan on test1  (cost=0.00..31250.00 rows=1 width=37) (actual time=4.967..84.232 rows=1 loops=1)
   Filter: (i = 50000)
   Rows Removed by Filter: 1499999
 Planning Time: 0.080 ms
 Execution Time: 84.266 ms
(5 rows)

edbstore=# set max_parallel_workers_per_gather = 2;
SET
edbstore=# explain analyze select* from test1 where i=50000;
                                                     QUERY PLAN
---------------------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..21312.60 rows=1 width=37) (actual time=4.266..50.612 rows=1 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on test1  (cost=0.00..20312.50 rows=1 width=37) (actual time=26.507..41.487 rows=0 loops=3)
         Filter: (i = 50000)
         Rows Removed by Filter: 500000
 Planning Time: 0.059 ms
 Execution Time: 50.634 ms
(8 rows)

edbstore=# create index idx1 on test1(i);
CREATE INDEX
edbstore=# analyze test1;
ANALYZE
edbstore=# explain analyze select* from test1 where i=50000;
                                                 QUERY PLAN
-------------------------------------------------------------------------------------------------------------
 Index Scan using idx1 on test1  (cost=0.43..8.45 rows=1 width=37) (actual time=0.127..0.129 rows=1 loops=1)
   Index Cond: (i = 50000)
 Planning Time: 0.713 ms
 Execution Time: 0.192 ms
(4 rows)

edbstore=# drop index idx1;
DROP INDEX
edbstore=# explain analyze select* from test1 where order by i;
ERROR:  syntax error at or near "order"
LINE 1: explain analyze select* from test1 where order by i;
                                                 ^
edbstore=# explain analyze select* from test1 order by i;
                                                             QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------
 Gather Merge  (cost=97007.70..242851.22 rows=1250000 width=37) (actual time=130.753..240.854 rows=1500000 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Sort  (cost=96007.68..97570.18 rows=625000 width=37) (actual time=108.284..129.430 rows=500000 loops=3)
         Sort Key: i
         Sort Method: external merge  Disk: 34264kB
         Worker 0:  Sort Method: external merge  Disk: 18000kB
         Worker 1:  Sort Method: external merge  Disk: 16976kB
         ->  Parallel Seq Scan on test1  (cost=0.00..18750.00 rows=625000 width=37) (actual time=0.016..34.843 rows=500000 loops=3)
 Planning Time: 0.149 ms
 Execution Time: 270.565 ms
(11 rows)

edbstore=# show work_mem ;
 work_mem
----------
 4MB
(1 row)

edbstore=# set work_mem to 40960;
SET
edbstore=# explain analyze select* from test1 order by i;
                                                             QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------
 Gather Merge  (cost=79917.20..225760.72 rows=1250000 width=37) (actual time=147.968..255.217 rows=1500000 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Sort  (cost=78917.18..80479.68 rows=625000 width=37) (actual time=127.393..144.245 rows=500000 loops=3)
         Sort Key: i
         Sort Method: external merge  Disk: 35312kB
         Worker 0:  Sort Method: quicksort  Memory: 35093kB
         Worker 1:  Sort Method: external merge  Disk: 18592kB
         ->  Parallel Seq Scan on test1  (cost=0.00..18750.00 rows=625000 width=37) (actual time=0.028..49.171 rows=500000 loops=3)
 Planning Time: 0.106 ms
 Execution Time: 286.086 ms
(11 rows)

edbstore=# set work_mem to 102400;
SET
edbstore=# show work_mem ;
 work_mem
----------
 100MB
(1 row)

edbstore=# explain analyze select* from test1 order by i;
                                                      QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------
 Sort  (cost=181373.98..185123.98 rows=1500000 width=37) (actual time=174.896..219.052 rows=1500000 loops=1)
   Sort Key: i
   Sort Method: external merge  Disk: 68984kB
   ->  Seq Scan on test1  (cost=0.00..27500.00 rows=1500000 width=37) (actual time=0.014..57.714 rows=1500000 loops=1)
 Planning Time: 0.066 ms
 Execution Time: 248.924 ms
(6 rows)

edbstore=# set work_mem to 204800;
SET
edbstore=# explain analyze select* from test1 order by i;
                                                      QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------
 Sort  (cost=181373.98..185123.98 rows=1500000 width=37) (actual time=147.674..183.271 rows=1500000 loops=1)
   Sort Key: i
   Sort Method: quicksort  Memory: 164450kB
   ->  Seq Scan on test1  (cost=0.00..27500.00 rows=1500000 width=37) (actual time=0.014..72.787 rows=1500000 loops=1)
 Planning Time: 0.148 ms
 Execution Time: 210.941 ms
(6 rows)

edbstore=# set work_mem to 4096;
SET
edbstore=# explain analyze select* from test1 order by i;
                                                             QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------
 Gather Merge  (cost=97007.70..242851.22 rows=1250000 width=37) (actual time=125.160..247.515 rows=1500000 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Sort  (cost=96007.68..97570.18 rows=625000 width=37) (actual time=104.002..124.515 rows=500000 loops=3)
         Sort Key: i
         Sort Method: external merge  Disk: 33080kB
         Worker 0:  Sort Method: external merge  Disk: 17272kB
         Worker 1:  Sort Method: external merge  Disk: 18888kB
         ->  Parallel Seq Scan on test1  (cost=0.00..18750.00 rows=625000 width=37) (actual time=0.013..36.607 rows=500000 loops=3)
 Planning Time: 0.063 ms
 Execution Time: 277.086 ms
(11 rows)

edbstore=#