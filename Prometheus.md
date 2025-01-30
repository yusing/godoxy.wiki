# Prometheus

## Prerequisites

To enable prometheus monitoring, set `GODOXY_PROMETHEUS_ADDR` environment variable (e.g. `:9090`)

[See Grafana dashboard template](https://github.com/yusing/go-proxy/blob/v0.9/examples/grafana_template.json)

## Example

Docker compose

```yaml
services:
  grafana:
    image: grafana/grafana-oss
    container_name: grafana
    restart: unless-stopped
    volumes:
      - ./grafana:/var/lib/grafana
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    restart: unless-stopped
    command: --web.enable-admin-api --config.file=/etc/prometheus/prometheus.yml
    volumes:
      - ./prom/config.yml:/etc/prometheus/prometheus.yml:ro
      - ./prom/data:/prometheus
```

Prometheus config

```yaml
scrape_configs:
  - job_name: GoDoxy
    metrics_path: /metrics
    scrape_interval: 5s
    scrape_timeout: 3s
    static_configs:
      - targets
        - 127.0.0.1:9090 # port should match `GODOXY_PROMETHEUS_ADDR`
```
