_**HOW TO IMPORT EXCEL FILE IN SQL LOADER:**_

_**TERMINAL 1:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Nov  4 21:06:44 2025
[oracle@localhost ~]$ su root
Password:
[root@localhost oracle]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G  9.5M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   36G  1.6G  96% /
/dev/mapper/ol-home   19G   39M   19G   1% /home
/dev/sda1           1014M  343M  672M  34% /boot
SOFTWARE             493G  403G   90G  82% /media/sf_SOFTWARE
tmpfs                363M   32K  363M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
[root@localhost oracle]# cd /media/sf_SOFTWARE
[root@localhost sf_SOFTWARE]# ll
total 2987997
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
-rwxrwx---. 1 root vboxsf        271 Nov  4 21:20 STUDENT 1.csv
[root@localhost sf_SOFTWARE]# cp STUDENT 1.csv /u02/sqlloader/
cp: cannot stat ‘STUDENT’: No such file or directory
cp: cannot stat ‘1.csv’: No such file or directory
[root@localhost sf_SOFTWARE]# ll
total 2987997
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
-rwxrwx---. 1 root vboxsf        271 Nov  4 21:20 STUDENT 1.csv
[root@localhost sf_SOFTWARE]# ll
total 2987997
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
-rwxrwx---. 1 root vboxsf        271 Nov  4 21:20 STUDENT 1.csv
-rwxrwx---. 1 root vboxsf        271 Nov  4 21:30 student.csv
[root@localhost sf_SOFTWARE]# cp student.csv /u02/sqlloader
[root@localhost sf_SOFTWARE]# chown -R oracle:oinstall /u02
[root@localhost sf_SOFTWARE]# chmod -R 775 /u02
[root@localhost sf_SOFTWARE]# su oracle
[oracle@localhost sf_SOFTWARE]$ cd /u02/sqlloader
[oracle@localhost sqlloader]$ ll
total 4
-rwxrwxr-x. 1 oracle oinstall 271 Nov  4 21:31 student.csv
[oracle@localhost sqlloader]$ pwd
/u02/sqlloader
[oracle@localhost sqlloader]$ vi control1.ctl
[oracle@localhost sqlloader]$ ll
total 8
-rw-r--r--. 1 oracle oinstall 121 Nov  4 21:44 control1.ctl
-rwxrwxr-x. 1 oracle oinstall 271 Nov  4 21:31 student.csv
[oracle@localhost sqlloader]$ chmod 775 control1.ctl
[oracle@localhost sqlloader]$ ll
total 8
-rwxrwxr-x. 1 oracle oinstall 121 Nov  4 21:44 control1.ctl
-rwxrwxr-x. 1 oracle oinstall 271 Nov  4 21:31 student.csv
[oracle@localhost sqlloader]$


_**TERMINAL 2**_:

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Nov  4 21:08:19 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 8
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:47 autobackup
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:48 backupset
[oracle@localhost u02]$ mkdir sqlloader
[oracle@localhost u02]$ ll
total 8
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:47 autobackup
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:48 backupset
drwxr-xr-x. 2 oracle oinstall    6 Nov  4 21:25 sqlloader
[oracle@localhost u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost u02]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Nov 4 21:34:51 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup;
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size                  8896880 bytes
Variable Size             956301312 bytes
Database Buffers          570425344 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> conn scott/oracle
Connected.
SQL> create table student (Roll number(3),Name varchar2(10),Course varchar2(10),Loc varchar2(10));

Table created.

SQL> desc student
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 ROLL                                               NUMBER(3)
 NAME                                               VARCHAR2(10)
 COURSE                                             VARCHAR2(10)
 LOC                                                VARCHAR2(10)

SQL> select * from student;

no rows selected

SQL> !
[oracle@localhost u02]$ sqlldr scott/oracle

control = /u02/sqlloader/control1.ctl

SQL*Loader: Release 19.0.0.0.0 - Production on Tue Nov 4 21:46:48 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Path used:      Conventional
Commit point reached - logical record count 20

Table STUDENT:
  20 Rows successfully loaded.

Check the log file:
  control1.log
for more information about the load.
[oracle@localhost u02]$ sqlplus scott/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Nov 4 21:48:59 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Tue Nov 04 2025 21:47:49 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> set lin 200 pages 200
SQL> select * from tab;

TNAME                                                                                                                      TABTYPE CLUSTERID
-------------------------------------------------------------------------------------------------------------------------------- ------------- ----------
DEPT                                                                                                                       TABLE
EMP                                                                                                                        TABLE
BONUS                                                                                                                      TABLE
SALGRADE                                                                                                                   TABLE
STUDENT                                                                                                                    TABLE

SQL> select * from STUDENT;

      ROLL NAME       COURSE     LOC
---------- ---------- ---------- ----------
         1 A          BCA        KOL
         2 B          MCA        KOL
         3 A          BCA        KOL
         4 B          MCA        KOL
         5 A          BCA        KOL
         6 B          MCA        KOL
         7 A          BCA        KOL
         8 B          MCA        KOL
         9 A          BCA        KOL
        10 B          MCA        KOL
        11 A          BCA        KOL
        12 B          MCA        KOL
        13 A          BCA        KOL
        14 B          MCA        KOL
        15 A          BCA        KOL
        16 B          MCA        KOL
        17 A          BCA        KOL
        18 B          MCA        KOL
        19 A          BCA        KOL
        20 B          MCA        KOL

20 rows selected.



