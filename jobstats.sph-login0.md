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