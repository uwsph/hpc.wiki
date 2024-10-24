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

# Containers