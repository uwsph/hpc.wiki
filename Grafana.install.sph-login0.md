-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [install](#install)
    -   [configure](#configure)

## Problem

Grafana monitoring system and a Prometheus data source needs to be installed and configured on this new Ubuntu cluster frontend.

## Solution

Install Grafana and Prometheus

## Notes

Among other references, I based installation and configuration steps on:

<https://grafana.com/docs/grafana/latest/getting-started>

## Steps taken

### install

I installed and configured Grafana and Prometheus as follows.

Reference: <https://oastic.com/posts/how-to-monitor-an-ubuntu-server-with-grafana-and-prometheus>

I switched to root user:
``` bash
sudo -i
```

#### grafana

I installed some required packages.
``` bash
apt install -y apt-transport-https software-properties-common wget
```

I enabled the grafana repository.
``` bash
wget -q -O /usr/share/keyrings/grafana.key https://apt.grafana.com/gpg.key
echo "deb [signed-by=/usr/share/keyrings/grafana.key] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```

I resynchronized package index files:
``` bash
apt update
```

I installed grafana
``` bash
apt install -y grafana
```

I started and enabled grafana-server service:
``` bash
systemctl start grafana-server
systemctl enable grafana-server
```

#### prometheus

I installed prometheus and its node-exporter service.
``` bash
apt install -y prometheus prometheus-node-exporter
```

Then I downloaded its slurm-exporter service.

Reference: <https://github.com/vpenso/prometheus-slurm-exporter/blob/master/DEVELOPMENT.md>
``` bash
cd /var/tmp/
git clone https://github.com/vpenso/prometheus-slurm-exporter.git
```

I compiled the slurm-exporter service:
``` bash
cd prometheus-slurm-exporter
make
```

I copied the newly-generated service into place.
``` bash
cp -p bin/prometheus-slurm-exporter /usr/local/bin/
```

I made copies of two prometheus config files.
``` bash
cp -p /etc/prometheus/prometheus.yml /var/tmp
cp -p /etc/default/prometheus /etc/default/prometheus.orig
```

I edited the first file, adding service definitions:
``` bash
vi /etc/prometheus/prometheus.yml
diff /var/tmp/prometheus.yml /etc/prometheus/prometheus.yml
```

'diff' output:
```
40c40
<   - job_name: node
---
>   - job_name: node-exporter
44c44,50
<       - targets: ['localhost:9100']
---
>       - targets: ['sph-login0:9100']
>
>   - job_name: 'slurm-exporter'
>     scrape_interval:  60s
>     scrape_timeout:   60s
>     static_configs:
>       - targets: ['sph-login0:8080']
```

Note: Compute-node monitoring will be enabled later, by adding compute nodes as targets for the node-explorer job, in this manner:
```
[...]
  - job_name: node-exporter
    # If prometheus-node-exporter is installed, grab stats about the local
    # machine by default.
    static_configs:
      - targets: ['sph-login0:9100']
      - targets: ['sph-n01:9100']
      - targets: ['sph-n02:9100']
      - targets: ['sph-n03:9100']
      - targets: ['sph-n04:9100']
[...]
```

Note: Prometheus configuration was modified later. Reference: [jobstats.sph-login0#cgroup_exporter](jobstats.sph-login0#cgroup_exporter)

And I edited the second file, adjusting data retention time:
``` bash
vi /etc/default/prometheus
diff /etc/default/prometheus.orig /etc/default/prometheus
```

'diff' output:
```
5c5
< ARGS=""
---
> ARGS="--storage.tsdb.retention=100d"
```

Note: Default retention time is 15d

I copied a service file into place and edited it ...
``` bash
cp -p lib/systemd/prometheus-slurm-exporter.service /etc/systemd/system/
vi /etc/systemd/system/prometheus-slurm-exporter.service
diff lib/systemd/prometheus-slurm-exporter.service /etc/systemd/system/prometheus-slurm-exporter.service
```

'diff' output:
```
5c5
< ExecStart=/usr/bin/prometheus-slurm-exporter
---
> ExecStart=/bin/bash -c 'PATH=/opt/slurm/current/bin:/opt/slurm/current/sbin:$PATH exec /usr/local/bin/prometheus-slurm-exporter'
```

I loaded the new service file:
``` bash
systemctl daemon-reload
```

I started and enabled the newly-installed service ...
``` bash
systemctl start prometheus-slurm-exporter
systemctl enable prometheus-slurm-exporter
```

... and I restarted prometheus server itself:
``` bash
systemctl restart prometheus
```

### configure

I configured the application as follows.

#### firewall

For previous cluster builds, I enabled access to various grafana and prometheus ports at this point:
``` bash
ufw allow 3000
ufw allow 9090
ufw allow 9100
ufw allow 8080
```

However, I ultimately decided to enable access to *all* frontend/controller ports instead, but from the private compute subnet only. That will be done later, as part of the compute-node-deployment setup routine.

Reference: [[FAI-setup.sph-login0#firewall]]

#### reverse proxy

Grafana is reachable via http protocol at port 3000 by default. In order to use https protocol without specifying a port, I set up a reverse proxy as follows.

References:

<https://bobcares.com/blog/apache-grafana-reverse-proxy>

<https://medium.com/@ppranav164/how-proxypass-proxypassreverse-works-in-the-apache-server-11177fb68b4c>

I enabled various proxy-related modules.
``` bash
a2enmod proxy proxy_http proxy_balancer lbmethod_byrequests
```

I restarted apache:
``` bash
systemctl restart apache2
```

I created a site-configuration file.
``` bash
vi /etc/apache2/sites-available/grafana.conf
cat /etc/apache2/sites-available/grafana.conf
```

'cat' output:
```
# grafana proxy
ProxyPreserveHost On
ProxyPass /grafana http://localhost:3000
ProxyPassReverse /grafana http://localhost:3000
```

I enabled the site.
``` bash
a2ensite grafana.conf
```

I reloaded apache.
``` bash
systemctl reload apache2
```

I updated the grafana server config file.
``` bash
cp -p /etc/grafana/grafana.ini /var/tmp/
vi /etc/grafana/grafana.ini
diff /var/tmp/grafana.ini /etc/grafana/grafana.ini
```

'diff' output:
```
52c52
< ;root_url = %(protocol)s://%(domain)s:%(http_port)s/
---
> root_url = %(protocol)s://%(domain)s:%(http_port)s/grafana
```

I restarted grafana.
``` bash
systemctl restart grafana-server
```

To verify, went to the newly-configured proxy urL

<https://sph-login0.hpc.sph.washington.edu/grafana>

The site loaded as expected.

#### password

At the login screen, I entered the default user name and temporary password ...
```
username: admin
password: admin
```

... and hit [Log in]

At the subsequent change-password prompt, I entered a new password and confirmed it ...
```
New password: < new password >
Confirm new password: < new password >
```

... then I hit [Submit]

A welcome screen was displayed.

Note: The new pw is in keepass: current -> HSB -> app - grafana

#### data source

I set up a data source as follows.

Reference: <https://oastic.com/posts/how-to-monitor-an-ubuntu-server-with-grafana-and-prometheus/#setting-up-the-prometheus-data-source>

At the welcome screen, I clicked [Add your first data source]

At the data-source screen, I clicked [Prometheus]

On the resulting Prometheus settings page, in the Connection section, I entered ...
```
Prometheus server URL: http://localhost:9090
```
... then at the bottom of the page, I clicked [Save & test]

A success message was displayed: "Successfully queried the Prometheus API."

#### dashboards

I set up dashboards as follows.

Reference: <https://oastic.com/posts/how-to-monitor-an-ubuntu-server-with-grafana-and-prometheus/#creating-the-new-dashboard>

##### node-explorer

I went to the three-bar "hamburger" menu (upper left corner of the screen) and selected "Dashboards"

On the dashboards page, I clicked [Create Dashboard]

On the resulting page I clicked [Import Dashboard]

... then I entered the dashboard ID "1860" and clicked [Load]

On the resulting options page, in the data-source drop-down menu I selected "Prometheus" and clicked [Import]

The Node Explorer dashboard was displayed.

##### slurm-explorer

Reference: <https://grafana.com/grafana/dashboards/4323-slurm-dashboard>

I returned to the "hamburger" menu -> Dashboards

I refreshed the dashboards page, noting that the node-explorer dashboard was now listed.

In the New drop-down menu, I selected "New Dashboard"

On the resulting page I clicked [Import Dashboard]

... then I entered the dashboard ID "4323" and clicked [Load]

On the resulting options page, in the data-source drop-down menu I selected "Prometheus" and clicked [Import]

The Slurm Explorer dashboard was displayed.

#### ldap auth

I enabled ldap auth for grafana as follows.

I updated the grafana server config file.
``` bash
cp -p /etc/grafana/grafana.ini /var/tmp/
vi /etc/grafana/grafana.ini
diff /var/tmp/grafana.ini /etc/grafana/grafana.ini
```

'diff' output:
```
805c805
< ;enabled = false
---
> enabled = true
```

I updated the ldap config file:
``` bash
cp -p /etc/grafana/ldap.toml /var/tmp/
vi /etc/grafana/ldap.toml
diff /var/tmp/ldap.toml /etc/grafana/ldap.toml
```

'diff' output:
```
7c7
< host = "127.0.0.1"
---
> host = "ezra.netid.washington.edu leia.netid.washington.edu kanan.netid.washington.edu ahsoka.netid.washington.edu obiwan.netid.washington.edu"
9c9
< port = 389
---
> port = 636
11c11
< use_ssl = false
---
> use_ssl = true
28c28
< bind_dn = "cn=admin,dc=grafana,dc=org"
---
> bind_dn = "CN=bstatweb,OU=UWNetID,DC=netid,DC=washington,DC=edu"
31c31
< bind_password = 'grafana'
---
> #bind_password = 'grafana'
33c33
< # bind_password = '$__env{LDAP_BIND_PASSWORD}'
---
> bind_password = '$__env{LDAP_BIND_PASSWORD}'
39c39
< search_filter = "(cn=%s)"
---
> search_filter = "(&(|(sAMAccountName=%s)(mail=%s))(objectClass=user))"
42c42
< search_base_dns = ["dc=grafana,dc=org"]
---
> search_base_dns = ["DC=netid,DC=washington,DC=edu"]
55,56c55,56
< member_of = "memberOf"
< email =  "email"
---
> #member_of = "memberOf"
> email =  "mail"
```

Note: Current ldap hosts can be identified with the 'nslookup' command:
``` bash
nslookup -type=srv _ldap._tcp.netid.washington.edu
```

I added the bind password to the grafana server environment file:
``` bash
cp -p /etc/default/grafana-server /var/tmp/
vi /etc/default/grafana-server
diff /var/tmp/grafana-server /etc/default/grafana-server
```

'diff' output:
```
24a25,27
>
> # pw
> LDAP_BIND_PASSWORD=<from keepass>
```

I restarted grafana.
``` bash
systemctl restart grafana-server
```

To verify, I went to the login page ...

<https://sph-login0.hpc.sph.washington.edu/grafana/login>

... and entered my netid user name and password.

I was logged in successfully.
