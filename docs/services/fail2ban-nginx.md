# Fail2ban - Nginx

This is a super quick and easy way to keep the bots & riff-raff off your private server. 

## Install

    sudo apt install fail2ban

Check status:

```
$ sudo fail2ban-client status

Status
|- Number of jail:      1
`- Jail list:   sshd
```

By default it only has the sshd jail.


### Allowlist

It's good practice to ensure a few IPs you control are exempt.

`/etc/fail2ban/jail.local`

```
[DEFAULT]
ignoreip = 192.168.0.0/16
```


## Spam log

This is a config that seperates out the requests to the default vhost, usually the box's public IP, and puts them in a dedicated "spam" log. Default vhost is only ever touched by misconfigured clients or malicious bots, so it's fairly safe to block anybody poking it.

### Nginx Config

Nginx will be set up to log these requests with a special response code like `420` to make sure no non-spam request is accidentally blocked.

Configure nginx to log junk requests to the host IP to a separate log file, `/var/log/nginx/spam.log`

```
server {
    listen 443 default ssl;
    listen [::]:443 default ssl;
    server_name _;
    ssl_certificate /etc/ssl/certs/ssl-cert-snakeoil.pem;
    ssl_certificate_key /etc/ssl/private/ssl-cert-snakeoil.key;
    ssl_protocols TLSv1.3 TLSv1.2;
    server_name_in_redirect off;

    location / {
        return 420;
        access_log /var/log/nginx/spam.log; 
    }
}
```

### Filter Config

A filter config looks for the `420` responses in the log.

`/etc/fail2ban/filter.d/nginx-spamlog.conf`

```ini
[Definition]
failregex = ^<HOST> .*"\S+ [^"]*" 420\b
ignoreregex = 
```

Test the regex:

    sudo fail2ban-regex /var/log/nginx/spam.log /etc/fail2ban/filter.d/nginx-spamlog.conf

### Jail Config

A jail tells the program who to ban.

`/etc/fail2ban/jail.d/nginx-spamlog.conf`

```ini
[nginx-spamlog]
filter   = nginx-spamlog
enabled  = true
port     = http,https
backend  = auto
logpath  = /var/log/nginx/spam.log

bantime  = 6h
findtime = 30m
maxretry = 3
```


### Verify it's working

With all changes in place, reload the config.

    sudo systemctl reload fail2ban

It should immediately begin banning IPs. After a few hours it will look like this:

```
$ sudo fail2ban-client status nginx-spamlog

Status for the jail: nginx-spamlog
|- Filter
|  |- Currently failed: 2
|  |- Total failed:     418
|  `- File list:        /var/log/nginx/spam.log
`- Actions
   |- Currently banned: 3
   |- Total banned:     34
   `- Banned IP list:   192.0.2.33 198.51.100.3 203.0.113.130
```

And should trust your IP:

```
$ sudo fail2ban-client get nginx-spamlog ignoreip

These IP addresses/networks are ignored:
`- 192.168.0.0/16
```

## Modsecurity

First, install and setup the [Modsecurity](/services/modsecurity/) plugin for Nginx. 

This extends the functionality of Modsecurity to not only block bad requests, but ban hosts that repeatedly make malicious requests to the server.

### Filter Config

The filter will read IPs from the nginx error log.

`/etc/fail2ban/filter.d/nginx-modsec.conf`


```ini
[Definition]
failregex = \[error\] .*?\[client <HOST>\] ModSecurity: Access denied
ignoreregex = 
```
Test the regex:

    sudo fail2ban-regex /var/log/nginx/error.log /etc/fail2ban/filter.d/nginx-modsec.conf


### Jail Config

A jail tells the program who to ban. The `bantime` should start at 10m and be increased after a few days of testing. It's recommended to start with this low to prevent accidentally locking yourself out.

`/etc/fail2ban/jail.d/nginx-modsec.conf`

```ini
[nginx-modsec]
filter   = nginx-modsec
enabled  = true
port     = http,https
backend  = auto
logpath  = /var/log/nginx/error.log

bantime  = 6h
findtime = 30m
maxretry = 3
```

### Verify it's working

After a quick double check, reload the config

    sudo systemctl reload fail2ban

It should now show the jail in status:


```
$ sudo fail2ban-client status nginx-modsec

Status for the jail: nginx-modsec
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     5
|  `- File list:        /var/log/nginx/error.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     1
   `- Banned IP list:
```

## Dealing with _Bastards_

### Reporting badguys to abuseipdb

Update the jail configs to use an "Action" that automatically narcs the IP to AbuseIPDB.com

Configure the API key in `/etc/fail2ban/action.d/abuseipdb.local`

```
[Init]
abuseipdb_apikey = XXXXX
```

See [categories](https://www.abuseipdb.com/categories) for which IDs to use for each report. 

* Port Scan = 14
* Webapp Attack = 21

Example:

```
[nginx-modsec]
...
action = %(action_)s
         %(action_abuseipdb)s[abuseipdb_category="21"]
```

### Reporting badguys to blocklist.de

Update the config at `/etc/fail2ban/jail.local`

```
[DEFAULT]
sender              = blocklist@example.com
blocklist_de_apikey = YOUR_BLOCKLIST_DE_KEY
```

Config example: 

```
[nginx-modsec]
...
action = %(action_)s
         %(action_blocklist_de)s
```

### Extended bans for repeat offenders

Any IPs that are banned three times within one day are banned for increasingly long periods of time. 

`/etc/fail2ban/jail.local`

```
[recidive]
enabled         = true
findtime        = 1d
bantime         = 1w
bantime.maxtime = 12w
```

These can also be reported.

```
[recidive]
...
action = %(action_)s
         %(action_abuseipdb)s[abuseipdb_category="14,21"]
         %(action_blocklist_de)s
```

Check status:

```
$ sudo fail2ban-client status recidive 

Status for the jail: recidive
|- Filter
|  |- Currently failed: 28
|  |- Total failed:     29
|  `- File list:        /var/log/fail2ban.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
```

Check actions:


```
$ sudo fail2ban-client get recidive actions

The jail recidive has the following actions:
nftables, abuseipdb, blocklist_de
```

This configuration will not report IPs that get banned once, but repeat offenders will get their IPs reported to AbuseIPDB.
