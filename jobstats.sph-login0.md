# References

- https://github.com/PrincetonUniversity/jobstats
- https://github.com/treydock/cgroup_exporter

# Enable cgroup based resource constrains in Slurm

1. Add cgroup TaskPlugin, /opt/slurm/current/etc/slurm.conf
```
TaskPlugin=task/cgroup,task/affinity
```
2.Constrain CPU and RAM, /opt/slurm/current/etc/cgroup.conf
```
ConstrainCores=yes
ConstrainRAMSpace=yes
```
3. Reload config
```
scontrol reconfigure
```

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
ExecStart=/usr/local/bin/cgroup_exporter --config.paths /slurm
Restart=always
RestartSec=15

[Install]
WantedBy=multi-user.target
```
3. Install service on nodes...
```
pdsh -w sph-n0[1-4] 'cp -p /usr/local/src/cgroup_exporter-1.0.0-rc.4.linux-amd64/cgroup_exporter.service /etc/systemd/system/; systemctl daemon-reload; systemctl enable cgroup_exporter.service; systemctl start cgroup_exporter.service'
```
4. Update Prometheus configuration (/etc/prometheus/prometheus.yml) to scrape the new service, and include a cluster label
```yaml
  - job_name: node-exporter
    # If prometheus-node-exporter is installed, grab stats about the local
    # machine by default.
    static_configs:
      - targets: 
        - 'sph-login0:9100'
        - 'sph-n01:9100'
        - 'sph-n02:9100'
        - 'sph-n03:9100'
        - 'sph-n04:9100'
        labels:
          cluster: sph-demo

  - job_name: cgroup-exporter
    static_configs:
      - targets: 
        - 'sph-n01:9306'
        - 'sph-n02:9306'
        - 'sph-n03:9306'
        - 'sph-n04:9306'
        labels: 
          cluster: sph-demo
