Compute nodes can be updated centrally from the head node. In general, nodes don't require a reboot for updates, unless the update is to Slurm or the Linux kernel. Non-kernel updates, like library updates, will often reboot any impacted services during installation. That said, kernel updates are often released every month or so, which means reboots are necessary atleast quarterly.

# Updating Packages (deb / apt)

This process is for updating software installed via package, which is primarily the operating system, and general utilities.

1. Login to the head node with an account that has administrative rights.
2. Install package updates on the compute nodes
```bash
sudo pdsh -w sph-n0[1-4] 'apt-get update; apt-get dist-upgrade -y'
```
3. Reboot the nodes as they become idle
```bash
scontrol reboot ASAP nextstate=RESUME sph-n0[1-4]
```

# Updating Source (compiled) Software

As long as the software was installed into an NFS share like `/usr/local`, no update is required. The exception is, for software that runs as a daemon on the compute node. In that case:

1. Login to the head node with an account that has administrative rights.
2. Restart the service via systemd
```bash
sudo pdsh -w sph-n0[1-4] 'systemctl restart SERVICE'
```
