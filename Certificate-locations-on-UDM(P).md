# UDM(P) Certificate Locations and black magic

Seems like UI has the intention to provide the user the largest potential to adjust systems to their needs. I trust they are working on a thorough documentation when done with their solar panels or whatever comes next, on a best effort. In other words, one could also get the impression they want to make it as complicated as possible.


## Console ("HTTPS Web Interface")

Where to find and put the cert and key files - files are here:

```
# to secure the core web services
UBIOS_CERT_PATH='/mnt/data/unifi-os/unifi-core/config'
```

## Captive Portal (Guest Hotspot and WiFi-Manager)

Just for fun, UI does use a Java Keystore for that. So well, let's convert the standard certificate and get it imported into that.

```
# these two items are required for the captive portal only
CERT_IMPORT_CMD='java -jar /usr/lib/unifi/lib/ace.jar import_key_cert'
UNIFIOS_CERT_PATH='/data/unifi-core/config'
```

Copy the files, then restart

```
unifi-os restart
```

## RADIUS server certificates

```
root@udm:~# ls $DATADIR/udapi-config/raddb/certs/
ca.key           ca.pem           index.txt.attr   server-key.pem   server.pem
```

Status: Firmware 1.11.4 on UDM Pro, tested March 2022