```
5. Restart prometheus
```
systemctl restart prometheus
```

## SPH modified exporter

Based on the exporter from OSC, but adds the jobid label needed by jobstats.

```bash
cd /usr/local/src/
git clone https://github.com/jtyocum/cgroup_exporter.git jtyocum_cgroup_exporter
cd jtyocum_cgroup_exporter/
git checkout jobstats
go build
cd /usr/local/bin/
mv cgroup_exporter cgroup_exporter_BAK-1.0.0rc4
cp -p ../src/jtyocum_cgroup_exporter/cgroup_exporter .
```

# jobstats

1. Create Directories
```bash
cd /opt
mkdir jobstats
cd jobstats/
```
2. Python Dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install requests blessed
```
3. Clone Repo
```bash
git clone https://github.com/PrincetonUniversity/jobstats.git
```
4. Copy executable from the git repo
```bash
mkdir bin
cd bin/
cp -p ../jobstats/jobstats .
cp -p ../jobstats/jobstats.py .
chmod +x jobstats
```
5. Create a config file (config.py)...
```
##########################
## JOBSTATS CONFIG FILE ##
##########################

# prometheus server address and port
PROM_SERVER = "http://localhost:9090"

# number of seconds between measurements
SAMPLING_PERIOD = 30

# threshold values for red versus black notes
GPU_UTIL_RED   = 15  # percentage
GPU_UTIL_BLACK = 25  # percentage
CPU_UTIL_RED   = 65  # percentage
CPU_UTIL_BLACK = 80  # percentage
TIME_EFFICIENCY_RED   = 40  # percentage
TIME_EFFICIENCY_BLACK = 70  # percentage
MIN_MEMORY_USAGE      = 70  # percentage
MIN_RUNTIME_SECONDS   = 10 * SAMPLING_PERIOD  # seconds

# translate cluster names in Slurm DB to informal names
CLUSTER_TRANS = {}  # if no translations then use an empty dictionary
CLUSTER_TRANS_INV = dict(zip(CLUSTER_TRANS.values(), CLUSTER_TRANS.keys()))

# maximum number of characters to display in jobname
MAX_JOBNAME_LEN = 64

# default CPU memory per core in bytes for each cluster
# if unsure then use memory per node divided by cores per node
DEFAULT_MEM_PER_CORE = {"sph-demo":11446087844}

# number of CPU-cores per node for each cluster
# this will eventually be replaced with explicit values for each node
CORES_PER_NODE = {"sph-demo":12}


#########################################################################################
##                               C U S T O M    N O T E S                              ##
##                                                                                     ##
## Be sure to work from the examples. Pay attention to the different quote characters  ##
## when f-strings are involved.                                                        ##
#########################################################################################
NOTES = []

# zero GPU utilization (single GPU jobs)
condition = 'self.gpus and (self.diff > c.MIN_RUNTIME_SECONDS) and num_unused_gpus > 0 ' \
            'and self.gpus == 1'
note = ("This job did not use the GPU. Please resolve this " \
        "before running additional jobs. Wasting " \
        "resources prevents other users from getting their work done " \
        "and it causes your subsequent jobs to have a lower priority. " \
        "Is the code GPU-enabled? " \
        "Please consult the documentation for the software. For more info:",
        "https://researchcomputing.princeton.edu/support/knowledge-base/gpu-computing")
style = "bold-red"
NOTES.append((condition, note, style))

# zero GPU utilization (multi-GPU jobs)
condition = 'self.gpus and (self.diff > c.MIN_RUNTIME_SECONDS) and num_unused_gpus > 0 ' \
            'and self.gpus > 1'
note = ('f"This job did not use {num_unused_gpus} of the {self.gpus} allocated GPUs. "' \
        '"Please resolve this before running additional jobs. "' \
        '"Wasting resources prevents other users from getting their work done "' \
        '"and it causes your subsequent jobs to have a lower priority. Is the "' \
        '"code capable of using multiple GPUs? Please consult the documentation for "' \
        '"the software. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/gpu-computing")
style = "bold-red"
NOTES.append((condition, note, style))

# low GPU utilization (ondemand and salloc)
condition = '(not zero_gpu) and self.gpus and (self.gpu_utilization <= c.GPU_UTIL_RED) ' \
            'and interactive_job and (self.diff / SECONDS_PER_HOUR > 12)'
note = ('f"The overall GPU utilization of this job is only {round(self.gpu_utilization)}%. "' \
        'f"This value is low compared to the cluster mean value of 50%. Please "' \
        'f"do not create \"salloc\" or OnDemand sessions for more than 12 hours unless you "' \
        'f"plan to work intensively during the entire period. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/gpu-computing#util")
style = "bold-red"
NOTES.append((condition, note, style))

# low GPU utilization (batch jobs)
condition = '(not zero_gpu) and self.gpus and (self.gpu_utilization <= c.GPU_UTIL_RED) ' \
            'and (not interactive_job)'
note = ('f"The overall GPU utilization of this job is only {round(self.gpu_utilization)}%. "' \
        '"This value is low compared to the cluster mean value of 50%. Please "' \
        '"investigate the reason for the low utilization. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/gpu-computing#util")
style = "bold-red"
NOTES.append((condition, note, style))

# low CPU utilization (black, more than one core)
condition = '(not zero_cpu) and (not self.gpus) and (self.cpu_efficiency <= c.CPU_UTIL_BLACK) ' \
            'and (self.cpu_efficiency > c.CPU_UTIL_RED) and int(self.ncpus) > 1'
note = ('f"The overall CPU utilization of this job is {ceff}%. This value "' \
        'f"is{somewhat}low compared to the target range of "' \
        'f"90% and above. Please investigate the reason for the low efficiency. "' \
        '"For instance, have you conducted a scaling analysis? For more info:"',
        "https://researchcomputing.princeton.edu/get-started/cpu-utilization")
style = "normal"
NOTES.append((condition, note, style))

# low CPU utilization (red, more than one core)
condition = '(not zero_cpu) and (not self.gpus) and (self.cpu_efficiency < c.CPU_UTIL_RED) ' \
            'and (int(self.ncpus) > 1)'
note = ('f"The overall CPU utilization of this job is {ceff}%. This value "' \
        'f"is{somewhat}low compared to the target range of "' \
        'f"90% and above. Please investigate the reason for the low efficiency. "' \
        '"For instance, have you conducted a scaling analysis? For more info:"',
        "https://researchcomputing.princeton.edu/get-started/cpu-utilization")
style = "bold-red"
NOTES.append((condition, note, style))

# low CPU utilization (black, serial job)
condition = '(not zero_cpu) and (not self.gpus) and (self.cpu_efficiency <= c.CPU_UTIL_BLACK) ' \
            'and (self.cpu_efficiency > c.CPU_UTIL_RED) and int(self.ncpus) == 1'
note = ('f"The overall CPU utilization of this job is {ceff}%. This value "' \
        'f"is{somewhat}low compared to the target range of "' \
        'f"90% and above. Please investigate the reason for the low efficiency. "' \
        '"For more info:"',
        "https://researchcomputing.princeton.edu/get-started/cpu-utilization")
style = "normal"
NOTES.append((condition, note, style))

# low CPU utilization (red, serial job)
condition = '(not zero_cpu) and (not self.gpus) and (self.cpu_efficiency < c.CPU_UTIL_RED) ' \
            'and (int(self.ncpus) == 1)'
note = ('f"The overall CPU utilization of this job is {ceff}%. This value "' \
        'f"is{somewhat}low compared to the target range of "' \
        'f"90% and above. Please investigate the reason for the low efficiency. "' \
        '"For more info:"',
        "https://researchcomputing.princeton.edu/get-started/cpu-utilization")
style = "bold-red"
NOTES.append((condition, note, style))

# out of memory
condition = 'self.state == "OUT_OF_MEMORY"'
note = ("This job failed because it needed more CPU memory than the amount that " \
        "was requested. The solution is to resubmit the job while " \
        "requesting more CPU memory by " \
        "modifying the --mem-per-cpu or --mem Slurm directive. For more info: ",
        "https://researchcomputing.princeton.edu/support/knowledge-base/memory")
style = "bold-red"
NOTES.append((condition, note, style))

# timeout
condition = 'self.state == "TIMEOUT"'
note = ("This job failed because it exceeded the time limit. If there are no " \
        "other problems then the solution is to increase the value of the " \
        "--time Slurm directive and resubmit the job. For more info:",
        "https://researchcomputing.princeton.edu/support/knowledge-base/slurm")
style = "bold-red"
NOTES.append((condition, note, style))

# excessive run time limit (red)
condition = 'self.time_eff_violation and self.time_efficiency <= c.TIME_EFFICIENCY_RED'
note = ('f"This job only needed {self.time_efficiency}% of the requested time "' \
        'f"which was {self.human_seconds(SECONDS_PER_MINUTE * self.timelimitraw)}. "' \
        '"For future jobs, please request less time by modifying "' \
        '"the --time Slurm directive. This will "' \
        '"lower your queue times and allow the Slurm job scheduler to work more "' \
        '"effectively for all users. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/slurm")
style = "bold-red"
NOTES.append((condition, note, style))

# excessive run time limit (black)
condition = 'self.time_eff_violation and self.time_efficiency > c.TIME_EFFICIENCY_RED'
note = ('f"This job only needed {self.time_efficiency}% of the requested time "' \
        'f"which was {self.human_seconds(SECONDS_PER_MINUTE * self.timelimitraw)}. "' \
        '"For future jobs, please request less time by modifying "' \
        '"the --time Slurm directive. This will "' \
        '"lower your queue times and allow the Slurm job scheduler to work more "' \
        '"effectively for all users. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/slurm")
style = "normal"
NOTES.append((condition, note, style))

# somewhat low GPU utilization
condition = '(not zero_gpu) and self.gpus and (self.gpu_utilization < c.GPU_UTIL_BLACK) and ' \
            '(self.gpu_utilization > c.GPU_UTIL_RED) and (self.diff > c.MIN_RUNTIME_SECONDS)'
note = ('f"The overall GPU utilization of this job is {round(self.gpu_utilization)}%. "' \
        '"This value is somewhat low compared to the cluster mean value of 50%. For more info:"',
        'https://researchcomputing.princeton.edu/support/knowledge-base/gpu-computing#util')
style = "normal"
NOTES.append((condition, note, style))

# excess CPU memory
condition = '(not zero_gpu) and (not zero_cpu) and (cpu_memory_utilization < c.MIN_MEMORY_USAGE) ' \
            'and (gb_per_core > (mpc / 1024**3) - 2) and (total > mpc) and gpu_show and ' \
            '(not self.partition == "datascience") and (not self.partition == "mig") and ' \
            '(self.state != "OUT_OF_MEMORY") and (cores_per_node < cpn) and ' \
            '(self.diff > c.MIN_RUNTIME_SECONDS)'
note = ('f"This job {opening} of the {self.cpu_memory_formatted(with_label=False)} "' \
        '"of total allocated CPU memory. "' \
        '"For future jobs, please allocate less memory by using a Slurm directive such "' \
        'f"as --mem-per-cpu={self.rounded_memory_with_safety(gb_per_core_used)}G or "' \
        'f"--mem={self.rounded_memory_with_safety(gb_per_node_used)}G. "' \
        '"This will reduce your queue times and make the resources available to "' \
        '"other users. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/memory")
style = "normal"
NOTES.append((condition, note, style))

# serial jobs wasting multiple cpu-cores
condition = '(self.nnodes == "1") and (int(self.ncpus) > 1) and (not self.gpus) and (serial_ratio > 0.85 ' \
            'and serial_ratio < 1.1)'
note = ('f"The CPU utilization of this job ({self.cpu_efficiency}%) is{approx}equal "' \
        '"to 1 divided by the number of allocated CPU-cores "' \
        'f"(1/{self.ncpus}={round(eff_if_serial)}%). This suggests that you may be "' \
        '"running a code that can only use 1 CPU-core. If this is true then "' \
        '"allocating more than 1 CPU-core is wasteful. Please consult the "' \
        '"documentation for the software to see if it is parallelized. For more info:"',
        "https://researchcomputing.princeton.edu/support/knowledge-base/parallel-code")
style = "normal"
NOTES.append((condition, note, style))

# job ran in the test queue
condition = '"test" in self.qos or "debug" in self.qos'
note = ('f"This job ran in the {self.qos} QOS. Each user can only run a small number of "' \
        '"jobs simultaneously in this QOS. For more info:"',
        'https://researchcomputing.princeton.edu/support/knowledge-base/job-priority#test-queue')
style = "normal"
NOTES.append((condition, note, style))

# more details for sph-demo
condition = '(self.cluster == "sph-demo")'
note = ("For additional job metrics including metrics plotted against time:",
        "https://ondemand.hpc.sph.washington.edu/pun/sys/jobstats  (VPN required)")
style = "normal"
NOTES.append((condition, note, style))

# example of a simple note that is always displayed
condition = 'True'
note = "Have a nice day!"
style = "normal"
NOTES.append((condition, note, style))
```

