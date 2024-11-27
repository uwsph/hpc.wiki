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

<https://duo.com/docs/duounix>

<https://joshua-d-miller.com/configuring-ubuntu-server-for-active-directory-authentication-with-duo>

## Steps taken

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
