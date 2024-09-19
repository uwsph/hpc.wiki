-   [Hardware information](#hardware-information){#toc-hardware-information}
-   [Problem](#problem){#toc-problem}
-   [Solution](#solution){#toc-solution}
-   [Notes](#notes){#toc-notes}
-   [Steps taken](#steps-taken){#toc-steps-taken}
    -   [create DNS records](#create-dns-records){#toc-create-dns-records}
    -   [configure firewall](#configure-firewall){#toc-configure-firewall}
    -   [obtain installation media](#obtain-installation-media){#toc-obtain-installation-media}
    -   [add xauth cookie](#add-xauth-cookie){#toc-add-xauth-cookie}
    -   [select bridges](#select-bridges){#toc-select-bridges}
    -   [configure virtual machine](#configure-virtual-machine){#toc-configure-virtual-machine}
    -   [proceed with initial Ubuntu setup](#proceed-with-initial-ubuntu-setup){#toc-proceed-with-initial-ubuntu-setup}
    -   [enable firewall](#enable-firewall){#toc-enable-firewall}
    -   [enable root](#enable-root){#toc-enable-root}
    -   [set fqdn](#set-fqdn){#toc-set-fqdn}
    -   [update network interface config](#update-network-interface-config){#toc-update-network-interface-config}
    -   [update system](#update-system){#toc-update-system}
    -   [install system utilities](#install-system-utilities){#toc-install-system-utilities}
    -   [configure fail2ban](#configure-fail2ban){#toc-configure-fail2ban}
    -   [configure time sync](#configure-time-sync){#toc-configure-time-sync}
    -   [set up postfix](#set-up-postfix){#toc-set-up-postfix}
    -   [set scratch dir perms](#set-scratch-dir-perms){#toc-set-scratch-dir-perms}
    -   [modify motd](#modify-motd){#toc-modify-motd}
    -   [configure rsyslog](#configure-rsyslog){#toc-configure-rsyslog}
    -   [install splunkforwarder](#install-splunkforwarder){#toc-install-splunkforwarder}
    -   [join netid domain](#join-netid-domain){#toc-join-netid-domain}
    -   [configure automount](#configure-automount){#toc-configure-automount}
    -   [modify sshd config](#modify-sshd-config){#toc-modify-sshd-config}
    -   [test auth and automount](#test-auth-and-automount){#toc-test-auth-and-automount}
    -   [install cron-apt](#install-cron-apt){#toc-install-cron-apt}
    -   [enable public key auth](#enable-public-key-auth){#toc-enable-public-key-auth}
    -   [enable config-file backups](#enable-config-file-backups){#toc-enable-config-file-backups}
    -   [install apache](#install-apache){#toc-install-apache}
    -   [install mariaDB](#install-mariadb){#toc-install-mariadb}
    -   [install php](#install-php){#toc-install-php}

[Rmoulton](User:Rmoulton "wikilink")
([talk](User_talk:Rmoulton "wikilink")) 10:47, 19 September 2024 (PDT)

## Hardware information

\- n/a

## Problem

An Ubuntu VM is needed to serve as an Apache webserver host.

## Solution

Install Ubuntu 24.04 LTS Server

## Notes

Among other references, installation and configuration steps are based on:

[Ubuntu-24.04.sph-infra0](Ubuntu-24.04.sph-infra0 "wikilink")

## Steps taken

### create DNS records

I logged on to the UW IT "DNS Resources" site ...

<https://networks.uw.edu/networks/dns>

... and navigated to the SPH HPC "public" (UW IT managed, reachable via Husky OnNet - Department VPN service) subnet, 10.171.246.128/25:

<https://networks.uw.edu/networks/dns/subnet/owner/uw/network/10.171.246.128/25>

I identified an available/unassigned public IP address (10.171.246.243).

Then for "private" (non-routed) storage and compute IP address assignments, I navigated to the SPH-managed subnet, 10.66.48.0/20:

<https://networks.uw.edu/networks/dns/subnet/owner/uw/network/10.66.48.0/20>

Note: For use on Biostat and SPH systems, this 4096-address UW-allocated subnet range is privately utilized as two /21 (2048-address) ranges:
```text
10.66.48.0/21
10.66.56.0/21
```

I verified that corresponding \*.243 IP addresses were available, then I proceeded to create three pairs of public A and PTR records:
```text
Public network: sph-www0.hpc.sph.washington.edu - 10.171.246.243
Storage (aka "NFS") network: sph-sss0-s.hpc.sph.washington.edu - 10.66.54.243
Compute (aka "cluster") network: sph-www0-c.hpc.sph.washington.edu - 10.66.62.243
```

After waiting a few minutes for the records to propagate, I verified.

Forward lookup (output omitted):
```bash
nslookup sph-www0.hpc.sph.washington.edu dns1.s.uw.edu
nslookup sph-www0-s.hpc.sph.washington.edu dns1.s.uw.edu
nslookup sph-www0-c.hpc.sph.washington.edu dns1.s.uw.edu
```

Reverse lookup (output omitted):
```bash
nslookup 10.171.246.243 dns1.s.uw.edu
nslookup 10.66.54.243 dns1.s.uw.edu
nslookup 10.66.62.243 dns1.s.uw.edu
```

### configure firewall

On the appropriate firewall, I added a virtual IP and NAT entry:

\- n/a -- UW Managed Firewall service will be used in this case -

### obtain installation media

Previously, from the Ubuntu download site ...

<https://ubuntu.com/download/server>

... the Ubuntu Server live ISO image file was downloaded:
```text
ubuntu-24.04.1-live-server-amd64.iso
```

It has been saved to an installation media storage directory on the hypervisor:
```text
sph-infra0:/var/os-ISOs/
```

### add xauth cookie

I logged on to the hypervisor system as my admin user:

Note: X forwarding must be enabled (with '-Y' option) in order to use the graphical virtual-machine utility in an upcoming step (VM configuration).
```bash
ssh -Y -l sadm_rmoulton sph-www0.hpc.sph.washington.edu
```

I identified my newly-generated X authorization cookie (last one in the
list) for the system:
```bash
xauth list | tail -1
```

output:
```text
sph-infra0.hpc.sph.washington.edu/unix:10  MIT-MAGIC-COOKIE-1  faa23f11ec41dc482e18c81d9aeaf7fa
```

I switched to root and added the cookie:
```bash
sudo -i

xauth add sph-infra0.hpc.sph.washington.edu/unix:10  MIT-MAGIC-COOKIE-1  faa23f11ec41dc482e18c81d9aeaf7fa
```

### select bridges

The system needs two virtual network interfaces -- the first for an IP address on the 'public' subnet, the second for IPs on the 'storage' and 'compute' subnets. This hypervisor provides a single bridge -- br0 and br1, respectively -- for each subnet.

Reference:
[Ubuntu-24.04.sph-infra0#configure_bridges](Ubuntu-24.04.sph-infra0#configure_bridges "wikilink")

I viewed current bridge assignments:
```bash
grep "source bridge" /etc/libvirt/qemu/*.xml
```

output:
```text
grep: /etc/libvirt/qemu/*.xml: No such file or directory
```
Note: On this new hypervisor system no VMs have been created yet.

For this system, I will assign:
```text
public: br0
storage/compute: br1
```

### configure virtual machine

I launched the graphical virtual-machine utility:
```bash
virt-manager &
```

In the graphical "Virtual Machine Manager" window, with "localhost (QEMU)" selected, I clicked
```text
[Create a new virtual machine]
```

In the subsequent windows, I entered the following settings:

In the "Create a new virtual machine Step 1 of 5" window
```text
[x] Local install media (ISO image or CDROM)
```

I clicked
```text
[Forward]
```

In the "Create a new virtual machine Step 2 of 5" window
```text
Choose ISO or CDROM install media: /var/os-ISOs/ubuntu-24.04.1-live-server-amd64.iso
[x] Automatically detect operating system based on install media
Choose the operating system you are installing: Ubuntu 24.04 LTS
```

I clicked
```text
[Forward]
```

In the "Create a new virtual machine Step 3 of 5" window
```text
Memory (RAM): 8192 MB
CPUs: 2
```

I clicked
```text
[Forward]
```

In the "Create a new virtual machine Step 4 of 5" window
```text
[x] Enable storage for this virtual machine
[x] Select or create custom storage:
```

I clicked
```text
[Manage...]
```

In the pop-up locate-or-create storage window, in the left-hand panel I selected ...
```text
guest_images
```

... then in the right-hand panel in order to create a new volume I clicked the plus-symbol icon:
```text
[+]
```

In the resulting create-storage-volume pop-up window, I entered ...
```text
Name: sph-www0
Format: qcow2
Capacity: 100.0 GiB
[x] Allocate entire volume now
```

... and clicked
```text
[Finish]
```

Back at the locate-or-create-storage window, with sph-www0.qcow2 auto-selected, I clicked
```text
[Choose Volume]
```

Back at the create-new-vm window, I clicked
```text
[Forward]
```
In the "Create a new virtual machine Step 5 of 5" window, a summary of installation settings was displayed, including an automatically-generated name:
```text
Name: ubuntu24.04
OS: Ubuntu 24.04
Install: Local CDROM/ISO
Memory: 8192 MiB
CPUs: 2
Storage: 100.0 GiB /guest_images/sph-www0.qcow2
```

I changed the name:
```text
Name: sph-www0
```

I selected ...
```text
[x] Customize configuration before install
```

... and in the "Network selection" section, from the drop-down network device list, I selected:
```text
Virtual network 'br0' : Bridge network
```

I clicked
```text
[Finish]
```

In the subsequent "sph-www0 on QEMU/KVM" window, below the left-hand panel, I clicked
```text
[Add Hardware]
```

in the left-hand menu I selected
```text
Network
```

in the right-hand window
```text
Network source: Virtual network 'br1' : Bridge network
MAC address: \[x\] 52:54:00:98:2e:1e
Device model: virtio
```

I clicked ...
```text
[Finish]
```

... then in the left-hand panel, I selected "Boot Options". In the right-hand panel, I selected:
```text
[x] Start virtual machine on host boot up
```

I clicked
```text
[Apply]
```

I clicked
```text
[Begin Installation]
```

### proceed with initial Ubuntu setup

The interactive Ubuntu Server installation utility loaded. I entered settings as follows.

#### language

At the Language screen, I selected ...
```text
English
```

... and hit
```text
[Enter]
```

At the Keyboard screen, I left the default settings unchanged:
```text
Layout: English (US)
Variant: English (US)
```

I tabbed to move to the bottom of the screen and select
...
```text
[Done]
```

... then I hit
```text
[Enter]
```

#### type

At the type-of-installation screen, I selected ...
```text
Ubuntu Server
```

I tabbed to move to the bottom of the screen and select ...
```text
[Done]
```

... then I hit
```text
[Enter]
```

#### network connections

At the network connections screen, I tabbed to select ...
```text
[enp1s0]
```

... and hit
```text
[Enter]
```

In the drop-down menu, I selected ...
```text
Edit IPv4
```

... and hit
```text
[enter]
```

In the Method drop-down menu, I selected ...
```text
Manual
```

... then I entered:
```text
Subnet: 10.171.246.128/25
Address: 10.171.246.243
Gateway: 10.171.246.129
Name Servers: 128.95.120.1, 128.95.112.1
Search Domains: hpc.sph.washington.edu, sph.washington.edu
```

I tabbed to select ...
```text
[Save]
```

... and hit
```text
[Enter]
```

Back at the network connections screen, I tabbed to select ...
```text
[enp2s0]
```

... and hit
```text
[Enter]
```

In the drop-down menu, I selected ...
```text
Edit IPv4
```

... and hit
```text
[enter]
```

In the Method drop-down menu, I selected ...
```text
Manual
```

... then I entered:
```text
Subnet: 10.66.48.0/21
Address: 10.66.54.243
Gateway: <blank>
Name Servers: <blank>
Search Domains: <blank>
```

I tabbed to select ...
```text
[Save]
```

... and hit
```text
[Enter]
```

Upon completion I tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

Note: Later, a second IP address (for the compute subnet) will be assigned to the latter interface.

#### internet settings

At the Proxy screen, I simply tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

At the Ubuntu archive mirror screen, I simply tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

At the "Installer update available" screen, I simply tabbed to select ...
```text
[Continue without updating]
```text

... and hit
```text
[Enter]
```

#### storage config

At the storage configuration screen, I tabbed down to ...
```text
[ ] Custom storage layout
```

... and hit \[space\] to enable it:
```text
[x] Custom storage layout
```

Note: Doing so effectively disables the default guided-storage option.

Then I tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

At the subsequent screen, I proceeded to create partitions as follows.

In the AVAILABLE DEVICES section, a single device was listed:
```text
[ /dev/vda local disk 100.000G > ]
```

Under that device, I selected ...
```text
[free space 99.998G >]
```

... and hit
```text
[Enter]
```

In the resulting drop-down menu, I selected ...
```text
[ Add GPT Partition > ]
```

... and hit
```text
[Enter]
```

At the add-gpt-partition pop-up window, I specified the desired size ...

Note that this will be used for the boot partition.
```text
Size: 1G
```

... and in the Format drop-down menu, I selected:
```text
Format: [ Leave unformatted ]
```

Then I tabbed to select ...
```text
[ Create ]
```

... and hit
```text
[Enter]
```text

Back at the main storage-configuration screen, I returned to the same device, selected 'free space' again, and hit
```text
[Enter]
```

In the resulting drop-down menu, I selected the GPT option again ...
```text
[ Add GPT Partition > ]
```

... and hit
```text
[Enter]
```

In the add-gpt-partition pop-up window, in order to create a 'root' partition, I entered ...
```text
Size: 10G
Format: ext4
Mount: /
```

... then I tabbed to select ...
```text
[ Create ]
```

... and hit
```text
[Enter]
```

Back at the main storage-configuration screen, I repeated this add-partition step several times, in order to create other desired
partitions:
```text
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /usr
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /usr/local
------------------------------------------------------------------------
Size: 10G
Format: ext4
Mount: /var/log
------------------------------------------------------------------------
Size: 8G
Format: swap
Mount: <blank>
------------------------------------------------------------------------
Size: <unspecified>
Format: ext4
Mount: /var
------------------------------------------------------------------------
```

Note that for the final partition (var), I left partition size unspecified (in order to use all remaining space).

Back at the main storage-configuration screen, I reviewed the resulting configuration:

     -------------------------------------------------------------------------------------
     |                                                                                   |
     | Storage configuration                                                             |
     |                                                                                   |
     | FILE SYSTEM SUMMARY                                                               |
     |                                                                                   |
     |   MOUNT POINT   SIZE    TYPE       DEVICE TYPE                                    |
     | [ /            10.000G  new  ext4  new GPT partition > ]                          |
     | [ /usr         10.000G  new  ext4  new GPT partition > ]                          |
     | [ /usr/local   10.000G  new  ext4  new GPT partition > ]                          |
     | [ /var         50.997G  new  ext4  new GPT partition > ]                          |
     | [ /var/log     10.000G  new  ext4  new GPT partition > ]                          |
     | [ SWAP          8.000G  new  swap  new GPT partition > ]                          |
     |                                                                                   |
     | AVAILABLE DEVICES                                                                 |
     |                                                                                   |
     |   DEVICE                     TYPE                                        SIZE     |
     | [ /dev/vda                   local disk                               100.00G > ] |
     |   partition 2  new, unused                                              1.000G >  |
     |                                                                                   |
     | [ Create software RAID (md) > ]                                                   |
     | [ Create volume group (LVM) > ]                                                   |
     |                                                                                   |
     | USED DEVICES                                                                      |
     |                                                                                   |
     |  DEVICE                                               TYPE               SIZE     |
     | [ /dev/vda                                            local disk     100.000G > ] |
     |   partition 1   new, bios_grub                                         1.000M >   |
     |   partition 3   new, to be formatted as ext4, mounted at /            10.000G >   |
     |   partition 4   new, to be formatted as ext4, mounted at /usr         10.000G >   |
     |   partition 5   new, to be formatted as ext4, mounted at /usr/local   10.000G >   |
     |   partition 6   new, to be formatted as ext4, mounted at /var/log     10.000G >   |
     |   partition 7   new, to be formatted as swap                           8.000G >   |
     |   partition 8   new, to be formatted as ext4, mounted at /var         50.997G >   |
     |                                                                                   |
     |     [ Done ]                                                                      |
     |     [ Reset ]                                                                     |
     |     [ Back ]                                                                      |
     -------------------------------------------------------------------------------------

Satisfied with the storage configuration, I tabbed to select ...
```text
[Done]
```
... and hit
```text
[Enter]
```

At the confirmation pop-up window, I tabbed to select ...
```text
[Continue]
```

... and hit
[Enter]
```

#### profile

At the server Profile screen, I entered:
```text
Your name: maint
Your server's name: sph-login0
Pick a username: maint
Choose a password: <-sph-hpc-root-password->
Confirm your password: <-sph-hpc-root-password->
```

Upon completion, I tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

#### ubuntu pro

At the upgrade-to-ubuntu-pro screen, I left the default setting selected ...
```text
[ ] Enable Ubuntu Pro
[x] Skip for now
```

... and simply tabbed to select ...
```text
[Continue]
```

... and hit
```text
[Enter]
```

#### ssh

At the ssh setup screen, I arrowed down to ...
```text
[ ] Install OpenSSH server
```

... and hit \[space\] to enable it:
```text
[x] Install OpenSSH server
```

Then I tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

#### snaps

At the Snaps (application-and-dependency bundles) screen, I simply tabbed to select ...
```text
[Done]
```

... and hit
```text
[Enter]
```

Installation proceeded.

Ultimately, installation took about fifteen minutes.

Upon successful completion, I tabbed to select ...
```text
[Reboot Now]
```

... and hit
```text
[Enter]
```

The system rebooted.

Once the reboot process completed, at the console I logged on as user 'maint' and verified that I could reach sites on the "public" network:
```bash
ping -c1 google.com`
```

'ping' output (example):
```text
PING google.com (142.251.33.110) 56(84) bytes of data.
64 bytes from sea30s10-in-f14.1e100.net (142.251.33.110): icmp_seq=1 ttl=57 time=1.20 ms
--- google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.199/1.199/1.199/0.000 ms
```

Then I logged off, closed Virtual Machine Manager, and opened an SSH terminal in order to proceed with remaining setup steps.

### enable firewall

In the ssh terminal, I logged back on as user 'maint' ...
```bash
ssh -l maint sph-www0.hpc.sph.washington.edu`
```

... then I started a root shell:
```bash
sudo -i
```

I edited the ufw (Uncomplicated Firewall) configuration file:
```bash
cp -p /etc/default/ufw /var/tmp/
vi /etc/default/ufw
diff /var/tmp/ufw /etc/default/ufw
```

'diff' output:
```text
7c7
< IPV6=yes
---
> IPV6=no
```

I set ufw to allow ssh traffic ...
```bash
ufw allow ssh/tcp
```

... then I enabled and started the firewall:
```bash
systemctl enable --now ufw
ufw enable
ufw status
```

'ufw status' output:
```text
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
```

### enable root

I enabled the root account by setting its password:
```bash
passwd root
```

Note that SSH login for root is disabled by default:
```bash
grep #PermitRootLogin /etc/ssh/sshd_config`
```

output:
```text
#PermitRootLogin prohibit-password`
```

### set fqdn

I set the fully-qualified domain name:
```bash
hostnamectl set-hostname sph-www0.hpc.sph.washington.edu
hostname -f
```

'hostname' output:
```text
sph-www0.hpc.sph.washington.edu
```

### update network interface config

I edited the netplan file to assign a second IP address (compute) to one
of the interfaces:
```bash
cp -p /etc/netplan/50-cloud-init.yaml /var/tmp/
vi /etc/netplan/50-cloud-init.yaml
cat /etc/netplan/50-cloud-init.yaml
```

'cat' output:
```yaml
    network:
        ethernets:
            enp1s0:
                addresses:
                - 10.171.246.243/25
                nameservers:
                    addresses:
                    - 128.95.120.1
                    - 128.95.112.1
                    search:
                    - hpc.sph.washington.edu
                    - sph.washington.edu
                routes:
                -   to: default
                    via: 10.171.246.129
            enp2s0:
                addresses:
                - 10.66.54.243/21
                - 10.66.62.243/21
                nameservers:
                    addresses: []
                    search: []
        version: 2
```

I applied the change:

    netplan apply

    ip a

'ip' output:

    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host noprefixroute
           valid_lft forever preferred_lft forever
    2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
        link/ether 52:54:00:61:d4:7d brd ff:ff:ff:ff:ff:ff
        inet 10.171.246.243/25 brd 10.171.246.255 scope global enp1s0
           valid_lft forever preferred_lft forever
        inet6 fe80::5054:ff:fe61:d47d/64 scope link
           valid_lft forever preferred_lft forever
    3: enp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
        link/ether 52:54:00:98:2e:1e brd ff:ff:ff:ff:ff:ff
        inet 10.66.54.243/21 brd 10.66.55.255 scope global enp2s0
           valid_lft forever preferred_lft forever
        inet 10.66.62.243/21 brd 10.66.63.255 scope global enp2s0
           valid_lft forever preferred_lft forever
        inet6 fe80::5054:ff:fe98:2e1e/64 scope link
           valid_lft forever preferred_lft forever

I verified that DNS name resolution was working ...

`host sph-login0-c`

output:

`sph-login0-c.hpc.sph.washington.edu has address 10.66.62.240`

... and verified that the host was reachable at that 'compute' IP
address:

`ping -c1 sph-login0-c`

output:

    PING sph-login0-c.hpc.sph.washington.edu (10.66.62.240) 56(84) bytes of data.
    64 bytes from sph-login0-c.hpc.sph.washington.edu (10.66.62.240): icmp_seq=1 ttl=64 time=0.707 ms
    --- sph-login0-c.hpc.sph.washington.edu ping statistics ---
    1 packets transmitted, 1 received, 0% packet loss, time 0ms
    rtt min/avg/max/mdev = 0.707/0.707/0.707/0.000 ms

### update system

I updated the system as follows.

I ran 'apt update' ...

    apt update
    < output snipped >

... then I ran 'apt upgrade':

`apt -y upgrade` `< output snipped >`

Upon completion I rebooted the system:

    reboot

### install system utilities

After the reboot, I logged back on and became root again ...

`sudo -i`

... and installed additional packages.

    apt -y install vim wget lm-sensors smartmontools xauth xterm \
    adwaita-icon-theme-full ldap-utils tree mailutils net-tools \
    logwatch unzip tcsh traceroute whois nfs-common cifs-utils \
    links autofs rcs acct chrony rename fail2ban
    < output snipped >

For the 'postfix' package (a 'mailutils' dependency), an interactive
package-configuration utility was automatically launched.

At postfix-configuration screen I arrowed down to select ...

No configuration

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

The interactive installation utility closed and package installation
proceeded to completion.

### configure fail2ban

I configured fail2ban as follows.

I noted that one jail was enabled by default:

`fail2ban-client status`

output:

    Status
    |- Number of jail:  1
    `- Jail list:   sshd

Note: The sshd jail is enabled by means of the defaults-debian
configuration file in the jail.d directory:

`cat jail.d/defaults-debian.conf`

'cat' output:

    [sshd]
    enabled = true

I created a 'jail.local' configuration file, based on the jail.conf
file, but with blank lines and commented-out lines stripped:

    cd /etc/fail2ban/
    egrep -v '^\s*(#|$)' jail.conf > jail.local

After setting aside a copy, I edited the file and viewed the changes:

    cp -p jail.local /var/tmp/

    vi jail.local

    diff /var/tmp/jail.local jail.local

'diff' output:

    16c16,17
    < sender = root@<fq-hostname>
    ---
    > sender = biosys@uw.edu
    > sendername = "Fail2Ban sph-www0"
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

I restarted fail2ban and verified the configuration:

    cd

    systemctl restart fail2ban

    fail2ban-client status

'fail2ban-client' output:

    Status
    |- Number of jail:  1
    `- Jail list:   sshd

I viewed sshd jail status:

`fail2ban-client status sshd`

output:

    Status for the jail: sshd
    |- Filter
    |  |- Currently failed: 0
    |  |- Total failed: 0
    |  `- File list:    /var/log/auth.log
    `- Actions
       |- Currently banned: 0
       |- Total banned: 0
       `- Banned IP list:

Note: Additional jails may be enabled later.

### configure time sync

I updated the timezone:

    timedatectl set-timezone America/Los_Angeles

    timedatectl status

output:

                   Local time: Fri 2024-09-06 16:03:33 PDT
               Universal time: Fri 2024-09-06 23:03:33 UTC
                     RTC time: Fri 2024-09-06 23:03:33
                    Time zone: America/Los_Angeles (PDT, -0700)
    System clock synchronized: yes
                  NTP service: active
              RTC in local TZ: no

The network time protocol daemon 'chrony' was installed previously. I
viewed its explicitly-set configuration options, for the record:

`egrep -v '^\s*(#|$)' /etc/chrony/chrony.conf`

output:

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

### set up postfix

With Postfix installed (in a previous step), I re-ran the
package-configuration utility:

`dpkg-reconfigure postfix` `< output snipped >`

At the configuration-type screen I arrowed down to select ...

Internet Site

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I left the fully-qualified host name unchanged:

System mail name: sph-www0.hpc.sph.washington.edu

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I entered the root mail alias:

Root and postmaster mail recipient: bstatsys@uw.edu

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I noted that default accept-for-delivery
destinations were automatically set:

Other domains to accept mail for (blank for none):

\$myhostname, sph-infra0.hpc.sph.washington.edu,
localhost.hpc.sph.washington.edu, , localhost

I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I noted that force-synchronous-updates was disabled
by default:

Force synchronous updates on mail queue?

Yes

\[No\]

I hit \[Enter\]

At the next screen, I noted that default network blocks were
automatically set:

Local networks: 127.0.0.0/8 \[::ffff:127.0.0.0\]/104 \[::1\]/128

I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I noted that default mailbox size was automatically
set to 'no limit':

Mailbox size limit: 0

I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I noted that the address extension character was set
to '+':

Local address extension character: +

In order to disable address extensions I deleted the '+' symbol.

Then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the next screen, I noted that all network protocols were enabled by
default:

Internet protocols to use:

\[all\]

ipv6

ipv4

I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At this point, the interactive package-configuration utility closed, and
configuration completed.

I updated /etc/aliases ...

    cd /etc/

    cp -p aliases aliases.release

    vi aliases

    cat aliases

'cat' output:

    # See man 5 aliases for format
    postmaster:    root
    servermon-notify:    root
    root:    bstatsys@uw.edu

I reinitialized the alias database:

`newaliases`

I enabled SASL-secured mail relay as follows.

    cd /etc/postfix/

    cp -p main.cf main.cf.release

    vi main.cf

    diff main.cf.release main.cf

'diff' output:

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

    vi /etc/postfix/sasl_passwd

    cat /etc/postfix/sasl_passwd

'cat' output:

    [smtp.washington.edu] biostatsmtp:<-actual pw from keepass->

I adjusted the password file permissions:

`chmod 0600 /etc/postfix/sasl_passwd`

I created a postfix lookup table:

`postmap /etc/postfix/sasl_passwd`

I checked postfix file/directory ownership and permissions:

    cd

    postfix check
    < no output >

I restarted postfix and checked its status:

    systemctl restart postfix

    systemctl status postfix

'systemctl status' output:

    ● postfix.service - Postfix Mail Transport Agent
         Loaded: loaded (/usr/lib/systemd/system/postfix.service; enabled; preset: enabled)
         Active: active (exited) since Mon 2024-09-09 09:45:23 PDT; 17ms ago
           Docs: man:postfix(1)
        Process: 16109 ExecStart=/bin/true (code=exited, status=0/SUCCESS)
       Main PID: 16109 (code=exited, status=0/SUCCESS)
            CPU: 5ms

    Sep 09 09:45:23 sph-www0.hpc.sph.washington.edu systemd[1]: Starting postfix.service - Postfix Mail Transport Agent...
    Sep 09 09:45:23 sph-www0.hpc.sph.washington.edu systemd[1]: Finished postfix.service - Postfix Mail Transport Agent.

I tested mail delivery:

    hostname=`hostname`
    echo "test" | mail -s "test e-mail on $hostname" root

The message was delivered as expected.

### set scratch dir perms

\- n/a -- this system doesn't have a scratch directory -

For the scratch directory, I set sticky-bit permissions:

    cd

    chmod 1777 /scratch

    ls -ld /scratch

'ls' output:

### modify motd

I created a message-of-the-day file:

    cd

    hostname >> /etc/motd
    echo "------------------------" >> /etc/motd

    cat /etc/motd

'cat' output:

    sph-www0.hpc.sph.washington.edu
    ------------------------

Then I disabled the dynamic motd as follows.

Reference:
<https://raymii.org/s/tutorials/Disable_dynamic_motd_and_motd_news_spam_on_Ubuntu_18.04.html#toc_4>

I made a copy of the sshd pluggable-auth-module file:

`cp -p /etc/pam.d/sshd /var/tmp/`

I edited the original and reviewed the changes:

    vi /etc/pam.d/sshd

    diff /var/tmp/sshd /etc/pam.d/sshd

'diff' output:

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

Note: I also disabled the mailbox-status message (by commenting out the
pam_mail.so directive).

To verify, I did a new login:

    ssh -l maint sph-www0.hpc.sph.washington.edu

'ssh' output:

    maint@sph-www0.hpc.sph.washington.edu's password:
    sph-www0.hpc.sph.washington.edu
    ------------------------
    Last login: Mon Sep  9 09:31:59 2024 from 10.104.148.119

I logged out.

`exit`

### configure rsyslog

Rsyslog daemon was installed and automatically enabled previously. I
updated its configuration in order to disable the daily email reports.

    cp -p /etc/cron.daily/00logwatch /var/tmp/
    vi /etc/cron.daily/00logwatch
    diff /var/tmp/00logwatch /etc/cron.daily/00logwatch

'diff' output:

     7c7
    < /usr/sbin/logwatch --output mail
    ---
    > /usr/sbin/logwatch --output file --filename /tmp/logwatch

(It's likely that log events will be redirected/monitored in some other
manner.)

### install splunkforwarder

\- n/a -- an alternative log-aggregating solution will likely be
utilized in this case -

### join netid domain

I joined the system to the netid domain as follows.

#### pre-create account

I logged on to a Windows admin server (biostat-vienna) with my sadm
account, launched an administrative powershell session, and pre-created
the netid account and desired SPNs:

    import-module activedirectory

    C:\bite\New-UWWIComputer -computerName "sph-www0" -path "OU=hpc,OU=sph,OU=Delegated,DC=netid,dc=washington,dc=edu"

    setspn -S HOST/sph-www0.hpc.sph.washington.edu sph-www0

    setspn -S nfs/sph-www0.hpc.sph.washington.edu sph-www0

    setspn -l sph-www0

    exit

powershell input and output:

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

#### install auth packages

I installed required packages:

    apt -y install realmd libnss-sss libpam-sss sssd sssd-tools \
    adcli samba-common-bin oddjob oddjob-mkhomedir packagekit krb5-user
    < output snipped >

In the course of installation, an interactive package-configuration
utility was automatically launched.

At the domain-realm screen, I left the default setting unchanged (for
the moment) ...

Default Kerberos version 5 realm: HPC.SPH.WASHINGTON.EDU

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the kerberos-server screen, I left the default setting blank (for the
moment) ...

Kerberos servers for your realm: \< blank \>

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

At the admin-server screen, I left the default setting blank (for the
moment) ...

Administrative server for your Kerberos realm: \< blank \>

... then I tabbed to the bottom of the screen to select ...

\[Ok\]

... and hit \[Enter\]

The interactive installation utility closed and package installation
proceeded to completion.

#### create domain users group

In netid domain 'Domain Users' is set as all users' primary group, but
sssd is unable to enumerate members of that group, so a corresponding
local group with the same gidNumber needs to be created. I created the
group:

    addgroup --gid 147849729 domain_users

    getent group 147849729

'getent' output:

`domain_users:x:147849729:`

#### join domain

I proceeded to join the netid domain as follows.

I verified that the domain could be found:

`realm discover netid.washington.edu`

output:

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

Using my sadm\_ account, I joined the domain, entering the appropriate
password at the prompt:

    realm join -U sadm_rmoulton netid.washington.edu

I verified that the domain was joined successfully, noting the line ...

configured: kerberos-member

... in the command output:

`realm discover netid.washington.edu`

output:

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

#### adjust sssd config

I updated the sssd configuration as follows.

    cd /etc/sssd/

    cp -p sssd.conf sssd.conf.orig

    vi sssd.conf

    cat sssd.conf

'cat' output:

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

I stopped and disabled various SSSD services:

Reference:<https://lists.fedorahosted.org/archives/list/sssd-users@lists.fedorahosted.org/thread/LVYKVL6KNBOQ6O2MKTBCQSSRQATLWPYT/>

```{=html}
<!-- -->
```
    systemctl stop sssd-pac.socket
    systemctl stop sssd-nss.socket
    systemctl stop sssd-pam.socket
    systemctl stop sssd-pam-priv.socket
    systemctl disable sssd-pac.socket
    systemctl disable sssd-nss.socket
    systemctl disable sssd-pam.socket
    systemctl disable sssd-pam-priv.socket

I restarted sssd:

`systemctl restart sssd`

```{=html}
</pre>
```
#### adjust kerberos config

I updated the kerberos configuration as follows.

    cd /etc/

    cp -p krb5.conf krb5.conf.netid-join.orig

    vi krb5.conf

    cat krb5.conf

'cat' output:

    [libdefaults]
    default_realm = NETID.WASHINGTON.EDU
    dns_lookup_realm = false
    dns_lookup_kdc = true
    rdns = false

#### enable sudo access

For sadm\_\* admin accounts, I enabled sudo access as follows.

As root, I set the default editor to 'vim' ...

`update-alternatives --config editor`

input/output:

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

... then I created a sadm_sudo sudoers config file:

    visudo /etc/sudoers.d/sadm_sudo

    cat /etc/sudoers.d/sadm_sudo

'cat' output:

    # allow members of group uw_sph_hpc_admins to execute any command
    %uw_sph_hpc_admins   ALL=(ALL:ALL) ALL

#### test

I tested kerberos:

    kinit rmoulton

    klist

'klist' output:

    Ticket cache: FILE:/tmp/krb5cc_0
    Default principal: rmoulton@NETID.WASHINGTON.EDU

    Valid starting       Expires              Service principal
    09/09/2024 11:19:14  09/09/2024 21:19:14  krbtgt/NETID.WASHINGTON.EDU@NETID.WASHINGTON.EDU
        renew until 09/10/2024 11:19:06

I destroyed the ticket:

`kdestroy`

I tested user lookup

`id rmoulton`

output:

    uid=45068(rmoulton) gid=147849729(domain_users) groups=147849729(domain_users),1044389(uw_sph_hpc_users),1044502(uw_sph_hpc_admins)

I tested ldap:

    kinit -k 'SPH-WWW0$@NETID.WASHINGTON.EDU'

    ldapsearch -LLL -Y GSSAPI -N -H ldap://ezra.netid.washington.edu:389 -b DC=netid,DC=washington,DC=edu '(name=biostat-wpkg)'

'ldapsearch' output:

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

I destroyed the ticket:

`kdestroy`

I viewed the default keytab file:

`klist -ke`

output:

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

### configure automount

I made a copy of '/etc/auto.misc' and checked the file into RCS:

    cd /etc/

    mkdir RCS

    cp -p auto.misc auto.misc.release

    ci -i auto.misc

    co -l ./auto.misc

I didn't make any changes to the file at this time.

I made a copy of '/etc/auto.master' and checked the file into RCS:

    cp -p auto.master auto.master.release

    ci -i auto.master

    co -l auto.master

Then I edited the file and reviewed the updates:

    vi auto.master

    cat auto.master

'cat' output:

    /home  /etc/auto.home  --timeout=1200
    /projects  /etc/auto.projects  --timeout=1200

I added/edited the automount files corresponding to the locations
specified in the above 'auto.master' file as follows.

I edited auto.home:

    vi auto.home

    cat auto.home

'cat' output:

    users      -rw,nosuid,nodev,bg,hard,intr sph-infra0-s.hpc.sph.washington.edu:/hpcdemo/users

I set aside a copy:

    cp -p auto.home auto.home.orig

    ci -i auto.home

    co -l ./auto.home

I created an auto.projects file:

    vi auto.projects

    cat auto.projects

'cat' output:

    *      -rw,nosuid,nodev,bg,hard,intr sph-infra0-s.hpc.sph.washington.edu:/hpcdemo/projects/&

I set aside a copy:

    cp -p auto.projects auto.projects.orig

    ci -i auto.projects

    co -l ./auto.projects

I reloaded and restarted 'autofs':

    systemctl reload autofs
    systemctl restart autofs
    systemctl status autofs

'systemctl status' output:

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

### modify sshd config

With netid auth enabled, I proceeded to secure ssh as follows.

I changed to the ssh configuration directory, checked in an
'sshd_config' file revision, and edited the file, explicitly enabling
admin and other selected group logins:

    cd /etc/ssh/

    mkdir RCS

    ci -i sshd_config

    co -l sshd_config

    vi sshd_config

    rcsdiff sshd_config

'rcsdiff' output:

    ===================================================================
    RCS file: RCS/sshd_config,v
    retrieving revision 1.1
    diff -r1.1 sshd_config
    122a123,125
    >
    > # allow access only for members of certain groups
    > AllowGroups root adm uw_sph_hpc_admins uw_sph_hpc_users

Note: SSH access for 'root' remains effectively disabled (unless/until
public-key login is set up), by means of this default setting:

PermitRootLogin prohibit-password

I restarted sshd:

`systemctl restart ssh`

### test auth and automount

I tested authentication (but not automount, since it isn't in use) as
follows.

I verified that user/group enumeration was working:

    cd

    id rmoulton

'id' output:

    uid=45068(rmoulton) gid=147849729(domain_users) groups=147849729(domain_users),1044389(uw_sph_hpc_users),1044502(uw_sph_hpc_admins)

In a separate ssh terminal, I logged on to the system with my own user
account:

`ssh sph-www0.hpc.sph.washington.edu`

output:

    rmoulton@sph-www0.hpc.sph.washington.edu's password:
    sph-www0.hpc.sph.washington.edu
    ------------------------

I listed the location of my auto-mounted home dir:

`pwd`

output:

    /home/users/rmoulton

I viewed homedir file system usage info:

`df -Th .`

'df' output:

    Filesystem                                         Type  Size  Used Avail Use% Mounted on
    sph-infra0-s.hpc.sph.washington.edu:/hpcdemo/users nfs4  4.0T  1.4G  3.8T   1% /home/users

I viewed homedir contents:

`ls -al`

output (partial):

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

I logged out:

`exit`

```{=html}
</pre>
```
Note: As a member of the multiple allowed groups, I was permitted to log
on.

I attempted to log on as a test user belonging to none of the permitted
groups. The attempt failed as expected:

`ssh -l tan18 sph-www0.hpc.sph.washington.edu`

'ssh' output:

    tan18@sph-www0.hpc.sph.washington.edu's password:
    Permission denied, please try again.
    tan18@sph-www0.hpc.sph.washington.edu's password:

Knowing that password-entry attempts would continue to fail, I did not
retry. I simply hit \[ctrl\]-\[c\] to cancel.

Back in the first ssh terminal, as root, I scanned the auth log and
found the user-not-allowed message corresponding to the attempt:

`grep AllowGroups /var/log/auth.log`

output:

    2024-09-09T18:37:23.875906+00:00 sph-www0 sshd[18789]: User tan18 from 10.104.148.119 not allowed because none of user's groups are listed in AllowGroups

I logged on to the system with my sadm\_\* admin account:

`ssh -l sadm_rmoulton sph-www0.hpc.sph.washington.edu`

output:

    sadm_rmoulton@sph-www0.hpc.sph.washington.edu's password:
    sph-www0.hpc.sph.washington.edu
    ------------------------

I verified that my sadm\_\* admin user account had sudo access:

`sudo tail -2 /var/log/auth.log`

output:

    [sudo] password for sadm_rmoulton:
    2024-09-09T18:39:34.697830+00:00 sph-www0 sudo: sadm_rmoulton : TTY=pts/2 ; PWD=/home/users/sadm_rmoulton ; USER=root ; COMMAND=/usr/bin/tail -2 /var/log/auth.log
    2024-09-09T18:39:34.700777+00:00 sph-www0 sudo: pam_unix(sudo:session): session opened for user root(uid=0) by sadm_rmoulton(uid=1171819)

I became root to proceed with subsequent steps:

`sudo -i`

I returned to the first ssh terminal where I was still logged on as
maint, logged off, then verified that I could still log on:

`ssh -l maint sph-login0.hpc.sph.washington.edu`

output:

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

I logged off.

### install cron-apt

I installed and configured cron-apt as follows.

I installed the package:

    apt install -y cron-apt
    < output snipped >

I added desired mail-and-log-related settings to the config file:

    echo 'MAILON="always"' >> /etc/cron-apt/config
    echo 'SYSLOGON="always"' >> /etc/cron-apt/config

    cat /etc/cron-apt/config

'cat' output:

    # Configuration for cron-apt. For further information about the possible
    # configuration settings see /usr/share/doc/cron-apt/README.gz.

    MAILON="always"
    SYSLOGON="always"

I created an action-related config file:

    echo 'dist-upgrade -y -o APT::Get::Show-Upgraded=true' > /etc/cron-apt/action.d/7-dist-upgrade

    cat /etc/cron-apt/action.d/7-dist-upgrade

'cat' output:

    dist-upgrade -y -o APT::Get::Show-Upgraded=true

Normally, I would to set the cron-apt cron job to run on the first Sat
of every month. In this case, as it may not be desirable to run
automatic updates on a webserver system, I opted to disable it for now.

    cp /etc/cron.d/cron-apt /var/tmp/

    vi /etc/cron.d/cron-apt

    diff /var/tmp/cron-apt /etc/cron.d/cron-apt

'diff' output:

    4,5c4,5
    < # Every night at 4 o'clock.
    < 0 4   * * *   root    test -x /usr/sbin/cron-apt && /usr/sbin/cron-apt
    ---
    > ## Every night at 4 o'clock.
    > ##0 4 * * *   root    test -x /usr/sbin/cron-apt && /usr/sbin/cron-apt
    9a10,11
    > # first Sat of month at 6am -- disabled for now
    > #00 06 * * 6     root    [ $(date +\%d) -le 07 ] && test -x /usr/sbin/cron-apt && /usr/sbin/cron-apt

I did a manual test run.

    /usr/bin/test -x /usr/sbin/cron-apt
    /usr/sbin/cron-apt

The test run took a minute or so and completed silently. An email
message was delivered promptly as expected.

### enable public key auth

For password-less root access from the infrastructure servers, I enabled
public-key auth as follows.

On the infrastructure servers, I viewed public keys:

sph-infra0:

`cat .ssh/id_ecdsa.pub`

output:

    ecdsa-sha2-nistp521 AAAAE2VjZHNhLXNoYTItbmlzdHA1MjEAAAAIbmlzdHA1MjEAAACFBAAT5gVuCHoqe8ABpmPXA6F8Pqx6ypKGm23YY10tFCL58sLyMzDnnveJpfrS0i82RVO8V1y0rUdQmQGvu4soVX1aaQGTvA5u/DVXwrARdZ0BbS/BSwPS078Kfn1d3rQfBbhicX6yYZy6MJe/1yebXspeiPr9b89f2X4NK9z3y9mhUhmaHQ== root@sph-infra0.hpc.sph.washington.edu

On this system, I added the keys to the authorized_keys file:

    vi .ssh/authorized_keys

    tail -1 .ssh/authorized_keys

'tail' output:

    ecdsa-sha2-nistp521 AAAAE2VjZHNhLXNoYTItbmlzdHA1MjEAAAAIbmlzdHA1MjEAAACFBAAT5gVuCHoqe8ABpmPXA6F8Pqx6ypKGm23YY10tFCL58sLyMzDnnveJpfrS0i82RVO8V1y0rUdQmQGvu4soVX1aaQGTvA5u/DVXwrARdZ0BbS/BSwPS078Kfn1d3rQfBbhicX6yYZy6MJe/1yebXspeiPr9b89f2X4NK9z3y9mhUhmaHQ== root@sph-infra0.hpc.sph.washington.edu

From the infrastructure servers, I verified that public key
authentication is working (a password isn't required).

From sph-infra0, for example:

`ssh sph-www0 ls -al`

output:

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

### enable config-file backups

\- nope, maybe later -

### install apache

For various web services (Open OnDemand, other?), I installed apache:

[Apache.install.sph-www0](Apache.install.sph-www0 "wikilink")

### install mariaDB

\- to do ? -

I installed and configured MariaDB.

### install php

\- to do ? -

I installed and configured php.

[Category:SPH-WWW-MISC](Category:SPH-WWW-MISC "wikilink")