Accounts (Slurm accounts) are used to manage the computing resources a group of users has access to. The account is associated with a QOS policy, that defines the amount of CPU, RAM, and GPU a group of users can use. And, in the case of checkpointing, it helps maintain fair use of idle resources.

# Adding an Account

In this example, we're going to create the account `sphit`, along with their related checkpoint (idle resources) accounts `sphit-ckpt`.

1. Login to the head node with an account that has administrative rights.
2. We need to create a QOS policy for the account to use. In this example, we're limiting the account to 32 CPU cores and 64G of RAM.
```bash
sacctmgr add qos sphit
sacctmgr modify qos sphit set Preempt=ckpt
sacctmgr modify qos sphit set PreemptMode=cluster
sacctmgr modify qos sphit set Flags=DenyOnLimit
sacctmgr modify qos sphit set UsageFactor=1.000000
sacctmgr modify qos sphit set GrpTRES=cpu=32,mem=64G
sacctmgr modify qos sphit set MaxSubmitPU=10000
```
3. Create the `sphit` account
```bash
sacctmgr create account name=sphit parent=allocs share=100 qos=sphit
```
4. Creat the checkpoint account
```bash
sacctmgr create account name=sphit-ckpt parent=ckpt share=100 qos=ckpt
```
5. Modify the Slurm configuration to allow the QOS policies to be used on partitions, `sudo nano /opt/slurm/current/etc/slurm.conf`. 
    * Locate the `ckpt` partition and add `sphit-ckpt` to list of `AllowAccounts`
    * Locate the `compute` partition and add `sphit` and `sphit-ckpt` to list of `AllowAccounts`. Add `sphit` to the list of `AllowQOS`
6. Reload the Slurm configuration
```bash
scontrol reconfigure
```

# Removing an Account

In this example, we're going to remove the account `sphit`, along with their related checkpoint (idle resources) accounts `sphit-ckpt`.

1. Login to the head node with an account that has administrative rights.
2. Modify the Slurm configuration to remove the QOS policies from the partitions, `sudo nano /opt/slurm/current/etc/slurm.conf`. 
    * Locate the `ckpt` partition and remove `sphit-ckpt` from the list of `AllowAccounts`
    * Locate the `compute` partition and remove `sphit` and `sphit-ckpt` from the list of `AllowAccounts`. Remove `sphit` from the list of `AllowQOS`
3. Reload the Slurm configuration
```bash
scontrol reconfigure
```
3. Remove the `sphit` account
```bash
sacctmgr delete account name=sphit
```
4. Delete the checkpoint account
```bash
sacctmgr delete account name=sphit-ckpt
```
5. Delete the QOS policy for `sphit`
```bash
sacctmgr delete qos sphit
```