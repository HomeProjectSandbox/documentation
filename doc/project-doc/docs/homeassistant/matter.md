---
sidebar_position: 1
---


# How to setup matter device with homeassistant

Simple test: https://github.com/HomeProjectSandbox/homelab_docker/tree/main/esp32s/matter_test/matter-test (led control)

(we need matter server)
```
matter-server:
    image: ghcr.io/home-assistant-libs/python-matter-server:stable
    container_name: matter-server
    restart: unless-stopped
    # Required for mDNS to work correctly
    network_mode: host
    security_opt:
      # Needed for Bluetooth via dbus
      - apparmor:unconfined
    volumes:
      # Create an .env file that sets the USERDIR environment variable.
      - ./matter-server/data:/data/
      # Required for Bluetooth via D-Bus
      - /run/dbus:/run/dbus:ro
    # If you adjust command line, make sure to pass the default CMD arguments too:
    #command: --storage-path /data --paa-root-cert-dir /data/credentials --bluetooth-adapter 0
```

open homeassistant: https://192.168.1.100:8123/

Settings -> Devices & services -> Devices -> Add Device
![devices](../../static/img/homeassistant_matter/devices.png)

Add Matter device -> (with phone, scan qr code)

(Connect with 2.4Ghz network on the phone!!)
![added device](../../static/img/homeassistant_matter/added_device.png)