# Grafana dashboards

The jobstats Grafana integration builds upon the Open OnDemand integration.

## Prometheus changes

- https://grafana.com/grafana/dashboards/12093-ondemand-clusters/

1. Create recording rules file (/etc/prometheus/ondemand_rules.yml)
```yaml
groups:
  - name: node
    rules:
    - record: node:cpus:count
      expr: count by(host,cluster,role) (node_cpu_info)
    - record: node:cpu_load_user:avg5m
      expr: avg by (host,cluster,role)(irate(node_cpu_seconds_total{mode="user"}[5m]))
    - record: node:cpu_load_system:avg5m
      expr: avg by (host,cluster,role)(irate(node_cpu_seconds_total{mode="system"}[5m]))
    - record: node:cpu_load_iowait:avg5m
      expr: avg by (host,cluster,role)(irate(node_cpu_seconds_total{mode="iowait"}[5m]))
    - record: node:cpu_load_total:avg5m
      expr: 1 - avg by (host,cluster,role)(irate(node_cpu_seconds_total{mode="idle"}[5m]))
    - record: node:network_received_rate_bytes
      expr: irate(node_network_receive_bytes_total[5m])
    - record: node:network_transmit_rate_bytes
      expr: irate(node_network_transmit_bytes_total[5m])

  - name: cgroup
    rules:
    - record: cgroup:cpu_user_seconds:irate5m
      expr: (irate(cgroup_cpu_user_seconds[5m]) / cgroup_cpus) * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:cpu_system_seconds:irate5m
      expr: (irate(cgroup_cpu_system_seconds[5m]) / cgroup_cpus) * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:cpu_total_seconds:irate5m
      expr: (irate(cgroup_cpu_total_seconds[5m]) / cgroup_cpus) * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:memory_used_bytes
      expr: cgroup_memory_used_bytes * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:memory_total_bytes
      expr: cgroup_memory_total_bytes * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:memory_rss_bytes
      expr: cgroup_memory_rss_bytes * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:memory_cache_bytes
      expr: cgroup_memory_cache_bytes * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
    - record: cgroup:swap_used_bytes
      expr: (cgroup_memsw_used_bytes - cgroup_memory_used_bytes) * on(cgroup, host) group_left(jobid,uid,username) cgroup_info
```
2. Modify Prometheus config to load rules, and add the necessary relabel_configs (diff showing changes):
```
root@sph-login0:/etc/prometheus# diff prometheus.yml prometheus.yml.BAK_JTY-20241007 
23d22
<   - "ondemand_rules.yml"
44,48d42
<     relabel_configs:
<       - source_labels: ['__address__']
<         regex: '([^.]+):.*'
<         replacement: '$1'
<         target_label: host
59d52
< 
61,65d53
<     relabel_configs:
<       - source_labels: ['__address__']
<         regex: '([^.]+):.*'
<         replacement: '$1'
<         target_label: host
76,80d63
<     relabel_configs:
<       - source_labels: ['__address__']
<         regex: '([^.]+):.*'
<         replacement: '$1'
<         target_label: host
85,88d67
<         labels:
<           cluster: sph-demo
<           environment: production
< 
```

