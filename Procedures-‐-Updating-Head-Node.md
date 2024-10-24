Updating the head node should be done somewhat carefully. With the current cluster design, we have a single head (login) node. An update that would require a reboot to the system will impact user connections, as well as break any NFS mounts that depend on the host. For example, the Slurm installation is shared out over NFS from the head node.

# Updating Packages (deb / apt)

This process is for updating software installed via package, which is primarily the operating system, and general utilities.

1. Login to the head node with an account that has administrative rights.
2. Perform package updates on the head node
```bash
sudo apt-get update
sudo apt-get dist-upgrade -y'
```
3. Assuming you have scheduled a cluster outage for the reboot
```bash
sudo reboot
```

# Updating Source (compiled) Software

In general, updating compiled software is the same process as the initial installation. So, please refer to those steps. In the event that the software runs as a service, you'll need to restart that service after the upgrade process. If the software being updated is run as a service on the compute nodes, refer to the update procedure for [Updating Compute Nodes](Procedures-‐-Updating-Compute-Nodes#updating-source-compiled-software).