# Fail2ban - Nginx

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

## Modsecurity

### Filter Config

`/etc/fail2ban/filter.d/nginx-modsec.conf`


```
[Definition]
failregex = ^\[.*\] \d+\.\d+ <HOST> .*
ignoreregex = 
```
Test the regex:

    sudo fail2ban-regex /var/log/nginx/modsec_audit.log.1 /etc/fail2ban/filter.d/nginx-modsec.conf


### Jail Config

A jail tells the program who to ban.

`/etc/fail2ban/jail.d/nginx-modsec.conf`

```
[nginx-modsec]
filter   = nginx-modsec
enabled  = true
port     = http,https
backend  = auto
logpath  = /var/log/nginx/modsec_audit.log

bantime  = 10m
findtime = 10m
maxretry = 3
```

### Verify it's working

After a quick double check, reload the config

    sudo systemctl reload fail2ban

It should now show the jail in status:


```
sudo fail2ban-client status nginx-modsec
Status for the jail: nginx-modsec
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /var/log/nginx/modsec_audit.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
```

## Spam log

### Nginx Config

Configure nginx to log junk requests to the host IP to a separate log file:

```
server {
    listen 443 default ssl;
    listen [::]:443 default ssl;
    server_name _;
    ssl_certificate /etc/ssl/certs/ssl-cert-snakeoil.pem;
    ssl_certificate_key /etc/ssl/private/ssl-cert-snakeoil.key;
    ssl_protocols TLSv1.3 TLSv1.2;
    server_name_in_redirect off;

    location /healthz {
        return 200;
        access_log off; 
    }

    location / {
        return 420;
        access_log /var/log/nginx/spam.log; 
    }
}
```

### Filter Config

A filter config looks for the `420` responses in the log.

`/etc/fail2ban/filter.d/nginx-spamlog.conf`

```
[Definition]
failregex = ^<HOST> .*"\S+ [^"]*" 420\b
ignoreregex = 
```

Test the regex:

    sudo fail2ban-regex /var/log/nginx/spam.log /etc/fail2ban/filter.d/nginx-spamlog.conf

### Jail Config

A jail tells the program who to ban.

`/etc/fail2ban/jail.d/nginx-spamlog.conf`

```
[nginx-spamlog]
filter   = nginx-spamlog
enabled  = true
port     = http,https
backend  = auto
logpath  = /var/log/nginx/spam.log

bantime  = 1h
findtime = 10m
maxretry = 3
bantime.increment = true
bantime.factor    = 1
bantime.maxtime   = 1w
```

### Allowlist

It's good practice to ensure a few IPs you control are exempt.

`/etc/fail2ban/jail.local`

```
[DEFAULT]
ignoreip = 192.168.0.0/16
```

With all changes in place, reload the config.

    sudo systemctl reload fail2ban

### Verify it's working

It should immediately begin banning IPs:

```
sudo fail2ban-client status nginx-spamlog
Status for the jail: nginx-spamlog
|- Filter
|  |- Currently failed: 2
|  |- Total failed:     12
|  `- File list:        /var/log/nginx/spam.log
`- Actions
   |- Currently banned: 1
   |- Total banned:     1
   `- Banned IP list:   35.206.x.x
```

And should trust your IP:

```
sudo fail2ban-client get nginx-spamlog ignoreip

These IP addresses/networks are ignored:
`- 192.168.0.0/16
```