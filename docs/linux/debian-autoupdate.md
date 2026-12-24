# Debian Automatic Updates

## References

* https://manpages.debian.org/trixie/unattended-upgrades/unattended-upgrade.8.en.html

## Install & Configure

    sudo apt install unattended-upgrades needrestart

Enable the feature. The default file path varies by distribution:

* Debian - `/etc/apt/apt.conf.d/20auto-upgrades`
* Ubuntu - `/etc/apt/apt.conf.d/10periodic`

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

The configuration file is at `/etc/apt/apt.conf.d/50unattended-upgrades`


Example: automatic security updates only

```
Unattended-Upgrade::Origins-Pattern {
        "origin=Debian,codename=${distro_codename},label=Debian";
        "origin=Debian,codename=${distro_codename},label=Debian-Security";
        "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
}
```

Example: automatic updates for full system

```
Unattended-Upgrade::Origins-Pattern {
        "origin=Debian,codename=${distro_codename}-updates";
        "origin=Debian,codename=${distro_codename},label=Debian";
        "origin=Debian,codename=${distro_codename},label=Debian-Security";
        "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
}
```

Example: send email to root if error occurs during update:

```
Unattended-Upgrade::Mail "root";
Unattended-Upgrade::MailReport "only-on-error";
```

Example: automatically reboot when complete:

```
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-WithUsers "true";
```


Test configuration

    sudo unattended-upgrades --dry-run --debug

Enable the service:

    sudo systemctl enable --now 
    
## Schedule

There are two schedules, one to download packages and one to install them. 

* `apt-daily.timer` - Downloads packages. Will run at 02:30
* `apt-daily-upgrade.timer` - Installs packages. Will run at 03:00

By default, these basically run at random times. It should be regular and deterministic. 

Override the schedule:

    sudo mkdir /etc/systemd/system/apt-daily.timer.d/
    sudo mkdir /etc/systemd/system/apt-daily-upgrade.timer.d/

Edit the schedules: 

1. `/etc/systemd/system/apt-daily.timer.d/override.conf`

```
[Timer]
OnCalendar=
OnCalendar=*-*-* 2:30
RandomizedDelaySec=0m
```

2.  `/etc/systemd/system/apt-daily-upgrade.timer.d/override.conf`

```
[Timer]
OnCalendar=
OnCalendar=*-*-* 3:00
RandomizedDelaySec=0m
```

Reload and check the config:

```
$ sudo systemctl daemon-reload

NEXT                        LEFT LAST                         PASSED UNIT                    ACTIVATES                
Thu 2026-12-24 02:30:00 EST   9h Wed 2026-12-23 02:30:01 EST 14h ago apt-daily.timer         apt-daily.service
Thu 2026-12-24 03:00:00 EST   9h Wed 2026-12-23 03:00:01 EST 14h ago apt-daily-upgrade.timer apt-daily-upgrade.service
```

After an update run, check the log files:

    sudo less /var/log/unattended-upgrades/unattended-upgrades.log  
    sudo less /var/log/dpkg.log
