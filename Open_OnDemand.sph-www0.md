Setting up Open OnDemand on the SPH HPC cluster.

Get our ondemand packages...

```bash
mkdir ondemand_setup
cd ondemand_setup/
wget https://staff.washington.edu/jtyocum/ood_ubuntu_2404/ondemand_9544a6d_amd64.deb
wget https://staff.washington.edu/jtyocum/ood_ubuntu_2404/ondemand-nginx_1.24.0.p6.0.20.ood3.1_amd64.deb
wget https://staff.washington.edu/jtyocum/ood_ubuntu_2404/ondemand-passenger_6.0.20.ood3.1_amd64.deb
```

Install packages...

```bash
apt install ./ondemand*.deb
```

Setup DNS CNAME "ondemand.hpc.sph.washington.edu" pointing to "sph-www0.hpc.sph.washington.edu". TTL of 600.

Shibboleth...

1. Install packages
```bash
apt-get install libapache2-mod-shib
```
2. Get Shibboleth configs used by DEOHS (pulled from our Ansible playbook)
```bash
cd /root/ondemand_setup/
mkdir shib
cd shib/
wget https://staff.washington.edu/jtyocum/ehit_shibboleth/attribute-map.xml 
wget https://staff.washington.edu/jtyocum/ehit_shibboleth/uw-idp-md-cert.pem
wget https://staff.washington.edu/jtyocum/ehit_shibboleth/shibboleth2.xml.j2
```
3. Edit shibboleth2.xml.j2. Replace "ansible_fqdn" with "ondemand.hpc.sph.washington.edu"
4. Copy configs...
```bash
cp attribute-map.xml /etc/shibboleth/
cp uw-idp-md-cert.pem /etc/shibboleth/
cp shibboleth2.xml.j2 /etc/shibboleth/shibboleth2.xml
```
5. Generate keys `shib-keygen`
6. Restart shibd `systemctl restart shibd`
7. Edit "/etc/apache2/conf-available/shib.conf", set "ShibCompatValidUser" to On
8. Edit /etc/ood/config/ood_portal.yml
```yaml
auth:
  - "AuthType shibboleth"
  - "ShibRequestSetting requireSession 1"
  - "RequestHeader edit* Cookie \"(^_shibsession_[^;]*(;\\s*)?|;\\s*_shibsession_[^;]*)\" \"\""
  - "RequestHeader unset Cookie \"expr=-z %{req:Cookie}\""
  - "Require shib-attr isMemberOf urn:mace:washington.edu:groups:uw_sph_hpc_users"
```
9. Rebuild config
```bash
/opt/ood/ood-portal-generator/sbin/update_ood_portal
```

SSL...

1. Edit /etc/ood/config/ood_portal.yml
```yaml
servername: ondemand.hpc.sph.washington.edu
ssl:
  - 'SSLCertificateFile "/etc/ssl/apache/certs/sph-hpc.crt"'
  - 'SSLCertificateKeyFile "/etc/ssl/apache/private/sph-hpc.key"'
  - 'SSLCertificateChainFile "/etc/ssl/apache/certs/ic-intermediate.crt"'
```
2. Rebuild config
```bash
/opt/ood/ood-portal-generator/sbin/update_ood_portal
```
3. Disable default Apache site configs
```bash
a2dissite 000-default
a2dissite default-ssl
```
4. Restart Apache
```bash
systemctl restart apache2
```

SLURM....

1. Install MUNGE `apt-get install munge`
2. Stop MUNGE, and remove automatically generated key
```bash
service munge stop
rm /etc/munge/munge.key
```
3. Update /etc/fstab to mount munge and slurm over NFS
```
sph-login0-c.hpc.sph.washington.edu:/etc/munge  /etc/munge  nfs
sph-login0-c.hpc.sph.washington.edu:/opt/slurm  /opt/slurm  nfs
```
4. Update systemd... `systemctl daemon-reload`
5. Mount `mount -a`
6. Align MUNGE UID / GID with cluster
```bash
groupmod -g 326 munge
usermod -u 326 -g 326 munge
chown -R munge:munge /var/log/munge
chown -R munge:munge /var/lib/munge
```
8. Start MUNGE `service munge start`
9. Create slurm user and group with UID / GID matching cluster
```bash
groupadd -g 574 slurm
useradd -u 574 -g 574 -m -d /var/lib/slurm slurm
```
10. Enable SLURM in OOD, create /etc/ood/config/clusters.d/hpc_sph_washington_edu.yml
```yaml
v2:
   metadata:
     title: "SPH HPC"
   login:
     host: "login.hpc.sph.washington.edu"
   job:
     adapter: "slurm"
     bin: "/opt/slurm/current/bin"
     conf: "/opt/slurm/current/etc/slurm.conf"
     # bin_overrides:
       # sbatch: "/usr/local/bin/sbatch"
       # squeue: ""
       # scontrol: ""
       # scancel: ""
     copy_environment: false
   batch_connect:
     ssh_allow: false
     vnc:
       script_wrapper: |
         export PATH="/opt/TurboVNC/bin:$PATH"
         export WEBSOCKIFY_CMD="/usr/local/bin/websockify"
         %s
       set_host: "host=$(hostname -A | awk '{print $1}')"
```

Reverse proxy to cluster nodes...

1. Edit `/etc/ood/config/ood_portal.yml`
```yaml
host_regex: 'sph-n\d+(-c\.hpc\.sph\.washington\.edu)*'
node_uri: /node
rnode_uri: /rnode
```
2. Rebuild config `/opt/ood/ood-portal-generator/sbin/update_ood_portal`
3. Restart apache `service apache2 restart`

