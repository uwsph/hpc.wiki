## Hardware information

DEOHS loaner system
```
packing slip:
UW tag #
SN #:
```

## Problem

An Ubuntu server is needed for hpc infrastructure services.

## Solution

Install Ubuntu 24.04 LTS Server

## Notes

Among other references, installation and configuration steps are based on:

[Ubuntu-24.04.sph-login0](Ubuntu-24.04.sph-login0)

## Steps taken

## create DNS records

I logged on to the UW IT "DNS Resources" site ...

<https://networks.uw.edu/networks/dns>

... and navigated to the SPH HPC "public" (UW IT managed, reachable via Husky OnNet - Department VPN service) subnet, 10.171.246.128/25:

<https://networks.uw.edu/networks/dns/subnet/owner/uw/network/10.171.246.128/25>

I identified an available/unassigned public IP address (10.171.246.242).

Then for "private" (non-routed) storage and compute IP address assignments, I navigated to the SPH-managed subnet, 10.66.48.0/20:

<https://networks.uw.edu/networks/dns/subnet/owner/uw/network/10.66.48.0/20>

Note: For use on Biostat and SPH systems, this 4096-address UW-allocated subnet range is privately utilized as two /21 (2048-address) ranges:
```
10.66.48.0/21
10.66.56.0/21
```

I verified that corresponding \*.242 IP addresses were available, then I proceeded to create three pairs of public A and PTR records:
```
Public network: sph-infra0.hpc.sph.washington.edu - 10.171.246.242
Storage (aka "NFS") network: sph-infra0-s.hpc.sph.washington.edu - 10.66.54.242
Compute (aka "cluster") network: sph-infra0-c.hpc.sph.washington.edu - 10.66.62.242
```

After waiting a few minutes for the records to propagate, I verified.

Forward lookup (output omitted):
``` bash
nslookup sph-infra0.hpc.sph.washington.edu dns1.s.uw.edu
nslookup sph-infra0-s.hpc.sph.washington.edu dns1.s.uw.edu
nslookup sph-infra0-c.hpc.sph.washington.edu dns1.s.uw.edu
```

Reverse lookup (output omitted):
``` bash
nslookup 10.171.246.242 dns1.s.uw.edu
nslookup 10.66.54.242 dns1.s.uw.edu
nslookup 10.66.62.242 dns1.s.uw.edu
```

### configure firewall

n/a - UW Managed Firewall service will be used in this case -

### obtain installation media

Installation media was prepared previously.

### mount in rack

The system is in rack 6H07, slots 0-1

### connect cables

Four ethernet cables and dual power cables were connected previously.

I temporarily connected mobile-KVM-cart cables.

### boot system

I inserted the Ubuntu USB drive and proceeded to boot the server.

### configure raid

n/a - this system doesn't have a RAID controller -

### adjust bios settings

n/a - BIOS settings were adjusted previously -

### proceed with initial Ubuntu setup

The interactive Ubuntu Server installation utility loaded. I entered settings as follows.

#### language

At the Language screen, I selected 'English and hit [Enter]

At the Keyboard screen, I left the default settings unchanged:
```
Layout: English (US)
Variant: English (US)
```

I tabbed to move to the bottom of the screen and select [Done] then I hit [Enter]

#### type

At the type-of-installation screen, I selected 'Ubuntu Server' then tabbed to select [Done] and hit [Enter]

#### network connections

At the network connections screen, I tabbed to select [Create Bond] and hit [Enter]

In the create-bond pop-up screen, I entered ...
```
Name: bond0
Devices:
 [x] eno1
 [x] eno2
Bond mode: [active-backup]
XMIT hash policy: [layer2]
LACP rate: [slow]
```
... and hit [Create]

Back at the network connections screen, in order to create a second bond, I repeated the process. I tabbed to select [Create Bond] and hit [Enter]

In the create-bond pop-up screen, I entered ...
```
Name: bond1
Devices:
 [x] ens15f0
 [x] ens15f1
Bond mode: [active-backup]
XMIT hash policy: [layer2]
LACP rate: [slow]
```
... and hit [Create]

Back at the network connections screen, I selected 'bond0' and entered the appropriate settings for the public subnet:
```
Subnet: 10.171.246.128/25
Address: 10.171.246.242
Gateway: 10.171.246.129
Name Servers: 128.95.120.1, 128.95.112.1
Search Domains: hpc.sph.washington.edu, sph.washington.edu
```

I tabbed to select [Save] and hit [Enter]

Back at the network connections screen, I selected 'bond1' and entered the appropriate settings for the storage subnet:
```
Subnet: 10.66.48.0/21
Address: 10.66.54.242
Gateway: <blank>
Name Servers: <blank>
Search Domains: <blank>
```

I tabbed to select [Save] and hit [Enter]

Upon completion I tabbed to select [Done] and hit [Enter]

Note: Later, a second IP address (for the compute subnet) will be assigned to the latter interface.

#### internet settings

At the Proxy screen, I simply tabbed to select [Done] and hit [Enter]

At the Ubuntu archive mirror screen, I simply tabbed to select [Done] and hit [Enter]

At the "Installer update available" screen, I simply tabbed to select [Continue without updating] and hit [Enter]

#### storage config

Note: This system doesn't have a RAID controller, so software RAID will be used.

At the storage configuration screen, I tabbed down to '[ ] Custom storage layout' and hit [space] to enable the option.

Note: Doing so effectively disables the default guided-storage option.

Then I tabbed to select [Done] and hit [Enter]

At the subsequent screen, I proceeded to create partitions as follows.

In the AVAILABLE DEVICES section, six system disk devices were listed:
```
[ 35000c5009382a63f local disk 3.638T > ]
[ 35000c500938e108c local disk 3.638T > ]
[ 35000c50093930d6b local disk 3.638T > ]
[ 35000c50093930f95 local disk 3.638T > ]
[ 355cd2e414d94cf17 local disk 1.091T > ]
[ 355cd2e414d94d3a9 local disk 1.091T > ]
```

Note: The usb flash installation disk was also listed, as "Patriot Memory".

I selected the fifth-listed device ...
```
[ 355cd2e414d94cf17 local disk 1.091T > ]
```

... then in its corresponding drop-down menu I selected [Use as Boot Device]

Back at the main storage-configuration screen, in the AVAILABLE DEVICES section, I selected the sixth-listed device ...
```
[ 355cd2e414d94d3a9 local disk 1.091T > ]
```

... then in its corresponding drop-down menu I selected [Add As Another Boot Device]

Back at the main storage-configuration screen, in the AVAILABLE DEVICES section, under the fifth device, I selected ...
```
[ free space 1.091T > ]
```

... and hit [Enter]

In the resulting drop-down menu, I selected [ Add GPT Partition > ] and hit [Enter]

At the add-gpt-partition pop-up window, I left size unspecified (in order to use all space), and in the Format drop-down menu, I selected [Leave unformatted] then I tabbed to select [Create] and hit [Enter]

Back at the main storage-configuration screen, in the AVAILABLE DEVICES section, for the free space of the sixth devices, I repeated the above add-gpt-partition steps.

Back at the main storage-configuration screen, I tabbed down to [ Create software RAID (md) > ] and hit [Enter]

In the software-RAID configuration pop-up window, I left name and raid level unchanged ...
```
Name: md0
[ RAID Level: 1 (mirrored) ]
```

... then I arrowed down to the Devices section and for each of the two 1.091T devices I hit [space] to select them for use, leaving both set as 'Active'.

Back at the main storage-configuration screen, in the AVAILABLE DEVICES section, in place of those two disk devices the newly-created RAID volume was now listed:
```
[ md0 (new, unused) software RAID 1 1.091T > ]
```

Under that device, I selected [ free space 1.091T > ] and in its corresponding drop-down menu I selected [Add GPT Partition] and hit [Enter]

In the add-gpt-partition pop-up window, in order to create a 'root' partition, I entered ...
```
Size: 10G
Format: ext4
Mount: /
```

... then I tabbed to select [ Create ] and hit [Enter]

Back at the main storage-configuration screen, I repeated this add-partition step several times, in order to create other desired
partitions:
```
------------------------------------------------------------------------
Size: 20G
Format: ext4
Mount: /usr
------------------------------------------------------------------------
Size: 40G
Format: ext4
Mount: /usr/local
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /srv
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /opt
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /var/log
------------------------------------------------------------------------
Size: 16G
Format: swap
Mount: <blank>
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /tmp
------------------------------------------------------------------------
Size: 500G
Format: ext4
Mount: /var
------------------------------------------------------------------------
Size: <unspecified>
Format: ext4
Mount: /scratch
------------------------------------------------------------------------
```

Note that for the final partition (scratch), I left partition size unspecified (in order to use all remaining space).

