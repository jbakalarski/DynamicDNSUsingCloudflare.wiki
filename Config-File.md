## Available variables:
* autorun - should it run again after some time (boolean - e.g. True)
* interval - define time between running again DDNS (dynamic DNS) (integer - e.g. 5)
* time_unit - define time unit of time between running again DDNS (dynamic DNS) (seconds/minutes/hours) (string - e.g. seconds)
* api_token - API token of Cloudflare account (you have to create it at this [page](https://dash.cloudflare.com/profile/api-tokens), and choose "Edit zone DNS" template, then specify the domain, and create it, then copy it and paste to config.ini file) (string)
* zone_identifier - copy it from bottom right corner of panel of domain you chose, while creating API key (string)
* domain - name of domain you created API key for (string - e.g. example.org)
* name - name of subdomain you want to be assigned with your IP address (use @ for root or * for wildcard) (string - e.g. home)
* ttl - [wiki](https://en.wikipedia.org/wiki/Time_to_live#DNS_records) (not available if you set proxied to "True") (if set to 1 - automatic TTL) (integer - e.g. 3600)
* proxied - [wiki](https://developers.cloudflare.com/learning-paths/prevent-ddos-attacks/baseline/proxy-dns-records/) (True/False) (boolean - e.g. False)

If you used sample variables and your IP address would be 8.8.8.8, DNS record would look like this and would refresh every 5 seconds:
![Example DNS Record](https://i.ibb.co/hHzgYyL/example-DNSRecord.png)