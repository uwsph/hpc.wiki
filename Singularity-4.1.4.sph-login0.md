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
    -   [test](#test)

## Problem

Singularity is needed on this Linux compute system

## Solution

Install and configure Singularity

## Notes

Among other references, I based installation and configuration steps on:

<https://docs.sylabs.io/guides/4.1/admin-guide/installation.html#install-from-source>

<https://singularity-tutorial.github.io/01-installation>

## Steps taken

### install dependencies

I installed required packages:
``` bash
apt update
apt install -y \
autoconf \
automake \
cryptsetup \
fuse3 \
fuse2fs \
git \
libfuse-dev \
libglib2.0-dev \
libseccomp-dev \
libtool \
pkg-config \
runc \
squashfs-tools \
squashfs-tools-ng \
uidmap \
wget \
zlib1g-dev
```

### install go

In this case Go has already been installed. Reference: [Ubuntu-24.04.sph-login0#go](Ubuntu-24.04.sph-login0#go)

### download

I downloaded singularity:
``` bash
export VERSION=4.1.4 && \
wget https://github.com/sylabs/singularity/releases/download/v${VERSION}/singularity-ce-${VERSION}.tar.gz && \
tar -xzf singularity-ce-${VERSION}.tar.gz && \
cd singularity-ce-${VERSION}
```

### install

I compiled and installed it:
``` bash
./mconfig --prefix=/usr/local/singularity/${VERSION} --localstatedir=/scratch && \
make -C ./builddir && \
make -C ./builddir install
```

### create symlinks

I created a 'singularity' symlink ...
``` bash
( cd /usr/local/bin ; ln -s /usr/local/singularity/${VERSION}/bin/singularity )
```

... and a 'run-singularity' symlink:
``` bash
( cd /usr/local/bin ; ln -s /usr/local/singularity/${VERSION}/bin/run-singularity )
```

### create session dir

I created the local state/session directory (as specified with the 'mconfig' command, above):
``` bash
mkdir -p /scratch/singularity/mnt/session
```

### test

I tested singularity as follows.

Reference: <https://singularity-tutorial.github.io/02-basic-usage>

I logged on as myself, then I downloaded and ran a container:
``` bash
singularity run library://godlovedc/funny/lolcow
```

output (example):
```
 _______________________________________
/ Troubled day for virgins over 16 who  \
| are beautiful and wealthy and live in |
\ eucalyptus trees.                     /
 ---------------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

I cleared the cache:
``` bash
singularity cache clean
```

output:
```
This will delete everything in your cache (containers from all sources and OCI blobs).
Hint: You can see exactly what would be deleted by canceling and using the --dry-run option.
Do you want to continue? [N/y] y
INFO:    No cached files to remove at /home/users/rmoulton/.singularity/cache/blob
INFO:    Removing library cache entry: sha256.03187b702f874cf974f12d168cb741f05a3cfc6ae63ff7f111042b43864edca1
INFO:    No cached files to remove at /home/users/rmoulton/.singularity/cache/oci-tmp
INFO:    No cached files to remove at /home/users/rmoulton/.singularity/cache/shub
INFO:    No cached files to remove at /home/users/rmoulton/.singularity/cache/oras
INFO:    No cached files to remove at /home/users/rmoulton/.singularity/cache/net
```