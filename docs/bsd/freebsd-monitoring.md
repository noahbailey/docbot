# node_exporter on FreeBSD

## Exporter

    pkg install node_exporter

    service node_exporter enable
    service node_exporter start


/etc/rc.conf.local

```ini
node_exporter_args="--collector.loadavg --collector.zfs --collector.meminfo"
```

