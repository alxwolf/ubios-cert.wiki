## OVH

Edit lines in `ubios-cert.env` as follows:

```
export DNS_API_PROVIDER="dns_ovh"

export OVH_AK="<your application key>"
export OVH_AS="<your application secret>"
export OVH_CK="<your consumer key>"
```

Refer to [OVH with acme.sh](https://github.com/acmesh-official/acme.sh/wiki/How-to-use-OVH-domain-api) for more details.