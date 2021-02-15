In August 2021, acme.sh plans to release v3.0 and will switch to ZeroSSL as default CA.

You can select which CA you want to use by setting the value for `DEFAULT_CA` in `ubioscert.env`.

Current choice is presented in the [source code of acme.sh](https://github.com/acmesh-official/acme.sh/blob/master/acme.sh) in the array `CA_NAMES`.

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

