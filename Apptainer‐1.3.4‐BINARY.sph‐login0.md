# Problem

We discovered that there were issues building custom Apptainer containers. After some investigation, it was determined that the problem had two parts. The first, the host operating system was newer than many containers, and thus had issues running "fakeroot" within them. Most of our containers use Debian or Ubuntu, and according to Apptainer the workaround of installing fakeroot into them, requires root access. The second issue was, while we had a AppArmor profile to place Apptainer into an unconfined state, one of the processes was still ending up in the "unprivileged_userns" profile, which broke things.

# Solution

The Apptainer developers have a solution for the fakeroot issue. They recommend installing a binary version of Apptainer that was compiled on an older Linux distribution. Thus, the "fakeroot" binary included with it, will be linked against an older glibc. The developers provide a shell script which can download, extract, and patch the required files.

This was run on a separate host. However, we could reduce the number of steps by running it on login0:

```bash
sudo apt-get install rpm2cpio cpio
mkdir apptainer
cd apptainer/
wget https://raw.githubusercontent.com/apptainer/apptainer/main/tools/install-unprivileged.sh
chmod +x install-unprivileged.sh
./install-unprivileged.sh ./1.3.4/
tar czf apptainer1.3.4.tgz 1.3.4/
scp apptainer1.3.4.tgz jtyocum@login.hpc.sph.washington.edu:~/
```

Rename the previously install copy, and move the new version into the same path.

```bash
cd /usr/local/apptainer/
mv 1.3.4 1.3.4-suid
tar zxf /home/users/jtyocum/apptainer1.3.4.tgz
chown -R root:root 1.3.4
```

For the second part of the issue, the AppArmor profile. The simplest solution was to put all of the executables within "/usr/local/apptainer" into an unconfined state. Profile was named /etc/apparmor.d/apptainer, and copied to all of the nodes.

```
# Permit unprivileged user namespace creation for apptainer starter
abi <abi/4.0>,
include <tunables/global>
profile apptainer /usr/local/apptainer/** flags=(unconfined) {
  userns,
  # Site-specific additions and overrides. See local/README for details.
  include if exists <local/apptainer>
}
```