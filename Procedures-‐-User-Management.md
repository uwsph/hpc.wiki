User access to the system itself is controlled by UW Groups (via Active Directory). While access to cluster resources is done locally through the use of Slurm accounts.

# Cluster / System Access

Access to the cluster is controlled by UW Groups.

## Adding

1. Login to [UW Groups](https://groups.uw.edu/)
2. Locate the group "uw_sph_hpc_users"
3. Click on the "Edit" tab
4. Add the user to the group

Changes within UW Groups can take several minutes to propagate. Advise the user that they may have to wait 15 - 20 minutes before access will work.

## Removing

1. Login to [UW Groups](https://groups.uw.edu/)
2. Locate the group "uw_sph_hpc_users"
3. Click on the "Edit" tab
4. Add the user to the group

Once the user has been removed, verify they don't have any running jobs or sessions on the cluster. If they do, terminate their jobs and processes.

## Administrative Access

The process for adding and removing administrative access is the same as a normal user account. The difference is, in addition to the main users group, they must be added to `uw_sph_hpc_admins`.

# Computing (Slurm Account) Access

Resources are controlled by Slurm account membership. The membership database is stored and managed on the cluster itself.

## Adding

We're going to assume the Slurm account the user needs access to already exists. If it doesn't, please refer to the Account Management procedures, to get that setup.

1. Login to the head node with an account that has administrative rights.
2. Use `sacctmgr` to add the user to the account. For this example, we'll add user `jtyocum` to the `sphit` account.
```bash
sacctmgr add user name=jtyocum account=sphit
```

## Removing

1. Login to the head node with an account that has administrative rights.
2. Use `sacctmgr` to add the user to the account. For this example, we'll remove user `jtyocum` from the `sphit` account.
```bash
sacctmgr delete user name=jtyocum account=sphit
```

# Storage Access

While every user is provisioned with a personal home directory. Groups may purchase an allocation of shared storage for usage by their members. Like system access, storage access is controlled by UW Group (via Active Directory).

HPC storage is distinct from the other storage systems, and thus uses its own groups for access control. Shared storage is managed by groups under the `uw_sph_hpc_groups` stem.

## Adding

1. Login to [UW Groups](https://groups.uw.edu/)
2. Locate the group "uw_sph_hpc_groups_GROUP"
3. Click on the "Edit" tab
4. Add the user to the group

Changes within UW Groups can take several minutes to propagate. Advise the user that they may have to wait 15 - 20 minutes before access will work. If the user is currently logged in, they will need to start a new session before access will work.

## Removing

1. Login to [UW Groups](https://groups.uw.edu/)
2. Locate the group "uw_sph_hpc_groups_GROUP"
3. Click on the "Edit" tab
4. Remove the user from the group

Removing a user will not immediately revoke their access. Aside from the delay in propagation, if the user has an active session, they will retain file access until the session is terminated, or their session (Kerberos) token expires.
