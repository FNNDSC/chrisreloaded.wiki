# List bugs and how we fixed them

### ​Fatal error: Allowed memory size of 134217728 bytes exhausted

#### Symptom
When a user logs in, the following error appears in its browser:
```
Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate 64 bytes) in /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/db.class.php on line 220
```

#### Track it down
1. Check with him when was the last time he could log into ChRIS successfully - the issue probably appeared this day. Something probably went wrong with the last feed he created.
```
Masahito Nangaku reported the bug on Wed. March 16 2016.
```
2. Log into MySQL and use the chris database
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

3. Find the user ID: 20047
```
mysql> SELECT * FROM user WHERE user.username="masahito.nangaku";
+-------+------------------+----------+----------------------------------------+
| id    | username         | password | email                                  |
+-------+------------------+----------+----------------------------------------+
| 20047 | masahito.nangaku | password | masahito.nangaku@childrens.harvard.edu |
+-------+------------------+----------+----------------------------------------+
1 row in set (0.00 sec)
```

4. Check feeds created by the user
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