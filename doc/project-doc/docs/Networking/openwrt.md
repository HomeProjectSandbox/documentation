---
sidebar_position: 1
---

# Openwrt setup with raspberry pi3

## Hardware:
- rasberry pi 3 model b+
  - RAM: 1GB
  - Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz
  - 2.4GHz and 5GHz IEEE 802.11.b/g/n/ac wireless LAN
  - Gigabit Ethernet over USB 2.0 (maximum throughput 300 Mbps)
  - pi internal wifi will be used for iot network
- TL-WN725N (wlan1, WAN client) ← gets known static IP (connects to main network)
- switch

## plan
![Plan](../../static/img/networkdiagram.svg)

OpenWrt Zones
wlan0 - wan - DHCP from telekom (usb Mode: client)
eth0 - lan (trusted) - subnet0
wlan1 - iot (untrusted) - subnet1 (builtin, mode AP)

Firewall Rules
IOT -> internet (allow)
IoT → Server (eth0) (block)
Server → IoT (allow)
Server → Internet (allow)
(Internet -> IOT blocked by design)


## Install openwrt to raspberry pi 3
- https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi
- raspberry pi 3 B+ factory image
- flash it to sdcard (raspberry pi imager - use custom)

connect with ethernet -> 192.168.1.1 (default)

```
ssh root@192.168.1.1
passwd

cd /etc/config
cp firewall firewall.bk     #backup
cp network network.bk     #backup
cp wireless wireless.bk     #backup

#change ip address in the network file example: 10.71.71.1
# +add option force_link '1'
```