Back at the main storage-configuration screen, I reviewed the resulting configuration:

      -------------------------------------------------------------------------------------
      |                                                                                   |
      | Storage configuration                                                             |
      |                                                                                   |
      | FILE SYSTEM SUMMARY                                                               |
      |                                                                                   |
      |   MOUNT POINT   SIZE    TYPE       DEVICE TYPE                                    |
      | [ /            10.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /opt         10.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /scratch      3.072T  new  ext4  new partition of software RAID 1 > ]           |
      | [ /srv         10.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /tmp         10.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /usr         20.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /usr/local   40.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /var        500.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ /var/log     10.000G  new  ext4  new partition of software RAID 1 > ]           |
      | [ SWAP         16.000G  new  swap  new partition of software RAID 1 > ]           |
      |                                                                                   |
      | AVAILABLE DEVICES                                                                 |
      |                                                                                   |
      | [ 35000c5009382a63f                                   local disk 3.638T > ]       |
      |   free space                                                     3.638T >         |
      | [ 35000c500938e108c                                   local disk 3.638T > ]       |
      |   free space                                                     3.638T >         |
      | [ 35000c50093930d6b                                   local disk 3.638T > ]       |
      |   free space                                                     3.638T >         |
      | [ 35000c50093930f95                                   local disk 3.638T > ]       |
      |   free space                                                     3.638T >         |
      |                                                                                   |
      | [ Create software RAID (md) > ]                                                   |
      | [ Create volume group (LVM) > ]                                                   |
      |                                                                                   |
      | USED DEVICES                                                                      |
      |                                                                                   |
      |  DEVICE                                               TYPE               SIZE     |
      | [ md0 (new, unused)                                   Software RAID 1  1.091T > ] |
      |   partition 1   new, to be formatted as ext4, mounted at /            10.000G >   |
      |   partition 2   new, to be formatted as ext4, mounted at /usr         20.000G >   |
      |   partition 3   new, to be formatted as ext4, mounted at /usr/local   40.000G >   |
      |   partition 4   new, to be formatted as ext4, mounted at /srv.        10.000G >   |
      |   partition 5   new, to be formatted as ext4, mounted at /opt         10.000G >   |
      |   partition 6   new, to be formatted as ext4, mounted at /var/log     10.000G >   |
      |   partition 7   new, to be formatted as swap                          16.000G >   |
      |   partition 8   new, to be formatted as ext4, mounted at /tmp         10.000G >   |
      |   partition 9   new, to be formatted as ext4, mounted at /var        500.000G >   |
      |   partition 10  new, to be formatted as ext4, mounted at /scratch    491.682G >   |
      |                                                                                   |
      | [ 355cd2e414d94cf17                                   local disk       1.091T > ] |
      |   partition 1   new, BIOS grub spacer                                  1.000M >   |
      |   partition 2   new, component of software RAID 1 md0                  1.091T >   |
      |                                                                                   |
      | [ 355cd2e414d94d3a9                                   local disk       1.091T > ] |
      |   partition 1   new, BIOS grub spacer                                  1.000M >   |
      |   partition 2   new, component of software RAID 1 md0                  1.091T >   |
      |                                                                                   |
      | [ _Patriot_Memory_<string>_0:0                        local disk       7.460G > ] |
      |   partition 1   existing, already formatted as vfat, in use            7.460G     |
      |                                                                                   |
      |     [ Done ]                                                                      |
      |     [ Reset ]                                                                     |
      |     [ Back ]                                                                      |
      -------------------------------------------------------------------------------------

Satisfied with the storage configuration, I tabbed to select [Done] and hit [Enter]

At the confirmation pop-up window, I tabbed to select [Continue] and hit [Enter]

#### profile

At the server Profile screen, I entered:
```
Your name: maint
Your server's name: sph-infra0
Pick a username: maint
Choose a password: <-sph-hpc-root-password->
Confirm your password: <-sph-hpc-root-password->
```

Upon completion, I tabbed to select [Done] and hit [Enter]

#### ubuntu pro

At the upgrade-to-ubuntu-pro screen, I left the default setting selected ...
```
[ ] Enable Ubuntu Pro
[x] Skip for now
```

... and simply tabbed to select [Continue] and hit [Enter]

#### ssh

At the ssh setup screen, I arrowed down to '[ ] Install OpenSSH server' and hit [space] to enable the option. Then I tabbed to select [Done]
 and hit [Enter]

#### snaps

At the Snaps (application-and-dependency bundles) screen, I simply tabbed to select [Done] and hit [Enter]

Installation proceeded.

Ultimately, installation took about fifteen minutes.

Upon successful completion, I tabbed to select [Reboot Now] and hit [Enter]

The system rebooted.

Once the reboot process completed, at the console I logged on as user 'maint' and verified that I could reach sites on the "public" network:
``` bash
ping -c1 google.com`
```

'ping' output (example):
```
PING google.com (142.251.33.110) 56(84) bytes of data.
64 bytes from sea30s10-in-f14.1e100.net (142.251.33.110): icmp_seq=1 ttl=57 time=1.20 ms
--- google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.199/1.199/1.199/0.000 ms
```

Then I logged off, returned to my desk, and opened an SSH terminal in order to proceed with remaining setup steps.

### enable firewall

In the ssh terminal, I logged back on as user 'maint' ...
``` bash
ssh -l maint sph-infra.hpc.sph.washington.edu`
```

... then I started a root shell:
``` bash
sudo -i
```

I edited the ufw (Uncomplicated Firewall) configuration file:
``` bash
cp -p /etc/default/ufw /var/tmp/
vi /etc/default/ufw
diff /var/tmp/ufw /etc/default/ufw
```

'diff' output:
```
7c7
< IPV6=yes
---
> IPV6=no
```

I set ufw to allow ssh traffic ...
``` bash
ufw allow ssh/tcp
```

... then I enabled and started the firewall:
``` bash
systemctl enable --now ufw
ufw enable
ufw status
```

'ufw status' output:
```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
```

### enable root

I enabled the root account by setting its password:
``` bash
passwd root
```

Note that SSH login for root is disabled by default:
``` bash
grep PermitRootLogin
```

output:
```
#PermitRootLogin prohibit-password`
```

### set fqdn

I set the fully-qualified domain name:
``` bash
hostnamectl set-hostname sph-infra0.hpc.sph.washington.edu
hostname -f
```

'hostname' output:
```
sph-infra0.hpc.sph.washington.edu
```

### update network interface config

I edited the netplan file to assign a second IP address (compute) to one of the bonded interface pairs:
``` bash
cp -p /etc/netplan/50-cloud-init.yaml /var/tmp/
vi /etc/netplan/50-cloud-init.yaml
cat /etc/netplan/50-cloud-init.yaml
```

'cat' output:
```yaml
network:
    bonds:
        bond0:
            addresses:
            - 10.171.246.242/25
            interfaces:
            - enp1s0f0
            - enp1s0f1
            nameservers:
                addresses:
                - 128.95.120.1
                - 128.95.112.1
                search: [hpc.sph.washington.edu,sph.washington.edu]
            parameters:
                mode: active-backup
            routes:
            -   to: default
                via: 10.171.246.129
        bond1:
            addresses:
            - 10.66.54.242/21
            - 10.66.62.242/21
            interfaces:
            - ens4f0
            - ens4f1
            nameservers:
                addresses: []
                search: []
            parameters:
                mode: active-backup
    ethernets:
        enp1s0f0: {}
        enp1s0f1: {}
        ens4f0: {}
        ens4f1: {}
    version: 2
```

I applied the change:
``` bash
netplan apply
ip a
```

'ip' output:
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp1s0f0: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond0 state UP group default qlen 1000
    link/ether e2:1f:57:96:ad:19 brd ff:ff:ff:ff:ff:ff permaddr 00:25:90:fa:47:92
3: enp1s0f1: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond0 state UP group default qlen 1000
    link/ether e2:1f:57:96:ad:19 brd ff:ff:ff:ff:ff:ff permaddr 00:25:90:fa:47:93
4: ens4f0: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond1 state UP group default qlen 1000
    link/ether ce:76:6f:22:d9:2b brd ff:ff:ff:ff:ff:ff permaddr 98:b7:85:20:ad:b0
    altname enp130s0f0
5: ens4f1: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond1 state UP group default qlen 1000
    link/ether ce:76:6f:22:d9:2b brd ff:ff:ff:ff:ff:ff permaddr 98:b7:85:20:ad:b1
    altname enp130s0f1
6: bond1: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether ce:76:6f:22:d9:2b brd ff:ff:ff:ff:ff:ff
    inet 10.66.54.242/21 brd 10.66.55.255 scope global bond1
       valid_lft forever preferred_lft forever
    inet 10.66.62.242/21 brd 10.66.63.255 scope global bond1
       valid_lft forever preferred_lft forever
    inet6 fe80::cc76:6fff:fe22:d92b/64 scope link
       valid_lft forever preferred_lft forever
7: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether e2:1f:57:96:ad:19 brd ff:ff:ff:ff:ff:ff
    inet 10.171.246.242/25 brd 10.171.246.255 scope global bond0
       valid_lft forever preferred_lft forever
    inet6 fe80::e01f:57ff:fe96:ad19/64 scope link
       valid_lft forever preferred_lft forever
```

