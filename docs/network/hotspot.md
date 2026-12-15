# Wi-Fi Hotspot

## Firmware

    sudo apt install firmware-ath9k-htc

## Hostapd

    sudo apt install hostapd

`/etc/hostapd/hostapd.conf`

```ini
interface=wlan0
hw_mode=g
channel=11
ieee80211d=1
country_code=US
ieee80211n=1
wmm_enabled=1

ssid=mycoolwifi
wpa_passphrase=securepassword
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
```

## dnsmasq

    sudo apt install dnsmasq

`/etc/dnsmasq.conf`

```ini
interface=wlan0
dhcp-range=192.168.0.100,192.168.0.150,255.255.255.0,6h
```
