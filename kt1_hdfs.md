# ===== Старт ===== 

Дата: 25.12.2026 18:55:50,59 
Папка: C:\Users\Logika\Downloads\meaw 
 Container meaw-namenode-1 Running 
 Container meaw-datanode-1 Running 

## ===== шаг 1 ===== 

Found 1 items
drwxr-xr-x   - hadoop supergroup          0 2026-12-25 15:52 /case/student01

## ===== шаг 2 ===== 

 meaw-namenode-1 Copying events_sample.csv to meaw-namenode-1:/tmp/events_sample.csv
 meaw-namenode-1 Copied events_sample.csv to meaw-namenode-1:/tmp/events_sample.csv
Found 1 items
-rw-r--r--   1 hadoop supergroup        315 2026-12-25 15:56 /case/student01/events_sample.csv
315  315  /case/student01/events_sample.csv

## ===== шаг 3 ===== 

event_id,user_id,event_type,product_id,price,ts
1,u101,view,p501,1990,2026-09-01T10:00:00Z
2,u101,cart,p501,1990,2026-09-01T10:02:10Z
3,u102,view,p502,3490,2026-09-01T10:05:00Z
4,u102,purchase,p502,3490,2026-09-01T10:07:45Z
event_id,user_id,event_type,product_id,price,ts
1,u101,view,p501,1990,2026-09-01T10:00:00Z
2,u101,cart,p501,1990,2026-09-01T10:02:10Z
FILES_IDENTICAL

## ===== шаг 4 =====

Connecting to namenode via http://namenode:9870/fsck?ugi=hadoop&files=1&blocks=1&locations=1&path=%2Fcase%2Fstudent01%2Fevents_sample.csv
FSCK started by hadoop (auth:SIMPLE) from /172.18.0.2 for path /case/student01/events_sample.csv at Fri Dec 25 15:56:12 UTC 2026

/case/student01/events_sample.csv 315 bytes, replicated: replication=1, 1 block(s):  OK
0. BP-1373235479-172.18.0.2-1798213882430:blk_1073741827_1003 len=315 Live_repl=1  [DatanodeInfoWithStorage[172.18.0.3:9866,DS-23c6a5bb-153c-400d-879c-9cd7574e4b54,DISK]]


Status: HEALTHY
 Number of data-nodes:	1
 Number of racks:		1
 Total dirs:			0
 Total symlinks:		0

Replicated Blocks:
 Total size:	315 B
 Total files:	1
 Total blocks (validated):	1 (avg. block size 315 B)
 Minimally replicated blocks:	1 (100.0 %)
 Over-replicated blocks:	0 (0.0 %)
 Under-replicated blocks:	0 (0.0 %)
 Mis-replicated blocks:		0 (0.0 %)
 Default replication factor:	1
 Average block replication:	1.0
 Missing blocks:		0
 Corrupt blocks:		0
 Missing replicas:		0 (0.0 %)
 Blocks queued for replication:	0

Erasure Coded Block Groups:
 Total size:	0 B
 Total files:	0
 Total block groups (validated):	0
 Minimally erasure-coded block groups:	0
 Over-erasure-coded block groups:	0
 Under-erasure-coded block groups:	0
 Unsatisfactory placement block groups:	0
 Average block group size:	0.0
 Missing block groups:		0
 Corrupt block groups:		0
 Missing internal blocks:	0
 Blocks queued for replication:	0
FSCK ended at Fri Dec 25 15:56:12 UTC 2026 in 1 milliseconds


The filesystem under path '/case/student01/events_sample.csv' is HEALTHY

## ===== шаг 5 ===== 

Replication 2 set: /case/student01/events_sample.csv
Connecting to namenode via http://namenode:9870/fsck?ugi=hadoop&files=1&blocks=1&path=%2Fcase%2Fstudent01%2Fevents_sample.csv
FSCK started by hadoop (auth:SIMPLE) from /172.18.0.2 for path /case/student01/events_sample.csv at Fri Dec 25 15:56:16 UTC 2026

/case/student01/events_sample.csv 315 bytes, replicated: replication=2, 1 block(s):  Under replicated BP-1373235479-172.18.0.2-1798213882430:blk_1073741827_1003. Target Replicas is 2 but found 1 live replica(s), 0 decommissioned replica(s), 0 decommissioning replica(s).
0. BP-1373235479-172.18.0.2-1798213882430:blk_1073741827_1003 len=315 Live_repl=1


Status: HEALTHY
 Number of data-nodes:	1
 Number of racks:		1
 Total dirs:			0
 Total symlinks:		0

Replicated Blocks:
 Total size:	315 B
 Total files:	1
 Total blocks (validated):	1 (avg. block size 315 B)
 Minimally replicated blocks:	1 (100.0 %)
 Over-replicated blocks:	0 (0.0 %)
 Under-replicated blocks:	1 (100.0 %)
 Mis-replicated blocks:		0 (0.0 %)
 Default replication factor:	1
 Average block replication:	1.0
 Missing blocks:		0
 Corrupt blocks:		0
 Missing replicas:		1 (50.0 %)
 Blocks queued for replication:	0

Erasure Coded Block Groups:
 Total size:	0 B
 Total files:	0
 Total block groups (validated):	0
 Minimally erasure-coded block groups:	0
 Over-erasure-coded block groups:	0
 Under-erasure-coded block groups:	0
 Unsatisfactory placement block groups:	0
 Average block group size:	0.0
 Missing block groups:		0
 Corrupt block groups:		0
 Missing internal blocks:	0
 Blocks queued for replication:	0