I verified that DNS name resolution was working ...
``` bash
host sph-login0-c
```

output:
``` bash
sph-login0-c.hpc.sph.washington.edu has address 10.66.62.240
```

... and verified that the host was reachable at that 'compute' IP address:
``` bash
ping -c1 sph-login0-c`
```

output:
```
PING sph-login0-c.hpc.sph.washington.edu (10.66.62.240) 56(84) bytes of data.
64 bytes from sph-login0-c.hpc.sph.washington.edu (10.66.62.240): icmp_seq=1 ttl=64 time=0.707 ms
--- sph-login0-c.hpc.sph.washington.edu ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.707/0.707/0.707/0.000 ms
```

### update system

I updated the system as follows.

I ran 'apt update' ...
``` bash
apt update
```

... then I ran 'apt upgrade':
``` bash
apt -y upgrade
```


Upon completion I rebooted the system:
``` bash
reboot
```

### install system utilities

After the reboot, I logged back on and became root again ...
``` bash
sudo -i
```

... and installed additional packages.
``` bash
apt -y install vim wget lm-sensors smartmontools xauth xterm \
adwaita-icon-theme-full ldap-utils tree mailutils net-tools \
logwatch unzip tcsh traceroute whois nfs-common cifs-utils \
links autofs rcs acct chrony rename fail2ban
```

For the 'postfix' package (a 'mailutils' dependency), an interactive package-configuration utility was automatically launched.

At the postfix-configuration screen I arrowed down to select ...
```
No configuration
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

The interactive installation utility closed and package installation proceeded to completion.

### configure fail2ban

I configured fail2ban as follows.

I noted that one jail was enabled by default:
``` bash
fail2ban-client status
```

output:
```
Status
|- Number of jail:  1
`- Jail list:   sshd
```

Note: The sshd jail is enabled by means of the defaults-debian configuration file in the jail.d directory:
``` bash
cat jail.d/defaults-debian.conf`
```

output:
```
[sshd]
enabled = true
```

I created a 'jail.local' configuration file, based on the jail.conf file, but with blank lines and commented-out lines stripped:
``` bash
cd /etc/fail2ban/
egrep -v '^\s*(#|$)' jail.conf > jail.local
``` bash

After setting aside a copy, I edited the file and viewed the changes:
``` bash
cp -p jail.local /var/tmp/
vi jail.local
diff /var/tmp/jail.local jail.local
```

'diff' output:
```
16c16,17
< sender = root@<fq-hostname>
---
> sender = biosys@uw.edu
> sendername = "Fail2Ban sph-infra0"
22,23c23
< banaction = iptables-multiport
< banaction_allports = iptables-allports
---
> banaction = ufw
26c26
<             %(mta)s-whois[sender="%(sender)s", dest="%(destemail)s", protocol="%(protocol)s", chain="%(chain)s"]
---
>             %(mta)s-whois[name=%(__name__)s, sender="%(sender)s", sendername="%(sendername)s", dest="%(destemail)s", protocol="%(protocol)s", chain="%(chain)s"]
28c28
<              %(mta)s-whois-lines[sender="%(sender)s", dest="%(destemail)s", logpath="%(logpath)s", chain="%(chain)s"]
---
>              %(mta)s-whois-lines[name=%(__name__)s, sender="%(sender)s", sendername="%(sendername)s", dest="%(destemail)s", logpath="%(logpath)s", chain="%(chain)s"]
32c32
<                 %(mta)s-whois-lines[sender="%(sender)s", dest="%(destemail)s", logpath="%(logpath)s", chain="%(chain)s"]
---
>                 %(mta)s-whois-lines[name=%(__name__)s, sender="%(sender)s", sendername="%(sendername)s", dest="%(destemail)s", logpath="%(logpath)s", chain="%(chain)s"]
39a40
> ignoreip  = 127.0.0.1/8
```

I restarted fail2ban and verified the configuration:
``` bash
cd
systemctl restart fail2ban
fail2ban-client status
```

'fail2ban-client' output:
```
Status
    |- Number of jail:  1
    `- Jail list:   sshd
```

I viewed sshd jail status:
``` bash
fail2ban-client status sshd
```

output:
``` bash
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed: 0
|  `- File list:    /var/log/auth.log
    `- Actions
   |- Currently banned: 0
   |- Total banned: 0
   `- Banned IP list:
```

Note: Additional jails may be enabled later.

### configure time sync

I updated the timezone:
``` bash
timedatectl set-timezone America/Los_Angeles
timedatectl status
```

output:
```
               Local time: Fri 2024-08-23 13:40:34 PDT
           Universal time: Fri 2024-08-23 20:40:34 UTC
                 RTC time: Fri 2024-08-23 20:40:34
                Time zone: America/Los_Angeles (PDT, -0700)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

The network time protocol daemon 'chrony' was installed previously. I viewed its explicitly-set configuration options, for the record:
``` bash
egrep -v '^\s*(#|$)' /etc/chrony/chrony.conf
```

output:
```
confdir /etc/chrony/conf.d
pool ntp.ubuntu.com        iburst maxsources 4
pool 0.ubuntu.pool.ntp.org iburst maxsources 1
pool 1.ubuntu.pool.ntp.org iburst maxsources 1
pool 2.ubuntu.pool.ntp.org iburst maxsources 2
sourcedir /run/chrony-dhcp
sourcedir /etc/chrony/sources.d
keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony
logdir /var/log/chrony
maxupdateskew 100.0
rtcsync
makestep 1 3
leapsectz right/UTC
```

### set up postfix

With Postfix installed (in a previous step), I re-ran the package-configuration utility:
``` bash
dpkg-reconfigure postfix
```

At the configuration-type screen I arrowed down to select ...
```
Internet Site
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
``` bash

... and hit
```
[Enter]
```

At the next screen, I left the fully-qualified host name unchanged:
```
System mail name: sph-infra0.hpc.sph.washington.edu
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the next screen, I entered the root mail alias:
```
Root and postmaster mail recipient: bstatsys@uw.edu
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the next screen, I noted that default accept-for-delivery destinations were automatically set:
```
Other domains to accept mail for (blank for none):
$myhostname, sph-infra0.hpc.sph.washington.edu, localhost.hpc.sph.washington.edu, , localhost
```

I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the next screen, I noted that force-synchronous-updates was disabled by default:
```
Force synchronous updates on mail queue?
Yes
[No]
```

I hit
```
[Enter]
```

At the next screen, I noted that default network blocks were automatically set:
```
Local networks: 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
```

I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the next screen, I noted that default mailbox size was automatically set to 'no limit':
```
Mailbox size limit: 0
```

I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the next screen, I noted that the address extension character was set to '+':
```
Local address extension character: +
```

In order to disable address extensions I deleted the '+' symbol.

Then I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the next screen, I noted that all network protocols were enabled by default:
```
Internet protocols to use:
[all]
ipv6
ipv4
```

I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At this point, the interactive package-configuration utility closed, and configuration completed.

I updated /etc/aliases ...
``` bash
cd /etc/
cp -p aliases aliases.release
vi aliases
cat aliases
```

'cat' output:
```
# See man 5 aliases for format
postmaster:    root
servermon-notify:    root
root:    bstatsys@uw.edu
```

I reinitialized the alias database:
``` bash
newaliases
```

I enabled SASL-secured mail relay as follows.
``` bash
cd /etc/postfix/
cp -p main.cf main.cf.release
vi main.cf
diff main.cf.release main.cf
```

'diff' output:
``` bash
42c42,48
< relayhost =
---
> relayhost = [smtp.washington.edu]
> smtp_sasl_auth_enable = yes
> smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
> smtp_sasl_security_options = noanonymous
> smtp_tls_CApath = /etc/ssl/certs
> smtp_use_tls = yes
> smtp_sasl_mechanism_filter = plain, login

I created the SASL password file:
``` bash
vi /etc/postfix/sasl_passwd
cat /etc/postfix/sasl_passwd
``` bash

'cat' output:
```
[smtp.washington.edu] biostatsmtp:<-actual pw from keepass->
```

I adjusted the password file permissions:
``` bash
chmod 0600 /etc/postfix/sasl_passwd
```

I created a postfix lookup table:
``` bash
postmap /etc/postfix/sasl_passwd
```

I checked postfix file/directory ownership and permissions:
``` bash
cd
postfix check
```

I restarted postfix and checked its status:
``` bash
systemctl restart postfix
systemctl status postfix
```

'systemctl status' output:
```
● postfix.service - Postfix Mail Transport Agent
     Loaded: loaded (/usr/lib/systemd/system/postfix.service; enabled; preset: enabled)
     Active: active (exited) since Fri 2024-08-23 13:47:51 PDT; 9s ago
       Docs: man:postfix(1)
    Process: 16840 ExecStart=/bin/true (code=exited, status=0/SUCCESS)
   Main PID: 16840 (code=exited, status=0/SUCCESS)
        CPU: 1ms

Aug 23 13:47:51 sph-infra0.hpc.sph.washington.edu systemd[1]: Starting postfix.service - Postfix Mail Transport Agent...
Aug 23 13:47:51 sph-infra0.hpc.sph.washington.edu systemd[1]: Finished postfix.service - Postfix Mail Transport Agent.
```

