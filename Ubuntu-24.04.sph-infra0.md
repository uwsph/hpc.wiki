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