A computing cluster is of limited value, without software. Being a shared environment, multiple versions of various applications may be required. In addition, users may need access to older software or library releases to rerun an analysis. To accommodate these needs, we utilize multiple methods, each having their own pros and cons.

# Packages (deb / apt)

Package based installation is great for common utilities and system libraries where users rarely need a specific version. For example, a text editor, web browser, or file transfer utility. In contrast, this isn't the best choice for something like R, where version changes can break the user's scripts.

Before installing a package, check the package's dependencies. How many other packages will it bring in, and does the functionality required justify the large number of packages or space required? If the package wants to bring in a lot of dependencies, you could try the flag `--no-install-recommends`.

1. Login to the head node with an account that has admin rights
2. Update the local package cache
```bash
sudo apt-get update
```
3. Install the package on the head node (verify the number of dependencies before proceeding)
```bash
sudo apt-get install PACKAGE
```
4. Install the package on the compute nodes
```bash
sudo pdsh -w sph-n0[1-4] 'apt-get update; apt-get install -y PACKAGE'
```
5. Update compute node deployment configuration, so the package is installed automatically during a rebuild. Using an editor of your choice, modify `/srv/fai/config/package_config/COMPUTE`. Add the package under the appropriate list, either `PACKAGES` or `PACKAGES install-norec`.
6. Update the packages section of the FAI [log file](FAI-setup.sph-login0#packages)

# Source

Source based installation has the advantage of allowing us to customize a software package. However, the downside is, we're then responsible for keeping it up to date, which is a manual process. To make this process a bit easier, software is stored on an NFS share, meaning we only need to build it once for each version.

1. Login to the head node using an account with administrative rights. We'll perform the compiling, and installation from this system.
2. Make yourself root
```bash
sudo -i
```
3. Create a directory for storing the source package, and change into it
```bash
mkdir -p /root/apps_sources/
cd /root/apps_sources/
```
4. Download the source code. Use whichever method is preferred by software vendor.
5. Unpack (if necessary, and CD into the source directory)
6. Configure the software package to install within `/usr/local/`. For software using Autoconf, the `configure` command often takes a `--prefix=/usr/local` parameter.
7. If configure gives any dependency errors, you may need to install some system libraries from Ubuntu. Install the `-dev` versions on the headnode, while installing the libraries themselves on the compute nodes. Refer to the package install process.
8. Make, and install.
9. Create a new log entry for the software package. The log entry should identify why it was added, where to get it, and how to install it.
 
# Containers

Our system is setup to run Apptainer or Singularity style containers. While they have a native container configuration and image format, they do support converting OCI / Docker containers. A container image is a great way to package software with many dependencies or packages consisting of many smaller tools.

## Converting existing Docker container

If the developer offers a prebuilt Docker container, this option is often easier, and quicker.

1. Login to the head node using an account with administrative rights.
2. Make yourself root (this reduces issues with container building)
3. Create a location for the shared usage container, something like `/usr/local/containers/APPLICATION`
```bash
mkdir -p /usr/local/containers/APPLICATION
cd /usr/local/containers/APPLICATION
```
4. Pull down the container image, and name it after the version of the container. This way, users can pick the version they need. Example using the rocker/verse image.
```bash
apptainer pull docker://rocker/verse:4.4.1 rocker-verse-4.4.1.sif
```

## Customizing a Docker container

1. Login to the head node using an account with administrative rights.
2. Make yourself root (this reduces issues with container building)
3. Create a location for the shared usage container, something like `/usr/local/containers/APPLICATION`
```bash
mkdir -p /usr/local/containers/APPLICATION
cd /usr/local/containers/APPLICATION
```
4. Build a definition file (for example rstudio_custom.def) for the new container. We'll base it on an existing container.
```
Bootstrap: docker
From: rocker/verse:4.4.1

%post
        apt -y update
        apt -y install wget
```
5. Use Apptainer to build it
```bash
apptainer build rstudio_custom.sif rstudio_custom.def
```
6. Create a new log entry for the software package. The log entry should identify why it was added, where to get it, and how to install it.