I tested mail delivery:
``` bash
hostname=`hostname`
echo "test" | mail -s "test e-mail on $hostname" root
```

The message was delivered as expected.

### set scratch dir perms
For the scratch directory, I set sticky-bit permissions:
``` bash
cd
chmod 1777 /scratch
ls -ld /scratch
```

'ls' output:
```
drwxrwxrwt 3 root root 4096 Aug  7 13:46 /scratch
```

### modify motd

I created a message-of-the-day file:
``` bash
cd
hostname >> /etc/motd
echo "------------------------" >> /etc/motd
cat /etc/motd
```

'cat' output:
```
sph-infra0.hpc.sph.washington.edu
------------------------
```

Then I disabled the dynamic motd as follows.

Reference:
<https://raymii.org/s/tutorials/Disable_dynamic_motd_and_motd_news_spam_on_Ubuntu_18.04.html#toc_4>

I made a copy of the sshd pluggable-auth-module file:
``` bash
cp -p /etc/pam.d/sshd /var/tmp/
```

I edited the original and reviewed the changes:
``` bash
vi /etc/pam.d/sshd
diff /var/tmp/sshd /etc/pam.d/sshd
```

'diff' output:
``` bash
33,34c33,35
< session    optional     pam_motd.so  motd=/run/motd.dynamic
< session    optional     pam_motd.so noupdate
---
> session    optional     pam_motd.so  motd=/etc/motd
> #session    optional     pam_motd.so  motd=/run/motd.dynamic
> #session    optional     pam_motd.so noupdate
37c38
< session    optional     pam_mail.so standard noenv # [1]
---
> #session    optional     pam_mail.so standard noenv # [1]
```

Note: I also disabled the mailbox-status message (by commenting out the pam_mail.so directive).

To verify, I did a new login:
``` bash
ssh -l maint sph-infra0.hpc.sph.washington.edu
```

'ssh' output:
```
maint@sph-infra0.hpc.sph.washington.edu's password:
sph-infra0.hpc.sph.washington.edu
------------------------
Last login: Fri Aug 23 13:25:37 2024 from 10.104.148.92
```

I logged out.
``` bash
exit
```

### configure rsyslog

Rsyslog daemon was installed and automatically enabled previously. I updated its configuration in order to disable the daily email reports.
``` bash
cp -p /etc/cron.daily/00logwatch /var/tmp/
vi /etc/cron.daily/00logwatch
diff /var/tmp/00logwatch /etc/cron.daily/00logwatch
```

'diff' output:
```
7c7
< /usr/sbin/logwatch --output mail
---
> /usr/sbin/logwatch --output file --filename /tmp/logwatch
```

