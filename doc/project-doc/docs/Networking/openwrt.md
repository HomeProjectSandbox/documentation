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

update firmware -> download sysupgrade image (connected to the device (ext4))
Use a Sysupgrade image to update a router that already runs OpenWrt. The image can be used with the LuCI web interface or the terminal.

- First step: change pw!!!!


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

- update firmware: Luci -> System -> Backup and flash firmware -> flash..

- setup interfaces
  - wlan0: (usb wifi): Network -> interfaces -> add new interface...
    - Troubleshooting
```
ssh root@192.168.1.1
iw dev
#or
ip link show
# You should see wlan0 (built-in) and wlan1 (USB). If wlan1 is missing → driver not installed yet (tell me the chipset/model).
```
usb wifi not detected:
```
# identify the chipset:
dmesg | grep -i usb

```

Let's install the driver: 
Network → Wireless → find radio0 → click Scan
Find your Telekom SSID → Join Network
Enter WiFi password
Network name: wwan_temp
Firewall zone: wan
Protocol: DHCP client
Save & Apply


LuCI → Network → Interfaces → LAN → Edit: (lan should be different subnet than the wifi)
IPv4 address: 192.168.2.1
IPv4 netmask: 255.255.255.0
Save & Apply

then (192.168.2.1 -> luci over ethernet) (after that wifi can work)

LuCI → System → Software
Click Update lists
Search: rtl8xxxu
Install kmod-rtl8xxxu

or via ssh: `opkg update && opkg install kmod-rtl8xxxu`

After install
Plug the USB WiFi back in (or if already plugged in):
```
rmmod rtl8xxxu && modprobe rtl8xxxu
# or just reboot
reboot
```
Then verify wlan1 appears:
```
iw dev
```

```
mkdir -p /lib/firmware/rtlwifi
wget -O /lib/firmware/rtlwifi/rtl8188eufw.bin \
  https://raw.githubusercontent.com/lwfinger/rtl8188eu/master/rtl8188eufw.bin

rmmod rtl8xxxu && modprobe rtl8xxxu
```

now radio1 is visible on the Network -> wireless (remove the other connection)
remove the wwan interface as well

Remove the temp connection:

Network → Wireless → radio0 → remove the wwan_temp association
Proceed with the full USB WiFi as WAN setup
Come back when wlan1 shows up.

try differnt usb -> scan 
Network name: wwanusb (firewall zone : wan) (setup wireless with radio2)

(now connected to the global network witrh usb wifi)
(wwan)

- Built-in WiFi (phy1) → IoT AP
LuCI → Network → Wireless → find (CYW43455 built-in)

Click Edit on the current phy1-sta0 (Telekom connection)
Change mode from Client to Access Point
SSID: e.g. MyIoT
Encryption: WPA2, set password
Country code: hu
Network: iotlan
Operating frequency : 2.4GHz
Channel: 1, 6, or 11 (or auto)
Save & Apply

Then Network -> interfaces
(change the subnet: 192.168.3.1)

create new interface manually
protocol static addreess (device iotlan) + setup dhcp server
Also — does the USB WiFi (phy0) have country code set too? Set it to HU as well.

TODO: access point