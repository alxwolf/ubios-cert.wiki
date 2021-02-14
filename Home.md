Welcome to the ubios-cert wiki!

# Installation

## Download the package

* `ssh` into your UDMP. 
* Download the archive to your home directory.
* Unzip it. 

````sh
# curl -JLO https://github.com/alxwolf/ubios-cert/archive/main.zip
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   121    0   121    0     0    489      0 --:--:-- --:--:-- --:--:--   489
100  5877    0  5877    0     0  12167      0 --:--:-- --:--:-- --:--:-- 12167
curl: Saved to filename 'ubios-cert-main.zip'
# unzip ubios-cert-main.zip 
Archive:  ubios-cert-main.zip
   creating: ubios-cert-main/
  inflating: ubios-cert-main/LICENSE
  inflating: ubios-cert-main/README.md
   creating: ubios-cert-main/ubios-cert/
   creating: ubios-cert-main/ubios-cert/on_boot.d/
  inflating: ubios-cert-main/ubios-cert/on_boot.d/99-ubios-cert.sh
  inflating: ubios-cert-main/ubios-cert/ubios-cert.env
  inflating: ubios-cert-main/ubios-cert/ubios-cert.sh
````

* [Make your adjustments](#make-your-adjustments) to `ubios-cert.env`
* Move the files to their proper place
* Enter the directory /mnt/data/ubios-cert
* Issue your certificate for the first time

````sh
# mv ubios-cert-main/ubios-cert /mnt/data/
# cd /mnt/data/ubios-cert/


````



## Make your adjustments

Adjust file `ubios-cert.env` to your liking. You typically only need to touch environment variables `CERT_HOSTS`, `DNS_API_PROVIDER` and `DNS_API_ENV`.

# First Run

`ssh` into your UDMP. Calling the script with parameter `initial` will


# Certificate Renewal

# De-installation and de-registration

`ssh` into your UDMP. Calling the script with parameter `cleanup` will

* Remove the cron file from `/etc/cron.d´
* Remove the boot trigger from `/mnt/data/on_boot.d/´
* Remove the (most recently issued) domains from the Let's Encrypt account
* De-activate the Let's Encrypt account

Then, you can delete the script directory. As always, be careful with `rm`.

`````sh
cd /mnt/data/
./ubios-cert/ubios-cert.sh cleanup
rm -irf ./ubios-cert

`````

Done.

## Debugging

* Increase the log level in `ubios-cert.sh` by setting `PODMAN_LOGLEVEL="--log-level 1"`
* Run `tail -f /mnt/data/ubios-cert/acme.sh/acme.sh.log`in separate terminal while running `sh ubios-cert.sh initial`, `sh ubios-cert.sh renew` or `sh ubios-cert.sh bootrenew` manually
