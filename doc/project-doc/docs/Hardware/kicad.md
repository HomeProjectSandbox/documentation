---
sidebar_position: 1
---

# Kicad

## Setup with docker

create docker compose file

```
services:
  kicad:
    image: lscr.io/linuxserver/kicad:latest
    container_name: kicad
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Europe/Budapest
    volumes:
      - ./config:/config
      - ./projects:/projects
    ports:
      - "127.0.0.1:3050:3000"
      - "127.0.0.1:3051:3001"
    shm_size: "1gb"
    restart: unless-stopped
```

```
mkdir -p config projects
docker compose up -d
```


https://localhost:3051

https://github.com/HomeProjectSandbox/hw_projects