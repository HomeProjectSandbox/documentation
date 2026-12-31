# Monitor homeassistant metrics

[Home Assistant Prometheus integration](https://www.home-assistant.io/integrations/prometheus/)
The Prometheus integration exposes metrics in a format which Prometheus can read.

To use the prometheus integration in your installation, add the following to your configuration.yaml file. After changing the configuration.yaml file, restart Home Assistant to apply the changes.

```
prometheus:
  namespace: hass
```

- namespace The “namespace” that will be assigned to all the Prometheus metrics. This is the prefix of the metric name. E.g., having myhass as the namespace will cause the device tracker metrics to be myhass_device_tracker_state, the switch metrics to be myhass_switch_state and so on. The default is to not add any prefix to the metrics name. (available in version 0.73.0 and later)

## prometheus

Important the long lived token shall be used on the prometheus side:
```
  - job_name: "hass"
    scrape_interval: 60s
    metrics_path: /api/prometheus

    scheme: http
    authorization:
      credentials_file: /etc/prometheus/hass.token
    static_configs:
      - targets: ['192.168.1.100:8123']
```

Get the long lived token:
(bottom left under the settings)
Username
![added device](../../static/img/homeassistant_prometheus/homeassistant_prometheus.png)

store the token under (https://github.com/HomeProjectSandbox/homelab_docker/tree/main/raspberry/prometheus_grafana/prometheus) as hass.token


## Exposed metrics

Example: ikea smart plug
![smart plug](../../static/img/homeassistant_prometheus/ikea_smart_plug.png)

Home Assistant groups metrics by entity domain and can also link them to areas and floors. A Matter plug typically appears under switch for on/off and sensor for power or energy. The exporter doesn’t include a matter integration label. Home Assistant metric labels