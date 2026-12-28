# Setup prometheus and grafana

Setup with docker compose

## prometheus
```
services:
  prometheus:
    image: prom/prometheus:v3.17.0
    container_name: prometheus
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yaml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/usr/share/prometheus/console_libraries'
      - '--web.console.templates=/usr/share/prometheus/consoles'
      - '--web.page-title=Raspberry prometheus'
      - '--web.enable-lifecycle'
    ports:
      - "9090:9090"
    networks:
      - monitoring
    restart: unless-stopped
```

We have a configfile where the scrape configs are stored.
https://prometheus.io/docs/prometheus/latest/storage/#on-disk-layout

flags: https://prometheus.io/docs/prometheus/latest/command-line/prometheus/#flags
- default `--web.listen-address` is used what is 0.0.0.0:9090
- `--web.console.templates` Path to the console template directory, available at /consoles.
- `--web.console.libraries` Path to the console library directory.
- `--web.page-title` Document title of Prometheus instance.
- `--storage.tsdb.retention.time` [DEPRECATED] How long to retain samples in storage. If neither this flag nor "storage.tsdb.retention.size" is set, the retention time defaults to 15d. Units Supported: y, w, d, h, m, s, ms. This flag has been deprecated, use the storage.tsdb.retention.time field in the config file instead. Use with server mode only.
- `--storage.tsdb.retention.size` [DEPRECATED] Maximum number of bytes that can be stored for blocks. A unit is required, supported units: B, KB, MB, GB, TB, PB, EB. Ex: "512MB". Based on powers-of-2, so 1KB is 1024B. This flag has been deprecated, use the storage.tsdb.retention.size field in the config file instead. Use with server mode only.

storage related settings moved to prometheus.yaml
```
storage:
  tsdb:
    retention:
      time: 15d
      size: 15GB
```

- `--web.enable-lifecycle` Enable shutdown and reload via HTTP request.

## grafana
https://grafana.com/docs/grafana/latest/setup-grafana/configure-docker/

```
  grafana:
    image: grafana/grafana:13.0.16
    container_name: grafana
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
      - ./grafana/dashboards:/var/lib/grafana/dashboards
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    ports:
      - "3000:3000"
    networks:
      - monitoring
    restart: unless-stopped

```

Grafana privionning: https://grafana.com/docs/grafana/latest/administration/provisioning/
can manage dashboards and data sources

we can define the dasboard location:
```
apiVersion: 1

providers:
  - name: 'Default'
    orgId: 1
    folder: ''
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    allowUiUpdates: true
    options:
      path: /var/lib/grafana/dashboards
```

can define the data source:
```
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

- GF_SECURITY_ADMIN_USER=admin sets the initial administrator username to admin.
- GF_SECURITY_ADMIN_PASSWORD=admin sets the initial password to admin. Grafana uses it only when creating the account. Restarting the container won’t reset a password you’ve changed.
- GF_USERS_ALLOW_SIGN_UP=false disables public self-registration. Administrators can still add users


## Upgrade

update the compose file, then:
`docker compose pull && docker compose up -d`

## Homeassistant setup
https://homeprojectsandbox.github.io/documentation/docs/category/homeassistant