Or, in full form...

```
  - job_name: node-exporter
    # If prometheus-node-exporter is installed, grab stats about the local
    # machine by default.
    relabel_configs:
      - source_labels: ['__address__']
        regex: '([^.]+):.*'
        replacement: '$1'
        target_label: host
    static_configs:
      - targets: 
        - 'sph-login0:9100'
        - 'sph-n01:9100'
        - 'sph-n02:9100'
        - 'sph-n03:9100'
        - 'sph-n04:9100'
        labels:
          cluster: sph-demo


  - job_name: cgroup-exporter
    relabel_configs:
      - source_labels: ['__address__']
        regex: '([^.]+):.*'
        replacement: '$1'
        target_label: host
    static_configs:
      - targets: 
        - 'sph-n01:9306'
        - 'sph-n02:9306'
        - 'sph-n03:9306'
        - 'sph-n04:9306'
        labels: 
          cluster: sph-demo

  - job_name: 'slurm-exporter'
    relabel_configs:
      - source_labels: ['__address__']
        regex: '([^.]+):.*'
        replacement: '$1'
        target_label: host
    scrape_interval:  60s
    scrape_timeout:   60s
    static_configs:
      - targets: ['sph-login0:8080']
        labels:
          cluster: sph-demo
          environment: production

```

