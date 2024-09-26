-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [install cert files](#install-cert-files)
    -   [enable cert](#enable-cert)
    -   [test](#test)
    -   [record cert status](#record-cert-status)
    -   [set renewal reminder](#set-renewal-reminder)

## Problem

An inCommon SSL cert needs to be installed for this new server.

## Solution

Install inCommon SSL cert

## Notes

A wildcard cert was obtained previously:

[[Ssl-cert-28637.sph-login0]]

## Steps taken

### install cert files

I logged on to an infrastructure server (sph-infra0) and became root, then I copied the apache-specific certificate-storage directory to this system:
``` bash
ssh -l sadm_rmoulton sph-infra0.hpc.sph.washington.edu
sudo -i
rsync -a /etc/ssl/apache sph-www0:/etc/ssl/
```

Back on this system, I viewed the cert files:
``` bash
tree -a /etc/ssl/apache
```

output:
```
/etc/ssl/apache
├── certs
│   ├── ic-intermediate.crt
│   ├── sph-hpc.crt -> /etc/ssl/apache/certs/sph-hpc.crt-28637
│   └── sph-hpc.crt-28637
├── misc
│   └── sph-hpc.csr
└── private
    └── sph-hpc.key

4 directories, 5 files
```

### enable cert

With the new certificate in place, I enabled it for apache use as follows.

I configured the apache default-ssl site, specifying the newly-obtained certificate, along with its corresponding key and the incommon cert:
``` bash
cd /etc/apache2/sites-available/
cp -p default-ssl.conf /var/tmp/
vi default-ssl.conf
diff /var/tmp/default-ssl.conf default-ssl.conf
```

Note: I left Strict-Transport-Security disabled for the moment; I plan to enable it later.

Reference: <https://https.cio.gov/hsts/>

'diff' output:
```
1a2
> 	#Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
24a26,28
> 	SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2
> 	SSLCipherSuite ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!3DES:!MD5:!PSK:!SHA1:!SHA256:!SHA384
> 	SSLHonorCipherOrder on
31,32c35,36
< 	SSLCertificateFile      /etc/ssl/certs/ssl-cert-snakeoil.pem
< 	SSLCertificateKeyFile   /etc/ssl/private/ssl-cert-snakeoil.key
---
> 	SSLCertificateFile      /etc/ssl/apache/certs/sph-hpc.crt
> 	SSLCertificateKeyFile   /etc/ssl/apache/private/sph-hpc.key
41c45
< 	#SSLCertificateChainFile /etc/apache2/ssl.crt/server-ca.crt
---
> 	SSLCertificateChainFile /etc/ssl/apache/certs/ic-intermediate.crt
```

I enabled the ssl module:
``` bash
a2enmod ssl
```

output:
```
Considering dependency mime for ssl:
Module mime already enabled
Considering dependency socache_shmcb for ssl:
Enabling module socache_shmcb.
Enabling module ssl.
See /usr/share/doc/apache2/README.Debian.gz on how to configure SSL and create self-signed certificates.
To activate the new configuration, you need to run:
  systemctl restart apache2
```

I enabled the default ssl site:
``` bash
a2ensite default-ssl.conf
```

output:
```
Enabling site default-ssl.
To activate the new configuration, you need to run:
  systemctl reload apache2
```

I enabled the headers module:

Note: It is required for the "Header" directive in the above ssl site config file.
``` bash
a2enmod headers
```

output:
```
Enabling module headers.
To activate the new configuration, you need to run:
  systemctl restart apache2
```

I reloaded and restarted apache:
``` bash
systemctl reload apache2
systemctl restart apache2
```

### test

In a web browser (Chrome), I entered the following URL:

<https://sph-www0.hpc.sph.washington.edu>

The site loaded.

In the browser address field, I clicked the lock symbol next to the URL

in the pop-up window, I clicked [Certificate (Valid)]

The Certificate Viewer pop-up window was displayed:

[[File:Incommon-ssl-cert-sph-hpc-28637.jpg]]

I closed all of the pop-up windows.

### record cert status

I updated the procedure used to track cert status:

nope

### set renewal reminder

nope

On the BITE events calendar, I added a cert-renewal reminder for an appropriate date (a few days prior to expiration).