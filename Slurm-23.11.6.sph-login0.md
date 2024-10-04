-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [download](#download)
    -   [unpack](#unpack)
    -   [configure build](#configure-build)
    -   [install](#install)
    -   [create current
        symlink](#create-current-symlink)
    -   [update library cache](#update-library-cache)
    -   [create user](#create-user)
    -   [configure](#configure)
    -   [test](#test)

## Problem

Slurm workload manager needs to be set up on this new cluster

## Solution

Install and configure Slurm

## Notes

Among other references, installation and configuration steps are based on:

<https://slurm.schedmd.com/quickstart_admin.html>

## Steps taken

### download
I downloaded the source distribution:

```bash
cd /var/tmp/
wget https://download.schedmd.com/slurm/slurm-23.11.6.tar.bz2
```

### unpack

I unpacked the source:
```bash
tar --bzip -x -f slurm*tar.bz2
```

In order to ensure that certain desired features were build, I installed some required packages:
```bash
apt install -y libhwloc-dev libpam0g-dev libpmix-dev libdbus-1-dev libgtk2.0-dev
```

### configure build

I configured the build:
```bash
cd slurm-23.11.6/
./configure --prefix=/opt/slurm/23.11.6
```

### install

I built and installed the application:
```bash
make install
```

Note: The process took about five minutes.

### create current symlink

In order to facilitate switching between multiple versions (if necessary), I created a 'current' symlink:
```bash
cd
ln -s /opt/slurm/23.11.6 /opt/slurm/current
ls -al /opt/slurm/current
```

'ls' output:
```
lrwxrwxrwx 1 root root 18 Aug 12 16:49 /opt/slurm/current -> /opt/slurm/23.11.6
```

### update library cache

I updated the library cache:
```bash
ldconfig -n /opt/slurm/current/lib
```

### create user

I created a slurm user:
```bash
useradd -m -c SlurmUser -d /var/lib/slurm -u 574 -U -r slurm
grep slurm /etc/passwd /etc/group
```

'grep' output:
```
/etc/passwd:slurm:x:574:574:SlurmUser:/var/lib/slurm:/bin/sh
/etc/group:slurm:x:574:
```
### configure

I proceeded to configure the application as follows.

#### config dir

I created a slurm configuration directory:
```bash
mkdir /opt/slurm/current/etc
```

#### main config

I created the main slurm configuration file:
```bash
vi /opt/slurm/current/etc/slurm.conf
cat /opt/slurm/current/etc/slurm.conf
```

'cat' output:
```
ClusterName=sph-compute
SlurmctldHost=sph-login0(10.66.62.240)
#
AuthType=auth/munge
#MailProg=/bin/mail
MpiDefault=none
#MpiParams=ports=#-#
ProctrackType=proctrack/cgroup
ReturnToService=1
SlurmctldPidFile=/run/slurm/slurmctld.pid
#SlurmctldPort=6817
SlurmdPidFile=/run/slurm/slurmd.pid
#SlurmdPort=6818
#SlurmdSpoolDir=/opt/slurm/state/slurmd
SlurmUser=slurm
#SlurmdUser=root
StateSaveLocation=/opt/slurm/state/slurmctld
SwitchType=switch/none
TaskPlugin=task/affinity
LaunchParameters=use_interactive_step
SrunPortRange=60001-63000
PrologFlags=X11
RebootProgram="/usr/sbin/reboot"
#ResumeTimeout=120
ResumeTimeout=900
Prolog=/opt/slurm/scripts/prolog
TaskProlog=/opt/slurm/scripts/task-prolog
Epilog=/opt/slurm/scripts/epilog
#
# TIMERS
#KillWait=30
#MinJobAge=300
#SlurmctldTimeout=120
#SlurmdTimeout=300
#
#
# SCHEDULING
SchedulerType=sched/backfill
SelectType=select/cons_tres
SelectTypeParameters=CR_CPU_Memory

# activate multifactor plugin with decay
# https://slurm.schedmd.com/priority_multifactor.html
PriorityType=priority/multifactor
PriorityDecayHalfLife=14-0 # 2 week half-life
PriorityFavorSmall=NO # larger jobs get greater priority
PriorityMaxAge=1-0 # job age factor reaches 1.0 after one-day wait
PriorityWeightAge=1000
PriorityWeightFairshare=10000
PriorityWeightJobSize=1000
PriorityWeightPartition=1000
PriorityWeightQOS=1000
PriorityFlags=ACCRUE_ALWAYS,CALCULATE_RUNNING
#
# LOGGING AND ACCOUNTING
JobAcctGatherType=jobacct_gather/cgroup
AccountingStorageEnforce=limits
AccountingStorageHost=sph-login0
#AccountingStoragePass=
#AccountingStoragePort=
AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageUser=slurm
#AccountingStoreFlags=

#SlurmctldDebug=info
SlurmctldLogFile=/var/log/slurm/slurmctld.log
#SlurmdDebug=info
SlurmdLogFile=/var/log/slurm/slurmd.log
#
#
# COMPUTE NODES
#NodeName=sph-n[01-04] CPUs=12 Boards=1 SocketsPerBoard=2 CoresPerSocket=6 ThreadsPerCore=1 RealMemory=128876 State=UNKNOWN
#PartitionName=12c128g Nodes=sph-n[01-042] Default=YES DefMemPerCPU=10740 MaxMemPerCPU=515599 DefaultTime=30-00:00:00 MaxTime=INFINITE State=UP AllowGroups=all
```
Note: Later, the TaskPlugin setting was modified:
```
TaskPlugin=task/cgroup,task/affinity
```

#### cgroup config

I created the cgroup configuration file:
```bash
vi /opt/slurm/current/etc/cgroup.conf
cat /opt/slurm/current/etc/cgroup.conf
```

'cat' output:
```
ConstrainCores=no
ConstrainRAMSpace=no
```

Note: Later, the two settings were modified:
```
ConstrainCores=yes
ConstrainRAMSpace=yes
```

#### db config

I created a slurmdb daemon config file ...
```bash
vi /opt/slurm/current/etc/slurmdbd.conf
cat /opt/slurm/current/etc/slurmdbd.conf
```

'cat' output:
```
AuthType=auth/munge
DbdHost=localhost
DebugLevel=info
PurgeEventAfter=1month
PurgeJobAfter=12month
PurgeResvAfter=1month
PurgeStepAfter=1month
PurgeSuspendAfter=1month
PurgeTXNAfter=12month
PurgeUsageAfter=24month
LogFile=/var/log/slurm/slurmdbd.log
PidFile=/run/slurm/slurmdbd.pid
SlurmUser=slurm
StoragePass=""
StorageType=accounting_storage/mysql
StorageUser=slurm
StorageLoc=slurm_acct_db
```

... and set appropriate ownership and permissions:
```bash
chmod 600 /opt/slurm/current/etc/slurmdbd.conf
chown slurm:slurm /opt/slurm/current/etc/slurmdbd.conf
ls -al /opt/slurm/current/etc/
```

'ls' output:
```
total 20
drwxr-xr-x 2 root  root  4096 Aug 13 09:49 .
drwxr-xr-x 8 root  root  4096 Aug 12 16:50 ..
-rw-r--r-- 1 root  root    39 Aug 13 09:48 cgroup.conf
-rw-r--r-- 1 root  root  2105 Aug 13 09:46 slurm.conf
-rw------- 1 slurm slurm  393 Aug 13 09:49 slurmdbd.conf
```

I updated MariaDB configuration, setting options recommended for slurm:

Reference: <https://slurm.schedmd.com/accounting.html#slurm-accounting-configuration-before-build>
```bash
cp /etc/mysql/my.cnf /var/tmp/
vi /etc/mysql/my.cnf
diff /var/tmp/my.cnf /etc/mysql/my.cnf
```

'diff' output:
```
29a30,34
>
> [mysqld]
> innodb_buffer_pool_size=4096M
> innodb_log_file_size=64M
> innodb_lock_wait_timeout=900
```

I restarted MariaDB:
```bash
systemctl restart mariadb
```

I created MariaDB user 'slurm' and granted the user all rights to database 'slurm_acct_db' as follows.

I launched the MySQL command-line tool, entering our mysql root password at the prompt:
```bash
mysql -p
```

'mysql' output:
```
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 31
Server version: 10.11.7-MariaDB-2ubuntu2 Ubuntu 24.04

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
```

I changed to the 'mysql' database:
```
use mysql;
```

mysql session input/output:
```
MariaDB [(none)]> use mysql;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
```

I viewed existing users:
```
select host, user, password from user;
```

mysql session input/output:
```
MariaDB [mysql]> select host, user, password from user;
+-----------+-------------+-------------------------------------------+
| Host      | User        | Password                                  |
+-----------+-------------+-------------------------------------------+
| localhost | mariadb.sys |                                           |
| localhost | root        | *099786974B6CC95867CC08FCB3E4AD346A928264 |
| localhost | mysql       | invalid                                   |
+-----------+-------------+-------------------------------------------+
3 rows in set (0.002 sec)
```

I created the user 'slurm' and granted the user all access:
```
create user 'slurm'@'localhost';
grant all on slurm_acct_db.* TO 'slurm'@'localhost';
```

mysql session input/output:
```
MariaDB [mysql]> create user 'slurm'@'localhost';
Query OK, 0 rows affected (0.001 sec)

MariaDB [mysql]> grant all on slurm_acct_db.* TO 'slurm'@'localhost';
Query OK, 0 rows affected (0.001 sec)
```

I viewed the updated users list:
```
select host, user, password from user;
```

mysql session input/output:
```
MariaDB [mysql]> select host, user, password from user;
+-----------+-------------+-------------------------------------------+
| Host      | User        | Password                                  |
+-----------+-------------+-------------------------------------------+
| localhost | mariadb.sys |                                           |
| localhost | root        | *099786974B6CC95867CC08FCB3E4AD346A928264 |
| localhost | mysql       | invalid                                   |
| localhost | slurm       |                                           |
+-----------+-------------+-------------------------------------------+
4 rows in set (0.002 sec)
```

I exited:
```
quit;
```

mysql session input/output:
```
MariaDB [mysql]> quit;
Bye
```

#### state dir

I identified the state directory location as specified in the config file:
```bash
grep StateSaveLocation /opt/slurm/current/etc/slurm.conf
```

output:
```
StateSaveLocation=/opt/slurm/state/slurmctld
```

I created the directory in that location and set its ownership:
```bash
mkdir -p /opt/slurm/state/slurmctld
chown slurm /opt/slurm/state/slurmctld
```

#### log dir

I identified the log directory location as specified in the config file:
```bash
grep LogFile /opt/slurm/current/etc/slurm*.conf
```

output:
```
/opt/slurm/current/etc/slurm.conf:SlurmctldLogFile=/var/log/slurm/slurmctld.log
/opt/slurm/current/etc/slurm.conf:SlurmdLogFile=/var/log/slurm/slurmd.log
/opt/slurm/current/etc/slurmdbd.conf:LogFile=/var/log/slurm/slurmdbd.log
```

I created the directory in that location and set its ownership:
```bash
mkdir /var/log/slurm
chown slurm:slurm /var/log/slurm/
```

#### run dir

I created a run directory as follows.

I identified the run directory location as specified in the config file:
```bash
grep run /opt/slurm/current/etc/slurm*.conf
```

output:
```
/opt/slurm/current/etc/slurm.conf:SlurmctldPidFile=/run/slurm/slurmctld.pid
/opt/slurm/current/etc/slurm.conf:SlurmdPidFile=/run/slurm/slurmd.pid
/opt/slurm/current/etc/slurm.conf:SrunPortRange=60001-63000
/opt/slurm/current/etc/slurmdbd.conf:PidFile=/run/slurm/slurmdbd.pid
```

In order to have a subdir created in the /run directory, a tmpfiles config file is needed. I created it:
```bash
vi /etc/tmpfiles.d/slurm.conf
cat /etc/tmpfiles.d/slurm.conf
```

'cat' output:
```
d /run/slurm 0775 slurm slurm - -
```

I used the systemd-tmpfiles command to create the directory:
```bash
systemd-tmpfiles --create /etc/tmpfiles.d/slurm.conf
ls -al /run/slurm
```

'ls' output:
```
total 0
drwxrwxr-x  2 slurm slurm   40 Aug 13 09:53 .
drwxr-xr-x 39 root  root  1340 Aug 13 09:53 ..
```

#### shell-init

I created a shell-initialization file:
```bash
vi /etc/profile.d/slurm.sh
cat /etc/profile.d/slurm.sh
```

'cat' output:
```
PATH=${PATH}:/opt/slurm/current/bin:/opt/slurm/current/sbin
```

I sourced the file, in order to make the shell adjustment effective immediately:
```bash
source /etc/profile.d/slurm.sh
```

#### tmpdir

I configured /scratch directory for use as tmpdir as follows.

I created a scripts directory:
```bash
mkdir /opt/slurm/scripts
```

Note: The slurm config file includes corresponding script-location directives:
```bash
grep scripts /opt/slurm/current/etc/slurm.conf
```

output:
```
Prolog=/opt/slurm/scripts/prolog
TaskProlog=/opt/slurm/scripts/task-prolog
Epilog=/opt/slurm/scripts/epilog
```

I created a prolog script:
```bash
vi /opt/slurm/scripts/prolog
cat /opt/slurm/scripts/prolog
```

'cat' output:
```
#!/bin/sh

mkdir -m 700 -p /scratch/${SLURM_JOB_USER}/${SLURM_JOB_ID}
chown -R ${SLURM_JOB_USER}.domain_users /scratch/${SLURM_JOB_USER}
chmod 700 /scratch/${SLURM_JOB_USER}/${SLURM_JOB_ID}
```

I created a task-prolog script:
```bash
vi /opt/slurm/scripts/task-prolog
cat /opt/slurm/scripts/task-prolog
```

'cat' output:
```
#!/bin/sh

echo "export TMPDIR=/scratch/$SLURM_JOB_USER/$SLURM_JOB_ID"
echo "unset XDG_RUNTIME_DIR"
echo "unset XDG_SESSION_ID"
echo "unset XDG_DATA_DIRS"
```

I created an epilog script:
```bash
vi /opt/slurm/scripts/epilog
cat /opt/slurm/scripts/epilog
```

'cat' output:
```
#!/bin/sh

rm -rf /scratch/${SLURM_JOB_USER}/${SLURM_JOB_ID}
```

I made the scripts executable:
```
chmod a+x /opt/slurm/scripts/*
```

#### logrotate

I created a logrotate file:
```bash
vi /etc/logrotate.d/slurm
cat /etc/logrotate.d/slurm
```

'cat' output:
```
##
# Slurm Logrotate Configuration
##
/var/log/slurm/*.log {
        compress
        missingok
        nocopytruncate
        nodelaycompress
        nomail
        notifempty
        noolddir
        rotate 5
        sharedscripts
        size=5M
        create 640 slurm adm
        postrotate
                pkill -x --signal SIGUSR2 slurmctld
                pkill -x --signal SIGUSR2 slurmd
                pkill -x --signal SIGUSR2 slurmdbd
                exit 0
        endscript
}
```

#### firewall

For previous cluster builds, I enabled access to various slurm and mariadb/mysql ports at this point:
```bash
ufw allow 6817
ufw allow 6818
ufw allow 60001:63000/tcp
ufw allow 60001:63000/udp
ufw allow mysql
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

Reference: [FAI-setup.sph-login0#firewall](FAI-setup.sph-login0#firewall)

#### services

I created systemd service files as follows.

From the slurm source code, I copied an auto-generated (during build process) controller service file into place:
```bash
cp -p /var/tmp/slurm-23.11.6/etc/slurmctld.service /etc/systemd/system/
```

I edited the file and viewed the changes:
```bash
vi /etc/systemd/system/slurmctld.service
diff /var/tmp/slurm-23.11.6/etc/slurmctld.service /etc/systemd/system/slurmctld.service
```

'diff' output:
```
5c5
< ConditionPathExists=/opt/slurm/23.11.6/etc/slurm.conf
---
> ConditionPathExists=/opt/slurm/current/etc/slurm.conf
15c15
< ExecStart=/opt/slurm/23.11.6/sbin/slurmctld --systemd $SLURMCTLD_OPTIONS
---
> ExecStart=/opt/slurm/current/sbin/slurmctld --systemd $SLURMCTLD_OPTIONS
```

I viewed the resulting file:
```bash
cat /etc/systemd/system/slurmctld.service
```

output:
```
[Unit]
Description=Slurm controller daemon
After=network-online.target remote-fs.target munge.service sssd.service
Wants=network-online.target
ConditionPathExists=/opt/slurm/current/etc/slurm.conf

[Service]
Type=notify
EnvironmentFile=-/etc/sysconfig/slurmctld
EnvironmentFile=-/etc/default/slurmctld
User=slurm
Group=slurm
RuntimeDirectory=slurmctld
RuntimeDirectoryMode=0755
ExecStart=/opt/slurm/current/sbin/slurmctld --systemd $SLURMCTLD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
LimitNOFILE=65536
TasksMax=infinity

# Uncomment the following lines to disable logging through journald.
# NOTE: It may be preferable to set these through an override file instead.
#StandardOutput=null
#StandardError=null

[Install]
WantedBy=multi-user.target
```

I copied an auto-generated database service file into place:
```bash
cp -p /var/tmp/slurm-23.11.6/etc/slurmdbd.service /etc/systemd/system/
```

I edited the file and viewed the changes:
```bash
vi /etc/systemd/system/slurmdbd.service
diff /var/tmp/slurm-23.11.6/etc/slurmdbd.service /etc/systemd/system/slurmdbd.service
```

'diff' output:
```
5c5
< ConditionPathExists=/opt/slurm/23.11.6/etc/slurmdbd.conf
---
> ConditionPathExists=/opt/slurm/current/etc/slurmdbd.conf
15c15
< ExecStart=/opt/slurm/23.11.6/sbin/slurmdbd -D -s $SLURMDBD_OPTIONS
---
> ExecStart=/opt/slurm/current/sbin/slurmdbd -D -s $SLURMDBD_OPTIONS
```

I viewed the resulting file:
```basdh
cat /etc/systemd/system/slurmdbd.service
```

output:
```
[Unit]
Description=Slurm DBD accounting daemon
After=network-online.target remote-fs.target munge.service mysql.service mysqld.service mariadb.service sssd.service
Wants=network-online.target
ConditionPathExists=/opt/slurm/current/etc/slurmdbd.conf

[Service]
Type=simple
EnvironmentFile=-/etc/sysconfig/slurmdbd
EnvironmentFile=-/etc/default/slurmdbd
User=slurm
Group=slurm
RuntimeDirectory=slurmdbd
RuntimeDirectoryMode=0755
ExecStart=/opt/slurm/current/sbin/slurmdbd -D -s $SLURMDBD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
LimitNOFILE=65536
TasksMax=infinity

# Uncomment the following lines to disable logging through journald.
# NOTE: It may be preferable to set these through an override file instead.
#StandardOutput=null
#StandardError=null

[Install]
WantedBy=multi-user.target
```

I loaded the new files:
```bash
systemctl daemon-reload
```

I started and enabled the db service:
```bash
systemctl start slurmdbd
systemctl enable slurmdbd
systemctl status slurmdbd
```

'status' output:
```
● slurmdbd.service - Slurm DBD accounting daemon
     Loaded: loaded (/etc/systemd/system/slurmdbd.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-08-13 10:10:56 PDT; 16s ago
   Main PID: 309842 (slurmdbd)
      Tasks: 5
     Memory: 1.6M (peak: 2.5M)
        CPU: 17ms
     CGroup: /system.slice/slurmdbd.service
             └─309842 /opt/slurm/current/sbin/slurmdbd -D -s

Aug 13 10:10:56 sph-login0.hpc.sph.washington.edu systemd[1]: Started slurmdbd.service - Slurm DBD accounting daemon.
Aug 13 10:10:56 sph-login0.hpc.sph.washington.edu (slurmdbd)[309842]: slurmdbd.service: Referenced but unset environment variable>
Aug 13 10:10:56 sph-login0.hpc.sph.washington.edu slurmdbd[309842]: slurmdbd: Not running as root. Can't drop supplementary groups
Aug 13 10:10:56 sph-login0.hpc.sph.washington.edu slurmdbd[309842]: slurmdbd: accounting_storage/as_mysql: _check_mysql_concat_is>
Aug 13 10:10:59 sph-login0.hpc.sph.washington.edu slurmdbd[309842]: slurmdbd: slurmdbd version 23.11.6 started
```

I started and enabled the controller service:
```bash
systemctl start slurmctld
systemctl enable slurmctld
systemctl status slurmctld
```

'status' output:
```bash
● slurmctld.service - Slurm controller daemon
     Loaded: loaded (/etc/systemd/system/slurmctld.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-08-13 10:11:53 PDT; 8s ago
   Main PID: 310123 (slurmctld)
      Tasks: 21
     Memory: 2.6M (peak: 3.8M)
        CPU: 23ms
     CGroup: /system.slice/slurmctld.service
             ├─310123 /opt/slurm/current/sbin/slurmctld --systemd
             └─310124 "slurmctld: slurmscriptd"

Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: No reservation state file (/opt/slurm/state/slurm>
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: error: Could not open trigger state file /opt/slu>
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: error: NOTE: Trying backup state save file. Trigg>
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: No trigger state file (/opt/slurm/state/slurmctld>
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: read_slurm_conf: backup_controller not specified
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: Reinitializing job accounting state
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: accounting_storage/slurmdbd: acct_storage_p_flush>
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: select/cons_tres: select_p_reconfigure: select/co>
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: Running as primary controller
Aug 13 10:11:59 sph-login0.hpc.sph.washington.edu slurmctld[310123]: slurmctld: error: No fed_mgr state file (/opt/slurm/state/sl>
```

Noting the error messages, I viewed the contents of the state directory:
```bash
ls -al /opt/slurm/state/slurmctld/
```

output:
```
total 20
drwxr-xr-x 2 slurm root  4096 Aug 13 10:11 .
drwxr-xr-x 3 root  root  4096 Aug 13 09:52 ..
-rw-r--r-- 1 slurm slurm    8 Aug 13 10:11 clustername
-rw------- 1 slurm slurm   42 Aug 13 10:11 last_config_lite
-rw------- 1 slurm slurm   16 Aug 13 10:11 priority_last_decay_ran
```

I restarted the controller:
```bash
systemctl restart slurmctld
systemctl status slurmctld
```

'status' output:
```
● slurmctld.service - Slurm controller daemon
     Loaded: loaded (/etc/systemd/system/slurmctld.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-08-13 10:13:06 PDT; 7s ago
   Main PID: 310488 (slurmctld)
      Tasks: 21
     Memory: 2.1M (peak: 3.9M)
        CPU: 27ms
     CGroup: /system.slice/slurmctld.service
             ├─310488 /opt/slurm/current/sbin/slurmctld --systemd
             └─310490 "slurmctld: slurmscriptd"

Aug 13 10:13:06 sph-login0.hpc.sph.washington.edu systemd[1]: Started slurmctld.service - Slurm controller daemon.
Aug 13 10:13:06 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: accounting_storage/slurmdbd: clusteracct_storage_>
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: No memory enforcing mechanism configured.
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: error: read_slurm_conf: default partition not set.
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: Recovered state of 0 nodes
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: Recovered information about 0 jobs
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: Recovered state of 0 reservations
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: read_slurm_conf: backup_controller not specified
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: select/cons_tres: select_p_reconfigure: select/co>
Aug 13 10:13:07 sph-login0.hpc.sph.washington.edu slurmctld[310488]: slurmctld: Running as primary controller
```

State directory contents:
```bash
ls -al /opt/slurm/state/slurmctld/
```

output:
```
total 68
drwxr-xr-x 2 slurm root  4096 Aug 13 10:13 .
drwxr-xr-x 3 root  root  4096 Aug 13 09:52 ..
-rw------- 1 slurm slurm  601 Aug 13 10:13 assoc_mgr_state
-rw------- 1 slurm slurm   35 Aug 13 10:13 assoc_usage
-rw-r--r-- 1 slurm slurm    8 Aug 13 10:11 clustername
-rw------- 1 slurm slurm    0 Aug 13 10:13 dbd.messages
-rw------- 1 slurm slurm   19 Aug 13 10:13 fed_mgr_state
-rw------- 1 slurm slurm   43 Aug 13 10:13 job_state
-rw------- 1 slurm slurm   42 Aug 13 10:13 last_config_lite
-rw------- 1 slurm slurm   42 Aug 13 10:11 last_config_lite.old
-rw------- 1 slurm slurm  289 Aug 13 10:13 last_tres
-rw------- 1 slurm slurm   47 Aug 13 10:13 node_state
-rw------- 1 slurm slurm   31 Aug 13 10:13 part_state
-rw------- 1 slurm slurm   16 Aug 13 10:13 priority_last_decay_ran
-rw------- 1 slurm slurm   16 Aug 13 10:11 priority_last_decay_ran.old
-rw------- 1 slurm slurm   35 Aug 13 10:13 qos_usage
-rw------- 1 slurm slurm   35 Aug 13 10:13 resv_state
-rw------- 1 slurm slurm   31 Aug 13 10:13 trigger_state
```

#### export

I set up an nfs export:
```bash
vi /etc/exports
tail -1 /etc/exports
```

'tail' output:
```
/opt/slurm 10.66.62.240/21(async,rw,no_subtree_check)
```

I enabled the export:
```bash
exportfs -r
showmount -e localhost
```

'showmount' output:
```
Export list for localhost:
/opt/slurm 10.66.62.240/21
/usr/local 10.66.62.240/21
/etc/munge 10.66.62.240/21
```

#### usage tracking

I added a usage-tracking account:
```bash
sacctmgr -i add account name=sph cluster=sph-demo description='sph users'
```

output:
```
 Adding Account(s)
  sph
 Settings
  Description     = sph users
  Organization    = Parent/Account Name
 Associations =
  C = sph-demo   A = sph
 Settings
```

I created an add-slurm-user script:
```bash
vi /usr/local/sbin/add-slurm-users.sh
cat /usr/local/sbin/add-slurm-users.sh
```

'cat' output:
```
#!/bin/bash

#############################################
# script: add-slurm-users.sh                #
# date: 08-13-2024                          #
# author: r moulton                         #
# purpose: add first-time users to slurm db #
# latest update: 08-13-2024                 #
#############################################

# set some variables #

clust=sph-demo
acc=sph
date=`date`

# check status of users who logged in within last 15 min
# (ignore 'last' command empty/blank-line output and ...
# ... lines starting with 'wtmp' and 'reboot')

for user in $(last -ws -15min | egrep -v '^$|^wtmp|^reboot' | cut -d' ' -f1)
  do  # check for user-association entry
    assoc=$(/opt/slurm/current/bin/sacctmgr show association -np user=$user)
    if [[ -z $assoc ]] ; then # if entry doesn't exist add it
      echo " - - - "
      echo "$date"
      echo " - - - "
      /opt/slurm/current/bin/sacctmgr -i add user name=$user cluster=$clust account=$acc DefaultAccount=$acc
    fi
  done
```

I made it executable:
```bash
chmod u+x /usr/local/sbin/add-slurm-users.sh
```

I created a cron job to run the script:
```bash
crontab -e
```

output:
```
no crontab for root - using an empty one

Select an editor.  To change later, run 'select-editor'.
  1. /bin/nano        <---- easiest
  2. /usr/bin/vim.basic
  3. /usr/bin/vim.tiny
  4. /bin/ed

Choose 1-4 [1]: 2
crontab: installing new crontab
```

I viewed the newly-created crontab:
```bash
crontab -l
```

output:
```
# explicitly set shell to bash (default is 'dash')
SHELL=/bin/bash

# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * command to be executed

# add first-time users to slurm db
*/15 * * * * /usr/local/sbin/add-slurm-users.sh >> /var/log/slurm/slurm-users.log
```

Note: The job is set to run every fifteen minutes.

To test the script, I logged in as myself, waited for the cron job to run, then I viewed the newly-created script-output log:
```bash
cat /var/log/slurm/slurm-users.log
```

output:
```
 - - -
Tue Aug 13 10:30:01 AM PDT 2024
 - - -
 Adding User(s)
  rmoulton
 Settings
  Default Account = sph
 Associations =
  C = sph-demo   A = sph                  U = rmoulton
```

I viewed my user-association details:
```bash
sacctmgr show association -np user=rmoulton
```

output:
```
sph-demo|sph|rmoulton||1|||||||||||||normal|||
```

I viewed my fair-share details:
```bash
sshare
```

output:
```
Account                    User  RawShares  NormShares    RawUsage  EffectvUsage  FairShare
-------------------- ---------- ---------- ----------- ----------- ------------- ----------
root                                          0.000000           0      1.000000
 sph                                     1    0.500000           0      0.000000
  sph                  rmoulton          1    1.000000           0      0.000000   0.000000
```

### test

To verify that slurm was working in general, I entered some simple test commands:
```bash
sinfo -V
```

output:
```
slurm 23.11.6
```

```bash
sinfo -l
```

output:
```
Tue Aug 13 10:22:21 2024
PARTITION AVAIL  TIMELIMIT   JOB_SIZE ROOT OVERSUBS     GROUPS  NODES       STATE RESERVATION NODELIST
```

```bash
squeue -l
```

output:
```
Tue Aug 13 10:22:40 2024
             JOBID PARTITION     NAME     USER    STATE       TIME TIME_LIMI  NODES NODELIST(REASON)
```