Normally this process is not required. However, when we started building the cluster, OSC hadn't released packages for Ubuntu 24.04. So, we had to build them ourselves.

## Setup Build Environment

- VM running Ubuntu 24.04
- Kernel `linux-azure`

Kernel

```bash
sudo -i
apt-get update
apt-get install linux-azure
reboot
```

Build dependencies

```bash
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install podman podman-docker ruby ruby-bundler
```

## Build Process

Get OSC's buildbox image

```bash
docker pull docker.io/ohiosupercomputer/ood-buildbox-ubuntu-24.04-x86_64:0.15.1
```

Clone ondemand

```bash
sudo -i
cd /opt
git clone --single-branch --branch release_3.1 https://github.com/OSC/ondemand.git
```

Latest commit tag for release_3.1: 9544a6d

Replicate some environment variables used in CI

```bash
export CI_COMMIT_TAG=9544a6d
export CI_COMMIT_BRANCH=release_3.1
```

Build script (/opt/build_ondemand.sh)...

```bash
#!/bin/bash
#
# Based on https://github.com/OSC/ondemand/blob/release_3.1/.gitlab-ci.yml
#

# before_script
MAJOR_VERSION=$(echo "${CI_COMMIT_TAG#v}" | cut -d'.' -f1)
MINOR_VERSION=$(echo "${CI_COMMIT_TAG#v}" | cut -d'.' -f2)
[ "x$CI_COMMIT_TAG" != "x" ] && OOD_PACKAGING_RELEASE="${MAJOR_VERSION}.${MINOR_VERSION}" || OOD_PACKAGING_RELEASE=main
bundle install --path vendor/bundle --without test

# build ondemand
bundle exec rake package:build[ubuntu-24.04,x86_64]
```

```bash
cd /opt/ondemand
../build_ondemand.sh
```

Output was saved to `/opt/ondemand/tmp/work/ubuntu-24.04-x86_64`

Clone ondemand-packaging....

```
cd /opt/
git clone https://github.com/OSC/ondemand-packaging.git
```

Build script (/opt/build_packaging.sh)...

```bash
#!/bin/bash
#
# https://github.com/OSC/ondemand-packaging/blob/main/.gitlab-ci.yml
#

# before_script
[ "$CI_PIPELINE_SOURCE" == "external_pull_request_event" ] && export OOD_PACKAGING_BUILD_BOX_VERSION=latest
[ -d tmp ] || mkdir tmp
bundle install --path vendor/bundle

# build passenger
bundle exec rake ood_packaging:package:passenger[ubuntu-24.04]
```

Build passenger and nginx

```bash
cd /opt/ondemand-packaging
../build_packaging.sh
```

Output was saved to `/opt/ondemand-packagingtmp/output/ubuntu-24.04-x86_64/`
