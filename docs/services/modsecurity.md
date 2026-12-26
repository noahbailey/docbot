# Modsecurity for Nginx

Install the nginx modules & core ruleset:

    sudo apt install libnginx-mod-http-modsecurity modsecurity-crs

Default rules files are in `/usr/share/modsecurity-crs/rules/`

## Config

Edit `/etc/nginx/modsecurity.local` and make sure the CRS ruleset is enabled. Both lines should be un-commented.

```
include modsecurity.conf
include /usr/share/modsecurity-crs/owasp-crs.load
```

Edit `/usr/share/modsecurity-crs/owasp-crs.load` and change "IncludeOptional" to "Include"

```
Include /etc/modsecurity/crs/crs-setup.conf
Include /etc/modsecurity/crs/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
Include /usr/share/modsecurity-crs/rules/*.conf
Include /etc/modsecurity/crs/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf
```

Turn off telemetry in `/etc/nginx/modsecurity.conf`

```
SecStatusEngine Off
```

## Configure Nginx

The `server` block must have the plugin enabled:

```
server {
    listen 443 ssl;
    ...
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity.local;
}
```


After these two lines are added, the config test should show additional output indicating the rules have been loaded:

```
$ sudo nginx -t
2026/12/11 15:06:00 [notice] 2805#2805: ModSecurity-nginx v1.0.3 (rules loaded inline/local/remote: 0/924/0)
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Nginx should be reloaded now, for the changes to take effect.

    sudo systemctl reload nginx


## Tuning rules

Check the log at `/var/log/nginx/modsec_audit.log`

`/etc/nginx/modsecurity.local` can be edited to whitelist rules.

An example: For Nextcloud there are some required allowlist rules.

```
SecRule REQUEST_URI "@beginsWith /remote.php" \
    "id:100200,phase:1,pass,nolog,\
    setvar:'tx.allowed_methods=GET HEAD POST OPTIONS PROPFIND PROPPATCH MKCOL COPY MOVE LOCK UNLOCK PUT DELETE REPORT',\
    setvar:'tx.allowed_request_content_type=|application/x-www-form-urlencoded| |multipart/form-data| |text/xml| |application/xml| |application/soap+xml| |application/json| |application/octet-stream| |text/plain|',\
    setvar:'tx.restricted_headers=/content-encoding/ /proxy/ /lock-token/ /content-range/ /if/',\
    ctl:ruleRemoveById=921110"

SecRule REQUEST_URI "@rx ^/(?:ocs|apps|settings)/" \
    "id:100201,phase:1,pass,nolog,\
    setvar:'tx.allowed_methods=GET HEAD POST OPTIONS PUT DELETE'"
```


## Enable blocking

Modsecurity does not enforce rules by default. This must be specifically enabled in `/etc/nginx/modsecurity.conf`

It's a good idea to leave it on the default permissive config for a couple days or weeks and get the false positve rate down to near zero before enabling blocking.

Change this line:

```
SecRuleEngine DetectionOnly
```

To:

```
SecRuleEngine On
```

If you're using some sort of file storage system, pay attention to the file upload limit as dictated by `SecRequestBodyLimit`, as it will return 403 or 413 for large file uploads. For something like Nextcloud where you're routinely uploading large media files, it may be beneficial to configure that feature to fail open. 

```
SecRequestBodyLimitAction ProcessPartial
SecResponseBodyLimitAction ProcessPartial
```


