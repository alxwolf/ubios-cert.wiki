# Where to find and put the cert and key files

Files are here:

````
# to secure the core web services
UBIOS_CERT_PATH='/mnt/data/unifi-os/unifi-core/config'

# these two items are required for the captive portal only
CERT_IMPORT_CMD='java -jar /usr/lib/unifi/lib/ace.jar import_key_cert'
UNIFIOS_CERT_PATH='/data/unifi-core/config'
````

Copy the files, then restart

````
unifi-os restart
````

Status: Firmware 1.8.6 on UDM Pro, tested February 2021

## Bonus material: Using acme.sh `--deploy-hook ssh`with UDM(P)

Unrelated to this project: if you create the certificate and key on another device and want to deploy it via SSH to your UDM(P), the required environment variables for `acme.sh --deploy --deploy-hook ssh` are

````
DEPLOY_SSH_USER=root
UBIOS_CERT_PATH='/mnt/data/unifi-os/unifi-core/config'
DEPLOY_SSH_KEYFILE=${UBIOS_CERT_PATH}/unifi-core.key
DEPLOY_SSH_CERTFILE=${UBIOS_CERT_PATH}/unifi-core.crt
````

