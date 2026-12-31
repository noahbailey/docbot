# Simple WireGuard VPN

Sourced from debian wiki:

* https://wiki.debian.org/SimplePrivateTunnelVPNWithWireGuard

Assumptions:

* Server is reachable by `vpn.example.com`
* VPN network is 10.8.0.1/24
* Server already has IP forwarding & NAT routing set up

## Install packages

Both client & server need the same utilities.

    sudo apt install wireguard wireguard-tools

The client may also require some additional packages to manage DNS config.

    sudo apt install openresolv

## Generate Keypairs

### Server keypair

This is run on the VPN server:

```
cd /etc/wireguard/

wg genkey | tee vpn-server-private.key | wg pubkey > vpn-server-public.key
```

### Client keypair

This is run on the VPN client:

```
cd /etc/wireguard/

wg genkey | tee vpn-client-private.key | wg pubkey > vpn-client-public.key
```

## Configure Server

Write the config file, including the content of the private key file.
Create the file `/etc/wireguard/wg0.conf`

```
# WireGuard remote access VPN service

[Interface]
PrivateKey = <content of vpn-server-private.key>
ListenPort = 55820

[Peer]
PublicKey = <content of vpn-client-public.key>
AllowedIPs = 10.8.0.0/24

```

Set up static interface in `/etc/network/interfaces.d/wg0`

```
iface wg0 inet static
    address 10.8.0.1/24
    pre-up ip link add wg0 type wireguard
    pre-up wg setconf wg0 /etc/wireguard/wg0.conf
```

If NAT is not already configured, add this to `/etc/nftables.conf`

```
add table wireguard-nat
table ip wireguard-nat {
        chain prerouting {
                type nat hook prerouting priority -100; policy accept;
        }
        chain postrouting {
                type nat hook postrouting priority 100; policy accept;
                oifname "ens5" masquerade
        }
}
```

Also be sure that forwarding & proxy arp are enabled. 

`/etc/sysctl.conf`

```
net.ipv4.conf.all.proxy_arp = 1
net.ipv4.ip_forward = 1
```

Apply the change: 

    sudo sysctl --system

## Configure client

Create the config file, `/etc/wireguard/wg0.conf`

```
# WireGuard client configuration

[Interface]
PrivateKey = <content of vpn-client-private.key>
Address = 10.8.0.2/24
DNS = 8.8.8.8

[Peer]
PublicKey = <content of vpn-server-public.key>
Endpoint = vpn.example.com:55820
AllowedIPs = 0.0.0.0/0, ::/0
```

It may also be helpful to reduce the MTU of the client when using mobile tethering, since they do a bunch of extra weird packet mangling. 

```
[Interface]
...
MTU = 1384
```

This may also be adjusted in the NetworkManager GUI.

## Startup server & client

On server:

    sudo systemctl enable --now wg-quick@wg0

```
# ifconfig wg0

wg0: flags=209<UP,POINTOPOINT,RUNNING,NOARP>  mtu 1420
        inet 10.8.0.1  netmask 255.255.255.0  destination 10.8.0.1
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 1000  (UNSPEC)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

On client:

    sudo wg-quick up wg0

### NetworkManager connection import

For a quick and easy toggle, use networkmanager

    sudo nmcli connection import type wireguard file /etc/wireguard/wg0.conf

### Check status

Show status of the connection, data sent, etc.

    sudo wg show wg0

Logs, when using NetworkManager:

```
device (wg0): state change: unmanaged -> unavailable (reason 'managed', managed-type: 'external')
device (wg0): state change: unavailable -> disconnected (reason 'user-requested', managed-type: 'full')
device (wg0): Activation: starting connection 'wg0' (3713a619-9ec6-427f-ae9f-a21dbc47e8d1)
device (wg0): state change: disconnected -> prepare (reason 'none', managed-type: 'full')
device (wg0): state change: prepare -> config (reason 'none', managed-type: 'full')
device (wg0): state change: config -> need-auth (reason 'none', managed-type: 'full')
device (wg0): state change: need-auth -> prepare (reason 'none', managed-type: 'full')
device (wg0): state change: prepare -> config (reason 'none', managed-type: 'full')
device (wg0): state change: config -> ip-config (reason 'none', managed-type: 'full')
device (wg0): state change: ip-config -> ip-check (reason 'none', managed-type: 'full')
device (wg0): state change: ip-check -> secondaries (reason 'none', managed-type: 'full')
device (wg0): state change: secondaries -> activated (reason 'none', managed-type: 'full')
device (wg0): Activation: successful, device activated.
```

### Extra things to check

Internal DNS and other internal pieces may need some additional firewall rules since the IP range for the VPN may be different than other intranet pieces.
