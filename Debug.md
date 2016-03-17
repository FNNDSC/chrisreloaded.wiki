# List bugs and how we fixed them

### ​Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate 64 bytes) in /net/tautona/neuro/labs/grantlab/users/chris/src/chrisreloaded/controller/db.class.php on line 220

It occurs when a user logs in.

Check with him when was the last time he could log in successfully - the issue probably appeared this day.

Something probably went wrong with the last feed he created.

Jacob reported the bug on Wed. March 16 2016.

1. Log into MySQL and use the chris database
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