# GeoIP for Nginx

## References:

* https://stackoverflow.com/questions/37389803/whitelist-ips-in-nginx-virtual-host-file-country-blocking
* https://nginx.org/en/docs/http/ngx_http_geoip_module.html
* https://nginx.org/en/docs/http/ngx_http_geo_module.html

## Install geoip

See geoip page [here](/general/geoip/)

Confirm the module is present: 

    /usr/sbin/nginx -V | grep geoip

### Reload nginx on database update

This adds an additional service reload step after the database update.

`/etc/systemd/system/geoipupdate.service.d/override.conf`

```ini
[Service]
ExecStartPost=/usr/bin/systemctl reload nginx
```

Systemd needs a quick reload to pick up this change.

    sudo systemctl daemon-reload

Further geoipupdate.timer executions will reload nginx as well, to make the updated database takes effect immediately. 

## Install nginx module

This works well on Debian & Ubuntu servers.

    sudo apt install libnginx-mod-http-geoip2


## Configure nginx

Configure nginx to examine the source IP of the request and the geoip lookup. Internal IPs can bypass the source IP check since they will not have an entry in the geo ip database. 

The country code should be only set to country where the server and its users reside. 

This is configured in `/etc/nginx/conf.d/geoip.conf` so it's included by `nginx.conf`

```
geoip2 /var/lib/GeoIP/GeoLite2-Country.mmdb {
    auto_reload 5m;
    $geoip2_data_country_name country names en;
    $geoip2_data_country_code default=US country iso_code;
}

map $geoip2_data_country_code $allowed_country {
    default 0;
    CA 1;
}

geo $internal {
    default         0;
    127.0.0.0/8     1;
    192.168.0.0/16  1;
}

map "$internal:$allowed_country" $geo_filter_allow {
    "1:0"   1;  #Internal / Geoip denied country
    "1:1"   1;  #Internal / Geoip allowed country
    "0:1"   1;  #External / Geoip allowed country
    default 0;  #Deny external / not allowed country
}
```

Checking the variable `$geo_filter_allow` will give `1` or True for an allowed connection, and `0` or False for all others.

## Configure site for restrictions

The `$geo_filter_allow` check can happen at the `server` or `location` level.

Most configurations use 403, but that can get lost in logs. It may be better to use a unique code between 405-490 while tuning the config to make log searching easier.

```
server {
    listen 443 ssl;
    ...
    if ($geo_filter_allow = 0) {
        return 451;
    }
}
```

## Allowing monitoring services

A common problem with Geoblocking IPs in the USA is that many uptime monitoring services have primary servers there, causing false positives for downtime.
We can prevent this by adding those ranges to the trusted IP list in `geoip.conf`

Example, using uptimerobot. Download the list of IP addresses, and format them for nginx geo format.

    curl -s  https://cdn.uptimerobot.com/api/IPv4.txt | sed 's/$/  1;/' > /opt/uptimerobot-ips.conf

Modify the nginx `geo` statement above to allow all the IP addresses used by the monitoring system:

```
geo $internal {
    include  /opt/uptimerobot-ips.conf;
    default         0;
    127.0.0.0/8     1;
    192.168.0.0/16  1;
}
```

### Automatically update trusted IP ranges

To keep things working smoothly, the trusted IP list should be updated frequently. 

This pulls the latest IP list from the provider, and then reloads nginx to pick up the changes.

`/opt/trusted-ip-update.sh`

```sh
#!/bin/bash
set -e
curl -s  https://cdn.uptimerobot.com/api/IPv4.txt | \
    sed 's/$/  1;/' > /opt/uptimerobot-ips.conf
systemctl reload nginx
echo "Done"
```

Make sure the script is executable

    sudo chmod +x /opt/trusted-ip-update.sh

Create the service & timer units.

`/etc/systemd/system/trusted-ip-update.service`

```ini
[Unit]
Description=Update trusted IPs for Nginx

[Service]
Type=oneshot
ExecStart=/opt/trusted-ip-update.sh
```

`/etc/systemd/system/trusted-ip-update.timer`

```ini
[Unit]
Description=Update trusted IPs for Nginx

[Timer]
OnCalendar=weekly

[Install]
WantedBy=timers.target
```

Then enable & start the timer

    sudo systemctl daemon-reload
    sudo systemctl enable --now trusted-ip-update.timer

The job will run on a weekly basis.

```
systemctl list-timers trusted-ip-update.timer
NEXT                            LEFT LAST PASSED UNIT                    ACTIVATES                
Mon 2026-12-28 00:00:00 EST 1 day 4h -         - trusted-ip-update.timer trusted-ip-update.service
```