## OnDemand dashboard

1. Login to Grafana as an admin
2. Go to Dashboards > New > Import
3. Import the ID 12093

After importing, set the "cluster" variable to reflect our clusters..

1. Click on Settings
2. Go to Variables
3. Select "cluster", for "custom all value" set it to "sph-demo"

Enable anonymous access in Grafana

1. Edit /etc/grafana/grafana.ini, set the following:
```
[auth.anonymous]
# enable anonymous access
enabled = true

# specify organization name that should be used for unauthenticated users
org_name = Main Org.

# specify role for unauthenticated users
org_role = Viewer
```
2. Then, further down in the config, enable embedding:
```
allow_embedding = true
```
3. Restart Grafana
```
systemctl restart grafana-server
```

## Jobstats dashboard

1. Download the dashboard in raw json, https://github.com/PrincetonUniversity/jobstats/blob/main/grafana/Single_Job_Stats.json
2. Login to Grafana as an admin
3. Go to Dashboards > New > Import
4. Import the JSON file you downloaded

## Configure OnDemand to integrate Grafana

Modify the cluster configuration on sph-www0, /etc/ood/config/clusters.d/hpc_sph_washington_edu.yml. Add the following:
```
   custom:
     grafana:
       host: "https://login.hpc.sph.washington.edu/grafana"
       orgId: 1
       dashboard:
         name: "ondemand-clusters"
         uid: "aaba6Ahbauquag"
         panels:
           cpu: 20
           memory: 24
       labels:
         cluster: "cluster"
         host: "host"
         jobid: "jobid"
       cluster_override: "sph-demo"
```

## Install jobstats OOD app

1. tar the app
```
cd /opt/jobstats/jobstats/
tar czf ../ood-jobstats.tgz ood-jobstats-helper/
```
2. scp the app to the ondemand server
```
cd ..
scp ood-jobstats.tgz jtyocum@ondemand.hpc.sph.washington.edu:~/
```
3. Unpack the app on the ondemand server
```
cd /var/www/ood/apps/sys/
tar zxf /home/users/jtyocum/ood-jobstats.tgz 
mv ood-jobstats-helper jobstats
```
4. Gemfile.lock was out of date, didn't reflect gems included with current OOD
```
cd /var/www/ood/apps/sys/jobstats/
rm Gemfile.lock 
chmod o+w .
```
5. Access the jobstats app from OOD, to generate a new Gemfile.lock. Then, secure the files.
```bash
chmod o-w .
chown root:root Gemfile.lock
```
5. Edit /var/www/ood/apps/sys/jobstats/command.rb. Update the path for "sacct" to reflect our installed location. Also need to hardcode the cluster name. Example:
```
  def to_s(jobid, cluster)
    "/opt/slurm/current/bin/sacct -P -n -X -o start,end,jobid,jobidraw -M %s -j %s" % ['sph-demo', jobid]
  end
```
