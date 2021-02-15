In August 2021, acme.sh plans to release v3.0 and [will switch to ZeroSSL](https://github.com/acmesh-official/acme.sh/wiki/Change-default-CA-to-ZeroSSL) as default CA.

You can select which CA you want to use by 

* setting the value for `DEFAULT_CA` in `ubioscert.env` and 
* running `sh /mnt/data/ubios-cert/ubios-cert.sh setdefaultca`.

Current choice of CAs is in the array [`CA_NAMES` of acme.sh](https://github.com/acmesh-official/acme.sh/blob/master/acme.sh).

````sh
CA_NAMES="
LetsEncrypt.org,letsencrypt
LetsEncrypt.org_test,letsencrypt_test,letsencrypttest
BuyPass.com,buypass
BuyPass.com_test,buypass_test,buypasstest
ZeroSSL.com,zerossl
"
````

To stay with Let's Encrypt, set

````
DEFAULT_CA="letsencrypt"
````

Last update: February 15, 2021

