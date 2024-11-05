-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [install fai](#install-fai)
    -   [create nfsroot](#create-nfsroot)
    -   [configure services](#configure-services)
    -   [prepare build env](#prepare-build-env)
    -   [build nodes](#build-nodes)

## Problem

FAI (Fully Automatic Installation) needs to be set up on this new cluster

## Solution

Install and configure FAI

## Notes

Among other references, installation and configuration steps are based on:

<https://wiki.debian.org/FAI>

<https://fai-project.org/fai-guide/#_a_id_setup_a_setup_your_faiserver>

## Steps taken

### install fai

I installed FAI packages as follows.

I downloaded and installed the FAI repository key:
``` bash
sudo -i
wget -O fai-project.gpg https://fai-project.org/download/2BF8D9FE074BCDE4.gpg
cp fai-project.gpg /etc/apt/trusted.gpg.d/
```

I added the FAI repository URL for debian 12 (and ubuntu 24.04):
``` bash
echo "deb https://fai-project.org/download bookworm koeln" > /etc/apt/sources.list.d/fai.list
```

I listed the quickstart packages:
``` bash
apt update
apt list fai-quickstart -a
```

output:
```
Listing... Done
fai-quickstart/bookworm 6.2.3 all
fai-quickstart/bookworm 6.2.2 all
fai-quickstart/noble 6.0.5ubuntu1 all
```

I installed it:
``` bash
apt install -y fai-quickstart
```

I noted that version 6.2.3 was installed:
``` bash
apt list fai-quickstart -a
```

output:
```
Listing... Done
fai-quickstart/bookworm,now 6.2.3 all [installed]
fai-quickstart/bookworm 6.2.2 all
fai-quickstart/noble 6.0.5ubuntu1 all
```

### create nfsroot

I created nfsroot as follows.

I updated the fai sources.list file.
``` bash
vi /etc/fai/apt/sources.list
cat /etc/fai/apt/sources.list
```

'cat' output:
``` bash
# These lines should work for many sites

deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb http://deb.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb http://deb.debian.org/debian bookworm-backports main contrib non-free non-free-firmware

# repository that may contain newer fai packages for bookworm
deb http://fai-project.org/download bookworm koeln
```

I verified that creation of log user 'fai' was enabled:

``` bash
grep LOGUSER /etc/fai/fai.conf
```

output:
```
LOGUSER=fai
```

I resynchronized package index files:
``` bash
apt update
```

I explicitly set the desired fai server interface as follows.

I double-checked the 'compute' IP address ...
``` bash
host sph-login0-c.hpc.sph.washington.edu
```

output:
```
sph-login0-c.hpc.sph.washington.edu has address 10.66.62.240
```

... and its corresponding interface name, bond1:
``` bash
ip a | grep 10.66.62.240
```

output:
```
   inet 10.66.62.240/21 brd 10.66.63.255 scope global bond1
```

I made a copy of the nfsroot config file, then I edited the original:
``` bash
cp -p /etc/fai/nfsroot.conf /var/tmp
vi /etc/fai/nfsroot.conf
diff /var/tmp/nfsroot.conf /etc/fai/nfsroot.conf
```

'diff' output:
```
10a11
> SERVERINTERFACE=bond1
```

I proceeded to run fai-setup:
``` bash
fai-setup -v
```

Note: The process took several minutes.

'fai-setup' output (partial, at conclusion):
```
[...]
fai-make-nfsroot finished properly.
Log file written to /var/log/fai/fai-make-nfsroot.log and /srv/fai/nfsroot/var/tmp
Adding line to /etc/exports: /srv/fai/config 10.66.54.240/21(async,ro,no_subtree_check)
Adding line to /etc/exports: /srv/fai/nfsroot 10.66.54.240/21(async,ro,no_subtree_check,no_root_squash)
Your initial config space is now located in /srv/fai/config
Please don't forget to fill out the FAI questionnaire after you've finished your project with FAI.

FAI setup finished.
Log file written to /var/log/fai/fai-setup.log
```

In the fai-setup output (above) I noticed that the exports were incorrectly created for the storage IP address (10.66.54.240/21), because it happens to be the first-listed of the two addresses assigned to the bond1 interface:
``` bash
ip a show bond1
```

output:
```
7: bond1: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 42:cb:46:c3:c6:4a brd ff:ff:ff:ff:ff:ff
    inet 10.66.54.240/21 brd 10.66.55.255 scope global bond1
       valid_lft forever preferred_lft forever
    inet 10.66.62.240/21 brd 10.66.63.255 scope global bond1
       valid_lft forever preferred_lft forever
    inet6 fe80::40cb:46ff:fec3:c64a/64 scope link
       valid_lft forever preferred_lft forever
```

I edited the exports file, to set the compute address (10.66.62.240/21):
``` bash
vi /etc/exports
cat /etc/exports
```

output (partial):
```
[...]
/etc/munge 10.66.62.240/21(async,rw,no_subtree_check)
/usr/local 10.66.62.240/21(async,rw,no_subtree_check)
/opt/slurm 10.66.62.240/21(async,rw,no_subtree_check)
/srv/fai/config 10.66.62.240/21(async,ro,no_subtree_check)
/srv/fai/nfsroot 10.66.62.240/21(async,ro,no_subtree_check,no_root_squash)
```

I enabled the updated exports:
``` bash
exportfs -r
showmount -e localhost
```

'showmount' output:
```
Export list for localhost:
/srv/fai/nfsroot 10.66.62.240/21
/srv/fai/config  10.66.62.240/21
/opt/slurm       10.66.62.240/21
/usr/local       10.66.62.240/21
/etc/munge       10.66.62.240/21
```

As part of the fai-setup process, the loguser 'fai' was created. I set its primary group:
``` bash
usermod -g adm fai
groups fai
```

'groups' output:
```
fai : adm
```

Then in order to enable appropriate access for the FAI remote-logs and tftp directories, I modified ownership/permissions:
``` bash
chgrp -R adm /srv/tftp
chown -R fai /srv/tftp/fai
```

### configure services

I configured FAI-related services as follows.

#### dhcp

DHCP server was installed and configured automatically by fai-setup. I adjusted its configuration as follows.

For previous cluster builds, I updated the firewall to enable access to dhcp ports at this point:
``` bash
ufw allow bootps
ufw allow 67/udp
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

Reference: [FAI-setup.sph-login0#firewall](FAI-setup.sph-login0#firewall)

After making a copy of the original dhcpd configuration file, I copied an sample config file into place:
``` bash
cd /etc/dhcp/
cp -p dhcpd.conf dhcpd.conf.release
cp -p /usr/share/doc/fai-doc/examples/etc/dhcpd.conf .
```

I edited the file, making appropriate changes:
``` bash
vi dhcpd.conf
diff /usr/share/doc/fai-doc/examples/etc/dhcpd.conf dhcpd.conf
```

'diff' output:
```
9,16c9,16
< subnet 192.168.33.0 netmask 255.255.255.0 {
<    option routers 192.168.33.250;
<    option domain-name "fai";
<    option domain-name-servers 192.168.33.250;
<    option time-servers faiserver;
<    option ntp-servers faiserver;
<    server-name faiserver;
<    next-server faiserver;
---
> subnet 10.66.56.0 netmask 255.255.248.0 {
>    option routers 10.66.62.240;
>    option domain-name "hpc.sph.washington.edu";
>    option domain-name-servers 128.95.120.1, 128.95.112.1;
>    option time-servers 10.66.62.240;
>    option ntp-servers 10.66.62.240;
>    server-name "sph-login0-c.hpc.sph.washington.edu";
>    next-server 10.66.62.240;
29c29
< host demohost {hardware ethernet 0:2:a3:b5:c5:41;fixed-address demohost;}
---
> #host demohost {hardware ethernet 0:2:a3:b5:c5:41;fixed-address demohost;}
```

Note: Appropriate 'host' entries will be added later.

I updated the dhcp server config, setting the appropriate interface (compute) as follows.

I double-checked the 'compute' IP address ...
``` bash
host sph-login0-c.hpc.sph.washington.edu
```

output:
```
sph-login0-c.hpc.sph.washington.edu has address 10.66.62.240
```

... and its corresponding interface name, eno2np1:
``` bash
ip a | grep 10.66.62.240
```

output:
```
   inet 10.66.62.240/21 brd 10.66.63.255 scope global bond1
```

Then after making a copy of the original dhcp-server config file, I edited it and reviewed the changes:
``` bash
cd /etc/default/
cp -p isc-dhcp-server /var/tmp/
vi isc-dhcp-server
diff /var/tmp/isc-dhcp-server isc-dhcp-server
```

'diff' output:
```
17,18c17,18
< INTERFACESv4=""
< INTERFACESv6=""
---
> INTERFACESv4="bond1"
> #INTERFACESv6=""
```

I restarted dhcp v4 server:
``` bash
systemctl restart isc-dhcp-server
```

I stopped and disabled dhcp v6 server:
``` bash
systemctl stop isc-dhcp-server6
systemctl disable isc-dhcp-server6
```

#### tftp

TFTP daemon was installed and configured automatically by fai-setup. I adjusted its configuration as follows.

For previous cluster builds, I updated the firewall to enable access to tftp at this point:
``` bash
ufw allow tftp
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

#### nfs

NFS server was installed and configured automatically by fai-setup. I verified that the appropriate interface was automatically set to be used for exports:
``` bash
showmount -e localhost
```

'showmount' output:
```
Export list for localhost:
/srv/fai/nfsroot 10.66.62.240/21
/srv/fai/config  10.66.62.240/21
/opt/slurm       10.66.62.240/21
/usr/local       10.66.62.240/21
/etc/munge       10.66.62.240/21
```

I updated nfs server mount options, specifying a specific port:
```
cp -p /etc/nfs.conf /var/tmp/
vi /etc/nfs.conf
diff /var/tmp/nfs.conf /etc/nfs.conf
```

'diff' output:
```
50c50
< # port=0
---
> port=32767
```

For previous cluster builds, I updated the firewall to enable access to various nfs-related ports at this point:
``` bash
ufw allow nfs
ufw allow 111
ufw allow 32767
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

I restarted rpcbind and nfs-server:
``` bash
systemctl restart rpcbind
systemctl restart nfs-server
```

#### dns

to do: describe UW IT DNS Resources usage

#### hosts

I updated /etc/hosts:
``` bash
cd /etc/
cp -p hosts /var/tmp/
vi hosts
diff /var/tmp/hosts /etc/hosts
```

'diff' output:
```
9a10,11
>
> 10.66.62.240    sph-login0-c.hpc.sph.washington.edu    sph-login0-c
```

#### chronyd

In order to provide time-synchronization for the local cluster-specific 'compute' subnet, I configured chronyd as follows.

For previous cluster builds, I updated the firewall to enable access to various ntp-related ports at this point:
``` bash
ufw allow ntp
ufw allow 37
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

I edited the chrony config file, enabling time-sync access from the local subnet:
``` bash
cp -p /etc/chrony/chrony.conf /var/tmp/
vi /etc/chrony/chrony.conf
diff /var/tmp/chrony.conf /etc/chrony/chrony.conf
```

'diff' output:
```
62a63,64
>
> allow 10.66.56.0/21
```

I restarted chronyd:
``` bash
systemctl restart chronyd
```

#### rsyslog

With dhcpd in use, unconfigured IPMI/BMC interfaces tend to generate a constant stream of "no free leases" log messages. I added an rsyslog rule to suppress such messages:
``` bash
vi /etc/rsyslog.d/22-dhcpd.conf
cat /etc/rsyslog.d/22-dhcpd.conf
```

'cat' output:
```
# do not log dhcpdiscover "no free leases" messages
:msg, contains, "no free leases" stop
```

I restarted rsyslog:
``` bash
systemctl restart rsyslog
```

#### postrouting

In order to allow hosts in the local cluster-specific 'compute' subnet to reach outside networks, I updated the firewall configuration as follows.

I viewed the current nat rules table:
``` bash
iptables -L -v -t nat
```

output:
```
Chain PREROUTING (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain POSTROUTING (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
```

I adjusted the default ufw forwarding policy:
``` bash
cp /etc/default/ufw /var/tmp/
vi /etc/default/ufw
diff /var/tmp/ufw /etc/default/ufw
```

'diff' output:
```
19c19
< DEFAULT_FORWARD_POLICY="DROP"
---
> DEFAULT_FORWARD_POLICY="ACCEPT"
```

Then I edited the ufw-sysctl config file, explicitly enabling forwarding:
``` bash
cp -p /etc/ufw/sysctl.conf /var/tmp/ufw-sysctl.conf
vi /etc/ufw/sysctl.conf
diff /var/tmp/ufw-sysctl.conf /etc/ufw/sysctl.conf
```

'diff' output:
```
10c10
< #net/ipv4/ip_forward=1
---
> net/ipv4/ip_forward=1
```

I edited the ufw before.rules file, adding appropriate rules as follows.

I double-checked the IP address of the 'public' interface ...
``` bash
host sph-login0
```

output:
```
sph-login0.hpc.sph.washington.edu has address 10.171.246.240
```

... and its corresponding interface name, bond0:
``` bash
ip a | grep 10.171.246.240
```

output:
```
   inet 10.171.246.240/25 brd 10.171.246.255 scope global bond0
```

Then after making a copy of the original rules file, I edited the original and reviewed the changes:
``` bash
cp -p /etc/ufw/before.rules /var/tmp/
vi /etc/ufw/before.rules
diff /var/tmp/before.rules /etc/ufw/before.rules
```

'diff' output:
```
10a11,20
> # nat Table rules
> *nat
> :POSTROUTING ACCEPT [0:0]
>
> # forward traffic through public interface (bond0)
> -A POSTROUTING -o bond0 -j MASQUERADE
>
> # don't delete the 'COMMIT' line or these nat table rules won't be processed
> COMMIT
>
```

I disabled ufw ...
``` bash
ufw disable
```

output:
```
Firewall stopped and disabled on system startup
```

... then re-enabled it:
``` bash
ufw enable
```

output:
```
Firewall is active and enabled on system startup
```

I viewed the updated nat rules table:
``` bash
iptables -L -v -t nat
```

'iptables' output:
```
Chain PREROUTING (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain POSTROUTING (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
    0     0 MASQUERADE  all  --  any    bond0   anywhere             anywhere
```

#### postfix

In order to enable mail relay for the local cluster-specific 'compute' subnet, I configured postfix as follows.

For previous cluster builds, I updated the firewall to enable access to the smtp port at this point:
``` bash
ufw allow mail
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

I edited the postfix config file, enabling access from the local subnet:
``` bash
cp -p /etc/postfix/main.cf /var/tmp/
vi /etc/postfix/main.cf
diff /var/tmp/main.cf /etc/postfix/main.cf
```

'diff' output:
```
49c49
< mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
---
> mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 10.66.56.0/21
```

I restarted postfix:
``` bash
systemctl restart postfix
```

#### firewall

I enabled access to *all* frontend/controller ports, from the private compute subnet only:
``` bash
ufw allow from 10.66.56.0/21
ufw status
```

output:
```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
Anywhere                   ALLOW       10.66.56.0/21
```

#### cluster ssh

For compute-node management, I installed cluster SSH:
``` bash
apt install -y clusterssh
```

I adjusted the ssh configuration -- adding a compute-node-specific settings stanza and enabling key signing:
``` bash
cp -p /etc/ssh/ssh_config /etc/ssh/ssh_config.orig
ci -i /etc/ssh/ssh_config
vi /etc/ssh/ssh_config
diff /etc/ssh/ssh_config.orig /etc/ssh/ssh_config
```

'diff' output:
```
20a21,29
> Host sph-n*
>       CheckHostIP             no
>       ForwardX11              yes
>       ForwardX11Trusted       yes
>       ForwardAgent            yes
>       StrictHostKeyChecking   no
>       HostbasedAuthentication yes
>       HashKnownHosts          yes
>
50a60
>     EnableSSHKeysign yes
```

#### mirror

For compute-node installation and update purposes, I set up an ubuntu package repository.

References:

<https://blog.programster.org/set-up-a-local-ubuntu-mirror-with-apt-mirror>

<https://www.osradar.com/create-ubuntu-20-04-repository-server>

Anticipating that a lot of space would be required for the mirror, when I set up the system I created a 500GB '/var' partition. I verified its size and that it had enough space available:
``` bash
df -Th /var/
```

output:
```
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/md0p9     ext4  492G  4.9G  462G   2% /var
```

I installed apt-mirror:
``` bash
apt -y install apt-mirror
```

I refreshed repository/package information:
``` bash
apt update
```

I made a copy of the mirror.list file, then I edited the original:
``` bash
cp -p /etc/apt/mirror.list /etc/apt/mirror.list.release
vi /etc/apt/mirror.list
diff /etc/apt/mirror.list.release /etc/apt/mirror.list
```

'diff' output:
```

17,21c17,21
< deb http://archive.ubuntu.com/ubuntu kinetic main restricted universe multiverse
< deb http://archive.ubuntu.com/ubuntu kinetic-security main restricted universe multiverse
< deb http://archive.ubuntu.com/ubuntu kinetic-updates main restricted universe multiverse
< #deb http://archive.ubuntu.com/ubuntu kinetic-proposed main restricted universe multiverse
< #deb http://archive.ubuntu.com/ubuntu kinetic-backports main restricted universe multiverse
---
> deb http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
> deb http://archive.ubuntu.com/ubuntu noble-security main restricted universe multiverse
> deb http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
> deb http://archive.ubuntu.com/ubuntu noble-proposed main restricted universe multiverse
> deb http://archive.ubuntu.com/ubuntu noble-backports main restricted universe multiverse
23,27c23,27
< deb-src http://archive.ubuntu.com/ubuntu kinetic main restricted universe multiverse
< deb-src http://archive.ubuntu.com/ubuntu kinetic-security main restricted universe multiverse
< deb-src http://archive.ubuntu.com/ubuntu kinetic-updates main restricted universe multiverse
< #deb-src http://archive.ubuntu.com/ubuntu kinetic-proposed main restricted universe multiverse
< #deb-src http://archive.ubuntu.com/ubuntu kinetic-backports main restricted universe multiverse
---
> #deb-src http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
> #deb-src http://archive.ubuntu.com/ubuntu noble-security main restricted universe multiverse
> #deb-src http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
> #deb-src http://archive.ubuntu.com/ubuntu noble-proposed main restricted universe multiverse
> #deb-src http://archive.ubuntu.com/ubuntu noble-backports main restricted universe multiverse
```

Anticipating that the initial package download process would take a long time, I opted to do it within a detachable 'screen' session (in case my connection was interrupted) as follows.

I launched a screen session:
``` bash
screen
```

I switched to user 'apt-mirror':
``` bash
sudo su apt-mirror
```

Then I ran the apt-mirror script:
``` bash
apt-mirror
```

output (partial):
```
[...]
190.3 GiB will be downloaded into archive.
Downloading 77918 archive files using 20 threads...
Begin time: Wed Aug 14 12:51:55 2024
[20]... [19]... [18]... [17]... [16]... [15]... [14]... [13]... [12]... [11]... [10]... [9]... [8]... [7]... [6]... [5]... [4]... [3]... [2]... [1]... [0]...
End time: Wed Aug 14 13:39:35 2024

0 bytes in 0 files and 0 directories can be freed.
Run /var/spool/apt-mirror/var/clean.sh for this purpose.

Running the Post Mirror script ...
(/var/spool/apt-mirror/var/postmirror.sh)

Post Mirror script has completed. See above output for any possible errors.
```

I reverted to user 'root':
``` bash
exit
```

Then I exited/closed the screen session:
``` bash
exit
```

output:
```
 [screen is terminating]
```

I viewed the updated disk space usage for /var partition:
``` bash
df -Th /var/
```

output:
```
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/md0p9     ext4  492G  197G  270G  43% /var
```

I made a copy of the apt-mirror cron job, then I edited the original in order to enable a daily 6am job and add a clean-up script job:
``` bash
cp /etc/cron.d/apt-mirror /var/tmp/
vi /etc/cron.d/apt-mirror
diff /var/tmp/apt-mirror /etc/cron.d/apt-mirror
```

'diff' output:
```
4c4,5
< #0 4  * * *   apt-mirror      /usr/bin/apt-mirror > /var/spool/apt-mirror/var/cron.log
---
> 0 4     * * *   apt-mirror      /var/spool/apt-mirror/var/clean.sh >> /var/spool/apt-mirror/var/cron.log
> 0 5     * * * apt-mirror      /usr/bin/apt-mirror >> /var/spool/apt-mirror/var/cron.log
```

For web access, I created a symlink pointing to the mirror:
``` bash
ln -s /var/spool/apt-mirror/mirror/archive.ubuntu.com/ubuntu/ /var/www/html/ubuntu
```

I adjusted ownership:
``` bash
chown www-data:www-data /var/www/html/ubuntu
```

I restarted apache:
``` bash
systemctl restart apache2
```

### prepare build env

I set up the compute-node deployment environment as follows.

#### nfsroot

When nfsroot was created an ssh known_hosts file was automatically generated for root. I verified that keys were added for its 'sph-login0-c' (for compute/control subnet) hostname:

Note: The keys are used for non-interactive secure shell connections for the FAI installation-routine tasks 'chboot' and 'savelog'.
``` bash
grep sph-login0-c /srv/fai/nfsroot/root/.ssh/known_hosts
```

output:
```
10.66.62.240,sph-login0-c.hpc.sph.washington.edu ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDe7+I7ej9wlrs6Kphdlani2s6ySWAzjrXMj6yOmXG18 root@sph-login0
10.66.62.240,sph-login0-c.hpc.sph.washington.edu ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDF0GahXuyqXnQ1bb+WKWN3UVQbtmQHsEHO5j1zvLWCybPt6MVqQE7S9bWte9qq7LwSnLuXTsp7ILKbDZx8ElwFawoJQJC2uDiC1Nm3IY+YlKyIKJ/cwLcEcSSr/tUZSMU4UyMPX4pEdi3Z6WY9X9384fQgVbZ9baM7zB00BsSB+4RYP2ZA8XA+K1TNhAwK9m+I70PTkkpEyq8iOJApwC7uHlyiE49H2PHXv/N9xEI2lTFzcEON+KoQkOiMiZrpRt/2guJRC6Cr0Vr2B6GtGQGquBepSKFuKb8yA5qXdEwRRXGUXXeW9pVln4WjRbOTyaKkv+q++OfrKhzTVIxaDQyl9ORWwDLteyZQ/hWsV41jEu4PDsmA0EmzBcl2zg+Kl6Fb2NCxI+R9YCJqylpMBlLTfL/j74K+7JPk+h7IcdGaJG/9D8liUliSD+VbSagg/87u91gK7aZqixXvtWEviJmIqfnr1lhnJaUCHv/cObJgADRyDFiXGgUSbFJxsP3Cmnk=
10.66.62.240,sph-login0-c.hpc.sph.washington.edu ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBNW2GmTvLcsyp3lp9Yqou/F/ucz5n9vYpWpkKoBY7+Ivt+uG9smbynYyJ2tiCJwrqMgO0Mpr6xI+Alx9hbersKQ=
```

#### cluster keys

For use by cluster compute nodes, I created shared host keys as follows.

Note: The frontend will continue to use its own set of keys.
``` bash
mkdir /etc/ssh/cluster-keys
cd /etc/ssh/cluster-keys/
ssh-keygen -N '' -q -C 'sph-login0-cluster-key' -t ecdsa -f ssh_host_ecdsa_key
ssh-keygen -N '' -q -C 'sph-login0-cluster-key' -t ed25519 -f ssh_host_ed25519_key
ssh-keygen -N '' -q -C 'sph-login0-cluster-key' -t rsa -f ssh_host_rsa_key
ls -al
```

'ls' output:
```
total 32
drwxr-xr-x 2 root root 4096 Aug 14 12:54 .
drwxr-xr-x 6 root root 4096 Aug 14 12:53 ..
-rw------- 1 root root  513 Aug 14 12:54 ssh_host_ecdsa_key
-rw-r--r-- 1 root root  184 Aug 14 12:54 ssh_host_ecdsa_key.pub
-rw------- 1 root root  419 Aug 14 12:54 ssh_host_ed25519_key
-rw-r--r-- 1 root root  104 Aug 14 12:54 ssh_host_ed25519_key.pub
-rw------- 1 root root 2610 Aug 14 12:54 ssh_host_rsa_key
-rw-r--r-- 1 root root  576 Aug 14 12:54 ssh_host_rsa_key.pub
```

I copied the keys into place in nfsroot, in order to make them available for use for ssh connections during the compute-node build process:
``` bash
cp *host* /srv/fai/nfsroot/etc/ssh/
ls -al /srv/fai/nfsroot/etc/ssh/*host*
```

'ls' output:
```
-rw------- 1 root root  513 Jul 17 15:21 /srv/fai/nfsroot/etc/ssh/ssh_host_ecdsa_key
-rw-r--r-- 1 root root  183 Jul 17 15:21 /srv/fai/nfsroot/etc/ssh/ssh_host_ecdsa_key.pub
-rw------- 1 root root  411 Jul 17 15:21 /srv/fai/nfsroot/etc/ssh/ssh_host_ed25519_key
-rw-r--r-- 1 root root  103 Jul 17 15:21 /srv/fai/nfsroot/etc/ssh/ssh_host_ed25519_key.pub
-rw------- 1 root root 2610 Jul 17 15:21 /srv/fai/nfsroot/etc/ssh/ssh_host_rsa_key
-rw-r--r-- 1 root root  575 Jul 17 15:21 /srv/fai/nfsroot/etc/ssh/ssh_host_rsa_key.pub
```

I created a known hosts file, adding three frontend-specific entries ...
``` bash
cd /etc/ssh
echo "sph-login0.hpc.sph.washington.edu" "$(</etc/ssh/ssh_host_ecdsa_key.pub)" >> ssh_known_hosts
echo "sph-login0-c.hpc.sph.washington.edu" "$(</etc/ssh/ssh_host_ecdsa_key.pub)" >> ssh_known_hosts
echo "sph-login0-s.hpc.sph.washington.edu" "$(</etc/ssh/ssh_host_ecdsa_key.pub)" >> ssh_known_hosts
```

... and two cluster-specific subnet entries:
``` bash
echo "*-c.hpc.sph.washington.edu" "$(</etc/ssh/cluster-keys/ssh_host_ecdsa_key.pub)" >> ssh_known_hosts
echo "*-s.hpc.sph.washington.edu" "$(</etc/ssh/cluster-keys/ssh_host_ecdsa_key.pub)" >> ssh_known_hosts
cat ssh_known_hosts
```

'cat' output:
```
sph-login0.hpc.sph.washington.edu ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBNW2GmTvLcsyp3lp9Yqou/F/ucz5n9vYpWpkKoBY7+Ivt+uG9smbynYyJ2tiCJwrqMgO0Mpr6xI+Alx9hbersKQ= root@sph-login0
sph-login0-c.hpc.sph.washington.edu ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBNW2GmTvLcsyp3lp9Yqou/F/ucz5n9vYpWpkKoBY7+Ivt+uG9smbynYyJ2tiCJwrqMgO0Mpr6xI+Alx9hbersKQ= root@sph-login0
sph-login0-s.hpc.sph.washington.edu ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBNW2GmTvLcsyp3lp9Yqou/F/ucz5n9vYpWpkKoBY7+Ivt+uG9smbynYyJ2tiCJwrqMgO0Mpr6xI+Alx9hbersKQ= root@sph-login0
*-c.hpc.sph.washington.edu ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBJRQ12gpyAy8/z6K+Btlp/CWYBZnXeokxK+ZcHViac6yWHJTPZFUrYMTb4KqWGwP4WPccQMI+28PsWspYIOZ4L4= sph-login0-cluster-key
*-s.hpc.sph.washington.edu ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBJRQ12gpyAy8/z6K+Btlp/CWYBZnXeokxK+ZcHViac6yWHJTPZFUrYMTb4KqWGwP4WPccQMI+28PsWspYIOZ4L4= sph-login0-cluster-key
```

Note: Later, host-specific entries specifying the ssh-ed25519 public cluster key (/etc/ssh/cluster-keys/ssh_host_ed25519_key.pub) will be added, of this form:
```
sph-n01 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIE8RmSqeBOWNSAMZRC/xG2AnZ78EbeLeoi38LZIsvKZe sph-login0-cluster-key
 ... etc ...
```

#### basefile

In order to build ubuntu 24.04 hosts, an appropriate basefile is needed. I downloaded it:
``` bash
cd
wget https://fai-project.org/download/basefiles/NOBLE64.tar.xz -P /srv/fai/config/basefiles
ls -al /srv/fai/config/basefiles/
```

'ls' output:
```
total 75728
drwxr-xr-x  2 root root     4096 Aug 14 12:59 .
drwxr-xr-x 12 root root     4096 Aug 13 17:15 ..
-rwxr-xr-x  1 root root     8311 Mar  1 01:00 mk-basefile
-rw-r--r--  1 root root 77520932 May  3 06:41 NOBLE64.tar.xz
```

Note: If a desired basefile isn't available for download, it can be generated as follows.

Edit the FAI-provided mk-basefile script, adding the desired operating-system option. For example:
``` bash
cd /srv/fai/config/basefiles/
cp -p mk-basefile mk-basefile.release
vi mk-basefile
diff mk-basefile.release mk-basefile
```

'diff' output:
```
43a44
> EXCLUDE_NOBLE=udhcpc,dibbler-client,info
240a242
>                  NOBLE64
326c328
<     TRUSTY*|XENIAL*|BIONIC*|FOCAL*|JAMMY*)
---
>     TRUSTY*|XENIAL*|BIONIC*|FOCAL*|JAMMY*|NOBLE*)
```

Run the script and verify. For example:
``` bash
./mk-basefile -J NOBLE64
ls -al
```

'ls' output:
```
total 84192
drwxr-xr-x  2 root root     4096 Jan  3 14:33 .
drwxr-xr-x 11 root root     4096 Dec 28 13:32 ..
-rwxr-xr-x  1 root root     8190 Jan  1 18:45 mk-basefile
-rwxr-xr-x  1 root root     8117 Jul 17 18:07 mk-basefile.release
-rw-r--r--  1 root root 86186308 Jan  1 19:26 NOBLE64.tar.xz
```

#### host class

I added a host class assignment for 'sph-n*' compute-node systems:
``` bash
cp -p /srv/fai/config/class/50-host-classes /var/tmp/
vi /srv/fai/config/class/50-host-classes
diff /var/tmp/50-host-classes /srv/fai/config/class/50-host-classes
```

'diff' output:
```
9a10,11
>     sph-n*)
>         echo "FAIBASE DEBIAN DEMO UBUNTU NOBLE NOBLE64 COMPUTE";;
```

#### time zone

I set the timezone:
``` bash
cp -p /srv/fai/config/class/FAIBASE.var /var/tmp/
vi /srv/fai/config/class/FAIBASE.var
diff /var/tmp/FAIBASE.var /srv/fai/config/class/FAIBASE.var
```

'diff' output:
```
8c8
< TIMEZONE=Europe/Berlin
---
> TIMEZONE=America/Los_Angeles
```

#### distribution

For the UBUNTU class, I verified that the distribution variable was set to 'noble' (Ubuntu 24.04):
``` bash
grep dist /srv/fai/config/class/UBUNTU.var
```

output:
```
ubuntudist=noble
```

#### variables

I set some COMPUTE-class-specific variables as follows.

The FAI setup routine automatically creates an admin user (username 'demo') and sets its password, along with the root password. I changed the admin user name to 'maint' and set the two passwords to the appropriate SPH values as follows.

I created a temporary file containing the actual plain-text password ...
``` bash
vi pw
```

... then I generated a hash of that password:
``` bash
echo "$(<pw)" | mkpasswd -m md5 -s
```

output:
```
$1$vRr4SlNB$Za2ESW1669Fem.k8M66L8/
```

I removed the temporary password file:
``` bash
rm pw
```

I created the COMPUTE-class variables file, adding the desired admin and root password values from above.
``` bash
vi /srv/fai/config/class/COMPUTE.var
cat /srv/fai/config/class/COMPUTE.var
```

output:
```
# define admin user and set its password
username=maint
USERPW='$1$vRr4SlNB$Za2ESW1669Fem.k8M66L8/'

# set root password
ROOTPW='$1$vRr4SlNB$Za2ESW1669Fem.k8M66L8/'
```

For an interface-setup script, I set two variables:

Note: The script will be created in an upcoming step.
``` bash
vi /srv/fai/config/class/COMPUTE.var
cat /srv/fai/config/class/COMPUTE.var
```

output (partial):
```
[...]
# identify storage-subnet ip address and set its variable -- including the trailing network identifier (21-bit in this case) 
CIDR2=`ping -w 1 $(hostname -s)-s.cbs.biostat.washington.edu | awk -vORS=' ' '{ print $0 }' | awk -F'[()]' '{ print $2 }'`/21
# identify second network device name and set its variable
NIC2=`ip -o -f inet link show |awk -vORS=' ' '$2 !~ "lo|docker" {print $2;}' | awk -F'[: ]' '{ print $3 }'`
```

I set the LOGUSER variable:

Reference: <https://lists.uni-koeln.de/pipermail/linux-fai/2018-June/012027.html>
``` bash
vi /srv/fai/config/class/COMPUTE.var
cat /srv/fai/config/class/COMPUTE.var
```

output (partial):
```
[...]
# set loguser
LOGUSER=fai
```

The complete variables file, for the record:
``` bash
cat /srv/fai/config/class/COMPUTE.var
```

output:
```
# define admin user and set its password
username=maint
USERPW='$1$vRr4SlNB$Za2ESW1669Fem.k8M66L8/'

# set root password
ROOTPW='$1$vRr4SlNB$Za2ESW1669Fem.k8M66L8/'

# identify storage-subnet ip address and set its variable -- including the trailing network identifier (21-bit in this case)
CIDR2=`ping -w 1 $(hostname -s)-s.hpc.sph.washington.edu | awk -vORS=' ' '{ print $0 }' | awk -F'[()]' '{ print $2 }'`/21
# identify second network device name and set its variable
NIC2=`ip -o -f inet link show |awk -vORS=' ' '$2 !~ "lo|docker" {print $2;}' | awk -F'[: ]' '{ print $3 }'`

# set loguser
LOGUSER=fai
```

Note: The storage-subnet variables are based on code in an FAI-provided interface-setup script:
```
/srv/fai/config/scripts/DEBIAN/30-interface
```

#### partitioning

I created a COMPUTE-specific disk-configuration scheme as follows.

I made a copy of an existing scheme ...
``` bash
cp /srv/fai/config/disk_config/LVM_EFI /srv/fai/config/disk_config/COMPUTE
```

... then I updated the newly-created file as appropriate for the desired compute-node partition scheme:
``` bash
vi /srv/fai/config/disk_config/COMPUTE
cat /srv/fai/config/disk_config/COMPUTE
```

'cat' output:
```
# <type> <mountpoint> <size>   <fs type> <mount options> <misc options>

# entire disk with LVM, separate /scratch

disk_config disk1 disklabel:gpt-bios fstabkey:uuid align-at:1M

primary         /boot/efi       512M    vfat    rw
primary         /boot           500     ext2    rw,noatime
primary         -               4G-     -       -

disk_config lvm

vg              vg1             disk1.3
vg1-root        /               3G-100G ext4    noatime,rw
vg1-swap        swap            200-8G  swap    sw
vg1-tmp         /tmp            250G    ext4    noatime,rw
vg1-scratch     /scratch        600-    ext4    noatime,rw
```

The above COMPUTE disk-config file is referenced when the FAI installation routine detects that legacy BIOS is in use. However, if EFI is detected, an alternative disk-config file (FAIBASE_EFI) is automatically referenced instead. After setting aside a copy of the latter file ...
``` bash
cp /srv/fai/config/disk_config/FAIBASE_EFI /srv/fai/config/disk_config/FAIBASE_EFI.orig
```

... I copied the COMPUTE disk-config file into its place, to ensure that it would be used for EFI systems:
``` bash
cp /srv/fai/config/disk_config/COMPUTE /srv/fai/config/disk_config/FAIBASE_EFI
```

#### packages

I created a COMPUTE-specific package-installation list as follows.

I made a copy of an existing list ...
``` bash
cp /srv/fai/config/package_config/UBUNTU /srv/fai/config/package_config/COMPUTE
```

... then I updated the newly-created file as appropriate for the desired compute-node packages:
``` bash
vi /srv/fai/config/package_config/COMPUTE
cat /srv/fai/config/package_config/COMPUTE
```

'cat' output:
```
# packages for compute nodes

PACKAGES install
acct
adcli
autofs
build-essential
chrony
cmake
cron-apt
default-jdk
default-libmysqlclient-dev
efibootmgr
environment-modules
firefox
gfortran
ghostscript
krb5-user
libblas-dev
libgdal-dev
libglpk-dev
libgnutls28-dev
libgsl-dev
libgtk-3-dev
liblapack-dev
liblapacke-dev
libhwloc-dev
libmysqlclient-dev
libnss-sss
libopenblas-dev
libopenblas-pthread-dev
libpam-sss
libpmix-dev
libseccomp-dev
libudunits2-dev
libxpm-dev
logwatch
mailutils
oddjob
packagekit
pandoc
postfix
prometheus-node-exporter
python3-jsonschema
python3-pandas
python3-pip
python3-venv
realmd
samba-common-bin
sshfs
sssd
sssd-tools
texinfo
tk-dev
unzip
virtualenvwrapper
wget
xterm
zip

# new packages for demo-cluster nodes

libcanberra-gtk-module
libcanberra-gtk3-module
gsfonts
imagemagick
libmagick++-dev
evince
libopenmpi-dev
liblapack-dev
libpcap-dev
libpcap0.8t64
libclang-dev
libxkbcommon-x11-0
fakeroot
dh-apparmor
libfuse3-dev
squashfuse
fuse2fs
gocryptfs

PACKAGES install-norec
r-base
xfce4
xfce4-terminal
```

For postfix installation, I made a related adjustment -- updating a DEBIAN-specific package installation list to remove a conflicting package:
``` bash
cp /srv/fai/config/package_config/DEBIAN /var/tmp/
vi /srv/fai/config/package_config/DEBIAN
diff /var/tmp/DEBIAN /srv/fai/config/package_config/DEBIAN
```

'diff' output:
```
13d12
< nullmailer
```

#### config files

I created appropriate COMPUTE-class-specific versions of various config files as follows.

I created config-file placeholder directories (with directory names based on corresponding file names):
``` bash
mkdir -p /srv/fai/config/files/etc/aliases
mkdir -p /srv/fai/config/files/etc/apparmor.d/apptainer
mkdir -p /srv/fai/config/files/etc/apt/sources.list
mkdir -p /srv/fai/config/files/etc/{auto.home,auto.master,auto.projects}
mkdir -p /srv/fai/config/files/etc/chrony/chrony.conf
mkdir -p /srv/fai/config/files/etc/cron-apt/action.d/7-dist-upgrade
mkdir -p /srv/fai/config/files/etc/cron-apt/config
mkdir -p /srv/fai/config/files/etc/cron.daily/00logwatch
mkdir -p /srv/fai/config/files/etc/cron.d/cron-apt
mkdir -p /srv/fai/config/files/etc/logrotate.conf
mkdir -p /srv/fai/config/files/etc/logrotate.d/btmp
mkdir -p /srv/fai/config/files/etc/logrotate.d/slurm
mkdir -p /srv/fai/config/files/etc/logrotate.d/wtmp
mkdir -p /srv/fai/config/files/etc/pam.d/sshd
mkdir -p /srv/fai/config/files/etc/profile.d/mkl.sh
mkdir -p /srv/fai/config/files/etc/profile.d/mpi.sh
mkdir -p /srv/fai/config/files/etc/profile.d/slurm.sh
mkdir -p /srv/fai/config/files/etc/profile.d/texlive.sh
mkdir -p /srv/fai/config/files/etc/resolv.conf
mkdir -p /srv/fai/config/files/etc/sadm.secret
mkdir -p /srv/fai/config/files/etc/ssh/ssh_config
mkdir -p /srv/fai/config/files/etc/ssh/{ssh_host_ecdsa_key,ssh_host_ecdsa_key.pub}
mkdir -p /srv/fai/config/files/etc/ssh/{ssh_host_ed25519_key,ssh_host_ed25519_key.pub}
mkdir -p /srv/fai/config/files/etc/ssh/{ssh_host_rsa_key,ssh_host_rsa_key.pub}
mkdir -p /srv/fai/config/files/etc/ssh/ssh_known_hosts
mkdir -p /srv/fai/config/files/etc/ssh/sshd_config
mkdir /srv/fai/config/files/etc/systemd/system/cgroup_exporter.service
mkdir -p /srv/fai/config/files/etc/systemd/system/munge.service
mkdir -p /srv/fai/config/files/etc/systemd/system/one-time.service
mkdir -p /srv/fai/config/files/etc/systemd/system/slurmd.service
mkdir -p /srv/fai/config/files/etc/tmpfiles.d/munge.conf
mkdir -p /srv/fai/config/files/etc/tmpfiles.d/slurm.conf
mkdir -p /srv/fai/config/files/root/.ssh/authorized_keys
```

I created corresponding COMPUTE-specific files:
``` bash
cp /etc/aliases /srv/fai/config/files/etc/aliases/COMPUTE
cp /etc/apparmor.d/apptainer /srv/fai/config/files/etc/apparmor.d/apptainer/COMPUTE
vi /srv/fai/config/files/etc/apt/sources.list/COMPUTE
cp /etc/auto.home /srv/fai/config/files/etc/auto.home/COMPUTE
cp /etc/auto.master /srv/fai/config/files/etc/auto.master/COMPUTE
cp /etc/auto.projects /srv/fai/config/files/etc/auto.projects/COMPUTE
vi /srv/fai/config/files/etc/chrony/chrony.conf/COMPUTE
cp /etc/cron-apt/action.d/7-dist-upgrade /srv/fai/config/files/etc/cron-apt/action.d/7-dist-upgrade/COMPUTE
cp /etc/cron-apt/config /srv/fai/config/files/etc/cron-apt/config/COMPUTE
cp /etc/cron.d/cron-apt /srv/fai/config/files/etc/cron.d/cron-apt/COMPUTE
cp /etc/cron.daily/00logwatch /srv/fai/config/files/etc/cron.daily/00logwatch/COMPUTE
cp /etc/logrotate.conf /srv/fai/config/files/etc/logrotate.conf/COMPUTE
cp /etc/logrotate.d/btmp /srv/fai/config/files/etc/logrotate.d/btmp/COMPUTE
cp /etc/logrotate.d/slurm /srv/fai/config/files/etc/logrotate.d/slurm/COMPUTE
cp /etc/logrotate.d/wtmp /srv/fai/config/files/etc/logrotate.d/wtmp/COMPUTE
cp /etc/pam.d/sshd /srv/fai/config/files/etc/pam.d/sshd/COMPUTE
cp /etc/profile.d/mkl.sh /srv/fai/config/files/etc/profile.d/mkl.sh/COMPUTE
cp /etc/profile.d/mpi.sh /srv/fai/config/files/etc/profile.d/mpi.sh/COMPUTE
cp /etc/profile.d/slurm.sh /srv/fai/config/files/etc/profile.d/slurm.sh/COMPUTE
cp /etc/profile.d/texlive.sh /srv/fai/config/files/etc/profile.d/texlive.sh/COMPUTE
vi /srv/fai/config/files/etc/resolv.conf/COMPUTE
vi /srv/fai/config/files/etc/sadm.secret/COMPUTE
vi /srv/fai/config/files/etc/ssh/ssh_config/COMPUTE
cp /etc/ssh/cluster-keys/ssh_host_ecdsa_key /srv/fai/config/files/etc/ssh/ssh_host_ecdsa_key/COMPUTE
cp /etc/ssh/cluster-keys/ssh_host_ecdsa_key.pub /srv/fai/config/files/etc/ssh/ssh_host_ecdsa_key.pub/COMPUTE
cp /etc/ssh/cluster-keys/ssh_host_ed25519_key /srv/fai/config/files/etc/ssh/ssh_host_ed25519_key/COMPUTE
cp /etc/ssh/cluster-keys/ssh_host_ed25519_key.pub /srv/fai/config/files/etc/ssh/ssh_host_ed25519_key.pub/COMPUTE
cp /etc/ssh/cluster-keys/ssh_host_rsa_key /srv/fai/config/files/etc/ssh/ssh_host_rsa_key/COMPUTE
cp /etc/ssh/cluster-keys/ssh_host_rsa_key.pub /srv/fai/config/files/etc/ssh/ssh_host_rsa_key.pub/COMPUTE
vi /srv/fai/config/files/etc/ssh/sshd_config/COMPUTE
cp /etc/ssh/ssh_known_hosts /srv/fai/config/files/etc/ssh/ssh_known_hosts/COMPUTE
vi /srv/fai/config/files/etc/systemd/system/cgroup_exporter.service/COMPUTE
vi /srv/fai/config/files/etc/systemd/system/munge.service/COMPUTE
vi /srv/fai/config/files/etc/systemd/system/one-time.service/COMPUTE
vi /srv/fai/config/files/etc/systemd/system/slurmd.service/COMPUTE
vi /srv/fai/config/files/etc/tmpfiles.d/munge.conf/COMPUTE
cp /etc/tmpfiles.d/slurm.conf /srv/fai/config/files/etc/tmpfiles.d/slurm.conf/COMPUTE
cp /root/.ssh/id_ecdsa.pub /srv/fai/config/files/root/.ssh/authorized_keys/COMPUTE
```

to do: generate single file showing contents of the newly-created compute-node-specific files (as opposed to those simply copied into place)

With their default permission mode of 0600, the hostkey files cannot be copied into place from the nfs mount during the build routine. I adjusted the permissions:
``` bash
chmod 0644 /srv/fai/config/files/etc/ssh/*key/COMPUTE
ls -al /srv/fai/config/files/etc/ssh/*key/COMPUTE
```

'ls' output:
```
-rw-r--r-- 1 root root  513 Aug 14 15:23 /srv/fai/config/files/etc/ssh/ssh_host_ecdsa_key/COMPUTE
-rw-r--r-- 1 root root  419 Aug 14 15:23 /srv/fai/config/files/etc/ssh/ssh_host_ed25519_key/COMPUTE
-rw-r--r-- 1 root root 2610 Aug 14 15:23 /srv/fai/config/files/etc/ssh/ssh_host_rsa_key/COMPUTE
```

The script to be used to copy those hostkey files into place will subsequently set their permissions to 0600.

#### scripts

I created some COMPUTE-class-specific configuration scripts as follows.

I created a scripts directory
``` bash
mkdir /srv/fai/config/scripts/COMPUTE
```

##### misc

I created a miscellaneous-task script:

Note: The script is based on: /srv/fai/config/scripts/DEBIAN/40-misc
``` bash
vi /srv/fai/config/scripts/COMPUTE/40-misc
cat /srv/fai/config/scripts/COMPUTE/40-misc
```

'cat' output:
```
#! /bin/bash

#if [ ! -e $target/etc/adjtime ]; then
#    printf "0.0 0 0.0\n0\nUTC\n" > $target/etc/adjtime
#fi
#if [ "$UTC" = "yes" ]; then
#    sed -i -e 's:^LOCAL$:UTC:' $target/etc/adjtime
#else
#    sed -i -e 's:^UTC$:LOCAL:' $target/etc/adjtime
#fi

fcopy -iB /etc/aliases
fcopy -iB /etc/apparmor.d/apptainer
fcopy -iB /etc/apt/sources.list
fcopy -iB /etc/chrony/chrony.conf
fcopy -iB /etc/cron-apt/action.d/7-dist-upgrade
fcopy -iB /etc/cron-apt/config
fcopy -iB /etc/cron.d/cron-apt
fcopy -iB /etc/cron.daily/00logwatch
fcopy -iB /etc/logrotate.conf
fcopy -iB /etc/logrotate.d/btmp
fcopy -iB /etc/logrotate.d/slurm
fcopy -iB /etc/logrotate.d/wtmp
fcopy -iB /etc/pam.d/sshd
fcopy -iB /etc/profile.d/mkl.sh
fcopy -iB /etc/profile.d/mpi.sh
fcopy -iB /etc/profile.d/slurm.sh
fcopy -iB /etc/profile.d/mkl.sh
fcopy -iB /etc/profile.d/mpi.sh
fcopy -iB /etc/profile.d/texlive.sh
fcopy -iB /etc/resolv.conf
fcopy -iB /etc/sadm.secret
fcopy -iB /etc/systemd/system/cgroup_exporter.service
fcopy -iB /etc/systemd/system/munge.service
fcopy -iB /etc/systemd/system/slurmd.service
fcopy -iB /etc/tmpfiles.d/munge.conf
fcopy -iB /etc/tmpfiles.d/slurm.conf
fcopy -iB /etc/auto.home
fcopy -iB /etc/auto.master
fcopy -iB /etc/auto.projects
fcopy -iB /etc/systemd/system/one-time.service
fcopy -iB /root/.ssh/authorized_keys
fcopy -iB /etc/cron-apt/config
fcopy -iB /etc/cron-apt/action.d/7-dist-upgrade
fcopy -iB /etc/cron.d/cron-apt
fcopy -irB /etc/ssh

$ROOTCMD chmod 0600 /etc/ssh/*key

mkdir -p $target/usr/users/$username
$ROOTCMD usermod -md /usr/users/$username $username
$ROOTCMD chown -R $username:$username /usr/users/$username

hostname -f > $target/etc/motd
echo "------------------------" >> $target/etc/motd

mv -f $target/usr/local $target/usr/local.release
echo "sph-login0-c.hpc.sph.washington.edu:/usr/local  /usr/local  nfs" >> $target/etc/fstab
mkdir $target/usr/local

$ROOTCMD groupadd -g 326 munge
$ROOTCMD useradd -u 326 -g munge -d /nonexistent -M -s /usr/sbin/nologin munge
$ROOTCMD apt-get update
$ROOTCMD apt-get -y install munge libmunge-dev
echo "sph-login0-c.hpc.sph.washington.edu:/etc/munge  /etc/munge  nfs" >> $target/etc/fstab

$ROOTCMD useradd -m -c SlurmUser -d /var/lib/slurm -u 574 -U -r slurm
echo "sph-login0-c.hpc.sph.washington.edu:/opt/slurm  /opt/slurm  nfs" >> $target/etc/fstab
mkdir $target/opt/slurm

$ROOTCMD chmod 644 /etc/systemd/system/slurmd.service

# enable services
$ROOTCMD ln -s /etc/systemd/system/slurmd.service /etc/systemd/system/multi-user.target.wants/
$ROOTCMD ln -s /etc/systemd/system/one-time.service /etc/systemd/system/multi-user.target.wants/

mkdir $target/var/log/slurm
$ROOTCMD chown slurm:adm /var/log/slurm

/usr/bin/chmod 1777 $target/scratch
# Note: Evidently addditional steps are required to make the scratch dir usable for temp-dir use:
# https://bugs.schedmd.com/show_bug.cgi?id=2664 Bug 2664 - Configure a TMPDIR other than /tmp
/usr/bin/mkdir -p $target/scratch/singularity/mnt/session
/usr/bin/mkdir -p $target/scratch/apptainer/mnt/session
```

I made the script executable:
``` bash
chmod 755 /srv/fai/config/scripts/COMPUTE/40-misc
```

For the motd, I made a related adjustment -- updating a FAIBASE-specific configuration script to prevent a conflicting motd file from being copied into place:
``` bash
cp /srv/fai/config/scripts/FAIBASE/10-misc /var/tmp/
vi /srv/fai/config/scripts/FAIBASE/10-misc
diff /var/tmp/10-misc /srv/fai/config/scripts/FAIBASE/10-misc
```

'diff' output:
```
22c22
< fcopy -iM /etc/hosts /etc/motd
---
> fcopy -iM /etc/hosts
```

##### interfaces

I customized the interface-setup routine, creating a script to set up a static bonded-interface connection for the compute and storage subnets:

Note: The script is based on: /srv/fai/config/scripts/DEBIAN/30-interface
``` bash
vi /srv/fai/config/scripts/COMPUTE/30-interface-bond
cat /srv/fai/config/scripts/COMPUTE/30-interface-bond
```

'cat' output:
```
#! /bin/bash
netplan_yaml() {
    # network configuration using ubuntu's netplan.io
    local IFNAME="$1"
    local METHOD="static"
    echo     "Generating netplan configuration for $IFNAME ($METHOD)" >&2
    echo     "# generated by FAI"
    echo     "network:"
    echo     "    version: 2"
    echo     "    renderer: $RENDERER"
    case "$RENDERER" in
      networkd)
        echo    "    ethernets:"
#        echo     "    $IFNAME:"
        case "$METHOD" in
          dhcp)
            echo "            dhcp4: true"
            ;;
          static)
            echo "        $NIC1:"
            echo "            dhcp4: no"
            echo "        $NIC2:"
            echo "            dhcp4: no"
            echo "    bonds:"
            echo "        bond0:"
            echo "            interfaces: [$NIC1, $NIC2]"
            echo "            addresses: [$CIDR, $CIDR2]"
            echo "            nameservers:"
            echo "                search: [$DOMAIN sph.washington.edu]"
            echo "                addresses: [${DNSSRVS// /, }]"
            echo "            parameters:"
            echo "                mode: active-backup"
            echo "            routes:"
            echo "                - to: default"
            echo "                  via: $GATEWAYS_1"
            ;;
        esac
    esac
}

iface_stanza() {
    # classic network configuration using /etc/network/interfaces
    local IFNAME="$1"
    local METHOD="$2"
    echo "Generating interface configuration for $IFNAME ($METHOD)" >&2
    echo "# generated by FAI"
    echo "auto $IFNAME"
    echo "iface $IFNAME inet $METHOD"
    case "$METHOD" in
      static)
        echo "    address $CIDR"
        echo "    gateway $GATEWAYS"
        ;;
    esac
}

newnicnames() {

    local name

    [ $do_init_tasks -eq 0 ] && return
    [ -z "$NIC1" ] && return

    fields="ID_NET_NAME_FROM_DATABASE ID_NET_NAME_ONBOARD ID_NET_NAME_SLOT ID_NET_NAME_PATH"
    for field in $fields; do
	name=$(udevadm info /sys/class/net/$NIC1 | sed -rn "s/^E: $field=(.+)/\1/p")
	if [[ $name ]]; then
	    NIC1=$name
	    return
	fi
    done

    # try to get altname net dev
    name=$(ip link show $NIC1 | awk '/altname / { print $2 }')
    if [[ $name ]]; then
	NIC1=$name
	return
    else
	echo "$0: error: could not find systemd predictable network name. Using $NIC1."
    fi
}

if [ -z "$NIC1" ]; then
    echo "WARNING: \$NIC1 is not defined. Cannot add ethernet to /etc/network/interfaces."
fi
CIDR=$(ip --br ad sh $NIC1|awk '{print $3}')
newnicnames

case "$FAI_ACTION" in
  install|dirinstall)
    ifclass DHCPC && METHOD=dhcp || METHOD=static
    ifclass XORG && RENDERER=NetworkManager || RENDERER=networkd

    if [ -d $target/etc/netplan ]; then
        # Ubuntu >= 17.10 with netplan.io
        if [ -n "$NIC1" ]; then
            netplan_yaml $NIC1 $METHOD > $target/etc/netplan/01-${NIC1}.yaml
            # explicitly set noble-specific name for i40e device. reference:
	    # "bookworm versus noble - i40e netdevice name discrepancy"
	    # https://lists.uni-koeln.de/pipermail/linux-fai/2024-June/013226.html
            driver=$(udevadm info /sys/class/net/$NIC1 | grep ID_NET_DRIVER | awk -F'[=]' '{ print $2 }')
            if [[ "$driver" == "i40e" ]]; then
                sed -i -e "s/${NIC1}/${NIC1}np0/g" $target/etc/netplan/01-${NIC1}.yaml
            fi
        fi
    elif [ -d $target/etc/network/interfaces.d ]; then
        # ifupdown >= 0.7.41 (Debian >= 8, Ubuntu >= 14.04)
        iface_stanza lo loopback > $target/etc/network/interfaces.d/lo

        if [ -n "$NIC1" -a ! -f $target/etc/NetworkManager/NetworkManager.conf ]; then
            iface_stanza $NIC1 $METHOD > $target/etc/network/interfaces.d/$NIC1
        fi
    else
        (
            iface_stanza lo loopback
            iface_stanza $NIC1 $METHOD
        ) > $target/etc/network/interfaces
    fi

    if ! ifclass DHCPC ; then
        [ -n "$NETWORK" ] && echo "localnet $NETWORK" > $target/etc/networks
        if [ ! -L $target/etc/resolv.conf -a -e /etc/resolv.conf ]; then
            cp -p /etc/resolv.conf $target/etc
        fi
    fi
    ;;
esac

# here fcopy is mostly used, when installing a client for running in a
# different subnet than during the installation
##fcopy -iM /etc/resolv.conf
##fcopy -iM /etc/network/interfaces /etc/networks

exit $error
```

I made the script executable:
``` bash
chmod 755 /srv/fai/config/scripts/COMPUTE/30-interface-bond
```

##### firstboot

Certain configuration steps cannot be done until the newly-built system has been rebooted. For this purpose, the previously-created systemd unit 'one-time.service' will be used to run a script upon first post-installation boot.

I created the first-boot script specified in the unit file, editing it to include various configuration-related commands:
``` bash
vi /usr/local/sbin/firstboot.sh
cat /usr/local/sbin/firstboot.sh
```

'cat' output:
```
#! /bin/bash

# first-boot configuration steps begin here

# update postfix config
postconf -e 'relayhost = sph-login0-c.hpc.sph.washington.edu'
newaliases
systemctl restart postfix

# update/restart chrony
rm -f /etc/adjtime
systemctl restart chronyd

# enable auth
addgroup --gid 147849729 domain_users

printf "%b" "$(</etc/sadm.secret)" | /usr/sbin/adcli join -U sadm_rmoulton --stdin-password netid.washington.edu
rm -f /etc/sadm.secret

tee /etc/sssd/sssd.conf > /dev/null <<EOT
[sssd]
domains = netid.washington.edu
config_file_version = 2
services = nss, pam
implicit_pac_responder = false

[domain/netid.washington.edu]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = True
krb5_realm = NETID.WASHINGTON.EDU
realmd_tags = manages-system joined-with-adcli
id_provider = ad
fallback_homedir = /home/users/%u
ad_domain = netid.washington.edu
use_fully_qualified_names = False
ldap_id_mapping = False
access_provider = simple
override_homedir = /home/users/%u

# disable gpo access controls
ad_gpo_access_control = disabled

# renew tickets automatically every 600 seconds for 90 days
krb5_renewable_lifetime = 90d
krb5_renew_interval = 600

# Domain Users isn't readable so force it here
override_gid = 147849729

# group search
ldap_group_search_base = OU=Standard,OU=GDS,OU=Groups,DC=netid,DC=washington,DC=edu?sub?(cn=uw_sph_hpc_*)
ldap_use_tokengroups = False
ldap_group_nesting_level = 2

# groups allowed access to the system
simple_allow_groups = uw_sph_hpc_admins,uw_sph_hpc_users
EOT

chmod 600 /etc/sssd/sssd.conf

systemctl stop sssd-pac.socket
systemctl stop sssd-nss.socket
systemctl stop sssd-pam.socket
systemctl stop sssd-pam-priv.socket
systemctl disable sssd-pac.socket
systemctl disable sssd-nss.socket
systemctl disable sssd-pam.socket
systemctl disable sssd-pam-priv.socket

systemctl restart sssd

tee /etc/krb5.conf > /dev/null <<EOT
[libdefaults]
default_realm = NETID.WASHINGTON.EDU
dns_lookup_realm = false
dns_lookup_kdc = true
rdns = false
EOT

# install and enable splunkforwarder
#/usr/bin/mkdir -p /opt/splunkforwarder/etc/system/local
#
#cat << 'EOT' > /opt/splunkforwarder/etc/system/local/user-seed.conf
#[user_info]
#USERNAME = splunkfwd
#HASHED_PASSWORD =$6$gbcj691WyXneQjAA$RHf7mYiskN3EqpKRba5mKjtmMO2IIDEGN4ktLS/4VQLq6uWhN/195CMvhERaA6Tnxn6kiM.kpuw0R9QJ1WO9b0
#EOT
#
#cat << 'EOT' > /opt/splunkforwarder/etc/system/local/deploymentclient.conf
#[target-broker:deploymentServer]
#targetUri = loghost.biostat.washington.edu:8089
#EOT
#
#/usr/sbin/groupadd -g 597 splunk
#/usr/sbin/useradd -u 597 -g 597 -d /opt/splunkforwarder splunk
#/usr/bin/chown -R splunk:splunk /opt/splunkforwarder
#
#dpkg -i /usr/local/pkgs/splunkforwarder-8.2.0-e053ef3c985f-linux-2.6-amd64.deb
#
#/usr/bin/chmod -R g+r /var/log
#/usr/sbin/usermod -aG adm splunk
#/usr/bin/su - splunk -c "/opt/splunkforwarder/bin/splunk start --accept-license --answer-yes --no-prompt"
#/opt/splunkforwarder/bin/splunk enable boot-start -user splunk
#/usr/bin/systemctl restart splunk
#sleep 5
#/usr/bin/systemctl restart splunk

# install rstudio
#dpkg -i /usr/local/pkgs/rstudio-2024.04.2-764-amd64.deb <-- nope - this is now handled by FAI
chmod 4755 /usr/lib/rstudio/chrome-sandbox

# last step: disable service
systemctl disable one-time.service
```

I made the script executable:
``` bash
chmod 755 /usr/local/sbin/firstboot.sh
```

For the splunk installation routine, I placed the above script-specified package in the nfs-exported /usr/local directory:

nope. n/a at the moment

``` bash
mkdir /usr/local/pkgs
cp /var/tmp/splunkforwarder/splunkforwarder-8.2.0-e053ef3c985f-linux-2.6-amd64.deb /usr/local/pkgs/
```

For rstudio installation, I downloaded the above script-specified package to a newly-created COMPUTE-class pkgs directory:

``` bash
mkdir /srv/fai/config/pkgs/COMPUTE
cd /srv/fai/config/pkgs/COMPUTE
wget 'https://download1.rstudio.org/electron/jammy/amd64/rstudio-2024.04.2-764-amd64.deb'
```

### build nodes

I (re)built compute nodes. This process is logged separately.

[Nodes‐install.n01‐04.2024.sph‐login0](Nodes‐install.n01‐04.2024.sph‐login0)