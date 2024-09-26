-   [Problem](#problem)
-   [Solution](#solution)
-   [Notes](#notes)
-   [Steps taken](#steps-taken)
    -   [generate csr](#generate-csr)
    -   [request cert](#request-cert)
    -   [retrieve cert](#retrieve-cert)
    -   [note expiration date](#note-expiration-date)
    -   [enable cert](#enable-cert)
    -   [test](#test)
    -   [record cert status](#record-cert-status)
    -   [set renewal reminder](#set-renewal-reminder)

## Problem

An inCommon SSL cert needs to be obtained and installed for this new cluster frontend

## Solution

Obtain and install inCommon SSL cert

## Notes

Among other references, installation and configuration steps are based on:

[[Ssl-cert-28510.cbs-david]]

<https://wiki.cac.washington.edu/display/infra/Obtain+a+Certificate+from+the+InCommon+CA>

## Steps taken

### generate csr

In a browser, I went to the UW Certificate Services site:

<https://iam-tools.u.washington.edu/cs/>

In the upper left-hand corner, in the Search box, I entered:

```
hpc.sph.washington.edu
```

No certificates were displayed.

On the server, I generated a new certificate signing request (CSR) as follows.

As root, I created apache-specific certificate-storage directories:
```bash
sudo -i
mkdir -p /etc/ssl/apache/{certs,misc,private}
```

I generated a new private key, specifying the output-file name and destination:
``` basj
cd /etc/ssl/apache/
openssl genrsa -out private/sph-hpc.key 2048
```

Then I generated a new CSR, specifying the previously-generated key along with the new output-file destination.

``` bash
openssl req -key private/sph-hpc.key -new -sha256 -out misc/sph-hpc.csr
```

input/output:

Note: At the 'password' and 'optional company name' prompts, I simply hit [enter]

```
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:Washington
Locality Name (eg, city) []:Seattle
Organization Name (eg, company) [Internet Widgits Pty Ltd]:University of Washington
Organizational Unit Name (eg, section) []:SPH
Common Name (e.g. server FQDN or YOUR name) []:hpc.sph.washington.edu
Email Address []:bite@uw.edu

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```

I viewed the CSR:

```bash
cat misc/sph-hpc.csr
```

output:
```
-----BEGIN CERTIFICATE REQUEST-----
MIIC6DCCAdACAQAwgaIxCzAJBgNVBAYTAlVTMRMwEQYDVQQIDApXYXNoaW5ndG9u
MRAwDgYDVQQHDAdTZWF0dGxlMSEwHwYDVQQKDBhVbml2ZXJzaXR5IG9mIFdhc2hp
bmd0b24xDDAKBgNVBAsMA1NQSDEfMB0GA1UEAwwWaHBjLnNwaC53YXNoaW5ndG9u
LmVkdTEaMBgGCSqGSIb3DQEJARYLYml0ZUB1dy5lZHUwggEiMA0GCSqGSIb3DQEB
AQUAA4IBDwAwggEKAoIBAQDAfC02bttH12gYWi5dXVuLTY8sa2cG3ZuGC3DKwB+U
1Inn40l8vV/iD4PuRCE74b0pCk7CGQUj/UrlXnvmdaDN4ezN0H60cgh8Yxwk2WXD
FvGfsMzW4BNRxUGM7/cyg3nsNezIDfO+tqOd7R4LIm8WTv4XEtUjVm1JRN1oWy55
5Cx860QIlnaVxm7HeTfrLtMNHyuuDMqHXfKRSO9f9x7VJMrEH4zkYRVM5b1nMFaB
JOuVup8w64jK1eCHLZoVuROP5Uj5hU/SdC+Opb3mpxQMTQdPO0hFUOGVzW41z2f+
B2mJxZKpT21ZybD+LHpezDVJMXSj+11QiMkTBgPcpzJzAgMBAAGgADANBgkqhkiG
9w0BAQsFAAOCAQEACZJw+/O9PMgh47oK5GTfJ5qkpAubRSnT9Apk9Sv+Z7PN3qM7
84Tw4nTJjIoDigK0YHmyCtmb7kQwFbgPiJwK/chRH0ToIAaGvFidLgZeNHOPdtVY
SOvribIrsbje2OvQgxRu0TXYvmBlhLhCEf/BSsfFkRIliLpbYMGvw9e2R2RzQUxF
HkzItsaU6brgLBWgf+R/U7D0KsXnnRqwvg4EK+IYYMxlSSH1Uyv5sIBpcZtcpkaN
ubZ9j6Y3JFOphzFSbtc8snWeeOVbQPPrPxJ/eGX5QDDjfL7bMvDJjXq3y0g8FfFU
Hxp5/RUk5DLIx5WOKOYUejsOmRpMo6LIdcOD3A==
-----END CERTIFICATE REQUEST-----
```

### request cert

In a browser, I returned to the UW Certificate Services site. In the CERTIFICATE SERVICE menu, I clicked [Verify DNS Ownership]

I entered the DNS name:
```
hpc.sph.washington.edu
```

I clicked [Verify ownership]

The site reported:
```
Status: You are an owner of that domain
```

In the CERTIFICATE SERVICE menu, I clicked [New inCommon Certificate]

I completed the provided form, inserting the text of the newly-created *.csr file into the 'CSR (PEM)' field, then completing the remaining fields as follows:
```
AltNames: *.hpc.sph.washington.edu
Type: SSL
Server: Apache
Number of servers: 1
Lifetime: 1 year
```

Note: For certificate lifetime, "1 year" is now the only option.

I clicked [Submit request]

The site reported:
```
Request 28637 submitted.
Authority:	InCommon
Identifier:	9950187
```

A short time later, I got an email message informing me that the certificate was ready for retrieval. The message:

[[Media:sph-hpc-28637.txt]]

Note: The resulting certificate number matches the above "Request" number.

### retrieve cert

In a browser, on the UW Certificate Services site, I located and selected the new certificate.

On the right-hand side of the page, I clicked [Get PEM]

In the pop-up window, I selected and copied the certificate text.

Back on the server, I created a new certificate file, inserting the PEM text copied from the pop-up window:
``` bash
vi certs/sph-hpc.crt-28637
cat certs/sph-hpc.crt-28637
```

'cat' output:
```
-----BEGIN CERTIFICATE-----
MIIG9TCCBV2gAwIBAgIRAKOqwhdvGXdS9Uxc45UHLewwDQYJKoZIhvcNAQEMBQAw
RDELMAkGA1UEBhMCVVMxEjAQBgNVBAoTCUludGVybmV0MjEhMB8GA1UEAxMYSW5D
b21tb24gUlNBIFNlcnZlciBDQSAyMB4XDTI0MDgxMzAwMDAwMFoXDTI1MDgxMzIz
NTk1OVowZjELMAkGA1UEBhMCVVMxEzARBgNVBAgTCldhc2hpbmd0b24xITAfBgNV
BAoTGFVuaXZlcnNpdHkgb2YgV2FzaGluZ3RvbjEfMB0GA1UEAxMWaHBjLnNwaC53
YXNoaW5ndG9uLmVkdTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMB8
LTZu20fXaBhaLl1dW4tNjyxrZwbdm4YLcMrAH5TUiefjSXy9X+IPg+5EITvhvSkK
TsIZBSP9SuVee+Z1oM3h7M3QfrRyCHxjHCTZZcMW8Z+wzNbgE1HFQYzv9zKDeew1
7MgN8762o53tHgsibxZO/hcS1SNWbUlE3WhbLnnkLHzrRAiWdpXGbsd5N+su0w0f
K64Myodd8pFI71/3HtUkysQfjORhFUzlvWcwVoEk65W6nzDriMrV4IctmhW5E4/l
SPmFT9J0L46lveanFAxNB087SEVQ4ZXNbjXPZ/4HaYnFkqlPbVnJsP4sel7MNUkx
dKP7XVCIyRMGA9ynMnMCAwEAAaOCAz4wggM6MB8GA1UdIwQYMBaAFO9MAJKm+3Yu
XpXiyV+HGxnVTeLZMB0GA1UdDgQWBBTNePtk/xUPNZhemd5HA76Z6bAhTDAOBgNV
HQ8BAf8EBAMCBaAwDAYDVR0TAQH/BAIwADAdBgNVHSUEFjAUBggrBgEFBQcDAQYI
KwYBBQUHAwIwSQYDVR0gBEIwQDA0BgsrBgEEAbIxAQICZzAlMCMGCCsGAQUFBwIB
FhdodHRwczovL3NlY3RpZ28uY29tL0NQUzAIBgZngQwBAgIwQAYDVR0fBDkwNzA1
oDOgMYYvaHR0cDovL2NybC5zZWN0aWdvLmNvbS9JbkNvbW1vblJTQVNlcnZlckNB
Mi5jcmwwcAYIKwYBBQUHAQEEZDBiMDsGCCsGAQUFBzAChi9odHRwOi8vY3J0LnNl
Y3RpZ28uY29tL0luQ29tbW9uUlNBU2VydmVyQ0EyLmNydDAjBggrBgEFBQcwAYYX
aHR0cDovL29jc3Auc2VjdGlnby5jb20wggF9BgorBgEEAdZ5AgQCBIIBbQSCAWkB
ZwB2AN3cyjSV1+EWBeeVMvrHn/g9HFDf2wA6FBJ2Ciysu8gqAAABkUzs2KYAAAQD
AEcwRQIhAIRctZJvoH4uh+V+zErzyr/HrKLN1AEphmhw2Gg0/qVDAiA5z1hxoJOh
0FmIlkHpIYSAuPh+3cxidbl0PFNBHiTosQB2AA3h8jAr0w3BQGISCepVLvxHdHyx
1+kw7w5CHrR+Tqo0AAABkUzs2IYAAAQDAEcwRQIhAO2v/QGIQTzomuMxlKIeLZTO
fLjW7FbntMTygufC0l5nAiBR38U34EQxCZRiTHzxlkiJvtO7r5xwgB2RaeP/DLPy
BAB1ABLxTjS9U3JMhAYZw48/ehP457Vih4icbTAFhOvlhiY6AAABkUzs2IQAAAQD
AEYwRAIgbq0JNWNQOiyfPkUYoCT9400c9Uooc6mRNiTq6Ht1GecCIH9F86PlaV8A
16eiOCiZYQylqBDib40i0mijramkRbzpMDsGA1UdEQQ0MDKCFmhwYy5zcGgud2Fz
aGluZ3Rvbi5lZHWCGCouaHBjLnNwaC53YXNoaW5ndG9uLmVkdTANBgkqhkiG9w0B
AQwFAAOCAYEAYbgouWaxDqEL9JPgWTC7MFfQZUyz9YYcfVo/9/pAD+qzFGd0YH7O
vWPI8aFlnIOPMvgNaqc/RScmzQGi1BY6YaxI+DcBDCF7URyEnXXmDXi8dQE187Et
gl0Z1zVq7/mJRlBMScar2yn72ITY/FE/MY9EaUgQwPKBNbxqQS4lMFY1GezXbTwK
CptyHBB4t9oYWGXBdSlKOjJOJFompF2TF4+nGo05ZER2sNnETS6MkB5bqqFCss98
XLpPCuqpuxp1W7mAY3QtxYv/R+Nx4BWwI5wx09sVN6AHa2/UuKRXeAm+u6wyjsiG
TtPpg/ShqQNYOO+72YmCprRNmRZWv/YjogiGUYml5BrnwLt4eesK9/pPSGq/Zojp
NclMCgEM+RN8rC36iWcvZGsyEuvawLYeJ9HCiUL1mg81StOBb7/PLYg0OlgEtEBb
E+rh/8HXqhVkb9lb3iORm8UzqSbQp59BNj2+AlVOiwzGrvjvo6QgGjWbbQXhvNQN
7z3BpPPXuLoR
-----END CERTIFICATE-----
```

I created a symlink:
``` bash
ln -s /etc/ssl/apache/certs/sph-hpc.crt-28637 /etc/ssl/apache/certs/sph-hpc.crt
```

Back on the iam-tools site, I closed the certificate pop-up window. I then clicked [InCommon intermediate certificates]

On the resulting page ...

<https://wiki.cac.washington.edu/display/infra/InCommon+SSL+Intermediate+Certificates>

... I selected and copied the certificate text.

On the system itself, I created the intermediate certificate file, inserting the PEM text copied from the pop-up window:
``` bash
vi certs/ic-intermediate.crt
cat certs/ic-intermediate.crt
```

'cat' output:
```
InCommon RSA Server CA 2
======================
-----BEGIN CERTIFICATE-----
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
-----END CERTIFICATE-----
 
USERTrust RSA Certification Authority
=====================================
-----BEGIN CERTIFICATE-----
MIIFgTCCBGmgAwIBAgIQOXJEOvkit1HX02wQ3TE1lTANBgkqhkiG9w0BAQwFADB7
MQswCQYDVQQGEwJHQjEbMBkGA1UECAwSR3JlYXRlciBNYW5jaGVzdGVyMRAwDgYD
VQQHDAdTYWxmb3JkMRowGAYDVQQKDBFDb21vZG8gQ0EgTGltaXRlZDEhMB8GA1UE
AwwYQUFBIENlcnRpZmljYXRlIFNlcnZpY2VzMB4XDTE5MDMxMjAwMDAwMFoXDTI4
MTIzMTIzNTk1OVowgYgxCzAJBgNVBAYTAlVTMRMwEQYDVQQIEwpOZXcgSmVyc2V5
MRQwEgYDVQQHEwtKZXJzZXkgQ2l0eTEeMBwGA1UEChMVVGhlIFVTRVJUUlVTVCBO
ZXR3b3JrMS4wLAYDVQQDEyVVU0VSVHJ1c3QgUlNBIENlcnRpZmljYXRpb24gQXV0
aG9yaXR5MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAgBJlFzYOw9sI
s9CsVw127c0n00ytUINh4qogTQktZAnczomfzD2p7PbPwdzx07HWezcoEStH2jnG
vDoZtF+mvX2do2NCtnbyqTsrkfjib9DsFiCQCT7i6HTJGLSR1GJk23+jBvGIGGqQ
Ijy8/hPwhxR79uQfjtTkUcYRZ0YIUcuGFFQ/vDP+fmyc/xadGL1RjjWmp2bIcmfb
IWax1Jt4A8BQOujM8Ny8nkz+rwWWNR9XWrf/zvk9tyy29lTdyOcSOk2uTIq3XJq0
tyA9yn8iNK5+O2hmAUTnAU5GU5szYPeUvlM3kHND8zLDU+/bqv50TmnHa4xgk97E
xwzf4TKuzJM7UXiVZ4vuPVb+DNBpDxsP8yUmazNt925H+nND5X4OpWaxKXwyhGNV
icQNwZNUMBkTrNN9N6frXTpsNVzbQdcS2qlJC9/YgIoJk2KOtWbPJYjNhLixP6Q5
D9kCnusSTJV882sFqV4Wg8y4Z+LoE53MW4LTTLPtW//e5XOsIzstAL81VXQJSdhJ
WBp/kjbmUZIO8yZ9HE0XvMnsQybQv0FfQKlERPSZ51eHnlAfV1SoPv10Yy+xUGUJ
5lhCLkMaTLTwJUdZ+gQek9QmRkpQgbLevni3/GcV4clXhB4PY9bpYrrWX1Uu6lzG
KAgEJTm4Diup8kyXHAc/DVL17e8vgg8CAwEAAaOB8jCB7zAfBgNVHSMEGDAWgBSg
EQojPpbxB+zirynvgqV/0DCktDAdBgNVHQ4EFgQUU3m/WqorSs9UgOHYm8Cd8rID
ZsswDgYDVR0PAQH/BAQDAgGGMA8GA1UdEwEB/wQFMAMBAf8wEQYDVR0gBAowCDAG
BgRVHSAAMEMGA1UdHwQ8MDowOKA2oDSGMmh0dHA6Ly9jcmwuY29tb2RvY2EuY29t
L0FBQUNlcnRpZmljYXRlU2VydmljZXMuY3JsMDQGCCsGAQUFBwEBBCgwJjAkBggr
BgEFBQcwAYYYaHR0cDovL29jc3AuY29tb2RvY2EuY29tMA0GCSqGSIb3DQEBDAUA
A4IBAQAYh1HcdCE9nIrgJ7cz0C7M7PDmy14R3iJvm3WOnnL+5Nb+qh+cli3vA0p+
rvSNb3I8QzvAP+u431yqqcau8vzY7qN7Q/aGNnwU4M309z/+3ri0ivCRlv79Q2R+
/czSAaF9ffgZGclCKxO/WIu6pKJmBHaIkU4MiRTOok3JMrO66BQavHHxW/BBC5gA
CiIDEOUMsfnNkjcZ7Tvx5Dq2+UUTJnWvu6rvP3t3O9LEApE9GQDTF1w52z97GA1F
zZOFli9d31kWTz9RvdVFGD/tSo7oBmF0Ixa1DVBzJ0RHfxBdiSprhTEUxOipakyA
vGp4z7h/jnZymQyd/teRCBaho1+V
-----END CERTIFICATE-----
```

I adjusted permissions:
``` bash
chown -R root:www-data /etc/ssl/apache
chmod -R 0550 /etc/ssl/apache/private
```

### note expiration date

I made note of the expiration date:
``` bash
openssl x509 -in /etc/ssl/apache/certs/sph-hpc.crt -noout -dates
```

output:
```
notBefore=Aug 13 00:00:00 2024 GMT
notAfter=Aug 13 23:59:59 2025 GMT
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

Note: I left Strict-Transport-Security disabled for the moment; I plan to enable it after verifying that some necessary web services (ubuntu package repo, Grafana, other?) work over https first.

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
```
systemctl reload apache2
systemctl restart apache2
```

### test

In a web browser (Chrome), I entered the following URL:

<https://sph-login0.hpc.sph.washington.edu>

The site loaded.

In the browser address field, I clicked the lock symbol next to the URL

In the pop-up window, I clicked [Certificate (Valid)]

The Certificate Viewer pop-up window was displayed:

[[File:Incommon-ssl-cert-sph-hpc-28637.jpg]]

I closed all of the pop-up windows.

### record cert status

I updated the procedure used to track cert status:

nope

### set renewal reminder

nope

On the BITE events calendar, I added a cert-renewal reminder for an appropriate date (a few days prior to expiration).