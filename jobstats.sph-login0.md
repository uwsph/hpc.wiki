# References

- https://github.com/PrincetonUniversity/jobstats
- https://github.com/treydock/cgroup_exporter

# cgroup_exporter

1. Download and copy the binary to the shared /usr/local/bin
```bash
wget https://github.com/treydock/cgroup_exporter/releases/download/v1.0.0-rc.4/cgroup_exporter-1.0.0-rc.4.linux-amd64.tar.gz
tar zxf cgroup_exporter-1.0.0-rc.4.linux-amd64.tar.gz 
chown -R root:root cgroup_exporter-1.0.0-rc.4.linux-amd64
cd cgroup_exporter-1.0.0-rc.4.linux-amd64/
cp -p cgroup_exporter /usr/local/bin/
```
2. Create a Systemd service file, /usr/local/src/cgroup_exporter-1.0.0-rc.4.linux-amd64/cgroup_exporter.service
```
[Unit]
Description=Prometheus cgroups Exporter

[Service]
ExecStart=/usr/local/bin/cgroup_exporter --config.paths /user.slice
Restart=always
RestartSec=15
User=nobody
Group=nogroup

[Install]
WantedBy=multi-user.target
```
3. Install service on nodes...
```
pdsh -w sph-n0[1-4] 'cp -p /usr/local/src/cgroup_exporter-1.0.0-rc.4.linux-amd64/cgroup_exporter.service /etc/systemd/system/; systemctl daemon-reload; systemctl enable cgroup_exporter.service; systemctl start cgroup_exporter.service'
```
4. Install service on login node..
```
cp -p /usr/local/src/cgroup_exporter-1.0.0-rc.4.linux-amd64/cgroup_exporter.service /etc/systemd/system/; systemctl daemon-reload; systemctl enable cgroup_exporter.service; systemctl start cgroup_exporter.service
```
5. Update Prometheus configuration (/etc/prometheus/prometheus.yml) to scrape the new service, and include a cluster label
```yaml
  - job_name: node-exporter
    # If prometheus-node-exporter is installed, grab stats about the local
    # machine by default.
    static_configs:
      - targets: ['sph-login0:9100']
      - targets: ['sph-n01:9100']
      - targets: ['sph-n02:9100']
      - targets: ['sph-n03:9100']
      - targets: ['sph-n04:9100']
      - labels:
          cluster: sph-demo

  - job_name: cgroup-exporter
    static_configs:
      - targets: ['sph-login0:9306']
      - targets: ['sph-n01:9306']
      - targets: ['sph-n02:9306']
      - targets: ['sph-n03:9306']
      - targets: ['sph-n04:9306']
      - labels: 
          cluster: sph-demo
```
6. Restart prometheus
```
systemctl restart prometheus
```

# jobstats

## Create Directories
```bash
cd /opt
mkdir jobstats
cd jobstats/
```

## Python Dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install requests blessed
```
## Clone Repo
```bash
git clone https://github.com/PrincetonUniversity/jobstats.git
```