FSCK ended at Fri Dec 25 15:56:16 UTC 2026 in 1 milliseconds


The filesystem under path '/case/student01/events_sample.csv' is HEALTHY
event_id,user_id,event_type,product_id,price,ts
1,u101,view,p501,1990,2026-09-01T10:00:00Z
2,u101,cart,p501,1990,2026-09-01T10:02:10Z
3,u102,view,p502,3490,2026-09-01T10:05:00Z
4,u102,purchase,p502,3490,2026-09-01T10:07:45Z
5,u103,view,p503,890,2026-09-01T10:10:00Z
6,u103,cart,p503,890,2026-09-01T10:11:30Z
Replication 1 set: /case/student01/events_sample.csv
Connecting to namenode via http://namenode:9870/fsck?ugi=hadoop&path=%2Fcase%2Fstudent01%2Fevents_sample.csv
FSCK started by hadoop (auth:SIMPLE) from /172.18.0.2 for path /case/student01/events_sample.csv at Fri Dec 25 15:56:20 UTC 2026


Status: HEALTHY
 Number of data-nodes:	1
 Number of racks:		1
 Total dirs:			0
 Total symlinks:		0

Replicated Blocks:
 Total size:	315 B
 Total files:	1
 Total blocks (validated):	1 (avg. block size 315 B)
 Minimally replicated blocks:	1 (100.0 %)
 Over-replicated blocks:	0 (0.0 %)
 Under-replicated blocks:	0 (0.0 %)
 Mis-replicated blocks:		0 (0.0 %)
 Default replication factor:	1
 Average block replication:	1.0
 Missing blocks:		0
 Corrupt blocks:		0
 Missing replicas:		0 (0.0 %)
 Blocks queued for replication:	0

Erasure Coded Block Groups:
 Total size:	0 B
 Total files:	0
 Total block groups (validated):	0
 Minimally erasure-coded block groups:	0
 Over-erasure-coded block groups:	0
 Under-erasure-coded block groups:	0
 Unsatisfactory placement block groups:	0
 Average block group size:	0.0
 Missing block groups:		0
 Corrupt block groups:		0
 Missing internal blocks:	0
 Blocks queued for replication:	0
FSCK ended at Fri Dec 25 15:56:20 UTC 2026 in 1 milliseconds


The filesystem under path '/case/student01/events_sample.csv' is HEALTHY

## ===== шаг 6 ===== 

![alt text](image.png)
(Block ID: 1073741827

Block Pool ID: BP-1373235479-172.18.0.2-1798213882430

Generation Stamp: 1003

Size: 315

Availability:

5d1b0fbc36dc)

## ===== шаг 7 ===== 

2026-12-25 15:56:23 INFO  TrashPolicyDefault:188 - Moved: 'hdfs://namenode/case/student01/tmp.csv' to trash at: hdfs://namenode/user/hadoop/.Trash/Current/case/student01/tmp.csv1798214183789
Found 2 items
-rw-r--r--   1 hadoop supergroup        315 2026-12-25 15:52 /user/hadoop/.Trash/Current/case/student01/tmp.csv
-rw-r--r--   1 hadoop supergroup        315 2026-12-25 15:56 /user/hadoop/.Trash/Current/case/student01/tmp.csv1798214183789
           1            1                315 /case/student01
Configured Capacity: 1081101176832 (1006.85 GB)
Present Capacity: 1021974754258 (951.79 GB)
DFS Remaining: 1021974728704 (951.79 GB)
DFS Used: 25554 (24.96 KB)
DFS Used%: 0.00%
Replicated Blocks:
	Under replicated blocks: 0
	Blocks with corrupt replicas: 0
	Missing blocks: 0
	Missing blocks (with replication factor 1): 0
	Low redundancy blocks with highest priority to recover: 0
	Pending deletion blocks: 0
Erasure Coded Block Groups: 
	Low redundancy block groups: 0
	Block groups with corrupt internal blocks: 0
	Missing block groups: 0
	Low redundancy blocks with highest priority to recover: 0
	Pending deletion blocks: 0


## == ответы на вопросы ==

Файлы делят на блоки, чтобы их можно было хранить и читать параллельно на разных узлах и реплицировать по частям. Размер 128 МБ выбран как компромисс: при 4 КБ на больших файлах появились бы миллионы записей в метаданных NameNode, и он бы не справился.

Статус under-replicated значит, что живых копий блока меньше, чем задано настройками. Сам по себе он исчезнет, когда вернётся упавший узел или NameNode успеет сделать копии на других узлах. На одном узле при репликации 1 потеря копии означает потерю данных, и сама она уже не восстановится.

NameNode хранит только метаданные: дерево каталогов и карту размещения блоков. DataNode хранят сами блоки данных. Чтение не идёт через NameNode, потому что клиент спрашивает у него только адреса нужных узлов, а байты качает напрямую с DataNode, чтобы NameNode не стал узким местом.

Для сырых логов сайта и архивных выгрузок заказов HDFS подходит хорошо: они большие, пишутся один раз и потом читаются пачками. Для таблицы корзины и остатков товаров HDFS не подходит: там нужны частые точечные обновления, а HDFS не умеет менять файлы на месте.