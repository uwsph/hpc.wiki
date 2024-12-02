-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [request](#request)
    -   [install](#install)
    -   [configure](#configure)

## Problem

Duo 2FA needs to be installed and configured on this new Ubuntu cluster frontend.

## Solution

Install Duo

## Notes

Among other references, I based installation and configuration steps on:

<https://wiki.cac.washington.edu/display/infra/Departmental+Duo+Integrations>

<https://itconnect.uw.edu/guides-by-topic/security-authentication/authn/2fa-for-systems>

<https://duo.com/docs/duounix>

<https://joshua-d-miller.com/configuring-ubuntu-server-for-active-directory-authentication-with-duo>

## Steps taken

### request

Based on UW IT instructions (referenced above), I submitted a request for Duo integration with SPH HPC systems. After a few workdays, the request was granted and a temporary link to the required integration credentials was provided. I retrieved the info and saved it to this system, in the root user's home directory.

### install

I installed and configured Duo as follows.

I switched to root user:
``` bash
sudo -i
```

I enabled the duo repository.
``` bash
echo 'deb [arch=amd64] https://pkg.duosecurity.com/Ubuntu noble main' >> /etc/apt/sources.list.d/duosecurity.list 
curl -s https://duo.com/DUO-GPG-PUBLIC-KEY.asc | sudo gpg --dearmor -o  /etc/apt/trusted.gpg.d/duo.gpg
```

I resynchronized package index files:
``` bash
apt update
```

I installed duo.
``` bash
apt install -y duo-unix
```

### configure

I configured the application as follows.

I edited the PAM config file:
``` bash
cp -p /etc/duo/pam_duo.conf /etc/duo/pam_duo.conf.release
vi /etc/duo/pam_duo.conf
diff /etc/duo/pam_duo.conf.release /etc/duo/pam_duo.conf
```

'diff' output:
```
4c4
< ikey =
---
> ikey = <actual-ikey-from-UWIT>
6c6
< skey =
---
> skey = <actual-skey-from-UWIT>
8c8
< host =
---
> host = <actual-host-from-UWIT>
```

I edited the sshd config file:
``` bash
cp -p /etc/ssh/sshd_config /var/tmp/
vi /etc/ssh/sshd_config
diff /var/tmp/sshd_config /etc/ssh/sshd_config
```

'diff' output:
```
78c78
< KbdInteractiveAuthentication no
---
> KbdInteractiveAuthentication yes
```

I restarted SSH.
``` bash
systemctl restart ssh
```

I edited the PAM common-auth config file:
``` bash
cp -p /etc/pam.d/common-auth /var/tmp/
vi /etc/pam.d/common-auth
diff /var/tmp/common-auth /etc/pam.d/common-auth
```

'diff' output:
```
17,18c17,19
< auth	[success=2 default=ignore]	pam_unix.so nullok
< auth	[success=1 default=ignore]	pam_sss.so use_first_pass
---
> auth	[success=3 default=ignore]	pam_unix.so nullok_secure
> auth	requisite			pam_sss.so use_first_pass
> auth	[success=1 default=ignore]	/lib64/security/pam_duo.so
```
... todo todo todo ...
