# Debian Automatic Updates

## References

* https://manpages.debian.org/trixie/unattended-upgrades/unattended-upgrade.8.en.html

## Install & Configure

    sudo apt install unattended-upgrades needrestart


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

## Schedule

Check that the timer service is running:

    systemctl status apt-daily.timer
    systemctl status apt-daily-upgrade.timer

Override the schedule:

    sudo mkdir /etc/systemd/system/apt-daily-upgrade.timer.d/

Make a file at `/etc/systemd/system/apt-daily-upgrade.timer.d/override.conf`

```
[Timer]
OnCalendar=
OnCalendar=*-*-* 3:00
RandomizedDelaySec=0m
```

Reload and check the config:

```
sudo systemctl daemon-reload
systemctl list-timers apt-daily-upgrade.timer
NEXT                        LEFT LAST                         PASSED UNIT                    ACTIVATES                
Sun 2026-12-20 03:00:00 EST   6h Sat 2026-12-19 06:01:53 EST 14h ago apt-daily-upgrade.timer apt-daily-upgrade.service
```
