-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [install](#install)
    -   [adjust firewall](#adjust-firewall)
    -   [configure](#configure)
    -   [enable ssl](#enable-ssl)
    -   [test](#test)
    -   [enable f2b jails](#enable-f2b-jails)
    -   [enable nagios checks](#enable-nagios-checks)
    -   [enable sudo access](#enable-sudo-access)
    -   [adjust log config](#adjust-log-config)

## Problem

Apache webserver needs to be installed on this new Ubuntu cluster frontend

## Solution

Install and configure Apache

## Notes

Among other references, installation and configuration steps are based on:

[Apache-install.cbs-david](Apache-install.cbs-david "wikilink")

## Steps taken

### install

As root, I installed apache and its dependencies:
``` bash
sudo -i
apt install -y apache2
```

### adjust firewall

I enabled access to https:
``` bash
ufw allow https/tcp
ufw reload
```

### configure

I adjusted permissions and ownership of the web data root directory:
``` bash
cd /var/www/
chgrp -R www-data html
chmod 2775 html
chmod g+r html/index.html
ls -al html/
```

'ls' output:
```
total 20
drwxrwsr-x 2 root www-data  4096 Aug 13 10:26 .
drwxr-xr-x 3 root root      4096 Aug 13 10:26 ..
-rw-r--r-- 1 root www-data 10671 Aug 13 10:26 index.html
```

I restarted apache ...
``` bash
cd
systemctl restart apache2
```

### enable ssl
I obtained an ssl cert and enabled its use. This process is logged separately.

[[Ssl-cert-28637.sph-login0]]

### test

In a web browser, I entered the URL:

<https://sph-login0.hpc.sph.washington.edu>

The site loaded as desired.

I did an SSL Labs "SSL Server Test" scan to ensure that it gets an A+ rating:

n/a -- the site is not accessible from ssllabs.com

<https://www.ssllabs.com/ssltest/analyze.html?d=sph-login0.hpc.sph.washington.edu>

### enable f2b jails

In order to enable apache-specific fail2ban jails, I created a defaults-local configuration file:
``` bash
vi /etc/fail2ban/jail.d/defaults-local.conf
cat /etc/fail2ban/jail.d/defaults-local.conf
```

'cat' output:
```
[apache-auth]
enabled = true
[apache-badbots]
enabled = true
[apache-noscript]
enabled = true
```

I restarted fail2ban and verified the configuration:
``` bash
systemctl restart fail2ban
fail2ban-client status
```

'status' output:
```
Status
|- Number of jail:	4
`- Jail list:	apache-auth, apache-badbots, apache-noscript, sshd
```

I viewed the status of the newly-enabled jails.

apache-auth:

``` bash
fail2ban-client status apache-auth
```

output:
```
Status for the jail: apache-auth
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	0
|  `- File list:	/var/log/apache2/error.log
`- Actions
   |- Currently banned:	0
   |- Total banned:	0
   `- Banned IP list:
```

apache-badbots:

``` bash
fail2ban-client status apache-badbots
```

output:
```
Status for the jail: apache-badbots
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	0
|  `- File list:	/var/log/apache2/other_vhosts_access.log /var/log/apache2/access.log
`- Actions
   |- Currently banned:	0
   |- Total banned:	0
   `- Banned IP list:
```

apache-noscript:

``` bash
fail2ban-client status apache-noscript
```

output:
```
Status for the jail: apache-noscript
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	0
|  `- File list:	/var/log/apache2/error.log
`- Actions
   |- Currently banned:	0
   |- Total banned:	0
   `- Banned IP list:
```

Note: If/when other apache logs are created, the jail configuration should be adjusted accordingly.

### enable nagios checks

nope. maybe later

### enable sudo access

I enabled sudo access for www-staff group members for various apache-related commands as follows.

nope, not applicable in this case

### adjust log config

For the Apache log directory and log files, for 'other' users I enabled read-execute and read permissions, respectively.

nope, not applicable in this case

### Sandbox Apache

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
2. Reload systemd configs
```bash
systemctl daemon-reload
```
3. Restart services...
```
systemctl restart apache2
```