# Health monitoring

## Behaviors

- Health monitoring is enabled by default for all proxied services
- If docker healthcheck is enabled, it will be used first. In this case, `use_get` and `path` will be ignored.
- In case docker healthcheck is not available (not enabled / failed to fetch), **GoDoxy** healthcheck will be used.

## Properties

| Property | Description                                      | Default | Allowed Values / Syntax     |
| -------- | ------------------------------------------------ | ------- | --------------------------- |
| disable  | disable health monitoring                        | false   | boolean                     |
| path     | relative path **(HTTP/s only)**                  | empty   | empty or URI like `/health` |
| use_get  | use GET method instead of HEAD **(HTTP/s only)** | false   | boolean                     |
| interval | health check interval                            | 5s      | duration                    |
| timeout  | health check timeout                             | 5s      | duration                    |

## Examples

### Docker compose

```yaml
services:
  qbittorrent:
    container_name: qbt
    image: nginx
    labels:
      proxy.qbt.healthcheck.use_get: true
    restart: unless-stopped
```

### Include file

```yaml
qbt:
  host: 10.0.0.1
  port: 8080
  healthcheck:
    use_get: true
```
