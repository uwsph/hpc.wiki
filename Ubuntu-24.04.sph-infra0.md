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
```bash
nslookup sph-infra0.hpc.sph.washington.edu dns1.s.uw.edu
nslookup sph-infra0-s.hpc.sph.washington.edu dns1.s.uw.edu
nslookup sph-infra0-c.hpc.sph.washington.edu dns1.s.uw.edu
```

Reverse lookup (output omitted):
```bash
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
      |   free space                                                       3.638T >       |
      | [ 35000c500938e108c                                   local disk 3.638T > ]       |
      |   free space                                                       3.638T >       |
      | [ 35000c50093930d6b                                   local disk 3.638T > ]       |
      |   free space                                                       3.638T >       |
      | [ 35000c50093930f95                                   local disk 3.638T > ]       |
      |   free space                                                       3.638T >       |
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
```bash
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