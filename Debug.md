# Bugs and Fixes
* [ERROR: Directory does not exist: /neuro/users/chris/data/xxxx-1197/xxxx-24968](#error-directory-pacs-pull)
* [Warning: mysqli::mysqli(): (08004/1040): Too many connections in](#warning-mysqli-too-many-connections-in)
* [fatal error allowed memory size of 134217728 bytes exhausted](#fatal-error-allowed-memory-size-of-134217728-bytes-exhausted)

### Error directory pacs pull

This issue means that the pacs_pull fails to create a link from the **feed/mrn/study/series** to the **data/mrn/study/series**.

It generally happens because that the data is not there, even though chris expect it to be. It can be due to previous bugs in the pacs_pull plugin or in the dicom_listener.

#### See it

After a pacs_pull, the directory that should contain the data is empty. In addition, the last line of `process.log` returns an error:
```
ERROR: Directory does not exist: /neuro/users/chris/data/xxxx-1197/xxxx-24968
```

#### Track it

Check on the file system if the directory that should contain the data exists:
```
chris@chris$> cd /neuro/users/chris/data/xxxx-1197/xxxx-24968
-bash: cd: /neuro/users/chris/data/xxxx-1197/xxxx-24968: No such file or directory
```

Check in the database if chris expects the data to be there:
```
chris@chris:~ $>mysql -u chris
...
mysql> USE chris;
mysql> SELECT * FROM data WHERE data.id = 1197;
+-------+------------------------------------------------------------+--------------------------+--------------------------+---------------------+----------+--------+-----------+
| id    | uid                                                        | description              | name                     | time                | nb_files | status | plugin    |
+-------+------------------------------------------------------------+--------------------------+--------------------------+---------------------+----------+--------+-----------+
| 1197 | 1.3.12.2.1107.5.2.32.35235.2014072812330958663890913.0.0.0 | Sag_T1_MPRAGE__no_angle_ | Sag_T1_MPRAGE__no_angle_ | 2014-07-28 00:00:00 |      176 |    176 | pacs_pull |
+-------+------------------------------------------------------------+--------------------------+--------------------------+---------------------+----------+--------+-----------+
1 row in set (0.00 sec)
```

If `nb_files` equals `status`, it means that chris expects the data to be there.

#### Fix it

We reset the `status` to 0 to force a new data retrieve on the next pacs_pull.
```
mysql> UPDATE data SET status=0 WHERE id = 24968;
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
// mysql> UPDATE data SET status=0 WHERE id>=24088 and id<=24099;
```

### Warning mysqli Too many connections in

This issue typically means that something wrong is going on with mysql. Too many connections or mysql has reached it maximum allowed cache size.

#### See it
When a user logs in, the following error appears in its browser:
```
Warning: mysqli::mysqli(): (08004/1040):
Too many connections in /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/db.class.php on line 68
Fatal error: Uncaught exception
'Exception' with message 'Failed to connect to database: Too many connections' in /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/db.class.php:72
Stack trace:
#0 /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/db.class.php(92): DB->__construct()
#1 /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/mapper.class.php(350): DB::getInstance()
#2 /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/user.controller.php(130): Mapper->get(
#3 ... 
```

#### Track it

I could be related to large pacs_pull because each incoming files connects several times to the database, overloading the database traffic.

It could also be related to the maximum cache size allowed for mysql.

#### Fix it

Restart the mysql service.
```
toor@chris:~ $>sudo service mysqld restart
```

### ​Fatal error: Allowed memory size of 134217728 bytes exhausted

This issue typically means that something funky is going on in the database. You will have to dig through the database and the problematic feed.

#### See it
When a user logs in, the following error appears in its browser:
```
Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate 64 bytes) in /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/db.class.php on line 220
```

#### Track it

**1- Check with him when was the last time he could log into ChRIS successfully**

The issue probably appeared this day. Something probably went wrong with the last feed he created.
```
Masahito Nangaku reported the bug on Wed. March 16 2016.
```

**2- Log into MySQL and use the chris database**

```
chris@chris:~ $>mysql -u chris
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1015025
Server version: 5.5.44-0ubuntu0.14.10.1 (Ubuntu)

Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> use chris;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
```

**3- Find the user ID: 20047**

```
mysql> SELECT * FROM user WHERE user.username="masahito.nangaku";
+-------+------------------+----------+----------------------------------------+
| id    | username         | password | email                                  |
+-------+------------------+----------+----------------------------------------+
| 20047 | masahito.nangaku | password | masahito.nangaku@childrens.harvard.edu |
+-------+------------------+----------+----------------------------------------+
1 row in set (0.00 sec)
```

**4- Check feeds created by the user**

```
mysql> SELECT * FROM feed WHERE feed.user_id=20047;
+-------+---------+------------------------+--------------+-------------------+----------+--------+----------+---------+
| id    | user_id | name                   | plugin       | time              | duration | status | favorite | archive |
+-------+---------+------------------------+--------------+-------------------+----------+--------+----------+---------+
| 20417 |   20047 | 2_19_2016__10_38_51_AM | file_browser | 1455896322.719396 |       -1 |    100 |        0 |       0 |
| 20419 |   20047 | 2_19_2016_11_1_6       | pacs_pull    | 1455897943.70651  |      286 |    100 |        0 |       0 |
...
| 21184 |   20047 | 3_14_2016_11_16_37     | pacs_pull    | 1457968662.241986 |       67 |    100 |        0 |       0 |
| 21185 |   20047 | 3_14_2016_11_18_50     | recon_all    | 1458013418.736012 |    44691 |    100 |        0 |       0 |
| 21202 |   20047 | 3_14_2016_12_0_14      | pacs_pull    | 1457971256.91528  |       45 |    100 |        0 |       0 |
| 21203 |   20047 | 3_14_2016_12_1_44      | recon_all    | 1458023973.137844 |    52668 |    100 |        0 |       0 |
+-------+---------+------------------------+--------------+-------------------+----------+--------+----------+---------+
162 rows in set (0.02 sec)
```

**5- Check the last created feed: 21203**

A recon all was created on March 14th 2016. It matches the timeline of the last successful login.

**6- Check its meta information**

There appear to be a lot of noise that should be there.
```
mysql> SELECT * FROM meta WHERE meta.target_id=21203;
+-------+------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------+-------+-----------+-------------+
| id    | name       | value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | type   | class | target_id | target_type |
+-------+------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------+-------+-----------+-------------+
|  2573 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/1_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2574 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2575 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/2_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2576 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2577 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/3_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2578 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2579 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/4_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2580 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2581 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/5_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2582 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2583 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/6_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2584 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2585 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/7_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2586 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2587 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/8_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2588 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
|  2589 | parameters | --dti /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/DIFFUSION_HighRes_Short_-DIFFUSION_HighRes_Short-1224 --t1 /chb/users/chris/users/cdoshi/search/February_19__2013_6_49_35_PM_EST-537/0_2013-02-19-18-49-05/4543113-72/2013.02.13-012Y-MR_Brain_w_o_Contrast-106/WIPmocoMEMPRAGE_1mm_FOV_220_RMS_-WIPmocoMEMPRAGE_1mm_FOV_220-1214 --anglethreshold 35 --recalgo FACT --immodel DTI --m1 DWI --m1lowerthreshold 0 --m1upperthreshold 1 --m2 FA --m2lowerthreshold 0 --m2upperthreshold 1 --b0 1 --output /chb/users/chris/users/cdoshi/connectome/February_19__2013_6_50_41_PM_EST-21203
538/9_4543113-012Y-F/ | simple |       |     21203 | feed        |
|  2590 | root_id    | 21203
538                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | extra  |       |     21203 | feed        |
| 66292 | root_id    | 21203                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | extra  |       |     21203 | feed        |
| 66293 | pid        | -1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |        |       |     21203 | feed        |
+-------+------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------+-------+-----------+-------------+
20 rows in set (0.04 sec)
```

**7- Check previous feed meta as a comparaison**

Much cleaner!
```
mysql> SELECT * FROM meta WHERE meta.target_id=21202;
+-------+---------+-------+-------+-------+-----------+-------------+
| id    | name    | value | type  | class | target_id | target_type |
+-------+---------+-------+-------+-------+-----------+-------------+
| 66290 | root_id | 21202 | extra |       |     21202 | feed        |
| 66291 | pid     | 26477 |       |       |     21202 | feed        |
+-------+---------+-------+-------+-------+-----------+-------------+
2 rows in set (0.04 sec)
```

#### Fix it

Remove the noise from the feed meta table. In this particular case, all entries that ID<10000 seems corrupted.
```
mysql> DELETE FROM meta WHERE meta.target_id=21203 AND meta.id<10000;
mysql> SELECT * FROM meta WHERE meta.target_id=21203;
+-------+---------+-------+-------+-------+-----------+-------------+
| id    | name    | value | type  | class | target_id | target_type |
+-------+---------+-------+-------+-------+-----------+-------------+
| 66292 | root_id | 21203 | extra |       |     21203 | feed        |
| 66293 | pid     | -1    |       |       |     21203 | feed        |
+-------+---------+-------+-------+-------+-----------+-------------+
2 rows in set (0.04 sec)
```

TADAM! You fixed the database!