Enable remote files (enables file manager to access remote systems)...

Create `/etc/ood/config/ondemand.d/remote_files.yml`
```
remote_files_enabled: true
```

Customize the dashboard branding to fit with UW / SPH...

Edit `/etc/ood/config/ondemand.d/branding.yml`

```yaml
dashboard_title: "SPH HPC OnDemand"
brand_bg_color: "#4b2e83"
```

Customize the "Help" menu...

```bash
cd /etc/ood/config
mkdir -p apps/dashboard
cd apps/dashboard/
```

Edit env:

```bash
OOD_DASHBOARD_DOCS_URL='https://github.com/uwsph/hpc/wiki'
OOD_DASHBOARD_PASSWD_URL='https://uwnetid.washington.edu/manage/?password'
```

Installing our RStudio and Jupyter apps..

```bash
cd /var/www/ood/apps/sys
git clone https://github.com/uwsph/ood_rstudio_apptainer.git rstudio
git clone https://github.com/uwsph/ood_jupyter_apptainer.git jupyter
```

**IF "Shell Access" Doesn't work**

This may be due to how I build the packages, or perhaps it is something that OSC needs to fix in their build environment. But, I ran into an issue with "Shell Access" being broken, and the problem was due to "node-pty" being built against a different version of Nodejs.

1. Install NPM... `apt-get install npm`
2. Rebuild node-pty:

```bash
cd /var/www/ood/apps/sys/shell/node_modules
npm rebuild node-pty --update-binary
```

## Desktop App

The desktop app requires both configuration of OnDemand, and some changes to the compute nodes.

### Compute Nodes

These tasks are execute from the login node.

ncat....

1. Build dependency
```bash
apt-get install libpcap-dev
```
2. Compile ncat
```bash
cd /root/
mkdir ood_desktop_app_deps
cd ood_desktop_app_deps/
wget https://nmap.org/dist/nmap-7.95.tgz
tar zxf nmap-7.95.tgz
cd nmap-7.95/
./configure
cd ncat/
make
make install
```
3. Install libpcap on the nodes
```bash
pdsh -w sph-n0[1-4] 'apt-get install -y libpcap0.8t64'
```

websockify...

```bash
cd /root/
mkdir ood_desktop_app_deps
cd ood_desktop_app_deps/
wget https://github.com/novnc/websockify/archive/refs/tags/v0.12.0.tar.gz
tar zxf v0.12.0.tar.gz
cd websockify-0.12.0/
python3 setup.py install
```

TurboVNC...

```bash
cd /root/
mkdir ood_desktop_app_deps
cd ood_desktop_app_deps/
wget https://github.com/TurboVNC/turbovnc/releases/download/3.1.2/turbovnc_3.1.2_amd64.deb
cp turbovnc_3.1.2_amd64.deb /usr/local/src/
pdsh -w sph-n0[1-4] 'apt install -y /usr/local/src/turbovnc_3.1.2_amd64.deb'
```

XFCE4...

We have to remove the sane-utils package, as it requires the "saned" user account. However, it conflicts with a username in NETID.

```bash
pdsh -w sph-n0[1-4] 'apt-get install -y xfce4'
pdsh -w sph-n0[1-4] 'apt-get remove -y sane-utils'
```

### OnDemand Server

Configure 'bc_desktop' for our cluster, create /etc/ood/apps/bc_desktop/hpc_sph_washington_edu.yml

```yaml
---
title: "SPH HPC Desktop"
cluster: "hpc_sph_washington_edu"
submit: submit/hpc_sph_washington_edu.yml.erb
attributes:
  desktop: "xfce"
  bc_email_on_started: null
  bc_queue: null
  bc_num_slots: 1
  sph_cpus:
    widget: "number_field"
    label: "Number of cores"
    value: 4
    help: Number of cores to allocate.
    min: 1
    max: 64
    step: 1
  sph_mem:
    widget: "number_field"
    label: "Memory [GiB]"
    value: 4
    help: Memory to allocate for job.
    min: 1
    max: 256
form:
  - bc_vnc_idle
  - desktop
  - node_type
  - bc_vnc_resolution
  - bc_num_hours
  - bc_num_slots
  - sph_cpus
  - sph_mem
  - auto_queues
  - auto_accounts
  - bc_queue
  - bc_email_on_started
```

Then, create our custom submission: /etc/ood/config/apps/bc_desktop/submit/hpc_sph_washington_edu.yml.erb

```
<%-
  cpus = sph_cpus.to_i
  mem = sph_mem.to_i
-%>
---
script:
  accounting_id: "<%= auto_accounts %>"
  queue_name: "<%= auto_queues %>"
  native:
    - "--cpus-per-task"
    - "<%= cpus %>"
    - "--mem"
    - "<%= mem * 1024 %>"
```

## Sandboxing Apache and Shibboleth

1. Apply sandboxing to Apache, /etc/systemd/system/apache2.service.d/override.conf
```
[Service]
ProtectProc=invisible
ProtectSystem=full
PrivateDevices=true
ProtectClock=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectKernelLogs=true
ProtectControlGroups=true
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```
2. Apply sandboxing to Shibboleth, /etc/systemd/system/shibd.service.d/override.conf
```
[Service]
ProtectProc=invisible
ProtectSystem=full
PrivateDevices=true
ProtectClock=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectKernelLogs=true
ProtectControlGroups=true
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```
3. Reload systemd configs
```bash
systemctl daemon-reload
```
4. Restart services...
```
systemctl restart apache2
systemctl restart shibd
```