(It's likely that log events will be redirected/monitored in some other manner.)

### install splunkforwarder

n/a - an alternative log-aggregating solution will likely be utilized in this case -

### add storage

I created storage volumes as follows.

#### raid array

Reference: <https://www.digitalocean.com/community/tutorials/how-to-create-raid-arrays-with-mdadm-on-ubuntu>

I identified four unused disks -- sdc, sdd, sde, and sdf:
``` bash 
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT
```

output:
```
NAME           SIZE FSTYPE            TYPE  MOUNTPOINT
sda            1.1T                   disk
├─sda1           1M                   part
└─sda2         1.1T linux_raid_member part
  └─md0        1.1T                   raid1
    ├─md0p1     10G ext4              part  /
    ├─md0p2     20G ext4              part  /usr
    ├─md0p3     40G ext4              part  /usr/local
    ├─md0p4     10G ext4              part  /srv
    ├─md0p5     10G ext4              part  /opt
    ├─md0p6     10G ext4              part  /var/log
    ├─md0p7     16G swap              part  [SWAP]
    ├─md0p8     10G ext4              part  /tmp
    ├─md0p9    500G ext4              part  /var
    └─md0p10 491.7G ext4              part  /scratch
sdb            1.1T                   disk
├─sdb1           1M                   part
└─sdb2         1.1T linux_raid_member part
  └─md0        1.1T                   raid1
    ├─md0p1     10G ext4              part  /
    ├─md0p2     20G ext4              part  /usr
    ├─md0p3     40G ext4              part  /usr/local
    ├─md0p4     10G ext4              part  /srv
    ├─md0p5     10G ext4              part  /opt
    ├─md0p6     10G ext4              part  /var/log
    ├─md0p7     16G swap              part  [SWAP]
    ├─md0p8     10G ext4              part  /tmp
    ├─md0p9    500G ext4              part  /var
    └─md0p10 491.7G ext4              part  /scratch
sdc            3.6T                   disk
sdd            3.6T                   disk
sde            3.6T                   disk
sdf            3.6T                   disk
```

I created a RAID6 array, specifying those four disks:
``` bash
mdadm --create --verbose /dev/md1 --level=6 --raid-devices=4 /dev/sdc /dev/sdd /dev/sde /dev/sdf
```

output:
```
mdadm: layout defaults to left-symmetric
mdadm: layout defaults to left-symmetric
mdadm: chunk size defaults to 512K
mdadm: size set to 3906886144K
mdadm: automatically enabling write-intent bitmap on large array
Continue creating array? y
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md1 started.
```

To verify, I viewed the updated 'lsblk' output ...
``` bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT
```

output:
```
NAME           SIZE FSTYPE            TYPE  MOUNTPOINT
sda            1.1T                   disk
├─sda1           1M                   part
└─sda2         1.1T linux_raid_member part
  └─md0        1.1T                   raid1
    ├─md0p1     10G ext4              part  /
    ├─md0p2     20G ext4              part  /usr
    ├─md0p3     40G ext4              part  /usr/local
    ├─md0p4     10G ext4              part  /srv
    ├─md0p5     10G ext4              part  /opt
    ├─md0p6     10G ext4              part  /var/log
    ├─md0p7     16G swap              part  [SWAP]
    ├─md0p8     10G ext4              part  /tmp
    ├─md0p9    500G ext4              part  /var
    └─md0p10 491.7G ext4              part  /scratch
sdb            1.1T                   disk
├─sdb1           1M                   part
└─sdb2         1.1T linux_raid_member part
  └─md0        1.1T                   raid1
    ├─md0p1     10G ext4              part  /
    ├─md0p2     20G ext4              part  /usr
    ├─md0p3     40G ext4              part  /usr/local
    ├─md0p4     10G ext4              part  /srv
    ├─md0p5     10G ext4              part  /opt
    ├─md0p6     10G ext4              part  /var/log
    ├─md0p7     16G swap              part  [SWAP]
    ├─md0p8     10G ext4              part  /tmp
    ├─md0p9    500G ext4              part  /var
    └─md0p10 491.7G ext4              part  /scratch
sdc            3.6T linux_raid_member disk
└─md1          7.3T                   raid6
sdd            3.6T linux_raid_member disk
└─md1          7.3T                   raid6
sde            3.6T linux_raid_member disk
└─md1          7.3T                   raid6
sdf            3.6T linux_raid_member disk
└─md1          7.3T                   raid6
```

... and I viewed current RAID/md array status:
``` bash
cat /proc/mdstat
```

output:
```
Personalities : [raid1] [raid0] [raid6] [raid5] [raid4] [raid10]
md1 : active raid6 sdf[3] sde[2] sdd[1] sdc[0]
      7813772288 blocks super 1.2 level 6, 512k chunk, algorithm 2 [4/4] [UUUU]
      [=>...................]  resync =  8.8% (346925440/3906886144) finish=320.7min speed=185006K/sec
      bitmap: 28/30 pages [112KB], 65536KB chunk

md0 : active raid1 sdb2[0] sda2[1]
      1171977216 blocks super 1.2 [2/2] [UU]
      bitmap: 3/9 pages [12KB], 65536KB chunk

unused devices: <none>
```

After making a copy of the mdadm config file, I scanned for current raid info ...
``` bash
cp -p /etc/mdadm/mdadm.conf /etc/mdadm/mdadm.conf.orig
mdadm --detail --scan
```

'mdadm' output:
```
ARRAY /dev/md0 metadata=1.2 UUID=016c0f4f:81a6de79:a3919112:cc642272
ARRAY /dev/md1 metadata=1.2 UUID=76e36639:fea6f895:e8c10eaf:c0ea7561
```

... then I updated the config file to include the newly-created RAID array, in order to ensure that it is started automatically at boot:
``` bash
vi /etc/mdadm/mdadm.conf
diff /etc/mdadm/mdadm.conf.orig /etc/mdadm/mdadm.conf
```

output:
```
1a2
> ARRAY /dev/md1 metadata=1.2 UUID=76e36639:fea6f895:e8c10eaf:c0ea7561
```

The complete updated file, for the record:
``` bash
cat /etc/mdadm/mdadm.conf
```

output:
```
ARRAY /dev/md0 metadata=1.2 UUID=016c0f4f:81a6de79:a3919112:cc642272
ARRAY /dev/md1 metadata=1.2 UUID=76e36639:fea6f895:e8c10eaf:c0ea7561
MAILADDR root
```

Finally, I updated the initial RAM file system, to make the array available during the early boot process:
``` bash
update-initramfs -u
```

output:
```
update-initramfs: Generating /boot/initrd.img-6.8.0-40-generic
I: The initramfs will attempt to resume from /dev/md0p7
I: (UUID=33668777-0617-4c60-a7cc-2f2023487c17)
I: Set the RESUME variable to override this.
```

#### physical volume

I initialized the raid array as a physical volume for use by LVM: 
``` bash
pvcreate /dev/md1
```

output:
```
WARNING: ext4 signature detected on /dev/md1 at offset 1080. Wipe it? [y/n]: y
  Wiping ext4 signature on /dev/md1.
  Physical volume "/dev/md1" successfully created.
```

I verified:
``` bash
pvscan
```

output:
```
  PV /dev/md1                      lvm2 [<7.28 TiB]
  Total: 1 [<7.28 TiB] / in use: 0 [0   ] / in no VG: 1 [<7.28 TiB]
```

#### volume group

I created a 'storage' volume group:
``` bash
vgcreate storage /dev/md1
```

output:
```
  Volume group "storage" successfully created
```

I verified:
``` bash
vgs
```

output:
```
  VG      #PV #LV #SN Attr   VSize  VFree
  storage   1   0   0 wz--n- <7.28t <7.28t
```

====logical volumes====
I created two logical volumes as follows.

I created a 4TiB volume, 'hpcdemo':
``` bash
lvcreate -L 4T -n hpcdemo storage
```

output:
```
  Logical volume "hpcdemo" created.
```

I verified:
``` bash
lvs
```

output:
```
  LV      VG      Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  hpcdemo storage -wi-a----- 4.00t
```

I viewed updated physical-volume status:
``` bash
pvs
```

output:
```
  PV         VG      Fmt  Attr PSize  PFree
  /dev/md1   storage lvm2 a--  <7.28t <3.28t
```

I identified the "Free PE" (unused physical-extent) count:
``` bash
pvdisplay
```
output:
```
   --- Physical volume ---
  PV Name               /dev/md1
  VG Name               storage
  PV Size               <7.28 TiB / not usable 0
  Allocatable           yes
  PE Size               4.00 MiB
  Total PE              1907659
  Free PE               859083
  Allocated PE          1048576
  PV UUID               SfdO39-6HZl-Tlni-8oXD-R6QS-6tr9-PMz9bm
```

I created a ~3.28TiB volume, 'guest_images', specifying the unused-extent count from above for its size:
``` bash
lvcreate -l 859083 -n guest_images storage
```

output:
```
  Logical volume "guest_images" created.
```

I verified:
``` bash
lvs
```

output:
```
  LV           VG      Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  guest_images storage -wi-a----- <3.28t
  hpcdemo      storage -wi-ao----  4.00t
```

I viewed updated physical-volume status:
``` bash
pvs
```

output:
```
  PV         VG      Fmt  Attr PSize  PFree
  /dev/md1   storage lvm2 a--  <7.28t    0
```

### mount storage

For shared use on other systems, I initialized and mounted the 'hpcdemo' volume as follows.

I created an ext4 filesystem:
``` bash
mkfs.ext4 /dev/storage/hpcdemo
```

output:
```
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 1073741824 4k blocks and 134217728 inodes
Filesystem UUID: 915534ac-0183-439e-b551-bd3b8536e1e1
Superblock backups stored on blocks:
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968,
	102400000, 214990848, 512000000, 550731776, 644972544

Allocating group tables: done
Writing inode tables: done
Creating journal (262144 blocks): done
Writing superblocks and filesystem accounting information: done
```

Based on the UUID reported in the above output, I located the device identifier path:
``` bash
find /dev -name *915534ac-0183-439e-b551-bd3b8536e1e1*
```

output:
```
/dev/disk/by-uuid/915534ac-0183-439e-b551-bd3b8536e1e1
```

I added a mount directive to the file systems table file, specifying that path:
``` bash
cp /etc/fstab /etc/fstab.orig
vi /etc/fstab
diff /etc/fstab.orig /etc/fstab
```

output:
```
26a27,28
> # storage - hpcdemo
> /dev/disk/by-uuid/915534ac-0183-439e-b551-bd3b8536e1e1 /hpcdemo ext4 defaults 0 1
```

I created the mount point and mounted the filesystem:
``` bash
mkdir /hpcdemo
mount /hpcdemo
```

I verified:
``` bash
df -Th /hpcdemo
```

output:
```
Filesystem                  Type  Size  Used Avail Use% Mounted on
/dev/mapper/storage-hpcdemo ext4  4.0T   28K  3.8T   1% /hpcdemo
```

### generate keypair

For password-less root access from this infrastructure host to other systems, a keypair will be needed. I generated it:

Note: At the 'file' and 'passphrase' prompts, I simply hit [enter]
``` bash
ssh-keygen -t ecdsa -b 521
```

output:
```
Generating public/private ecdsa key pair.
Enter file in which to save the key (/root/.ssh/id_ecdsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_ecdsa
Your public key has been saved in /root/.ssh/id_ecdsa.pub
The key fingerprint is:
SHA256:l5XkajdzA2jd+N+dsVvn72kNSQUQL9CYydkOx/xt5wg root@sph-infra0.hpc.sph.washington.edu
The key's randomart image is:
+---[ECDSA 521]---+
|         ..X+o.. |
|          B**=  .|
|          o+O.oo |
|         . +E+o +|
|        S = +o+*.|
|         o . ++oB|
|               +B|
|               o*|
|              .+=|
+----[SHA256]-----+
```

I viewed the public key:
``` bash
cat .ssh/id_ecdsa.pub
```

output:
```
ecdsa-sha2-nistp521 AAAAE2VjZHNhLXNoYTItbmlzdHA1MjEAAAAIbmlzdHA1MjEAAACFBAAT5gVuCHoqe8ABpmPXA6F8Pqx6ypKGm23YY10tFCL58sLyMzDnnveJpfrS0i82RVO8V1y0rUdQmQGvu4soVX1aaQGTvA5u/DVXwrARdZ0BbS/BSwPS078Kfn1d3rQfBbhicX6yYZy6MJe/1yebXspeiPr9b89f2X4NK9z3y9mhUhmaHQ== root@sph-infra0.hpc.sph.washington.edu
```

### enable exports

I updated the firewall, to enable nfs access from storage-subnet systems
``` bash
ufw allow from 10.66.48.0/21 to any port 111
ufw allow from 10.66.48.0/21 to any port 2049
```

I copied home-directory and project data into place from its original/temporary location on the cluster frontend:
``` bash
rsync -a sph-login0:/home/users /hpcdemo/
rsync -a sph-login0:/scratch/projects /hpcdemo/
ls -al /hpcdemo/
```

'ls' output:
```
total 32
drwxr-xr-x  5 root root          4096 Aug 26 11:08 .
drwxr-xr-x 25 root root          4096 Aug 23 15:57 ..
drwx------  2 root root         16384 Aug 23 15:45 lost+found
drwxrwsr-x  4 root domain_users  4096 Aug 21 16:37 projects
drwxrwxr-x  5 root root          4096 Aug 20 16:42 users
```

I viewed its space usage:
``` bash
df -Th /hpcdemo/
```

output:
```
Filesystem                  Type  Size  Used Avail Use% Mounted on
/dev/mapper/storage-hpcdemo ext4  4.0T  1.4G  3.8T   1% /hpcdemo
```

I proceeded to enable corresponding exports, to be automounted on other systems (temporarily, until a permanent fileserver is deployed) as follows.

I installed NFS server:
``` bash
apt install -y  nfs-kernel-server
```

I updated the exports file:
```
vi /etc/exports
tail -3 /etc/exports
```

'tail' output:
```
# temporary exports for user homedirs and projects
/hpcdemo/users 10.66.54.242/21(async,rw,no_subtree_check)
/hpcdemo/projects 10.66.54.242/21(async,rw,no_subtree_check)
```

I enabled the two exports:
``` bash
exportfs -r
showmount -e
```

'showmount' output:
```
Export list for sph-infra0.hpc.sph.washington.edu:
/hpcdemo/projects 10.66.54.242/21
/hpcdemo/users    10.66.54.242/21
```

For access by users of this system, I created bind mounts:
``` bash
mkdir /hpcdemo/users /projects
mount --bind /hpcdemo/users /home/users
mount --bind /hpcdemo/projects /projects
ls -al /hpcdemo/users /projects
```

'ls' output:
```
/hpcdemo/users:
total 20
drwxrwxr-x  5 root          root         4096 Aug 20 16:42 .
drwxr-xr-x  5 root          root         4096 Aug 26 11:08 ..
drwxrwx--- 15 high          domain_users 4096 Aug 24 12:44 high
drwxrwx---  8 rmoulton      domain_users 4096 Aug 23 10:52 rmoulton
drwxrwx---  5 sadm_rmoulton domain_users 4096 Aug 23 13:54 sadm_rmoulton

/projects:
total 16
drwxrwsr-x  4 root domain_users 4096 Aug 21 16:37 .
drwxr-xr-x 26 root root         4096 Aug 26 11:35 ..
drwxrwsr-x  5 root domain_users 4096 Aug 22 13:48 demo
drwxr-sr-x  2 root domain_users 4096 Aug 19 09:34 foo
```

I updated the file system table file:
``` bash
vi /etc/fstab
tail -3 /etc/fstab
```

'tail' output:
```
# bind mounts for local use of nfs exports
/hpcdemo/users    /home/users    none    defaults,bind    0 0
/hpcdemo/projects    /projects    none    defaults,bind    0 0
```

### join netid domain

I joined the system to the netid domain as follows.

#### pre-create account

I logged on to a Windows admin server (biostat-vienna) with my sadm account, launched an administrative powershell session, and pre-created the netid account and desired SPNs:
```powershell
import-module activedirectory
C:\bite\New-UWWIComputer -computerName "sph-www0" -path "OU=hpc,OU=sph,OU=Delegated,DC=netid,dc=washington,dc=edu"
setspn -S HOST/sph-www0.hpc.sph.washington.edu sph-www0
setspn -S nfs/sph-www0.hpc.sph.washington.edu sph-www0
setspn -l sph-www0
exit
```

powershell input and output:
```
PS C:\Windows\system32> import-module activedirectory

PS C:\Windows\system32> c:\bite\new-uwwicomputer -computername "sph-www0" -path "OU=hpc,OU=sph,OU=Delegated,DC=netid,dc=washington,dc=edu"
New computer objected created for sph-www0

PS C:\Windows\system32> setspn -S HOST/sph-www0.hpc.sph.washington.edu sph-www0
Checking domain DC=netid,DC=washington,DC=edu
Registering ServicePrincipalNames for CN=sph-www0,OU=hpc,OU=sph,OU=Delegated,DC=netid,DC=washington,DC=edu
        HOST/sph-www0.hpc.sph.washington.edu
Updated object

PS C:\Windows\system32> setspn -S nfs/sph-www0.hpc.sph.washington.edu sph-www0
Checking domain DC=netid,DC=washington,DC=edu
Registering ServicePrincipalNames for CN=sph-www0,OU=hpc,OU=sph,OU=Delegated,DC=netid,DC=washington,DC=edu
        nfs/sph-www0.hpc.sph.washington.edu
Updated object

PS C:\Windows\system32> setspn -l sph-www0
Registered ServicePrincipalNames for CN=sph-www0,OU=hpc,OU=sph,OU=Delegated,DC=netid,DC=washington,DC=edu:
        nfs/sph-www0.hpc.sph.washington.edu
        HOST/sph-www0.hpc.sph.washington.edu

PS C:\Windows\system32> exit
```

#### install auth packages

I installed required packages:
``` bash
apt -y install realmd libnss-sss libpam-sss sssd sssd-tools \
adcli samba-common-bin oddjob oddjob-mkhomedir packagekit krb5-user
```

In the course of installation, an interactive package-configuration utility was automatically launched.

At the domain-realm screen, I left the default setting unchanged (for the moment) ...
```
Default Kerberos version 5 realm: HPC.SPH.WASHINGTON.EDU
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
```
... and hit
```
[Enter]
```

At the kerberos-server screen, I left the default setting blank (for the moment) ...
```
Kerberos servers for your realm: < blank >
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
```

... and hit
```
[Enter]
```

At the admin-server screen, I left the default setting blank (for the moment) ...
```Administrative server for your Kerberos realm: < blank >
```

... then I tabbed to the bottom of the screen to select ...
```
[Ok]
```
... and hit
```
[Enter]
```

The interactive installation utility closed and package installation proceeded to completion.

#### create domain users group

In netid domain 'Domain Users' is set as all users' primary group, but sssd is unable to enumerate members of that group, so a corresponding local group with the same gidNumber needs to be created. I created the group:
``` bash
addgroup --gid 147849729 domain_users
getent group 147849729
```

'getent' output:
```
domain_users:x:147849729:
```

#### join domain

I proceeded to join the netid domain as follows.

I verified that the domain could be found:
``` bash
realm discover netid.washington.edu
```

output:
```
    netid.washington.edu
      type: kerberos
      realm-name: NETID.WASHINGTON.EDU
      domain-name: netid.washington.edu
      configured: no
      server-software: active-directory
      client-software: sssd
      required-package: sssd-tools
      required-package: sssd
      required-package: libnss-sss
      required-package: libpam-sss
      required-package: adcli
      required-package: samba-common-bin
```

Using my sadm\_ account, I joined the domain, entering the appropriate password at the prompt:
``` bash
realm join -U sadm_rmoulton netid.washington.edu
```

I verified that the domain was joined successfully, noting the 'kerberos-member' line in the command output.
``` bash
realm discover netid.washington.edu`
```

output:
```
    netid.washington.edu
      type: kerberos
      realm-name: NETID.WASHINGTON.EDU
      domain-name: netid.washington.edu
      configured: kerberos-member
      server-software: active-directory
      client-software: sssd
      required-package: sssd-tools
      required-package: sssd
      required-package: libnss-sss
      required-package: libpam-sss
      required-package: adcli
      required-package: samba-common-bin
      login-formats: %U@netid.washington.edu
      login-policy: allow-realm-logins
```

#### adjust sssd config

I updated the sssd configuration as follows.
``` bash
cd /etc/sssd/
cp -p sssd.conf sssd.conf.orig
vi sssd.conf
cat sssd.conf
```

'cat' output:
```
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
```

I stopped and disabled various SSSD services:

Reference:<https://lists.fedorahosted.org/archives/list/sssd-users@lists.fedorahosted.org/thread/LVYKVL6KNBOQ6O2MKTBCQSSRQATLWPYT/>

``` bash
systemctl stop sssd-pac.socket
systemctl stop sssd-nss.socket
systemctl stop sssd-pam.socket
systemctl stop sssd-pam-priv.socket
systemctl disable sssd-pac.socket
systemctl disable sssd-nss.socket
systemctl disable sssd-pam.socket
systemctl disable sssd-pam-priv.socket
```

I restarted sssd:
``` bash
systemctl restart sssd`
```

#### adjust kerberos config

I updated the kerberos configuration as follows.
``` bash
cd /etc/
cp -p krb5.conf krb5.conf.netid-join.orig
vi krb5.conf
cat krb5.conf
```

'cat' output:
```
[libdefaults]
default_realm = NETID.WASHINGTON.EDU
dns_lookup_realm = false
dns_lookup_kdc = true
rdns = false
```

#### enable sudo access

For sadm\_\* admin accounts, I enabled sudo access as follows.

As root, I set the default editor to 'vim' ...
``` bash
update-alternatives --config editor
```

input/output:
```
There are 4 choices for the alternative editor (providing /usr/bin/editor).

      Selection    Path                Priority   Status
    ------------------------------------------------------------
    * 0            /bin/nano            40        auto mode
      1            /bin/ed             -100       manual mode
      2            /bin/nano            40        manual mode
      3            /usr/bin/vim.basic   30        manual mode
      4            /usr/bin/vim.tiny    15        manual mode

    Press <enter> to keep the current choice[*], or type selection number: 3
    update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/editor (editor) in manual mode
```

... then I created a sadm_sudo sudoers config file:
``` bash
visudo /etc/sudoers.d/sadm_sudo
cat /etc/sudoers.d/sadm_sudo
```

'cat' output:
```
# allow members of group uw_sph_hpc_admins to execute any command
%uw_sph_hpc_admins   ALL=(ALL:ALL) ALL
```

#### test

I tested kerberos:
``` bash
kinit rmoulton
klist
```

'klist' output:
```
Ticket cache: FILE:/tmp/krb5cc_0
    Default principal: rmoulton@NETID.WASHINGTON.EDU

    Valid starting       Expires              Service principal
    09/09/2024 11:19:14  09/09/2024 21:19:14  krbtgt/NETID.WASHINGTON.EDU@NETID.WASHINGTON.EDU
        renew until 09/10/2024 11:19:06
```

I destroyed the ticket:
``` bash
kdestroy
```

I tested user lookup
``` bash
id rmoulton
```

output:
```
uid=45068(rmoulton) gid=147849729(domain_users) groups=147849729(domain_users),1044389(uw_sph_hpc_users),1044502(uw_sph_hpc_admins)
```

I tested ldap:
``` bash
kinit -k 'SPH-WWW0$@NETID.WASHINGTON.EDU'
ldapsearch -LLL -Y GSSAPI -N -H ldap://ezra.netid.washington.edu:389 -b DC=netid,DC=washington,DC=edu '(name=biostat-wpkg)'
```

'ldapsearch' output:
```
    SASL/GSSAPI authentication started
    SASL username: SPH-WWW0$@NETID.WASHINGTON.EDU
    SASL SSF: 256
    SASL data security layer installed.
    dn: CN=biostat-wpkg,OU=UWNetID,DC=netid,DC=washington,DC=edu
    objectClass: top
    objectClass: uwEntity
    objectClass: uwCatalystMacSupport
    objectClass: uwPrincipal
    objectClass: person
    objectClass: organizationalPerson
    objectClass: user
    cn: biostat-wpkg
    sn: biostat-wpkg
    givenName: -
    distinguishedName: CN=biostat-wpkg,OU=UWNetID,DC=netid,DC=washington,DC=edu
    displayName: Department of Biostatistics
    name: biostat-wpkg
    objectGUID:: zT93AgpQsUCGv+/4JSRd7g==
    userAccountControl: 1049088
    codePage: 0
    countryCode: 0
    primaryGroupID: 513
    objectSid:: AQUAAAAAAAUVAAAARugdWAxflwfuf2d1NR8oAA==
    sAMAccountName: biostat-wpkg
    sAMAccountType: 805306368
    userPrincipalName: biostat-wpkg@uw.edu
    objectCategory: CN=Person,CN=Schema,CN=Configuration,DC=netid,DC=washington,DC
     =edu
    msDS-ExternalDirectoryObjectId: User_03b465e0-104c-4877-a2a0-63887ec4703e
    mail: biostat-wpkg@uw.edu
    gidNumber: 1102629429
    uwTest: 0
    uidNumber: 1203142
    uwEntityType: non-person
    uwCatalystMacHomeDir: /Users/biostat-wpkg
    uwNetID: biostat-wpkg
    extensionAttribute1: 0

    # refldap://ForestDnsZones.netid.washington.edu/DC=ForestDnsZones,DC=netid,DC=w
     ashington,DC=edu

    # refldap://DomainDnsZones.netid.washington.edu/DC=DomainDnsZones,DC=netid,DC=w
     ashington,DC=edu

    # refldap://netid.washington.edu/CN=Configuration,DC=netid,DC=washington,DC=edu
```

I destroyed the ticket:
``` bash
kdestroy
```

I viewed the default keytab file:
``` bash
klist -ke
```

output:
```
    Keytab name: FILE:/etc/krb5.keytab
    KVNO Principal
    ---- --------------------------------------------------------------------------
       3 SPH-WWW0$@NETID.WASHINGTON.EDU (aes256-cts-hmac-sha1-96)
       3 SPH-WWW0$@NETID.WASHINGTON.EDU (aes128-cts-hmac-sha1-96)
       3 SPH-WWW0$@NETID.WASHINGTON.EDU (DEPRECATED:des3-cbc-sha1)
       3 SPH-WWW0$@NETID.WASHINGTON.EDU (DEPRECATED:arcfour-hmac)
       3 host/SPH-WWW0@NETID.WASHINGTON.EDU (aes256-cts-hmac-sha1-96)
       3 host/SPH-WWW0@NETID.WASHINGTON.EDU (aes128-cts-hmac-sha1-96)
       3 host/SPH-WWW0@NETID.WASHINGTON.EDU (DEPRECATED:des3-cbc-sha1)
       3 host/SPH-WWW0@NETID.WASHINGTON.EDU (DEPRECATED:arcfour-hmac)
       3 host/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (aes256-cts-hmac-sha1-96)
       3 host/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (aes128-cts-hmac-sha1-96)
       3 host/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (DEPRECATED:des3-cbc-sha1)
       3 host/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (DEPRECATED:arcfour-hmac)
       3 RestrictedKrbHost/SPH-WWW0@NETID.WASHINGTON.EDU (aes256-cts-hmac-sha1-96)
       3 RestrictedKrbHost/SPH-WWW0@NETID.WASHINGTON.EDU (aes128-cts-hmac-sha1-96)
       3 RestrictedKrbHost/SPH-WWW0@NETID.WASHINGTON.EDU (DEPRECATED:des3-cbc-sha1)
       3 RestrictedKrbHost/SPH-WWW0@NETID.WASHINGTON.EDU (DEPRECATED:arcfour-hmac)
       3 RestrictedKrbHost/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (aes256-cts-hmac-sha1-96)
       3 RestrictedKrbHost/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (aes128-cts-hmac-sha1-96)
       3 RestrictedKrbHost/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (DEPRECATED:des3-cbc-sha1)
       3 RestrictedKrbHost/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (DEPRECATED:arcfour-hmac)
       3 nfs/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (aes256-cts-hmac-sha1-96)
       3 nfs/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (aes128-cts-hmac-sha1-96)
       3 nfs/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (DEPRECATED:des3-cbc-sha1)
       3 nfs/sph-www0.hpc.sph.washington.edu@NETID.WASHINGTON.EDU (DEPRECATED:arcfour-hmac)
```

### configure automount

I made a copy of '/etc/auto.misc' and checked the file into RCS:
``` bash
cd /etc/
mkdir RCS
cp -p auto.misc auto.misc.release
ci -i auto.misc
co -l ./auto.misc
```

I didn't make any changes to the file at this time.

I made a copy of '/etc/auto.master' and checked the file into RCS:
``` bash
cp -p auto.master auto.master.release
ci -i auto.master
co -l auto.master
```

Then I edited the file and reviewed the updates:
``` bash
vi auto.master
cat auto.master

'cat' output:
```
/home  /etc/auto.home  --timeout=1200
/projects  /etc/auto.projects  --timeout=1200
```

I added/edited the automount files corresponding to the locations specified in the above 'auto.master' file as follows.

I edited auto.home:
``` bash
vi auto.home
cat auto.home
```

'cat' output:
```
users      -rw,nosuid,nodev,bg,hard,intr sph-infra0-s.hpc.sph.washington.edu:/hpcdemo/users
```

I set aside a copy:
``` bash
cp -p auto.home auto.home.orig
ci -i auto.home
co -l ./auto.home
```

I created an auto.projects file:
``` bash
vi auto.projects
cat auto.projects
```

'cat' output:
```
*      -rw,nosuid,nodev,bg,hard,intr sph-infra0-s.hpc.sph.washington.edu:/hpcdemo/projects/&
```

I set aside a copy:
``` bash
cp -p auto.projects auto.projects.orig
ci -i auto.projects
co -l ./auto.projects
```

I reloaded and restarted 'autofs':
``` bash
systemctl reload autofs
systemctl restart autofs
systemctl status autofs
```

'systemctl status' output:
```
    ● autofs.service - Automounts filesystems on demand
         Loaded: loaded (/usr/lib/systemd/system/autofs.service; enabled; preset: enabled)
         Active: active (running) since Mon 2024-09-09 11:32:20 PDT; 6s ago
           Docs: man:autofs(8)
        Process: 18540 ExecStart=/usr/sbin/automount $OPTIONS --pid-file /var/run/autofs.pid (code=exited, status=0/SUCCESS)
       Main PID: 18541 (automount)
          Tasks: 6 (limit: 9445)
         Memory: 1.5M (peak: 2.5M)
            CPU: 55ms
         CGroup: /system.slice/autofs.service
                 └─18541 /usr/sbin/automount --pid-file /var/run/autofs.pid

    Sep 09 11:32:20 sph-www0.hpc.sph.washington.edu systemd[1]: Starting autofs.service - Automounts filesystems on demand...
    Sep 09 11:32:20 sph-www0.hpc.sph.washington.edu (utomount)[18540]: autofs.service: Referenced but unset environment variable>
    Sep 09 11:32:20 sph-www0.hpc.sph.washington.edu systemd[1]: Started autofs.service - Automounts filesystems on demand.
```

### modify sshd config

With netid auth enabled, I proceeded to secure ssh as follows.

I changed to the ssh configuration directory, checked in an 'sshd_config' file revision, and edited the file, explicitly enabling admin and other selected group logins:
``` bash
cd /etc/ssh/
mkdir RCS
ci -i sshd_config
co -l sshd_config
vi sshd_config
rcsdiff sshd_config
```

'rcsdiff' output:
```
===================================================================
RCS file: RCS/sshd_config,v
retrieving revision 1.1
diff -r1.1 sshd_config
122a123,125
>
> # allow access only for members of certain groups
> AllowGroups root adm uw_sph_hpc_admins uw_sph_hpc_users
```

Note: SSH access for 'root' remains effectively disabled (unless/until public-key login is set up), by means of this default setting:
```
PermitRootLogin prohibit-password
```

I restarted sshd:
``` bash
systemctl restart ssh
```

### test auth and automount

I tested authentication and automount as follows.

I verified that user/group enumeration was working:
``` bash
cd
id rmoulton
```

'id' output:
```
uid=45068(rmoulton) gid=147849729(domain_users) groups=147849729(domain_users),1044389(uw_sph_hpc_users),1044502(uw_sph_hpc_admins)
```

In a separate ssh terminal, I logged on to the system with my own user account:
``` bash
ssh sph-www0.hpc.sph.washington.edu
```

output:
```
rmoulton@sph-www0.hpc.sph.washington.edu's password:
sph-www0.hpc.sph.washington.edu
------------------------
```

I listed the location of my auto-mounted home dir:
``` bash
pwd
```

output:
```
/home/users/rmoulton
```

I viewed homedir file system usage info:
``` bash
df -Th .
```

'df' output:
```
Filesystem                                         Type  Size  Used Avail Use% Mounted on
sph-infra0-s.hpc.sph.washington.edu:/hpcdemo/users nfs4  4.0T  1.4G  3.8T   1% /home/users
```

I viewed homedir contents:
``` bash
ls -al

output (partial):
```
total 148
drwx------ 10 rmoulton domain_users 4096 Aug 29 15:47 .
drwxr-xr-x  6 root     root         4096 Aug 28 15:58 ..
drwx------  3 rmoulton domain_users 4096 Aug 22 16:37 .apptainer
-rw-------  1 rmoulton domain_users 8391 Sep  5 16:17 .bash_history
-rw-rw----  1 rmoulton domain_users  220 Aug 12 15:37 .bash_logout
-rw-rw----  1 rmoulton domain_users 3771 Aug 12 15:37 .bashrc
drwx------  2 rmoulton domain_users 4096 Aug 12 15:37 .cache
drwx------  3 rmoulton domain_users 4096 Aug 28 16:56 .config
-rw-r--r--  1 rmoulton domain_users   20 Aug 13 16:41 .emacs
[...]
```

I logged out:
``` bash
exit
```

Note: As a member of the multiple allowed groups, I was permitted to log on.

I attempted to log on as a test user belonging to none of the permitted groups. The attempt failed as expected:
``` bash
ssh -l tan18 sph-www0.hpc.sph.washington.edu
```

'ssh' output:
```
tan18@sph-www0.hpc.sph.washington.edu's password:
Permission denied, please try again.
tan18@sph-www0.hpc.sph.washington.edu's password:
```

Knowing that password-entry attempts would continue to fail, I did not retry. I simply hit \[ctrl\]-\[c\] to cancel.

Back in the first ssh terminal, as root, I scanned the auth log and found the user-not-allowed message corresponding to the attempt:
``` bash
grep AllowGroups /var/log/auth.log
```

output:
```
2024-09-09T18:37:23.875906+00:00 sph-www0 sshd[18789]: User tan18 from 10.104.148.119 not allowed because none of user's groups are listed in AllowGroups
```

I logged on to the system with my sadm\_\* admin account:
``` bash
ssh -l sadm_rmoulton sph-www0.hpc.sph.washington.edu
```

output:
```
sadm_rmoulton@sph-www0.hpc.sph.washington.edu's password:
sph-www0.hpc.sph.washington.edu
------------------------
```

I verified that my sadm\_\* admin user account had sudo access:
``` bash
sudo tail -2 /var/log/auth.log
```

output:
```
[sudo] password for sadm_rmoulton:
2024-09-09T18:39:34.697830+00:00 sph-www0 sudo: sadm_rmoulton : TTY=pts/2 ; PWD=/home/users/sadm_rmoulton ; USER=root ; COMMAND=/usr/bin/tail -2 /var/log/auth.log
2024-09-09T18:39:34.700777+00:00 sph-www0 sudo: pam_unix(sudo:session): session opened for user root(uid=0) by sadm_rmoulton(uid=1171819)
```
I became root to proceed with subsequent steps:
``` bash
sudo -i
```

I returned to the first ssh terminal where I was still logged on as maint, logged off, then verified that I could still log on:
``` bash
ssh -l maint sph-www0.hpc.sph.washington.edu
```

output:
```
maint@sph-www0.hpc.sph.washington.edu's password:
sph-www0.hpc.sph.washington.edu
------------------------

Last login: Mon Sep  9 10:28:09 2024 from 10.104.148.119
Could not chdir to home directory /home/maint: No such file or directory
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

maint@sph-www0:/$ exit
logout
Connection to sph-www0.hpc.sph.washington.edu closed.
```

I logged off.

### install cron-apt

I installed and configured cron-apt as follows.

I installed the package:
``` bash
apt install -y cron-apt
```

I added desired mail-and-log-related settings to the config file:
``` bash
echo 'MAILON="always"' >> /etc/cron-apt/config
echo 'SYSLOGON="always"' >> /etc/cron-apt/config
cat /etc/cron-apt/config
```

'cat' output:
```
# Configuration for cron-apt. For further information about the possible
# configuration settings see /usr/share/doc/cron-apt/README.gz.

MAILON="always"
SYSLOGON="always"

I created an action-related config file:
``` bash
echo 'dist-upgrade -y -o APT::Get::Show-Upgraded=true' > /etc/cron-apt/action.d/7-dist-upgrade
cat /etc/cron-apt/action.d/7-dist-upgrade
```

'cat' output:
```
dist-upgrade -y -o APT::Get::Show-Upgraded=true
```

Normally, I would to set the cron-apt cron job to run on the first Sat of every month. In this case, as it may not be desirable to run automatic updates on a webserver system, I opted to disable it for now.
``` bash
cp /etc/cron.d/cron-apt /var/tmp/
vi /etc/cron.d/cron-apt
diff /var/tmp/cron-apt /etc/cron.d/cron-apt
```

'diff' output:
```
4,5c4,5
< # Every night at 4 o'clock.
< 0 4   * * *   root    test -x /usr/sbin/cron-apt && /usr/sbin/cron-apt
---
> ## Every night at 4 o'clock.
> ##0 4 * * *   root    test -x /usr/sbin/cron-apt && /usr/sbin/cron-apt
9a10,11
> # first Sat of month at 6am -- disabled for now
> #00 06 * * 6     root    [ $(date +\%d) -le 07 ] && test -x /usr/sbin/cron-apt && /usr/sbin/cron-apt
```

I did a manual test run.
``` bash
/usr/bin/test -x /usr/sbin/cron-apt
/usr/sbin/cron-apt
```

The test run took a minute or so and completed silently. An email message was delivered promptly as expected.

### enable public key auth

For password-less root access from the infrastructure servers, I enabled public-key auth as follows.

On the infrastructure servers, I viewed public keys:

sph-infra0:
``` bash
cat .ssh/id_ecdsa.pub
```

output:
```
ecdsa-sha2-nistp521 AAAAE2VjZHNhLXNoYTItbmlzdHA1MjEAAAAIbmlzdHA1MjEAAACFBAAT5gVuCHoqe8ABpmPXA6F8Pqx6ypKGm23YY10tFCL58sLyMzDnnveJpfrS0i82RVO8V1y0rUdQmQGvu4soVX1aaQGTvA5u/DVXwrARdZ0BbS/BSwPS078Kfn1d3rQfBbhicX6yYZy6MJe/1yebXspeiPr9b89f2X4NK9z3y9mhUhmaHQ== root@sph-infra0.hpc.sph.washington.edu
```

On this system, I added the keys to the authorized_keys file:
``` bash
vi .ssh/authorized_keys
tail -1 .ssh/authorized_keys
```

'tail' output:
```
ecdsa-sha2-nistp521 AAAAE2VjZHNhLXNoYTItbmlzdHA1MjEAAAAIbmlzdHA1MjEAAACFBAAT5gVuCHoqe8ABpmPXA6F8Pqx6ypKGm23YY10tFCL58sLyMzDnnveJpfrS0i82RVO8V1y0rUdQmQGvu4soVX1aaQGTvA5u/DVXwrARdZ0BbS/BSwPS078Kfn1d3rQfBbhicX6yYZy6MJe/1yebXspeiPr9b89f2X4NK9z3y9mhUhmaHQ== root@sph-infra0.hpc.sph.washington.edu
```

From the infrastructure servers, I verified that public key authentication is working (a password isn't required).

From sph-infra0, for example:
``` bash
ssh sph-www0 ls -al
```

output:
```
Warning: Permanently added the ECDSA host key for IP address '10.171.246.243' to the list of known hosts.
total 48
drwx------  4 root root  4096 Sep  9 12:55 .
drwxr-xr-x 24 root root  4096 Sep  9 12:34 ..
-rw-------  1 root root  4431 Sep  9 12:34 .bash_history
-rw-r--r--  1 root root  3106 Apr 22 06:04 .bashrc
drwx------  2 root root  4096 Sep  9 12:45 .cache
-rw-------  1 root root    20 Sep  9 11:32 .lesshst
-rw-r--r--  1 root root   161 Apr 22 06:04 .profile
drwx------  2 root root  4096 Sep  9 12:42 .ssh
-rw-------  1 root root 11609 Sep  9 12:55 .viminfo
```

### enable config-file backups