-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [install dependencies](#install-dependencies)
    -   [install go](#install-go)
    -   [download](#download)
    -   [install](#install)
    -   [create symlinks](#create-symlinks)
    -   [create session dir](#create-session-dir)
    -   [create apparmor profile](#create-apparmor-profile)
    -   [test](#test)

## Problem

Apptainer is needed on this Linux compute system

## Solution

Install and configure Apptainer

## Notes

Among other references, I based installation and configuration steps on:

<https://github.com/apptainer/apptainer/blob/release-1.3/INSTALL.md>

## Steps taken

### install dependencies

I installed required packages:
``` bash
apt update
apt install -y \
build-essential libseccomp-dev pkg-config uidmap squashfs-tools \
fakeroot cryptsetup tzdata dh-apparmor curl wget git
```

Note: All of the packages except 'fakeroot' and 'dh-apparmor' were already installed.

### install go

In this case Go has already been installed. Reference: [Ubuntu-24.04.sph-login0#go](Ubuntu-24.04.sph-login0#go)

### download

I downloaded apptainer:
``` bash
git clone https://github.com/apptainer/apptainer.git
```

I checked out the latest release tag (as listed on the github site):
``` bash
cd apptainer
git checkout v1.3.4
```

### install

I compiled and installed it:
``` bash
export VERSION=1.3.4
./mconfig --prefix=/usr/local/apptainer/${VERSION} --localstatedir=/scratch
cd $(/bin/pwd)/builddir
make
make install
```

### create symlinks

In order to facilitate switching between multiple versions (if necessary), I created a 'current' symlink:
``` bash
cd
ln -s /usr/local/apptainer/1.3.4 /usr/local/apptainer/current
ls -al /usr/local/apptainer/current
```
'ls' output:
```
lrwxrwxrwx 1 root root 26 Oct  4 12:27 /usr/local/apptainer/current -> /usr/local/apptainer/1.3.4
```

I noted that one binary executable was installed, along with a shell script and a symlink:
``` bash
file /usr/local/apptainer/current/bin/*
```

output:
```
/usr/local/apptainer/current/bin/apptainer:       ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=74c702d8d28e979bb649ca93ef5afb6226b116a1, for GNU/Linux 3.2.0, with debug_info, not stripped
/usr/local/apptainer/current/bin/run-singularity: POSIX shell script, ASCII text executable
/usr/local/apptainer/current/bin/singularity:     symbolic link to apptainer
```

I created corresponding symlinks in the /usr/local/bin directory:
``` bash
cd /usr/local/bin
ln -s /usr/local/apptainer/current/bin/apptainer
ln -s /usr/local/apptainer/current/bin/run-singularity
ln -s /usr/local/apptainer/current/bin/singularity
ls -alt
```

'ls' output (partial):
```
total 90388
drwxr-xr-x  2 root root     4096 Oct  4 11:44 .
lrwxrwxrwx  1 root root       42 Oct  4 11:44 singularity -> /usr/local/apptainer/current/bin/singularity
lrwxrwxrwx  1 root root       46 Oct  4 11:44 run-singularity -> /usr/local/apptainer/current/bin/run-singularity
lrwxrwxrwx  1 root root       40 Oct  4 11:44 apptainer -> /usr/local/apptainer/current/bin/apptainer
[...]
```

### create session dir

I created the local state/session directory (as specified with the 'mconfig' command, above):
``` bash
mkdir -p /scratch/apptainer/mnt/session
```

### create apparmor profile

I created an apparmor profile, in order to permit Apptainer to create unprivileged user namespaces.
``` bash
tee /etc/apparmor.d/apptainer << 'EOF'
# Permit unprivileged user namespace creation for apptainer starter
abi <abi/4.0>,
include <tunables/global>
profile apptainer /usr/local/apptainer/1.3.4/libexec/apptainer/bin/starter{,-suid}
    flags=(unconfined) {
  userns,
  # Site-specific additions and overrides. See local/README for details.
  include if exists <local/apptainer>
}
EOF
```

Note: In the apparmor profile, the previously-created 'current' symlink cannot be used in place of the actual path.

I enabled the profile:
``` bash
systemctl reload apparmor
```

### test

I tested apptainer as follows.

I logged on as myself, then I ran a container:
``` bash
apptainer run .singularity/cache/library/sha256.03187b702f874cf974f12d168cb741f05a3cfc6ae63ff7f111042b43864edca1
```

output:
```
INFO:    squashfuse not found, will not be able to mount SIF or other squashfs files
INFO:    gocryptfs not found, will not be able to use gocryptfs
INFO:    Converting SIF file to temporary sandbox...
 _______________________________________
/ If you think last Tuesday was a drag, \
| wait till you see what happens        |
\ tomorrow!                             /
 ---------------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
INFO:    Cleaning up image...
```