## Available variables:
* interval - define time between running again DDNS (dynamic DNS) (_integer_ e.g. 5)
* time_unit - define time unit of time between running again DDNS (dynamic DNS) (seconds/minutes/hours) _string_ (e.g. seconds)
* api_token - API token of Cloudflare account (you have to create it at this [page](https://dash.cloudflare.com/profile/api-tokens), and choose "Edit zone DNS" template, then specify the domain, and create it, then copy it and paste to config.ini file) _string_
* zone_identifier - copy it from bottom right corner of panel of domain you chose, while creating API key _string_
* domain - name of domain you created API key for _string_ (e.g. example.org)
* name - name of subdomain you want to be assigned with your IP address _string_ (e.g. home)
* ttl - [wiki](https://en.wikipedia.org/wiki/Time_to_live#DNS_records) (not available if you set proxied to "True") (if set to 1 - automatic TTL) _integer_ (e.g. 3600)
* proxied - [wiki](https://developers.cloudflare.com/learning-paths/prevent-ddos-attacks/baseline/proxy-dns-records/) (True/False) _boolean_ (e.g. False)

If you used sample variables and your IP address would be 8.8.8.8, DNS record would look like this:
![Example DNS Record](https://i.ibb.co/hHzgYyL/example-DNSRecord.png)