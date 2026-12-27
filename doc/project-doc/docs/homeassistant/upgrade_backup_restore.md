---
sidebar_position: 2
---

# Upgrade

## Create and save backup
Settings -> System -> Backups
![backup](../../static/img/homeassistant_upgrade/backup.png)

Download the backup. (Download the encription key also)

## Upgrade the homeassistant image
update the compose file (https://github.com/HomeProjectSandbox/homelab_docker/blob/main/raspberry/homeassistant/docker-compose.yaml)
`docker compose pull && docker compose up -d`

upload and restore the backup
![restore](../../static/img/homeassistant_upgrade/restore.png)

## Restore
![upload](../../static/img/homeassistant_upgrade/upload-backup.png)