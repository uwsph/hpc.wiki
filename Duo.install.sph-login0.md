-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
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

... todo todo todo ...
