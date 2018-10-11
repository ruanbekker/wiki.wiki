## Kibana

### Kibana Queries:

Match specific fields:

```
geoip.src_ip.country: "South Africa"
```

Exclude specific fields:

```
NOT ipv4.protocol_name: "UDP"
```

IPv4 Length Up to 128:

```
ipv4.length: [128 TO *]
```

IPv4 Length from and to:

```
ipv4.length: [128 TO 400]
```

Multi Matches:

```
geoip.src_ip.country: "South Africa" AND ipv4.src_ip: "10.20.30.40" AND ipv4.length: [128 TO 400]
```

Grouping:

```
(ipv4.protocol_name: "UDP" OR ipv4.protocol_name: "ICMP") AND ipv4.length: [128 TO 400]
```

Match and Exclude with `-`:

```
ipv4.protocol_name: "UDP" OR ipv4.protocol_name: "ICMP" -"Durban" -"Upington"
```

Boolean:

```
NOT error.message: "some error message"
```

Mix AND with AND NOT:

```
ticket.group_id_name:"Ops" AND ticket.status_name:"Open" AND NOT ticket.deleted:true
```

Nginx Access Logs:

```
nginx.access.response_code:[200 TO 301] AND nginx.access.geoip.country_iso_code:ZA AND -nginx.access.url:*.css?* AND -nginx.access.url:*.js?* AND -nginx.access.url:\/ AND -nginx.access.url:\/wp-login.php

-nginx.access.url:*.js?* AND -nginx.access.url:*.css?* AND -nginx.access.url: \/author* AND -nginx.access.url: \/rss\/ AND fields.blog_name:sysadmins AND nginx.access.response_code:[200 TO 309]
```

### References:

- https://www.elastic.co/guide/en/beats/packetbeat/current/kibana-queries-filters.html
- http://lucene.apache.org/core/3_5_0/queryparsersyntax.html
- https://www.cheatography.com/swaglord/cheat-sheets/kibana/